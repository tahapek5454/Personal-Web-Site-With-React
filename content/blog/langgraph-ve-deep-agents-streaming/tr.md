---
title: "LangGraph ve Deep Agents Streaming: Alt Grafik ve Subagent"
description: "LangGraph ek stream modları (values, checkpoints, tasks, debug), nostream, Python < 3.11 async ve Deep Agents subagent streaming nasıl çalışır?"
date: 2026-12-13
topic: ai
tags: [langgraph, deepagents, langchain, streaming, python]
draft: false
---

`create_agent` günlük işlerin çoğunu çözüyor ama özel bir `StateGraph` kurduğumuzda ya da Deep Agents ile kendi araçlarına sahip subagent'lar çalıştırdığımızda streaming tarafında yeni sorular çıkıyor. Hangi node'un token'ını bastıracağız, LangChain dışı bir LLM SDK'sını akışa nasıl dahil edeceğiz, paralel çalışan subagent'ların hangisinin ne durumda olduğunu nasıl ayıracağız? **LangGraph bu kontrolü düşük seviyede verirken, Deep Agents aynı altyapının üstüne subagent odaklı namespace ve yaşam döngüsü kuralları ekliyor.**

[Serinin ilk yazısında](/blog/langchain-ile-streaming-kullanimi) temel modları, [ikinci yazısında](/blog/langchain-streaming-gercek-senaryolar) ise `create_agent` üzerindeki ürün senaryolarını konuşmuştuk. Bu son yazıda LangGraph'ın ek yeteneklerine ve Deep Agents'ın subagent streaming yapısına geçiyoruz.

> **Bu yazının kapsamı:** Bu yazıda önceki iki yazıda gördüğümüz temel `updates`, `messages` ve `custom` akışını tekrar etmiyoruz. Doğrudan **LangGraph'ın ve Deep Agents'ın getirdiği farklara** odaklanıyoruz.

## LangGraph'ın ek stream modları

LangChain dokümantasyonu üç temel moda odaklanırken, LangGraph toplamda yedi belgelenmiş mod sunuyor (kaynak kodda araç olayları için yeni eklenen `"tools"` modu da bulunuyor).

| Mod | `StreamPart` tipi | Ne verir? | Checkpointer şart mı? |
|---|---|---|---|
| `values` | `ValuesStreamPart` | Her adımdan sonra state'in tam anlık görüntüsü (ilk adım başlangıç state'idir) | Hayır |
| `updates` | `UpdatesStreamPart` | Sadece ilgili node'un döndürdüğü state değişiklikleri | Hayır |
| `messages` | `MessagesStreamPart` | `(message_chunk, metadata)` ikilileri | Hayır |
| `custom` | `CustomStreamPart` | `get_stream_writer()` ile gönderilen özel veriler | Hayır |
| `checkpoints` | `CheckpointStreamPart` | `get_state()` ile aynı biçimde checkpoint olayları | **Evet** |
| `tasks` | `TasksStreamPart` | Task başlangıç ve bitiş olayları, sonuçlar ve hatalar | **Evet** |
| `debug` | `DebugStreamPart` | `checkpoints` + `tasks` + ek metadata | Hayır |

`version="v2"` kullandığımızda `ValuesStreamPart` üzerinde bir de `interrupts` alanı geliyor. Ayrıca state şemamız Pydantic modeli veya dataclass ise `chunk["data"]` doğrudan o tipte dönüyor. Aynı şekilde `graph.invoke(..., version="v2")` çağrısı da ham sözlük yerine `.value` ve `.interrupts` alanlarına sahip bir `GraphOutput` döndürüyor.

## Token'ları node ve etiketle filtrelemek (`nostream` dahil)

Bir grafikte birden fazla LLM çağrısı varsa hepsinin çıktısını kullanıcıya göndermek istemeyebiliriz. LangGraph tarafında bunu üç şekilde yönetebiliyoruz:

- **Node adına göre filtrelemek:** `metadata["langgraph_node"] == "write_poem"` kontrolüyle sadece belirli bir düğümün token'larını göstermek.
- **Etikete göre filtrelemek:** Modeli `init_chat_model("gpt-5.4-mini", tags=["joke"])` ile tanımlayıp `metadata["tags"]` üzerinden ayırmak.
- **`nostream` etiketiyle tamamen gizlemek:** İçeride not alan veya sınıflandırma yapan bir modeli akıştan tamamen çıkarmak.

