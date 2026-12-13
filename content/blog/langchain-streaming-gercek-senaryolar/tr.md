---
title: "LangChain Streaming: Reasoning, Tool Call ve Onay Akışı"
description: "LangChain streaming ile reasoning token'ları, structured output, tool call parçaları, guardrail ve human-in-the-loop onayı nasıl yönetilir?"
date: 2026-12-11
topic: ai
tags: [langchain, streaming, agents, human-in-the-loop, python]
draft: false
---

Ekrana sadece düz metin akıtmak işin en kolay kısmı. Gerçek bir uygulamada kullanıcıya modelin düşünme adımlarını ayrı bir kutuda göstermek, tool çağrısının parametrelerini yazılırken izlemek, yapısal JSON çıktısını doğrulamak ya da kritik bir araç çalışmadan önce kullanıcıdan onay almak gerekiyor. **LangChain'in `content_blocks` standardı ve çoklu `stream_mode` desteği sayesinde bu senaryoların hepsini aynı streaming döngüsü içinde temiz bir şekilde yönetebiliyoruz.**

[Serinin ilk yazısında](/blog/langchain-ile-streaming-kullanimi) `updates`, `messages` ve `custom` modlarını ve `version="v2"` formatını konuşmuştuk. Bu yazıda günlük ürün geliştirmede en çok karşılaşılan beş gerçek senaryoyu tek tek ele alıyoruz.

> **Bu yazının kapsamı:** Bu yazıda `create_agent` üzerindeki ileri streaming senaryolarına odaklanıyoruz. Düşük seviye LangGraph grafik modları (`checkpoints`, `tasks`, `debug`), `nostream` ve Deep Agents subagent akışları [serinin üçüncü yazısında](/blog/langgraph-ve-deep-agents-streaming) yer alıyor.

## Düşünme (reasoning) token'larını ayırmak

Reasoning destekli modeller (Anthropic thinking veya OpenAI reasoning gibi) cevabı yazmadan önce bir düşünme süreci yürütüyor. LangChain, sağlayıcıların farklı yanıt formatlarını `token.content_blocks` altında tek bir `"reasoning"` tipinde birleştiriyor. Yani Anthropic veya OpenAI için ayrı ayrıştırma kodu yazmamız gerekmiyor.

```python
from langchain.agents import create_agent
from langchain.messages import AIMessageChunk
from langchain_anthropic import ChatAnthropic

def get_weather(city: str) -> str:
    """Verilen şehir için hava durumunu döndürür."""
    return f"{city} için hava güneşli!"

model = ChatAnthropic(
    model_name="claude-sonnet-4-6",
    thinking={"type": "enabled", "budget_tokens": 5000},
)

agent = create_agent(model=model, tools=[get_weather])

for chunk in agent.stream(
    {"messages": [{"role": "user", "content": "İstanbul'da hava nasıl?"}]},
    stream_mode="messages",
    version="v2",
):
    token, _metadata = chunk["data"]
    if not isinstance(token, AIMessageChunk):
        continue

    reasoning = [b for b in token.content_blocks if b["type"] == "reasoning"]
    text = [b for b in token.content_blocks if b["type"] == "text"]

    if reasoning:
        print(f"[düşünüyor] {reasoning[0]['reasoning']}", end="")
    if text:
        print(text[0]["text"], end="")
```

**Beklenen çıktı:**

```text
[düşünüyor] Kullanıcı İstanbul'un hava durumunu soruyor. get_weather aracını çağırmalıyım.
İstanbul için hava güneşli!
```

Bunun çalışması için model tarafında reasoning özelliğinin açık olması gerekiyor. Arayüz tarafında `[düşünüyor]` parçalarını katlanabilir bir "Düşünme süreci" paneline, `text` parçalarını ise ana mesaj balonuna yönlendirmek gayet rahat oluyor.

## Structured output akıtmak

