---
title: "LangChain Streaming: updates, messages, custom ve v2"
description: "LangChain'de create_agent ile streaming nasıl yapılır? updates, messages, custom modları, get_stream_writer ve version='v2' formatı nedir?"
date: 2026-12-09
topic: ai
tags: [langchain, streaming, agents, python]
draft: false
---

Bir agent'a soru sorduğumuzda cevabın tamamlanmasını beklemek birkaç saniye, bazen onlarca saniye sürebiliyor. Özellikle araya tool çağrıları girdiğinde kullanıcı ekranda sadece boş bir yükleme ikonu görüyor. **LangChain'deki streaming altyapısı, agent çalışırken her adımı ve üretilen her token'ı anlık olarak dışarıya aktararak bu bekleme hissini ortadan kaldırıyor.**

[Tool tanımlama](/blog/langchain-ile-tool-tanimlama) ve [MCP serisinde](/blog/langchain-ile-mcp-kullanimi) agent'larımıza dış dünyayla konuşma yeteneği kazandırmıştık. Bu seride ise o agent'ların ürettiği çıktıları kullanıcıya gerçek zamanlı nasıl ulaştıracağımıza odaklanıyoruz.

> **Bu yazının kapsamı:** Streaming konusu LangChain, LangGraph ve Deep Agents tarafında farklı katmanlara ayrıldığı için bunu üç yazılık bir seri olarak ele alıyoruz.
>
> 1. **LangChain Streaming Temelleri** (bu yazı) – `updates`, `messages`, `custom` modları, `version="v2"` formatı ve streaming'i kapatmak
> 2. [LangChain Streaming: Reasoning, Tool Call ve Onay Akışı](/blog/langchain-streaming-gercek-senaryolar) – düşünme token'ları, structured output, guardrail ve human-in-the-loop
> 3. [LangGraph ve Deep Agents Streaming](/blog/langgraph-ve-deep-agents-streaming) – ek grafik modları, `nostream`, Python < 3.11 async notu ve subagent takibi

## Bir bakışta

| Özellik | Değer |
|---|---|
| Temel metotlar | `agent.stream()` (sync) ve `agent.astream()` (async) |
| Temel modlar | `updates`, `messages`, `custom` |
| Önerilen çıktı formatı | `version="v2"` (`StreamPart` sözlüğü: `type`, `ns`, `data`) |
| Minimum altyapı | LangGraph 1.1+ (`version="v2"` için) |
| Özel veri akışı | `langgraph.config.get_stream_writer` |

## Streaming nasıl çalışıyor?

Aslında `create_agent` bize derlenmiş bir LangGraph grafiği döndürüyor. Bu yüzden `agent.invoke()` yerine `agent.stream()` çağırdığımızda agent'ın içindeki her adım ve LLM çağrısı bir olay akışına dönüşüyor.

```text
kullanıcı girdisi
       │
       ▼
  agent.stream(..., stream_mode=..., version="v2")
       │
       ├──► updates  ──► her adımda state güncellemesi (model / tools)
       ├──► messages ──► LLM'den gelen token parçaları + metadata
       └──► custom   ──► tool veya node içinden kendi gönderdiğimiz veriler
```

Burada sevdiğim bir ayrıntı var. Bir agent veya grafik içinde model `.invoke()` ile çağrılsa bile, dışarıdan `.stream(..., stream_mode="messages")` çalıştırdığımızda LangChain bunu otomatik olarak akış moduna çeviriyor. Yani agent'ın içindeki kodları sırf streaming için değiştirmemiz gerekmiyor.

## v2 çıktı formatı (`version="v2"`)

LangGraph 1.1 ile gelen `version="v2"` seçeneği, streaming tarafındaki en büyük karmaşayı çözüyor. Varsayılan olan v1 formatında tek mod kullanırken ham veri, birden fazla modda `(mode, data)` tuple'ı, alt grafik açıldığında ise `(ns, mode, data)` üçlüsü dönüyordu.

`version="v2"` geçtiğimizde kombinasyon ne olursa olsun her parça aynı yapıda bir `StreamPart` sözlüğü olarak geliyor:

```python
{
    "type": "updates",   # "updates" | "messages" | "custom" | ...
    "ns": (),            # alt grafik namespace'i (ana agent için boş tuple)
    "data": ...,         # moda göre değişen asıl içerik
}
```

Bu yazının ve serinin tamamında `version="v2"` kullanacağız. Tek bir `if chunk["type"] == ...` kontrolüyle tüm modları aynı döngüde yönetebiliyoruz.

## Hangi modu ne zaman seçmeliyiz?

LangChain tarafında günlük işlerin neredeyse tamamı üç temel modla çözülüyor.