```python
from typing import Any, TypedDict
from langchain_anthropic import ChatAnthropic
from langgraph.graph import START, StateGraph

stream_model = ChatAnthropic(model_name="claude-haiku-4-5-20251001")
internal_model = ChatAnthropic(model_name="claude-haiku-4-5-20251001").with_config(
    {"tags": ["nostream"]}
)

class State(TypedDict):
    topic: str
    answer: str
    notes: str

def answer(state: State) -> dict[str, Any]:
    r = stream_model.invoke([{"role": "user", "content": f"{state['topic']} hakkında kısa bilgi ver"}])
    return {"answer": r.content}

def internal_notes(state: State) -> dict[str, Any]:
    # nostream etiketi yüzünden bu çağrının token'ları messages akışına düşmez
    r = internal_model.invoke([{"role": "user", "content": f"{state['topic']} için iç notlar"}])
    return {"notes": r.content}

graph = (
    StateGraph(State)
    .add_node("write_answer", answer)
    .add_node("internal_notes", internal_notes)
    .add_edge(START, "write_answer")
    .add_edge("write_answer", "internal_notes")
    .compile()
)
```

`internal_notes` düğümü normal şekilde çalışıp state'i güncelliyor ama `nostream` etiketi sayesinde token'ları istemciye hiç gönderilmiyor.

## LangChain dışı herhangi bir LLM ile streaming

Bir düğüm içinde LangChain chat modeli yerine doğrudan OpenAI SDK'sı veya kendi özel HTTP istemcimizle çalışıyorsak, `messages` modu bu token'ları yakalayamaz. Bunun yerine `custom` modunu ve `get_stream_writer()` fonksiyonunu kullanabiliyoruz:

```python
from langgraph.config import get_stream_writer

def call_arbitrary_model(state):
    writer = get_stream_writer()
    for chunk in your_custom_streaming_client(state["topic"]):
        writer({"custom_llm_chunk": chunk})
    return {"result": "completed"}
```

Dışarıda `graph.stream(..., stream_mode="custom", version="v2")` dinlediğimizde kendi istemcimizden gelen parçalar aynen akışa düşüyor.

## Python < 3.11 ve async uyarısı

Python 3.10 veya daha eski bir sürümde `astream()` kullanıyorsak dikkat etmemiz gereken iki teknik sınır var. Eski Python sürümlerinde `asyncio.Task` otomatik context yayılımını desteklemediği için:

1. Async node içinde `model.ainvoke(...)` çağırırken `config` parametresini fonksiyondan alıp `ainvoke`'a elle geçmemiz gerekiyor.
2. `get_stream_writer()` yerine fonksiyon imzasına `writer: StreamWriter` parametresi eklememiz gerekiyor. LangGraph bunu otomatik enjekte ediyor.

```python
from langgraph.types import StreamWriter

async def generate_joke(state: dict, writer: StreamWriter):
    writer({"status": "hazırlanıyor"})
    return {"joke": f"{state['topic']} hakkında kısa bir şaka"}
```

Python 3.11 ve üzeri kullanıyorsak bu iki ek adıma gerek kalmıyor.

## Alt grafikler ve Deep Agents farkı

Bir `create_agent` nesnesini başka bir `StateGraph` içine node olarak koyduğumuzda o artık bir alt grafik (subgraph) hâline geliyor. **`subgraphs=True` geçilmediği sürece üst grafikten yapılan `stream_mode="messages"` çağrısı içteki agent'ın token'larını yayınlamıyor.**

Deep Agents (`create_deep_agent`) tam olarak bu alt grafik mekanizmasının üzerine kuruluyor. Ana agent, `task` adlı aracı çağırarak subagent'ları birer alt grafik olarak çalıştırıyor:

```text
Ana Agent  (ns = ())
   │
   ├──► model düğümü: task(subagent_type="researcher") çağrısı üretir
   │
   └──► tools düğümü ──► Subagent alt grafiği (ns = ("tools:<task_id>",))
                            ├──► PatchToolCallsMiddleware.before_agent
                            ├──► model / tools adımları
                            └──► sonuç ana agent'ın tools düğümüne ToolMessage olarak döner
```

Burada Deep Agents'a özgü üç ayrıntı öne çıkıyor:

- **Namespace yapısı:** Ana agent olayları boş tuple `()` ile geliyor. Subagent olayları ise `("tools:<task_id>",)` biçiminde. Bu `<task_id>` Pregel'in `tools` düğümüne verdiği görev kimliğidir, **`task` tool çağrısının `tool_call_id`'si değildir**. Kesin eşleştirme için `deepagents>=0.7.33` ile subagent `messages` metadata'sına eklenen `lc_subagent_tool_call_id` alanını okuyabiliyoruz.
- **Varsayılan middleware düğümleri:** `create_deep_agent`, dosya sistemi, özetleme, `PatchToolCallsMiddleware` ve `_ParentNotifierMiddleware` gibi dahili middleware'leri otomatik ekliyor. `updates` modunda bunların `PatchToolCallsMiddleware.before_agent` gibi adım adları akışa düşüyor. Kullanıcıya sadece anlamlı adımları göstermek için `INTERESTING_NODES = {"model", "tools"}` filtresi kullanmak akışı temiz tutuyor.
- **Subagent token ve özel olayları:** `subgraphs=True` açıkken subagent'ın kendi tool'ları içinde çağırdığı `get_stream_writer()` olayları da `ns=("tools:<task_id>",)` ile ana akışa ulaşıyor.