Agent'tan Pydantic modeli gibi yapısal bir çıktı beklediğimizde (`response_format=ToolStrategy(ContactInfo)`), iki şeye aynı anda ihtiyaç duyabiliyoruz. Üretim sırasında JSON parçalarını görmek ve sonunda doğrulanmış Python nesnesini almak.

Burada `stream_mode=["messages", "values"]` ikilisi devreye giriyor. `messages` modunda tool çağrısının ham JSON parçaları gelirken, `values` modu her adımda tam state anlık görüntüsünü veriyor ve doğrulanmış sonuç `structured_response` alanında yer alıyor.

```python
from langchain.agents import create_agent
from langchain.agents.structured_output import ToolStrategy
from langchain.messages import AIMessageChunk
from pydantic import BaseModel, Field

class ContactInfo(BaseModel):
    name: str = Field(description="Kişinin adı")
    email: str = Field(description="E-posta adresi")

agent = create_agent(
    model="openai:gpt-6.1-sol",
    tools=[],
    response_format=ToolStrategy(ContactInfo),
)

structured_response = None
for chunk in agent.stream(
    {"messages": [{"role": "user", "content": "İletişim bilgisi çıkar: Ali Yılmaz, ali@example.com"}]},
    stream_mode=["messages", "values"],
    version="v2",
):
    if chunk["type"] == "messages":
        token, _metadata = chunk["data"]
        if isinstance(token, AIMessageChunk):
            for tool_chunk in token.tool_call_chunks or []:
                print(tool_chunk.get("args") or "", end="")
    elif chunk["type"] == "values":
        structured_response = chunk["data"].get("structured_response")

print("\nDoğrulanmış çıktı:", structured_response)
```

Burada küçük bir not düşmek istiyorum. `messages` içinden gelen `args` parçaları tek başına geçerli JSON değildir (`'{"'`, `'name'`, `'":"'` gibi kırık parçalardır) ve agent'ın çağırdığı başka tool'ların parçalarını da içerebilir. Bu yüzden **nihai ve güvenilir veriyi her zaman `values` akışındaki `structured_response` alanından** okumalıyız. Sağlayıcının yerel structured output stratejisini kullanıyorsak tool call parçaları oluşmaz ama `structured_response` alanı yine aynı yerdedir.

## Tool call parçaları ve tamamlanan mesajlar

Model bir tool çağırırken argümanları parça parça üretir. Kullanıcıya hem "şu tool hazırlanıyor" bilgisini anlık göstermek hem de çağrı tamamlandığında ayrıştırılmış `tool_calls` listesini almak için `["messages", "updates"]` kullanabiliriz:

```python
from langchain.agents import create_agent
from langchain.messages import AIMessage, AIMessageChunk, AnyMessage, ToolMessage

def get_weather(city: str) -> str:
    """Verilen şehir için hava durumunu döndürür."""
    return f"{city} için hava güneşli!"

agent = create_agent("openai:gpt-6.1-sol", tools=[get_weather])

def render_chunk(token: AIMessageChunk) -> None:
    if token.text:
        print(token.text, end="|")
    if token.tool_call_chunks:
        print(token.tool_call_chunks)

def render_completed(message: AnyMessage) -> None:
    if isinstance(message, AIMessage) and message.tool_calls:
        print(f"Tamamlanan tool çağrısı: {message.tool_calls}")
    if isinstance(message, ToolMessage):
        print(f"Tool sonucu: {message.content_blocks}")

for chunk in agent.stream(
    {"messages": [{"role": "user", "content": "Ankara'da hava nasıl?"}]},
    stream_mode=["messages", "updates"],
    version="v2",
):
    if chunk["type"] == "messages":
        token, _metadata = chunk["data"]
        if isinstance(token, AIMessageChunk):
            render_chunk(token)
    elif chunk["type"] == "updates":
        for source, update in chunk["data"].items():
            if source in ("model", "tools"):
                render_completed(update["messages"][-1])
```

