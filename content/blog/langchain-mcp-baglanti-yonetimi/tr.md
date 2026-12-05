---
title: "LangChain MCP Bağlantıları: MCPConfig, ClientGroup ve Cache"
description: "LangChain'de MCP bağlantı yaşam döngüsü, MCPConfig ve ClientGroup ile çoklu sunucu, ölçekleme, cache ve protokol dönemleri nasıl yönetilir?"
date: 2026-12-03
topic: ai
tags: [langchain, mcp, agents, fastmcp, python]
draft: false
---

Tek bir MCP sunucusuna küçük bir script'ten bağlanmak oldukça kolay. İşler gerçek projelerde karışmaya başlıyor. Agent'ımız beş farklı sunucudan tool alıyor olabilir, bu sunuculardan biri hâlâ eski protokolü kullanıyor olabilir ya da uygulamamız aynı anda yüzlerce isteğe cevap veriyor olabilir. **Bu yazıda bu durumları konuşacağız ve göreceğiz ki `MCPAdapter`'da bağlantı yönetimi aslında iki sorunun cevabından ibaret: sunucuları nasıl bir araya getiriyoruz ve bağlantıyı ne kadar süre açık tutuyoruz?**

[Serinin ilk yazısında](/blog/langchain-ile-mcp-kullanimi) transport'ları, [ikinci yazısında](/blog/langchain-mcp-tool-yonetimi) ise tool çıktılarını, metadata'yı ve elicitation'ı konuşmuştuk. Bu yazıda işin bağlantı tarafına geçiyoruz. Bağlantının ne zaman açılıp kapandığına, birden fazla sunucuyla çalışmaya, ölçeklemeye, cache'e ve protokol dönemlerine bakacağız.

> **Bu yazının kapsamı:** Bağlantıyı aslında arka planda FastMCP yönetiyor. Biz burada LangChain tarafında kullanacağımız yöntemleri konuşacağız, gerektiğinde de FastMCP'nin detaylarına gireceğiz. `langgraph dev` ve LangSmith Agent Server'dan sadece MCP ile ilgili kısımlarıyla bahsedeceğiz; deployment konusunu ilerleyen yazılarda ayrıca ele alacağız.

## Doğru yöntemi seçmek

Dokümantasyonda bu konu için hoşuma giden pratik bir yaklaşım var. Aşağıdaki iki tablonun her birinden bir satır seçiyoruz ve hangi yöntemi kullanacağımız ortaya çıkıyor. **Bu iki seçim birbirinden bağımsız**, yani herhangi bir sunucu yapısını herhangi bir bağlantı süresiyle birlikte kullanabiliyoruz.

**Sunucu şekli**

| İhtiyaç | Kullanılacak yapı |
| --- | --- |
| Tek sunucu | URL, `Path` veya bellek içi hedef |
| Tek bağlantı arkasında birden fazla sunucu | `MCPConfig` sözlüğü |
| Ayrı auth, protokol dönemi veya pool gerektiren birden fazla sunucu | `ClientGroup` |

**Bağlantı ömrü**

| Durum | Desen |
| --- | --- |
| Script, notebook ve çoğu agent | `async with` içinde keşfet, sonra çık |
| Bir çalışma boyunca birden fazla tool çağrısında aynı oturumu tutmak | Agent çağrısı süresince adapter'ı açık tut |
| Deployment'ta çok sayıda eşzamanlı çalışma | Her çalışmada keşfet; paylaşılan pool ve cache kullan |

Özel bir ihtiyacımız yoksa ilk satırlarla başlamak gayet yeterli. Diğer seçenekler birden fazla sunucuya bağlandığımızda ya da aynı anda çok sayıda isteğe cevap vermemiz gerektiğinde işe yarıyor.

## Bağlantı yaşam döngüsü

İlk yazıda gördüğümüz gibi `MCPAdapter` bir async context manager. `async with` bloğuna girdiğimizde istemci sunucuya bağlanıyor, bloktan çıktığımızda bağlantı kapanıyor. Tool'ları blok içinde alıyoruz ama tool'lar istemciyi kendi içlerinde tuttuğu için bloktan çıktıktan sonra da çalışmaya devam ediyorlar.

```python
from langchain.agents import create_agent
from langchain.mcp import MCPAdapter


async def build_agent(target):
    async with MCPAdapter(target) as adapter:
        tools = await adapter.list_tools()
        return create_agent("openai:gpt-6.1-sol", tools)
```