## Deep Agents ile çoklu mod ve subagent takibi

Ana agent ve subagent çıktılarını tek bir döngüde ayırmak için `chunk["ns"]` kontrolü yeterli oluyor:

```python
from deepagents import create_deep_agent

agent = create_deep_agent(
    model="openai:gpt-6.1-sol",
    system_prompt="Araştırma isteklerini researcher subagent'ına devret.",
    subagents=[
        {
            "name": "researcher",
            "description": "Bir konuyu derinlemesine araştırır",
            "system_prompt": "Kısa ve net bir araştırma özeti hazırla.",
        },
    ],
)

INTERESTING_NODES = {"model", "tools"}

for chunk in agent.stream(
    {"messages": [{"role": "user", "content": "Kuantum bilişimdeki son gelişmeleri özetle"}]},
    stream_mode=["updates", "messages", "custom"],
    subgraphs=True,
    version="v2",
):
    is_subagent = any(s.startswith("tools:") for s in chunk["ns"])
    source = "subagent" if is_subagent else "main"

    if chunk["type"] == "updates":
        for node_name in chunk["data"]:
            if node_name in INTERESTING_NODES:
                print(f"\n[{source}] adım: {node_name}")

    elif chunk["type"] == "messages":
        token, metadata = chunk["data"]
        if token.content:
            print(token.content, end="", flush=True)

    elif chunk["type"] == "custom":
        print(f"\n[{source}] özel olay:", chunk["data"])
```

Arayüzde her subagent için ayrı bir durum kartı (`pending` → `running` → `complete`) göstermek istersek bunu üç sinyalle takip edebiliriz:

- **Pending:** Ana agent'ın `model` güncellemesinde `name == "task"` olan bir tool çağrısı oluştuğunda.
- **Running:** `("tools:<task_id>",)` namespace'inden ilk olay geldiğinde (paralel subagent'larda kesin eşleştirme için `messages` metadata'sındaki `lc_subagent_tool_call_id` kullanılır).
- **Complete:** Ana agent'ın `tools` güncellemesinde ilgili `tool_call_id` ile `ToolMessage` döndüğünde.

Deep Agents tarafında `interrupt_on` ile human-in-the-loop açıldığında ise akış yine `updates` içindeki `__interrupt__` anahtarıyla yakalanıyor ve `Command(resume={"decisions": decisions})` döngüsüyle kaldığı yerden devam ediyor. Subagent içinden gelen kesintiler de üst akışın `updates` kanalına otomatik taşınıyor.

## Kapanış

Bu yazıyla birlikte LangChain ekosistemindeki streaming serisini tamamlamış olduk. Serideki tüm yazılara buradan ulaşabiliriz:

1. [LangChain Streaming Temelleri](/blog/langchain-ile-streaming-kullanimi) – `updates`, `messages`, `custom`, `version="v2"`
2. [LangChain Streaming: Reasoning, Tool Call ve Onay Akışı](/blog/langchain-streaming-gercek-senaryolar) – gerçek ürün senaryoları
3. **LangGraph ve Deep Agents Streaming** (bu yazı) – ek grafik modları, `nostream`, Python < 3.11 async ve subagent takibi

Özetle günlük agent akışında LangChain'in üç temel modu gayet yeterli oluyor. İnce ayar ve hata ayıklamada LangGraph'ın ek modları ile `nostream` devreye giriyor, çoklu subagent mimarisinde ise Deep Agents `subgraphs=True` ve namespace yapısıyla tüm resmi görünür kılıyor. İlerleyen yazılarda React tarafında `useStream` ile frontend entegrasyonuna göz atabiliriz. Bir sonraki yazıda görüşmek üzere.

## Kaynaklar

Burada anlatılan API'ler ve middleware düğüm adları sürümlere göre değişebilir. Kullandığımız sürüme ait ayrıntıları resmi dokümantasyondan doğrulamamız iyi bir alışkanlıktır.

- [LangGraph – Streaming](https://docs.langchain.com/oss/python/langgraph/streaming) – tüm stream modları, `version="v2"` geçiş tablosu, `nostream` ve Python < 3.11 async
- [Deep Agents – Streaming](https://docs.langchain.com/oss/python/deepagents/streaming) – `subgraphs=True`, namespace'ler ve subagent yaşam döngüsü
- [Deep Agents – Human-in-the-loop](https://docs.langchain.com/oss/python/deepagents/human-in-the-loop#handle-interrupts-with-streaming) – streaming ile onay döngüsü
- [LangChain – Streaming](https://docs.langchain.com/oss/python/langchain/streaming) – temel agent streaming rehberi
