---
title: "LangChain MCP Kullanımı: MCPAdapter ile Agent'a MCP Bağlamak"
description: "MCP nedir, LangChain'de MCPAdapter nasıl çalışır, hangi transport'ları destekler ve langchain-mcp-adapters'tan nasıl geçilir? Sorularına cevap arıyoruz."
date: 2026-11-29
topic: ai
tags: [langchain, mcp, agents, tools, python]
draft: false
---

[Tool tanımlama yazısında](/blog/langchain-ile-tool-tanimlama) agent'ın dış dünyayla tool'lar sayesinde konuştuğunu görmüştük. Peki agent'ımızın GitHub'a, veri tabanına ve dosya sistemine aynı anda erişmesini istersek ne olacak? Her biri için ayrı ayrı `@tool` fonksiyonları yazmak ilk başta sorun gibi görünmüyor ama servis sayısı arttıkça bu kodu yazmak da bakımını yapmak da zorlaşıyor. **MCP (Model Context Protocol) tam olarak bu noktada işimize yarıyor: tool'lar bir kez MCP sunucusu olarak yazılıyor, biz de LangChain'deki `MCPAdapter` sınıfıyla bu tool'ları agent'ımıza bağlıyoruz.**

Tool yazısının sonunda MCP'den birkaç satırla bahsetmiştik. Konu bir yazıya sığmayacak kadar geniş olduğu için bunu bir seri hâline getirmeye karar verdim. LangChain dokümantasyonu MCP'yi dört başlık altında anlatıyor, biz de aynı sırayı takip edeceğiz.

> **Bu yazının kapsamı:** Bu yazıyı serinin haritası gibi düşünebiliriz. MCP'nin ne olduğunu, `MCPAdapter`'ın nasıl kurulduğunu, ilk agent'ımızı, transport'ları ve eski `langchain-mcp-adapters` paketinden geçişi konuşacağız. Serinin geri kalanı şöyle:
>
> 1. **LangChain MCP Kullanımı** (bu yazı)
> 2. [LangChain MCP Tool Yönetimi](/blog/langchain-mcp-tool-yonetimi) – çıktılar, metadata, human-in-the-loop ve elicitation
> 3. [LangChain MCP Bağlantı Yönetimi](/blog/langchain-mcp-baglanti-yonetimi) – yaşam döngüsü, çoklu sunucu, ölçekleme, cache ve protokol dönemleri
> 4. [LangChain MCP Kimlik Doğrulama](/blog/langchain-mcp-kimlik-dogrulama) – bearer token, OAuth 2.1, sunucu ve kullanıcı bazlı yetkilendirme

## Bir bakışta