Varsayılan kullanım bu. Adapter'ı agent yaşadığı sürece açık tutmamız **gerekmiyor**; agent'ı döndürüp istediğimiz kadar kullanabiliyoruz.

### Tool çağrısı başına bir oturum

Bunun nasıl çalıştığını merak etmiş olabilirsiniz. Adapter'ın ürettiği tool'lar **reentrant**, yani tekrar tekrar girilebilir şekilde tasarlanmış. Bir tool çağrıldığında istemciyi açıyor, MCP çağrısını yapıyor ve istemciyi kapatıyor. Bunu yaparken başka bir yerde açık bir bağlantı olup olmamasına bakmıyor. Sonuç olarak bir agent çalıştığında tek bir oturumu baştan sona açık tutmuyor, **her tool çağrısı için ayrı bir oturum** açıp çağrı bitince kapatıyor.

```text
Varsayılan (context dışında):
  agent.ainvoke ─┬─ tool A ─ [aç ─ çağır ─ kapat]
                 ├─ model düşünüyor... (açık bağlantı yok)
                 └─ tool B ─ [aç ─ çağır ─ kapat]

Context açıkken:
  async with adapter ───────────────────────────── [açık oturum]
     agent.ainvoke ─┬─ tool A ─ [mevcut oturumu kullan]
                    └─ tool B ─ [mevcut oturumu kullan]
```

Bu yaklaşımın iki faydası var. Birincisi, model düşünürken yani iki tool çağrısı arasında **boşta bekleyen bir bağlantı tutulmuyor.** Uzun süren agent'larda bu fark ediyor. İkincisi, tool'lar `async with` bloğu kapandıktan sonra da çalışmaya devam edebiliyor.

Ama bazen bağlantının açık kalmasını isteyebiliriz. Örneğin stdio sunucusunu her tool çağrısında yeniden başlatmak istemiyorsak agent'ı adapter'ın bloğu içinde çağırmamız yeterli. Bu durumda tool'lar yeni bir bağlantı açmak yerine zaten açık olan bağlantıyı kullanıyor:

```python
async def run_with_held_session(target, question: str) -> dict:
    async with MCPAdapter(target) as adapter:
        tools = await adapter.list_tools()
        agent = create_agent("openai:gpt-6.1-sol", tools)
        # Agent context içinde çağrıldığı için tüm tool çağrıları aynı oturumu kullanır
        return await agent.ainvoke(
            {"messages": [{"role": "user", "content": question}]}
        )
```

Bu fark en çok **stdio** sunucularında hissediliyor, çünkü stdio'da her yeni oturum yeni bir alt süreç başlatmak demek. HTTP sunucularında fark daha az ama yine de her seferinde bağlantı kurma maliyetinden kurtulmuş oluyoruz.

## Birden fazla sunucu

Agent'ımıza birden fazla sunucudan tool vermek istediğimizde iki seçeneğimiz var. Tek bir ortak bağlantı işimizi görüyorsa `MCPConfig`, her sunucunun kendi bağlantısı olsun istiyorsak `ClientGroup` kullanıyoruz.

### Tek ortak bağlantı: `MCPConfig`

`MCPConfig`, Claude Desktop ve Cursor gibi araçlardan da tanıdığımız `mcpServers` biçimindeki bir sözlük. Bunu adapter'a verdiğimizde birden fazla sunucuya tek bir ortak bağlantı üzerinden bağlanmış oluyoruz:

```python
from langchain.agents import create_agent
from langchain.mcp import MCPAdapter

CONFIG = {
    "mcpServers": {
        "weather": {"command": "python", "args": ["/path/to/weather_server.py"]},
        "calc": {"command": "python", "args": ["/path/to/calc_server.py"]},
    }
}


async def fleet_agent(config):
    async with MCPAdapter(config) as adapter:
        # weather_get_forecast, calc_divide ...
        tools = await adapter.list_tools()
        return create_agent("openai:gpt-6.1-sol", tools)
```

Burada FastMCP her tool'un adının başına **konfigürasyondaki anahtarı ekliyor** (`weather_...`, `calc_...`). Böylece iki sunucuda aynı isimde bir tool olsa bile modele verdiğimiz listede birbirine karışmıyorlar. Eski paketteki `tool_name_prefix` ayarına artık bu yüzden ihtiyaç kalmadı.

Her girdi kendi transport'unu belirlediği için aynı konfigürasyonda hem stdio hem HTTP sunucularını birlikte kullanabiliyoruz. Bir girdide kullanabileceğimiz alanlar şunlar:

| Alan | Hangi sunucu için? | Ne işe yarar? |
| --- | --- | --- |
| `command` | Yerel (stdio) | Sunucuyu başlatacak çalıştırılabilir komut |
| `args` | Yerel (stdio) | Komuta sırayla verilecek argümanlar |
| `env` | Yerel (stdio) | Alt sürece verilecek ortam değişkenleri (değerler string olmalı) |
| `url` | Uzak (HTTP) | Sunucunun MCP endpoint'i |
| `transport` | Uzak (HTTP) | Opsiyonel; URL'den çıkarılıyor (`/sse` ile biten SSE, diğerleri Streamable HTTP) |
| `headers` | Uzak (HTTP) | Her istekle gönderilecek header'lar |
| `auth` | Uzak (HTTP) | Sunucuya özel kimlik bilgisi ([kimlik doğrulama yazısında](/blog/langchain-mcp-kimlik-dogrulama)) |

```python
CONFIG = {
    "mcpServers": {
        "files": {
            "command": "python",
            "args": ["/path/to/files_server.py"],
            "env": {"ROOT_DIR": "/workspace"},
        },
        "weather": {
            "url": "https://weather.example.com/mcp",
            "headers": {"X-Api-Key": "..."},
        },
    }
}
```

`MCPConfig` kullanmanın bir dezavantajı da var. **Konfigürasyondaki bütün sunucular aynı protokol dönemini kullanmak zorunda.** İçlerinden biri sadece eski protokolü destekliyorsa, diğer bütün sunucular da eski protokole geçiyor. Handler'lar ve cache gibi istemci ayarları da tüm sunucular için ortak oluyor.

### Ayrı bağlantılar: `ClientGroup`

Her sunucunun kendi bağlantısı olsun istiyorsak FastMCP'nin `ClientGroup` sınıfını kullanıyoruz. Gruptaki her istemci kendi protokol dönemini, kimlik doğrulamasını ve handler'larını koruyor. Bir tool çağrıldığında da grup, çağrıyı o tool'u sunan istemciye yönlendiriyor:

```python
from fastmcp.client import Client
from fastmcp.client.group import ClientGroup
from langchain.agents import create_agent
from langchain.mcp import MCPAdapter


async def agent_from_group(legacy_url: str, modern_url: str):
    group = ClientGroup(
        {
            "weather": Client(legacy_url, mode="legacy"),
            "calc": Client(modern_url, mode="auto"),
        }
    )
    async with MCPAdapter(group) as adapter:
        tools = await adapter.list_tools()  # weather_..., calc_...
        return create_agent("openai:gpt-6.1-sol", tools)
```

`ClientGroup`'a verdiğimiz sözlüğün anahtarları (`weather`, `calc`) burada da tool adlarının başına ekleniyor, yani aynı isimli tool'lar yine çakışmıyor. Gruptaki her üye bağımsız bir `fastmcp.Client` olduğu için `mode`, `auth`, `cache` ve handler gibi ayarları her sunucu için ayrı ayrı verebiliyoruz. Bir tool çağrıldığında adapter, tool adındaki önekten hangi sunucuya gideceğini buluyor ve çağrıyı sunucunun bildiği asıl tool adıyla yapıyor.

İki yöntemi yan yana koyduğumuzda farkları daha net görüyoruz:

| Özellik | `MCPConfig` | `ClientGroup` |
| --- | --- | --- |
| Bağlantı | Tek ortak bağlantı | Her sunucu için ayrı bağlantı |
| Protokol dönemi | Bütün sunucular için ortak (en eskisine göre belirlenir) | Her sunucu destekleyebildiği en yeni dönemi kullanır |
| Kimlik doğrulama | Her girdide `auth` | Her istemcide `auth` |
| Handler'lar, cache | Bütün sunucular için ortak | Her istemci için ayrı |
| Tool adları | `{anahtar}_{tool}` | `{anahtar}_{tool}` |
| Ne zaman? | Basit kurulumlar, hızlı başlangıç | Farklı protokol dönemleri, farklı auth, ortak connection pool |

## Çok sayıda isteğe cevap vermek

Uygulamamız aynı anda çok sayıda isteğe cevap veriyorsa yapmak istediğimiz şey şu: **tool listesini her istekte yeniden almak ama bağlantıları tekrar tekrar kurmamak.** Böylece sunucuya yeni bir tool eklendiğinde agent bunu bir sonraki istekte görüyor, ama her seferinde sıfırdan bağlantı kurma maliyetine katlanmıyoruz.