| Mod | Ne zaman işe yarıyor? | `chunk["data"]` içeriği |
|---|---|---|
| `updates` | Agent'ın hangi adımda olduğunu göstermek ("araç çağrılıyor", "cevap hazır") | `{node_adi: state_guncellemesi}` sözlüğü |
| `messages` | LLM cevabını kelime kelime ekrana yazdırmak | `(token, metadata)` ikilisi |
| `custom` | Uzun süren bir tool'dan ilerleme yüzdesi veya durum mesajı göndermek | `writer(...)` içine ne verdiysek o |

## Agent ilerlemesini izlemek (`updates`)

Önce küçük bir başlangıç yapalım. Tek bir `get_weather` tool'u olan bir agent çalıştırdığımızda `updates` modu bize üç adım döndürüyor. Önce `model` düğümü tool çağrısını istiyor, sonra `tools` düğümü sonucu üretiyor, son olarak `model` düğümü kullanıcıya nihai cevabı yazıyor.

```python
from langchain.agents import create_agent
from langchain_core.utils.uuid import uuid7
from langgraph.checkpoint.memory import InMemorySaver

def get_weather(city: str) -> str:
    """Verilen şehir için hava durumunu döndürür."""
    return f"{city} için hava güneşli!"

agent = create_agent(
    model="openai:gpt-6.1-sol",
    tools=[get_weather],
    checkpointer=InMemorySaver(),
)

config = {"configurable": {"thread_id": str(uuid7())}}

for chunk in agent.stream(
    {"messages": [{"role": "user", "content": "İstanbul'da hava nasıl?"}]},
    config=config,
    stream_mode="updates",
    version="v2",
):
    if chunk["type"] == "updates":
        for step, data in chunk["data"].items():
            print(f"adım: {step}")
            print(f"içerik: {data['messages'][-1].content_blocks}")
```

**Beklenen çıktı:**

```text
adım: model
içerik: [{'type': 'tool_call', 'name': 'get_weather', 'args': {'city': 'İstanbul'}, 'id': 'call_9lBt...'}]
adım: tools
içerik: [{'type': 'text', 'text': 'İstanbul için hava güneşli!'}]
adım: model
içerik: [{'type': 'text', 'text': 'İstanbul için hava güneşli görünüyor.'}]
```

Burada `thread_id` ve `InMemorySaver` yalnızca konuşma geçmişini korumak için var, `stream_mode` ile doğrudan bir bağı yok. Yerel geliştirmede `InMemorySaver()` gayet yeterli oluyor. Sonraki örneklerde kodu kısa tutmak için bunu çıkarabiliriz.

## LLM token'larını canlı almak (`messages`)

Kullanıcıya daktilo gibi akan bir cevap göstermek istediğimizde `stream_mode="messages"` kullanıyoruz. Bu modda `chunk["data"]` bize `(token, metadata)` ikilisi veriyor. `metadata["langgraph_node"]` alanı token'ın hangi düğümden geldiğini söylüyor.

```python
from langchain.agents import create_agent
from langchain.messages import AIMessageChunk

def get_weather(city: str) -> str:
    """Verilen şehir için hava durumunu döndürür."""
    return f"{city} için hava güneşli!"

agent = create_agent(
    model="openai:gpt-6.1-sol",
    tools=[get_weather],
)

for chunk in agent.stream(
    {"messages": [{"role": "user", "content": "İstanbul'da hava nasıl?"}]},
    stream_mode="messages",
    version="v2",
):
    if chunk["type"] == "messages":
        token, metadata = chunk["data"]
        if isinstance(token, AIMessageChunk) and token.text:
            print(token.text, end="", flush=True)
```

Burada `isinstance(token, AIMessageChunk)` kontrolü önemli. Çünkü `messages` akışı sadece LLM token'larını değil, `tools` düğümünün ürettiği `ToolMessage` nesnelerini ve zaman zaman boş `content: []` parçalarını da içeriyor.

Doğrudan model seviyesinde (`model.stream(...)`) çalışırken de aynı `AIMessageChunk` nesnesiyle karşılaşıyoruz. Parçaları `+` operatörüyle birleştirerek tam bir mesaj elde edebiliyoruz:

```python
full = None
for chunk in model.stream("Gökyüzü neden mavidir?"):
    full = chunk if full is None else full + chunk
print(full.content_blocks)
```

`create_agent` tarafında da `token.content_blocks` özelliği tüm sağlayıcılardan gelen metin, düşünme ve tool çağrısı bloklarını tek bir standart yapıda veriyor.

## Tool içinden özel veri göndermek (`custom`)