Peki ya bir LLM çağrısı agent'ın ana `messages` state'ine yazılmıyorsa? Örneğin `@after_agent` içinde çalışan ayrı bir güvenlik kontrol (guardrail) modelimiz varsa, onun tamamlanan mesajı `updates` içinde görünmez. Bu durumda iki yolumuz var:

- **Middleware içinden `get_stream_writer()` ile göndermek:** Guardrail içinde `stream_writer(result)` çağırıp dışarıda `stream_mode=["messages", "updates", "custom"]` dinlemek.
- **Parçaları döngüde toplayıp son parçayı yakalamak:** `AIMessageChunk` nesnelerini `+` ile birleştirip `token.chunk_position == "last"` geldiğinde tamamlanan mesajı işlemek.

```python
full_message = None
for chunk in agent.stream(
    {"messages": [{"role": "user", "content": "Ankara'da hava nasıl?"}]},
    stream_mode=["messages", "updates"],
    version="v2",
):
    if chunk["type"] == "messages":
        token, _metadata = chunk["data"]
        if isinstance(token, AIMessageChunk):
            full_message = token if full_message is None else full_message + token
            if token.chunk_position == "last":
                if full_message.tool_calls:
                    print(f"Tamamlanan tool çağrısı: {full_message.tool_calls}")
                full_message = None
```

İkinci yöntem ek middleware kodu gerektirmediği için çoğu zaman daha az zahmetli oluyor.

## Human-in-the-loop (onay akışı) ile streaming

Agent kritik bir tool çağırmadan önce durup kullanıcıdan onay isteyecekse, `HumanInTheLoopMiddleware` ve bir `checkpointer` ekliyoruz. Streaming sırasında akış şöyle ilerliyor:

```text
1. agent.stream(input)  ──► token'lar akar ──► updates["__interrupt__"] gelir (durur)
2. Kullanıcı onaylar / düzenler / reddeder
3. agent.stream(Command(resume=...)) ──► kaldığı yerden akmaya devam eder
```

Onay bekleme adımını şu şekilde kurabiliriz:

```python
from langchain.agents import create_agent
from langchain.agents.middleware import HumanInTheLoopMiddleware
from langchain.messages import AIMessageChunk
from langgraph.checkpoint.memory import InMemorySaver
from langgraph.types import Command

agent = create_agent(
    "openai:gpt-6.1-sol",
    tools=[get_weather],
    middleware=[HumanInTheLoopMiddleware(interrupt_on={"get_weather": True})],
    checkpointer=InMemorySaver(),
)

config = {"configurable": {"thread_id": "onay-thread-1"}}
interrupts = []

for chunk in agent.stream(
    {"messages": [{"role": "user", "content": "İstanbul ve İzmir hava durumuna bak."}]},
    config=config,
    stream_mode=["messages", "updates"],
    version="v2",
):
    if chunk["type"] == "messages":
        token, _metadata = chunk["data"]
        if isinstance(token, AIMessageChunk) and token.text:
            print(token.text, end="", flush=True)
    elif chunk["type"] == "updates":
        if "__interrupt__" in chunk["data"]:
            interrupts.extend(chunk["data"]["__interrupt__"])
            for req in chunk["data"]["__interrupt__"][0].value["action_requests"]:
                print("\nOnay gerekiyor:", req["description"])
```

Varsayılan (toplu) modda tüm bekleyen çağrılar tek bir kesintide toplanıyor. Devam ederken `action_requests` sırasıyla eşleşen karar listesini `Command(resume={"decisions": [...]})` içinde gönderiyoruz. Eğer `HumanInTheLoopMiddleware(..., interrupt_mode="per_call")` seçilmişse her tool çağrısı ayrı bir kesinti üretiyor ve kararları `{interrupt.id: {"type": "approve"}}` biçiminde ID bazlı veriyoruz.