| Konu | Değer |
| --- | --- |
| Paket | `langchain[mcp]` (FastMCP'yi de kurar) |
| Minimum sürüm | `langchain>=1.4.0` |
| Namespace | `langchain.mcp` |
| Durum | Beta; import sırasında süreç başına bir kez `LangChainBetaWarning` verir |
| Temel sınıf | `MCPAdapter` (async context manager) |
| Altyapı | [FastMCP](https://gofastmcp.com) istemcisi |
| Yerini aldığı paket | `langchain-mcp-adapters` (`MultiServerMCPClient`) |
| Desteklenen MCP primitive'i | Tool'lar (prompt ve resource için henüz wrapper yok) |

## MCP nedir, neden gerekli?

MCP olmadan her AI uygulaması, kullanmak istediği her servis için kendi entegrasyonunu yazmak zorunda kalıyor. Beş uygulamamız ve on servisimiz olduğunu düşünelim; bu, elli ayrı entegrasyon kodu demek. MCP ile servis bir kez **MCP sunucusu** olarak yazılıyor ve MCP'yi destekleyen her uygulama aynı sunucuyu kullanabiliyor. Sık yapılan bir benzetme var: MCP, AI uygulamaları için bir USB-C girişi gibi. Fişin şekli standart olduğu sürece hangi cihazı taktığımızın bir önemi kalmıyor.

Protokolde üç temel rol bulunuyor:

| Rol | Ne yapar? | LangChain'deki karşılığı |
| --- | --- | --- |
| **Host** | Bir veya daha fazla istemciyi yöneten AI uygulaması | Bizim agent uygulamamız |
| **Client** | Tek bir sunucuyla bağlantıyı tutan bileşen | `fastmcp.Client` (adapter içeride oluşturur) |
| **Server** | Tool, resource ve prompt sunan program | FastMCP veya başka bir SDK ile yazılmış sunucu |

Bizim tarafımızda host, yazdığımız agent uygulaması oluyor. Client'ı çoğu zaman elle oluşturmamıza bile gerek kalmıyor, `MCPAdapter` bunu bizim yerimize yapıyor.

MCP iki katmandan oluşuyor. **Data layer** mesajların yapısını (JSON-RPC 2.0), keşif adımını ve tool, resource, prompt gibi temel yapı taşlarını tanımlıyor. **Transport layer** ise bu mesajların nasıl taşınacağıyla ilgileniyor. Sunucu bizim makinemizde çalışıyorsa genelde `stdio`, ağ üzerindeyse **Streamable HTTP** kullanılıyor.

Bir tool çağrısının baştan sona yolculuğunu şöyle gösterebiliriz:

```text
Kullanıcı ──► Agent (create_agent)
                 │  model bir tool seçer
                 ▼
            LangChain tool (MCPAdapter'ın ürettiği)
                 │  tools/call (JSON-RPC)
                 ▼
            MCP Client ──transport (stdio / HTTP)──► MCP Server
                 ▲                                      │
                 └──────────── CallToolResult ◄─────────┘
                 │
                 ▼
            ToolMessage ──► Model ──► Kullanıcıya yanıt
```

Burada küçük bir not düşmek istiyorum. MCP sunucuları tool'ların yanında **resource** (okunabilir veri) ve **prompt** (hazır şablon) da sunabiliyor. Ancak `langchain.mcp` şimdilik yalnızca tool'larla ilgileniyor. Prompt ve resource'lara nasıl ulaşabileceğimizi yazının sonundaki geçiş bölümünde göreceğiz.

## Kurulum

Kurulum için LangChain'i `mcp` extra'sıyla kurmamız yeterli. Bu komut FastMCP'yi de beraberinde getiriyor:

```bash
pip install "langchain[mcp]"
```

`uv` kullanıyorsak:

```bash
uv add "langchain[mcp]"
```

`langchain.mcp` namespace'i henüz **beta** durumunda. İlk import'ta süreç başına bir kez `LangChainBetaWarning` görüyoruz ve API'nin sürümler arasında değişebileceğini akılda tutmakta fayda var.

## İlk MCP sunucumuzu yazmak

İstemci tarafına geçmeden önce konuşabileceğimiz bir sunucuya ihtiyacımız var. LangChain'in MCP desteği zaten FastMCP üzerine kurulu, bu yüzden sunucuyu da FastMCP ile yazmak bence en rahat yol. Küçük bir hava durumu sunucusuyla başlayalım:

```python
# weather_server.py
from fastmcp import FastMCP

mcp = FastMCP(name="WeatherServer")


@mcp.tool
def get_forecast(city: str, days: int = 1) -> str:
    """Get the weather forecast for a city.

    Args:
        city: City name, e.g. "Oslo"
        days: Number of days to forecast (1-7)
    """
    return f"{city}: {days} gün boyunca güneşli, 18°C"


if __name__ == "__main__":
    mcp.run()  # varsayılan transport: stdio
```

Kod tanıdık geldiyse şaşırmamak lazım, çünkü `@mcp.tool` decorator'ı LangChain'deki `@tool` ile neredeyse aynı mantıkta çalışıyor. Fonksiyon adı tool'un adı, docstring açıklaması, type hint'ler de input şeması oluyor. `FastMCP(name=...)` ile verdiğimiz ad ise sunucunun kimliği; bu adı ikinci yazıda tool metadata'sının içinde tekrar göreceğiz.

`mcp.run()` metodunu argümansız çağırdığımızda sunucu **stdio** transport'unu kullanıyor. Yani stdin/stdout üzerinden konuşuyor ve onu istemci bir alt süreç olarak başlatıyor. Aynı sunucuyu ağ üzerinden erişilebilir yapmak istersek transport'u değiştirmemiz yeterli:

```python
if __name__ == "__main__":
    mcp.run(transport="http", host="127.0.0.1", port=8000)
```

Bu durumda sunucu `http://localhost:8000/mcp` adresinde **Streamable HTTP** ile yayın yapıyor ve aynı anda birden fazla istemciye hizmet verebiliyor.

`@mcp.tool` decorator'ı sadece fonksiyonu sarmakla kalmıyor, birkaç parametre de alabiliyor. Bu parametreler istemci tarafında agent'ın davranışını doğrudan etkilediği için en sık kullanılanlarına bakmakta fayda var:

| Parametre | Ne işe yarar? |
| --- | --- |
| `name` | Modele görünen tool adı. Verilmezse fonksiyon adı kullanılır. |
| `description` | Tool açıklaması. Verilirse docstring'in açıklama kısmı yok sayılır. |
| `title` | İnsanın okuyacağı başlık. Bazı istemciler başlığı olmayan tool'ları listelemiyor. |
| `tags` | Tool'ları gruplamak ve filtrelemek için etiket kümesi. |
| `annotations` | `readOnlyHint`, `destructiveHint`, `idempotentHint`, `openWorldHint` gibi davranış ipuçları. |
| `meta` | İstemciye `_meta` alanı olarak giden serbest metadata (sürüm, sahip ekip vb.). |
| `timeout` | Saniye cinsinden çalışma süresi sınırı; aşılırsa MCP hatası döner. |
| `output_schema` | Yapılandırılmış çıktının JSON şeması. Verilmezse dönüş tipinden üretilir. |

Bu tablodan özellikle `annotations` ve `meta` alanlarını aklımızın bir köşesinde tutalım. LangChain bu bilgileri tool'un metadata'sına taşıyor. Böylece örneğin "veri silen tool'lar çalışmadan önce bir insandan onay alalım" gibi kurallar yazabiliyoruz. Bu konuyu [MCP tool yönetimi yazısında](/blog/langchain-mcp-tool-yonetimi) detaylıca konuşacağız.

## `MCPAdapter` ile ilk agent

Sunucumuz hazır, artık istemci tarafına geçebiliriz. Yapacağımız iş üç adımdan ibaret: adapter'ı açmak, tool'ları keşfetmek ve agent'ı oluşturmak.

```python
import asyncio
from pathlib import Path

from langchain.agents import create_agent
from langchain.mcp import MCPAdapter


async def main():
    async with MCPAdapter(Path("weather_server.py")) as adapter:
        tools = await adapter.list_tools()
        agent = create_agent("openai:gpt-6.1-sol", tools)

    # Context'ten çıktık ama agent hâlâ kullanılabilir
    result = await agent.ainvoke(
        {"messages": [{"role": "user", "content": "Oslo'da hava nasıl?"}]}
    )
    print(result["messages"][-1].content)


asyncio.run(main())
```

`MCPAdapter` bir **async context manager**. `async with` bloğuna girdiğimizde arka plandaki FastMCP istemcisi sunucuya bağlanıyor, bloktan çıktığımızda da bağlantı kapanıyor. Blok içinde çağırdığımız `list_tools()` ise sunucudaki tool'ları keşfedip her birini standart bir LangChain `BaseTool` nesnesine çeviriyor. Bu tool'ları `create_agent`'a diğer tool'lar gibi doğrudan verebiliyoruz.

Koddaki yorum satırı dikkatinizi çekmiş olabilir. Agent'ı context'in dışında çağırıyoruz ama yine de çalışıyor. Bunun sebebi, **dönen tool'ların istemciyi kendi içlerinde tutması**. Her tool çağrıldığında gerekiyorsa bağlantıyı kendisi yeniden açıyor. Bu davranışın detaylarını [bağlantı yönetimi yazısında](/blog/langchain-mcp-baglanti-yonetimi) konuşacağız.

Son olarak agent'ı `invoke` değil `ainvoke` ile çağırdığımıza dikkat edelim. **MCP tool'ları yalnızca asenkron çalışıyor**, adapter onları senkron bir gövde olmadan oluşturuyor. Bu yüzden `invoke` yerine `ainvoke` ya da `astream` kullanmamız gerekiyor.

### Adapter'ın ürettiği tool'un anatomisi

`list_tools()` ile gelen her tool aslında bir `StructuredTool` ve alanlarını sunucudan alıyor:

| LangChain alanı | Kaynağı |
| --- | --- |
| `name` | MCP tool adı (çoklu sunucuda `{sunucu}_{tool}` önekli) |
| `description` | MCP tool açıklaması (yoksa boş string) |
| `args_schema` | MCP `inputSchema` (JSON Schema) |
| `response_format` | Her zaman `"content_and_artifact"` |
| `metadata` | `{"mcp": {...}}` altında annotation'lar, `_meta` ve sunucu kimliği |

Tablodaki `response_format="content_and_artifact"` satırı ilk bakışta önemsiz görünebilir ama aslında işimizi epey kolaylaştırıyor. Bu ayar, tool sonucunu ikiye ayırıyor. Bir tarafta modelin okuyacağı **content**, diğer tarafta uygulamamızın kullanacağı **artifact** var. Yani sunucudan gelen büyük bir JSON'u modelin bağlamına doldurmadan uygulamamızda kullanabiliyoruz. Bunu bir sonraki yazıda örneklerle göreceğiz.

## `MCPAdapter` API'si

Sınıfın dışarıya açtığı kısım oldukça küçük:

```python
MCPAdapter(target: MCPAdapterTarget)
```

| Üye | Tür | Açıklama |
| --- | --- | --- |
| `target` | Constructor parametresi | Bağlanılacak hedef: URL, `Path`, transport, FastMCP sunucusu, `MCPConfig`, `fastmcp.Client` veya `ClientGroup` |
| `list_tools(*, cache_mode="use")` | Async metot | Tool'ları keşfeder ve `list[BaseTool]` döner |
| `client` | Property | Altta yatan `fastmcp.Client` veya `ClientGroup`; ileri seviye MCP işlemleri için |

`list_tools` tek bir parametre alıyor: `cache_mode`. Bu parametreyle, tool listesini sunucudan her seferinde yeniden mi alacağımızı yoksa cache'teki kopyayı mı kullanacağımızı seçiyoruz:

| `cache_mode` | Davranış |
| --- | --- |
| `"use"` (varsayılan) | Cache'te geçerli bir liste varsa onu kullanır, yoksa sunucudan alıp cache'e yazar |
| `"refresh"` | Sunucudan taze listeyi alır ve cache'i yeniler |
| `"bypass"` | Cache'i tamamen yok sayar |

Burada bir ayrıntı var: cache'in kendisini `list_tools` değil, istemci (`Client(cache=...)`) tanımlıyor. `cache_mode` sadece var olan cache'in nasıl okunacağını seçiyor. Cache konusunu [bağlantı yönetimi yazısında](/blog/langchain-mcp-baglanti-yonetimi) daha detaylı konuşacağız.

Bunun dışında bir de daha alt seviye bir yardımcımız var: `as_langchain_tool`. Bu fonksiyon tek bir MCP tool'unu alıp, verdiğimiz istemci üzerinden çağrılan bir LangChain tool'una çeviriyor. Kendisi bir coroutine olduğu için `await` ile çağırmamız gerekiyor:

```python
from fastmcp import Client
from langchain.mcp import as_langchain_tool

client = Client("https://example.com/mcp")
async with client:
    mcp_tools = await client.list_tools()

# Yalnızca belirli tool'ları dönüştürmek
tools = [
    await as_langchain_tool(t, client)
    for t in mcp_tools
    if t.name.startswith("search_")
]
```

| Parametre | Ne işe yarar? |
| --- | --- |
| `tool` | `fastmcp.Client.list_tools()` ile gelen MCP `Tool` nesnesi |
| `client` | Tool'un çağrılacağı `fastmcp.Client` veya `ClientGroup` |

Açıkçası günlük kullanımda `MCPAdapter.list_tools()` çoğu zaman yetiyor. `as_langchain_tool`'a, sunucudaki tool'ların sadece bir kısmını almak istediğimizde ya da bir tool'u özel bir istemciyle kullanmak istediğimizde ihtiyaç duyuyoruz. Yalnız şunu bilmekte fayda var: ikinci yazıda konuşacağımız elicitation desteğini istemciye `MCPAdapter` ekliyor. Kendi oluşturduğumuz bir `Client` ile `as_langchain_tool` kullanırsak bu destek gelmiyor.

## Transport'lar: hedefi nasıl veriyoruz?

`MCPAdapter`'ın en sevdiğim özelliği, transport'u **verdiğimiz hedefin tipine bakarak kendisinin seçmesi**. Bellek içindeki bir sunucuya, stdio ile çalışan yerel bir script'e ya da uzaktaki bir URL'ye bağlanmak arasındaki tek fark, adapter'a ne verdiğimiz:

```python
from pathlib import Path

from langchain.mcp import MCPAdapter
from weather_server import mcp as server  # bir FastMCP örneği

# Bellek içi: alt süreç yok, soket yok. Testler için ideal.
in_memory = MCPAdapter(server)

# Script yolu: adapter başına bir alt süreç, stdio üzerinden
stdio = MCPAdapter(Path("weather_server.py"))

# String yalnızca http(s) URL olabilir: Streamable HTTP
http = MCPAdapter("http://localhost:8000/mcp")
```

Adapter'a hedef olarak verebileceğimiz her şeyi bir tabloda toplayalım:

| Hedef | Tip | Transport | Ne zaman? |
| --- | --- | --- | --- |
| `http`/`https` URL | `str` | Streamable HTTP | Uzak veya ağ üzerindeki sunucular |
| Script yolu | `Path` | stdio (alt süreç) | Yerel araçlar, geliştirme |
| Transport nesnesi | ör. `StreamableHttpTransport` | Önceden yapılandırılmış | Header, `httpx` ayarları gerektiğinde |
| FastMCP sunucusu | `FastMCP` | Bellek içi | Birim testleri |
| `MCPConfig` sözlüğü | `{"mcpServers": {...}}` | Sunucu başına çıkarılır | Birden fazla sunucuyu tek adapter'da toplamak |
| Hazır istemci | `fastmcp.Client` | İstemcinin ayarı | Auth, cache, protokol dönemi üzerinde tam kontrol |
| İstemci grubu | `ClientGroup` | Üye başına | Sunucu başına ayrı bağlantı/auth |

Tablonun son üç satırını serinin geri kalanında sık sık göreceğiz. `MCPConfig` ve `ClientGroup`'u [bağlantı yönetimi yazısında](/blog/langchain-mcp-baglanti-yonetimi), `fastmcp.Client(auth=...)` kullanımını da [kimlik doğrulama yazısında](/blog/langchain-mcp-kimlik-dogrulama) detaylıca inceleyeceğiz.

Örneğin her isteğe bir header eklememiz gerekiyorsa transport nesnesini kendimiz oluşturup adapter'a verebiliyoruz:

```python
from fastmcp.client.transports import StreamableHttpTransport
from langchain.mcp import MCPAdapter

transport = StreamableHttpTransport(
    "https://example.com/mcp",
    headers={"X-Tenant-Id": "acme"},
)
async with MCPAdapter(transport) as adapter:
    tools = await adapter.list_tools()
```

### Bellek içi sunucu ile test yazmak

Bellek içi hedef, test yazarken çok işimize yarıyor. Gerçek bir süreç başlatmadan ya da port açmadan agent'ımızın MCP entegrasyonunu test edebiliyoruz:

```python
import pytest
from fastmcp import FastMCP
from langchain.mcp import MCPAdapter

server = FastMCP("TestServer")


@server.tool
def add(a: int, b: int) -> int:
    """Add two integers."""
    return a + b


@pytest.mark.asyncio
async def test_add_tool():
    async with MCPAdapter(server) as adapter:
        tools = await adapter.list_tools()

    add_tool = next(t for t in tools if t.name == "add")
    result = await add_tool.ainvoke({"a": 2, "b": 3})
    assert "5" in str(result)
```

Bu testte sunucu ve istemci aynı Python sürecinde çalışıyor ve doğrudan bellek üzerinden konuşuyor. Ağa ihtiyaç olmadığı için CI'da hızlı çalışıyor ve her seferinde aynı sonucu veriyor.

### Neden string hedef yalnızca URL olabilir?

Bu kural ilk bakışta biraz gereksiz gelebilir ama arkasındaki sebebi öğrenince oldukça mantıklı görünüyor. FastMCP bir string'i çözerken onu **önce dosya yolu, sonra URL** olarak deniyor. Yani `"tools.py"` gibi bir string verdiğimizde, bu dosya diskte varsa FastMCP onu **alt süreç olarak çalıştırıyor**.

Hedefin string olarak geldiği durumları düşünelim: bir konfigürasyon dosyası, bir veri tabanı kaydı, hatta bir modelin ürettiği çıktı. Böyle dışarıdan gelen bir değerin biz farkında olmadan yerel bir kodu çalıştırması ciddi bir güvenlik açığı olurdu. `MCPAdapter` bu yüzden URL'ye benzemeyen string'leri **reddediyor**. Yerel bir sunucuya bağlanmak istediğimizde ise niyetimizi açıkça gösteren bir `Path`, transport nesnesi ya da `MCPConfig` kullanmamız gerekiyor.

```python
MCPAdapter("http://localhost:8000/mcp")   # ✅ URL
MCPAdapter(Path("weather_server.py"))      # ✅ açıkça yerel script
MCPAdapter("weather_server.py")            # ❌ reddedilir
```

## Gerçek bir sunucu: LangChain docs MCP

Denemek için illa kendi sunucumuzu yazmamız da gerekmiyor. LangChain, kendi dokümantasyonu için `https://docs.langchain.com/mcp` adresinde herkese açık bir MCP sunucusu yayınlıyor ve bu sunucu API anahtarı da istemiyor:

```python
from langchain.agents import create_agent
from langchain.mcp import MCPAdapter


async def ask_docs(question: str) -> str:
    async with MCPAdapter("https://docs.langchain.com/mcp") as adapter:
        tools = await adapter.list_tools()
        agent = create_agent("openai:gpt-6.1-sol", tools)

    result = await agent.ainvoke(
        {"messages": [{"role": "user", "content": question}]}
    )
    return result["messages"][-1].content


# await ask_docs("LangChain agent'ına kısa süreli hafıza nasıl eklenir?")
```

Sunucunun sunduğu tool'lar şunlar:

| Tool | Açıklama |
| --- | --- |
| `search_docs_by_lang_chain` | Dokümantasyonda ilgili rehber, how-to ve örnekleri arar |
| `query_docs_filesystem_docs_by_lang_chain` | Dokümanları sanal bir dosya sistemi üzerinden (`rg`, `head`, `cat`) okur |
| `submit_feedback` | Bir dokümantasyon sayfasındaki sorunu bildirir |

Aynı sunucuyu Claude Code, Cursor ya da VS Code gibi editörlere de ekleyebiliyoruz. Editörde açık tutmanızı gerçekten öneririm; dokümantasyonda bir şey aramak için sekme değiştirmeye bile gerek kalmıyor.

## `langchain-mcp-adapters`'tan geçiş

LangChain 1.4.0'dan önce MCP desteği `langchain-mcp-adapters` adında ayrı bir paketle geliyordu ve bu paketin merkezinde `MultiServerMCPClient` sınıfı vardı. Artık bu sınıfın yerini tek bir `MCPAdapter` aldı. Daha önce eski paketi kullandıysanız önce paketleri değiştirmemiz gerekiyor:

```bash
pip uninstall langchain-mcp-adapters
pip install "langchain[mcp]"
```

Kod tarafında en çok değişen şey konfigürasyonun yazılış biçimi. Eskiden şöyle yazıyorduk:

```python
from langchain_mcp_adapters.client import MultiServerMCPClient

client = MultiServerMCPClient(
    {
        "math": {"transport": "stdio", "command": "python", "args": ["/path/to/math_server.py"]},
        "weather": {"transport": "http", "url": "http://localhost:8000/mcp"},
    }
)
tools = await client.get_tools()
```

Şimdi ise aynı şeyi şöyle yazıyoruz:

```python
from langchain.mcp import MCPAdapter

config = {
    "mcpServers": {
        "math": {"command": "python", "args": ["/path/to/math_server.py"]},
        "weather": {"url": "http://localhost:8000/mcp"},
    }
}
async with MCPAdapter(config) as adapter:
    tools = await adapter.list_tools()
```

Yeni konfigürasyon, Claude Desktop ve Cursor gibi araçların da kullandığı standart `MCPConfig` (`mcpServers`) biçiminde. Dikkat ederseniz `transport` anahtarı da ortadan kalktı. Artık girdide `command` varsa stdio, `url` varsa HTTP kullanılıyor.

Geçiş sırasında karşımıza çıkabilecek diğer değişiklikleri bir tabloda topladım:

| `langchain-mcp-adapters` | `langchain.mcp` |
| --- | --- |
| `MultiServerMCPClient(...).get_tools()` | `MCPAdapter(...).list_tools()` |
| `load_mcp_tools` | `MCPAdapter(...).list_tools()` |
| `convert_mcp_tool_to_langchain_tool` | `as_langchain_tool` (artık bir coroutine) |
| `MCPToolArtifact` | Aynı adla `langchain.mcp` içinde |
| `tool_name_prefix` | Çoklu sunucuda otomatik `{sunucu}_{tool}` öneki |
| `handle_tool_errors` | Kaldırıldı; davranış sabit (ikinci yazıda) |
| `tool_interceptors` | `@wrap_tool_call` middleware'i |
| `Callbacks(on_progress=..., on_logging_message=...)` | `Client(progress_handler=..., log_handler=...)` |
| `Callbacks(on_elicitation=...)` | Otomatik; LangGraph `interrupt` ile |
| Bağlantı bazlı `auth` / `headers` | `fastmcp.Client(auth=...)` / `StreamableHttpTransport(url, headers=...)` |
| `httpx_client_factory` | FastMCP transport'u üzerinde |
| `session(...)` | Dışarı açılmıyor; her tool çağrısı kendi oturumunu açıyor |

Eski paketteki callback'ler de artık doğrudan FastMCP istemcisine veriliyor. Örneğin ilerleme bildirimlerini şöyle yakalayabiliriz:

```python
from fastmcp.client import Client
from langchain.mcp import MCPAdapter


async def on_progress(progress: float, total: float | None, message: str | None):
    print(f"İlerleme: {progress}/{total} {message or ''}")


client = Client("https://example.com/mcp", progress_handler=on_progress)
async with MCPAdapter(client) as adapter:
    tools = await adapter.list_tools()
```

### Henüz desteklenmeyenler

Eski paketten gelen her şeyin yeni yapıda karşılığı yok. Bazı özellikleri `langchain.mcp` henüz desteklemiyor, bazılarını ise MCP protokolünün kendisi kaldırmış:

| Özellik | Durum |
| --- | --- |
| Prompt'lar (`get_prompt`, `load_mcp_prompt`) | Wrapper yok; `adapter.client.get_prompt(...)` ile FastMCP üzerinden erişilebilir |
| Resource'lar (`get_resources`, `load_mcp_resources`) | Wrapper yok; `adapter.client.read_resource(...)` ile erişilebilir |
| Sampling ve roots | Desteklenmiyor; `NotImplementedError` fırlatır |
| HTTP+SSE transport | Protokolde deprecated; `Client(SSETransport(url))` ile hâlâ çalışır |
| WebSocket | FastMCP transport'u yok; sunucuyu Streamable HTTP'ye taşımak gerekiyor |
| `to_fastmcp` (LangChain tool → MCP tool) | Karşılığı yok |

Sampling, sunucunun istemciden bir LLM çağrısı yapmasını istemesi; roots ise sunucunun istemciye "hangi klasörlere erişebiliyorsun?" diye sorması demek. Bunların desteklenmemesi aslında bilinçli bir karar. Yeni MCP sürümü **oturumsuz (stateless)** çalışıyor, yani sunucunun bir isteğin ortasında istemciyi geri çağırabileceği açık bir kanal artık yok. Bu konuya [bağlantı yönetimi yazısındaki](/blog/langchain-mcp-baglanti-yonetimi) protokol dönemleri bölümünde biraz daha değineceğiz.

## Kapanış

Bu yazıda MCP'nin ne olduğunu, neden işimize yaradığını ve LangChain'de `MCPAdapter` ile bir agent'a nasıl bağlandığını gördük. Aslında yaptığımız iş oldukça basit: adapter'a bir hedef veriyoruz, `list_tools()` ile tool'ları alıyoruz ve bunları `create_agent`'a veriyoruz. Agent açısından bu tool'ların kendi yazdığımız tool'lardan hiçbir farkı yok. Hedefi URL, `Path` ya da bellek içi sunucu olarak vermemiz yeterli, transport'u adapter kendisi seçiyor.

Serinin ikinci yazısında bu tool'ların içine biraz daha gireceğiz. Tool'ların döndürdüğü görselleri, yapılandırılmış verileri ve hataları nasıl ele aldığımızı, MCP annotation'larıyla insan onayı nasıl istediğimizi ve sunucunun tool çalışırken kullanıcıya soru sorduğu **elicitation** mekanizmasını konuşacağız. Bir sonraki yazıda görüşmek üzere.

## Kaynaklar

Burada anlatılan `langchain.mcp` API'si beta durumunda ve sürümlere göre değişebilir. Kullandığımız sürüme ait ayrıntıları resmi dokümantasyondan doğrulamak iyi bir alışkanlıktır.

- [LangChain – Model Context Protocol (MCP)](https://docs.langchain.com/oss/python/langchain/mcp) – kurulum, quickstart ve transport'lar
- [Migrate from langchain-mcp-adapters](https://docs.langchain.com/oss/python/migrate/langchain-mcp-adapters) – eski paketten geçiş rehberi
- [MCPAdapter Reference](https://reference.langchain.com/python/langchain/mcp/adapter/MCPAdapter) – `MCPAdapter`, `list_tools` ve `client` referansı
- [MCP Architecture Overview](https://modelcontextprotocol.io/docs/learn/architecture) – host, client, server ve katmanlar
- [FastMCP – Tools](https://gofastmcp.com/servers/tools) – sunucu tarafında `@mcp.tool` parametreleri
- [FastMCP – Running Your Server](https://gofastmcp.com/deployment/running-server) – stdio ve HTTP transport'ları