Bunun için agent'ı bir `langgraph dev` **graph factory**'si içinde oluşturuyoruz. Graph factory, her çalışmada bir kez çağrılan ve agent'ı oluşturan bir fonksiyon:

```python
# agent.py
from langchain.agents import create_agent
from langchain.mcp import MCPAdapter

SERVERS = {
    "weather": "http://localhost:8001/mcp",
    "calc": "http://localhost:8002/mcp",
}


async def make_graph():
    """langgraph dev tarafından her çalışmada bir kez çağrılır."""
    config = {"mcpServers": {name: {"url": url} for name, url in SERVERS.items()}}
    async with MCPAdapter(config) as adapter:
        tools = await adapter.list_tools(cache_mode="use")
        return create_agent("openai:gpt-6.1-sol", tools)
```

LangSmith Agent Server'da ise derlenmiş sabit bir graph yerine bu fonksiyonu `langgraph.json` içinde tanımlıyoruz:

```json
{
  "dependencies": ["."],
  "graphs": {
    "agent": "./agent.py:make_graph"
  }
}
```

Burada bilmemiz gereken iki detay var. Birincisi, **factory fonksiyonundaki type hint'lerin çalışma anında import edilebilir olması gerekiyor.** `langgraph-api` fonksiyonun ne istediğini anlamak için `typing.get_type_hints()` kullanıyor. Parametre ya da dönüş tiplerini sadece `TYPE_CHECKING` bloğunda import ettiysek bu tipler çözülemiyor ve fonksiyona runtime yerine bir config sözlüğü veriliyor. Bu da kafa karıştırıcı hatalara yol açabiliyor.

İkincisi, `list_tools()` ile aldığımız tool'lar blok kapandıktan sonra da çalıştığı için çoğu durumda agent'ı döndürmemiz yeterli. Çalışma bittikten sonra bir temizlik yapmamız gerekiyorsa ya da bazı durumlarda pahalı MCP işlemlerini atlamak istiyorsak LangSmith'in **context manager factory** yöntemini ve `execution_runtime` kontrolünü kullanabiliyoruz. Bunları deployment yazısında konuşacağız.

### Ortak connection pool

Varsayılan olarak her FastMCP istemcisi kendi HTTP bağlantılarını yönetiyor. Çok sayıda sunucumuz ya da aynı anda çalışan çok sayıda isteğimiz varsa, bu da çok sayıda ayrı bağlantı havuzu (pool) demek. Hepsinin tek bir havuzu paylaşmasını istiyorsak transport'a, tek bir havuzdan beslenen bir `httpx_client_factory` vermemiz gerekiyor:

```python
import httpx2
from fastmcp.client import Client
from fastmcp.client.group import ClientGroup
from fastmcp.client.transports import StreamableHttpTransport
from langchain.mcp import MCPAdapter

# Deployment'ın konuştuğu tüm sunucuların paylaştığı tek pool
_POOL = httpx2.AsyncHTTPTransport()


class _SharedPool(httpx2.AsyncBaseTransport):
    """_POOL'u her istemciye ödünç verir ama kapatmalarına izin vermez."""

    handle_async_request = _POOL.handle_async_request

    async def aclose(self) -> None: ...


def _client_factory(**kwargs: object) -> httpx2.AsyncClient:
    return httpx2.AsyncClient(transport=_SharedPool(), **kwargs)


async def load_over_shared_pool(servers: dict[str, str]) -> list:
    group = ClientGroup(
        {
            name: Client(
                StreamableHttpTransport(url, httpx_client_factory=_client_factory)
            )
            for name, url in servers.items()
        }
    )
    async with MCPAdapter(group) as adapter:
        return await adapter.list_tools()
```

Kod ilk bakışta biraz karışık görünebilir, o yüzden adım adım gidelim. `_POOL`, gerçek bağlantıları tutan tek havuz ve modül yüklenirken bir kez oluşturuluyor. `_SharedPool` ise istekleri bu havuza yönlendiren küçük bir sarmalayıcı. Buradaki en kritik satır boş bırakılan `aclose()` metodu. Bir istemci kapandığında ortak havuzu kapatamasın diye bu metodu boş bıraktık; yoksa ilk kapanan istemci herkesin bağlantısını koparırdı.