Bazen kullanıcıya sadece LLM cevabını değil, uzun süren bir tool'un ara aşamalarını da göstermek isteriz. Örneğin bir veri tabanından 100 kayıt çekerken "10/100 kayıt alındı" bilgisini iletmek gibi.

Bunun için `langgraph.config` içindeki `get_stream_writer()` fonksiyonunu çağırıp istediğimiz veriyi yazabiliyoruz:

```python
from langchain.agents import create_agent
from langgraph.config import get_stream_writer

def get_weather(city: str) -> str:
    """Verilen şehir için hava durumunu döndürür."""
    writer = get_stream_writer()
    writer(f"{city} için veri sorgulanıyor...")
    writer(f"{city} verisi alındı.")
    return f"{city} için hava güneşli!"

agent = create_agent(
    model="openai:gpt-6.1-sol",
    tools=[get_weather],
)

for chunk in agent.stream(
    {"messages": [{"role": "user", "content": "İstanbul'da hava nasıl?"}]},
    stream_mode="custom",
    version="v2",
):
    if chunk["type"] == "custom":
        print(chunk["data"])
```

**Beklenen çıktı:**

```text
İstanbul için veri sorgulanıyor...
İstanbul verisi alındı.
```

**Dikkat edilmesi gereken bir sınır var.** İçinde `get_stream_writer()` çağrısı bulunan bir tool, LangGraph çalışma bağlamı dışında doğrudan normal bir Python fonksiyonu gibi çağrıldığında `RuntimeError` fırlatıyor. Unit test yazarken bunu aklımızda tutmakta fayda var.

## Birden fazla modu aynı anda kullanmak

Gerçek bir arayüzde genelde tek bir mod yetmiyor. Hem adım geçişlerini (`updates`) hem özel ilerleme mesajlarını (`custom`) hem de akan metni (`messages`) aynı döngüde almak için `stream_mode` parametresine bir liste verebiliyoruz.

```python
for chunk in agent.stream(
    {"messages": [{"role": "user", "content": "İstanbul'da hava nasıl?"}]},
    stream_mode=["updates", "custom"],
    version="v2",
):
    if chunk["type"] == "updates":
        print("adım güncellemesi:", list(chunk["data"].keys()))
    elif chunk["type"] == "custom":
        print("özel durum:", chunk["data"])
```

`version="v2"` kullandığımız için tek moddan çoklu moda geçtiğimizde döngü yapısını değiştirmemiz gerekmiyor. Sadece yeni bir `elif chunk["type"] == ...` dalı eklememiz yeterli oluyor.

## Streaming'i belirli bir model için kapatmak

Çoklu model kullanan bir sistemde bazı modellerin çıktısını kullanıcıya akıtmak istemeyebiliriz. Ya da kullandığımız bir model sağlayıcısı streaming desteklemiyor olabilir. Bu durumda modeli tanımlarken `streaming=False` verebiliyoruz:

```python
from langchain_openai import ChatOpenAI

model = ChatOpenAI(
    model="gpt-6.1-sol",
    streaming=False,
)
```

Tüm model entegrasyonları `streaming` parametresini desteklemiyor. Eğer kullandığımız entegrasyon bunu kabul etmezse, tüm chat modellerinin temel sınıfında bulunan `disable_streaming=True` parametresini kullanabiliriz.

## Kapanış

Bu yazıda LangChain'de `create_agent` ile streaming'in temel taşlarını gördük. `version="v2"` ile gelen standart `StreamPart` yapısına, `updates`, `messages` ve `custom` modlarına, `get_stream_writer()` kullanımına ve gerektiğinde streaming'i kapatma yollarına baktık.

Serinin ikinci yazısında gerçek projelerde sık karşımıza çıkan senaryolara geçiyoruz. Reasoning token'larını ayırmak, structured output akıtmak, tool call parametrelerini parça parça göstermek ve human-in-the-loop onay akışını streaming ile birleştirmek sıradaki konularımız olacak. Bir sonraki yazıda görüşmek üzere.

## Kaynaklar

Burada anlatılan API'ler ve `version="v2"` varsayılanları sürümlere göre değişebilir. Kullandığımız sürüme ait ayrıntıları resmi dokümantasyondan doğrulamamız iyi bir alışkanlıktır.

- [LangChain – Streaming](https://docs.langchain.com/oss/python/langchain/streaming) – `create_agent` streaming modları ve `version="v2"` rehberi
- [LangChain – Models (Stream)](https://docs.langchain.com/oss/python/langchain/models#stream) – `model.stream()`, `AIMessageChunk` ve `content_blocks`
- [LangGraph – Streaming](https://docs.langchain.com/oss/python/langgraph/streaming) – `StreamPart` spesifikasyonu ve alt grafik detayları