```python
# İlk çağrıyı düzenle, ikincisini onayla
decisions = [
    {"type": "edit", "edited_action": {"name": "get_weather", "args": {"city": "İstanbul, TR"}}},
    {"type": "approve"},
]

for chunk in agent.stream(
    Command(resume={"decisions": decisions}),
    config=config,
    stream_mode=["messages", "updates"],
    version="v2",
):
    if chunk["type"] == "messages":
        token, _metadata = chunk["data"]
        if isinstance(token, AIMessageChunk) and token.text:
            print(token.text, end="", flush=True)
```

Kararların sırasının `action_requests` sırasıyla birebir tutması gerekiyor. Aksi hâlde yanlış çağrı onaylanmış veya düzenlenmiş olur.

## Çoklu agent (sub-agent) akışını ayırmak

Bir supervisor agent başka bir agent'ı tool gibi çağırıyorsa, ekrana akan token'ların hangi agent'tan geldiğini ayırt etmemiz gerekiyor. LangChain tarafında bunun en pratik yolu her `create_agent` çağrısına bir `name` vermek ve dışarıda `subgraphs=True` açmak.

```python
from langchain.agents import create_agent
from langchain.messages import AIMessageChunk

weather_agent = create_agent(
    model="openai:gpt-6.1-sol",
    tools=[get_weather],
    name="weather_agent",
)

def call_weather_agent(query: str) -> str:
    """Hava durumu agent'ına sorar."""
    result = weather_agent.invoke({"messages": [{"role": "user", "content": query}]})
    return result["messages"][-1].text

supervisor = create_agent(
    model="openai:gpt-6.1-sol",
    tools=[call_weather_agent],
    name="supervisor",
)

current_agent = None
for chunk in supervisor.stream(
    {"messages": [{"role": "user", "content": "İstanbul'da hava nasıl?"}]},
    stream_mode=["messages", "updates"],
    subgraphs=True,
    version="v2",
):
    if chunk["type"] == "messages":
        token, metadata = chunk["data"]
        if agent_name := metadata.get("lc_agent_name"):
            if agent_name != current_agent:
                print(f"\n[{agent_name}] ", end="")
                current_agent = agent_name
        if isinstance(token, AIMessageChunk) and token.text:
            print(token.text, end="", flush=True)
```

`subgraphs=True` verilmediğinde içteki `weather_agent`'ın token'ları dışarıya sızmıyor. `name` parametresi ise `metadata["lc_agent_name"]` alanına otomatik olarak yazılıyor.

## Kapanış

Bu yazıda LangChain streaming'in gerçek uygulamalardaki beş temel ihtiyacını ele aldık. `content_blocks` üzerinden reasoning token'larını ayırdık, `values` ile doğrulanmış structured output aldık, tool call parçalarını ve tamamlanan mesajları izledik, `__interrupt__` ile onay akışı kurduk ve `lc_agent_name` ile çoklu agent çıktılarını ayırdık.

Serinin son yazısında bir katman derine iniyoruz. LangGraph'ın sunduğu ek modlar (`checkpoints`, `tasks`, `debug`), `nostream` etiketi, LangChain dışı LLM'lerle streaming, Python < 3.11 async kısıtı ve Deep Agents'ta `tools:<task_id>` namespace'leriyle subagent yaşam döngüsü takibi sıradaki konularımız olacak. Bir sonraki yazıda görüşmek üzere.

## Kaynaklar

Burada anlatılan API'ler sürümlere göre değişebilir. Kullandığımız sürüme ait ayrıntıları resmi dokümantasyondan doğrulamamız iyi bir alışkanlıktır.

- [LangChain – Streaming (Common Patterns)](https://docs.langchain.com/oss/python/langchain/streaming#common-patterns) – reasoning, structured output, tool calls, HITL ve sub-agent örnekleri
- [LangChain – Human-in-the-loop](https://docs.langchain.com/oss/python/langchain/human-in-the-loop) – toplu ve `per_call` kesinti modları
- [LangChain – Standard Content Blocks](https://docs.langchain.com/oss/python/langchain/messages#standard-content-blocks) – sağlayıcıdan bağımsız içerik blokları