`httpx_client_factory` ise FastMCP'nin HTTP istemcisini oluştururken çağırdığı fonksiyon. Her istemci kendi `AsyncClient`'ını alıyor ama hepsi aynı havuzu kullanıyor. Sonuçta her sunucu için ayrı bir havuz yerine bütün sunucular için **tek bir bağlantı havuzu** açılmış oluyor.

Örnekte `httpx` yerine `httpx2` görmemizin sebebi, FastMCP'nin güncel sürümlerinin HTTP tarafında `httpx2` kullanması. Daha eski bir FastMCP sürümü kullanıyorsak aynı yapıyı `httpx` ile kurmamız gerekiyor.

## Cache

FastMCP, `list_tools` sonucunu cache'e alarak her seferinde sunucuya gitmekten kurtarabiliyor. Bu özellik varsayılan olarak kapalı ve sunucunun gönderdiği cache bilgilerine (`ttlMs`, `cacheScope`) göre çalışıyor. Bu bilgileri sadece **yeni protokolü** kullanan sunucular gönderdiği için, eski protokoldeki bir bağlantıda cache'i açsak bile hiçbir şey değişmiyor.

Cache'i istemciyi oluştururken açıyoruz:

```python
from fastmcp.client import Client
from mcp.client.caching import CacheConfig
from langchain.mcp import MCPAdapter

# En basit hâli: bellek içi varsayılan cache
client = Client("https://example.com/mcp", cache=True)

# Daha fazla kontrol: kimlik ve varsayılan TTL
config = CacheConfig(target_id="weather-api", default_ttl_ms=60_000)
client = Client("https://example.com/mcp", cache=config)

async with MCPAdapter(client) as adapter:
    tools = await adapter.list_tools()  # cache_mode="use"
```

`list_tools()` metodundaki `cache_mode` parametresiyle de bu cache'in nasıl kullanılacağını seçiyoruz:

| `cache_mode` | Davranış | Ne zaman? |
| --- | --- | --- |
| `"use"` (varsayılan) | TTL içindeyse cache'ten verir; değilse sunucudan alıp saklar | Normal çalışma |
| `"refresh"` | Sunucudan taze liste alır ve cache'i yeniler | Sunucuya yeni tool eklendiğini bildiğimizde |
| `"bypass"` | Cache'i tamamen atlar | Hata ayıklama, cache'e yazılmaması gereken durumlar |

```python
tools = await adapter.list_tools(cache_mode="refresh")
```

Burada kafa karıştırabilecek küçük bir fark var. `MCPAdapter.list_tools()` varsayılan olarak `"use"` kullanırken, `ClientGroup.list_tools()`'u doğrudan çağırdığımızda varsayılan değer `"refresh"` oluyor. Adapter, açtığımız cache gerçekten kullanılsın diye `"use"`'u tercih ediyor.

Uygulamamız birden fazla sunucuda çalışıyorsa ve hepsinin aynı cache'i kullanmasını istiyorsak (örneğin Redis ile), FastMCP'nin `KeyValueResponseCacheStore` sınıfını kullanabiliyoruz. Bu durumda bir **partition** vermemiz zorunlu. Ortak bir cache farklı kullanıcıların verilerini birbirine karıştırabileceği için her kullanıcının ya da müşterinin kendine ait bir bölümü olması gerekiyor. Bu bölümü de istekten gelen bir değerden değil, **doğrulanmış kimlikten** üretmemiz gerekiyor. Bu konuya [kimlik doğrulama yazısında](/blog/langchain-mcp-kimlik-dogrulama) kullanıcı bazlı yetkilendirmeyi konuşurken tekrar döneceğiz.

## Protokol dönemleri

MCP, istemci ile sunucunun birbirlerinin neleri desteklediğini öğrenme şeklini değiştirdi. Bu yüzden bugün protokolün iki farklı "dönemi" var:

| | Legacy (handshake) dönemi | Modern dönem |
| --- | --- | --- |
| Sürüm | `2025-11-25` ve öncesi | `2026-07-28` ve sonrası |
| Başlangıç | Her bağlantı bir `initialize` handshake'i ile başlıyor | Sunucunun `server/discover` endpoint'i yoklanıyor |
| Oturum | Kalıcı oturum ve geri kanal var | Oturumsuz (stateless); her istek kendi bilgisini taşıyor |
| Sunucunun istemciye sorması | Push ile (`ctx.elicit()`, sampling, roots) | `InputRequiredResult` ile çok turlu istekler |
| Cache ipuçları | Yok | `ttlMs`, `cacheScope` |
| LangChain elicitation (interrupt) | Desteklenmiyor | Destekleniyor |

İyi haber şu ki hangi dönemin kullanılacağına FastMCP **her bağlantı için kendisi karar veriyor.** LangChain tarafında bir sunucunun hangi dönemi kullandığını bilmemize gerek yok. Yine de istersek bir `fastmcp.Client` oluştururken `mode` parametresiyle bunu kendimiz seçebiliyoruz:

| `mode` | Davranış |
| --- | --- |
| `"auto"` (varsayılan) | `server/discover`'ı yoklar; sunucu cevap verirse modern döneme geçer, aksi hâlde legacy handshake'e düşer |
| `"legacy"` | `initialize` handshake'ini zorlar; push eden eski sunucular için |
| `"2026-07-28"` gibi bir sürüm | Keşif yapmadan doğrudan o modern sürümü kullanır |

Farklı dönemleri kullanan sunuculardaki tool'ları tek bir agent'ta toplamak istiyorsak her sunucuya kendi bağlantısını vermemiz gerekiyor. Bunu bir `ClientGroup` ile ya da her sunucu için ayrı bir adapter açarak yapabiliyoruz:

```python
from fastmcp.client import Client
from langchain.agents import create_agent
from langchain.mcp import MCPAdapter


async def agent_across_eras(legacy_target, modern_target):
    legacy = Client(legacy_target, mode="legacy")
    modern = Client(modern_target, mode="auto")
    async with (
        MCPAdapter(legacy) as legacy_adapter,
        MCPAdapter(modern) as modern_adapter,
    ):
        tools = await legacy_adapter.list_tools() + await modern_adapter.list_tools()
        return create_agent("openai:gpt-6.1-sol", tools)
```

Bu iki sunucuyu tek bir `MCPConfig` içinde verseydik, bütün sunucular için tek bir dönem seçilecekti ve bu da en eski olanı olacaktı. Yani yeni protokolü destekleyen sunucu da eski protokole geçecek, elicitation ve cache gibi özellikleri kullanamayacaktık.

Son bir not: SSE transport'u sadece eski protokolle çalışabiliyor. Bu yüzden SSE ile bağlanan bir istemci, `mode="auto"` olsa bile her zaman eski protokolü kullanıyor.

## Kapanış

Bu yazıda MCP bağlantılarını nasıl yönettiğimizi konuştuk. Başta da söylediğimiz gibi her şey iki soruya çıkıyor: sunucuları nasıl bir araya getiriyoruz ve bağlantıyı ne kadar süre açık tutuyoruz? Çoğu durumda `async with` içinde tool'ları alıp bloktan çıkmak yeterli, çünkü her tool çağrısı zaten kendi bağlantısını açıyor. Birden fazla sunucuyla çalışırken basit kurulumlarda `MCPConfig`, farklı protokol dönemleri ya da farklı kimlik bilgileri söz konusu olduğunda `ClientGroup` kullanıyoruz. Çok sayıda isteğe cevap veren uygulamalarda ise tool listesini her istekte alıp ortak connection pool ve cache ile maliyeti düşürebiliyoruz.

Serinin son yazısında kimlik doğrulamaya geçiyoruz. Bearer token, OAuth 2.1, her sunucu için ayrı kimlik bilgisi kullanmayı ve her isteği o isteği yapan kullanıcı adına çalıştırmayı konuşacağız. Bir sonraki yazıda görüşmek üzere.

## Kaynaklar

Burada anlatılan `langchain.mcp` API'si beta durumunda ve FastMCP'nin bağlantı ayrıntıları sürümlere göre değişebilir. Kullandığımız sürüme ait ayrıntıları resmi dokümantasyondan doğrulamak iyi bir alışkanlıktır.

- [LangChain – MCP Connections](https://docs.langchain.com/oss/python/langchain/mcp/connections) – yaşam döngüsü, çoklu sunucu, ölçekleme, cache ve protokol dönemleri
- [FastMCP – The FastMCP Client](https://gofastmcp.com/clients/client) – `mode`, protokol müzakeresi ve response caching
- [FastMCP – Client Groups](https://gofastmcp.com/clients/client-groups) – bağımsız bağlantılarla tek tool kataloğu
- [FastMCP – MCP JSON Configuration](https://gofastmcp.com/integrations/mcp-json-configuration) – `mcpServers` biçimi ve alanları
- [LangGraph – Run a local server](https://docs.langchain.com/oss/python/langgraph/local-server) – `langgraph dev` ve graph factory'ler
