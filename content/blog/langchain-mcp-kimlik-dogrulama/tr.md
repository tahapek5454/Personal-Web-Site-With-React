---
title: "LangChain MCP Kimlik Doğrulama: Bearer Token ve OAuth 2.1"
description: "LangChain'de MCP sunucularına bearer token ve OAuth 2.1 ile nasıl bağlanılır, sunucu ve kullanıcı bazlı yetki nasıl kurulur? Sorularına cevap arıyoruz."
date: 2026-12-05
topic: ai
tags: [langchain, mcp, authentication, oauth, python]
draft: false
---

Kendi makinemizde çalışan bir stdio sunucusu için kimlik doğrulama genelde bir sorun olmuyor, çünkü sunucu zaten bizim bilgisayarımızda ve bizim kullanıcımızla çalışıyor. Uzaktaki MCP sunucularında ise durum farklı. GitHub, Sentry ya da şirket içindeki bir CRM sistemi olsun, neredeyse hepsi kim olduğumuzu bilmek istiyor. **İşin güzel tarafı, `MCPAdapter` kimlik doğrulama için yeni bir şey öğrenmemizi istemiyor. Bu işi tamamen FastMCP'ye bırakıyor; biz kimlik bilgisini bir `fastmcp.Client`'a veriyoruz, istemciyi de adapter'a veriyoruz.**

Serinin önceki yazılarında [`MCPAdapter`'ı ve transport'ları](/blog/langchain-ile-mcp-kullanimi), [tool yönetimini](/blog/langchain-mcp-tool-yonetimi) ve [bağlantı yönetimini](/blog/langchain-mcp-baglanti-yonetimi) konuşmuştuk. Serinin bu son yazısında kimlik doğrulamaya geçiyoruz. Basit bir token ile başlayıp OAuth akışına, oradan da birden fazla sunucu ve birden fazla kullanıcı olan senaryolara bakacağız.

> **Bu yazının kapsamı:** LangSmith Agent Server'daki kimlik doğrulama handler'larından sadece kullanıcı bazlı MCP yetkisiyle ilgili kısmıyla bahsedeceğiz. Agent Server'ı ve deployment'ı ilerleyen yazılarda ayrıca ele alacağız.

## Kimlik bilgisi istemcide duruyor

Eski `langchain-mcp-adapters` paketinde `auth` ve `headers` bilgilerini bağlantı konfigürasyonunun içine yazıyorduk. Artık kimlik bilgisini bir `fastmcp.Client`'a veriyoruz ve bu istemciyi adapter'a geçiyoruz:

```text
kimlik bilgisi ──► fastmcp.Client(url, auth=...) ──► MCPAdapter(client) ──► list_tools()
```

`Client`'ın `auth` parametresine üç farklı türde değer verebiliyoruz:

| `auth` değeri | Ne olur? | Ne zaman? |
| --- | --- | --- |
| Bir string (ör. `"sk-..."`) | Bearer token olarak `Authorization` header'ına eklenir | Servis hesapları, API anahtarları, CI/CD |
| `"oauth"` literal'i | Tam OAuth 2.1 akışı (keşif, dinamik kayıt, tarayıcı, token değişimi) | Kullanıcı adına çalışan etkileşimli uygulamalar |
| Bir `httpx.Auth` nesnesi | Kimlik doğrulama tamamen bu nesneye bırakılır | `BearerAuth`, `OAuth`, özel şemalar |

Hangi durumda hangisini seçeceğimizi de şöyle özetleyebiliriz:

| Senaryo | Önerilen yaklaşım |
| --- | --- |
| Tek sunucu, elimizde hazır bir token var | Bearer token |
| Sunucu kendi kimlik bilgilerini veriyor, kullanıcı giriş yapacak | OAuth 2.1 |
| Bir agent, farklı kimlik bilgileri isteyen birden fazla sunucu | Sunucu bazlı auth (`ClientGroup`) |
| Deployment'ta her çalışma, çağıran kullanıcı adına | Kullanıcı bazlı auth |

## Bearer token

En basit durumla başlayalım. Elimizde sunucunun daha önce bize verdiği bir token var ve bu token'ı her istekte `Authorization: Bearer <token>` header'ıyla gönderiyoruz. Tarayıcı açmak, token yenilemek gibi ek bir adım yok.

```python
import os

from fastmcp.client import Client
from langchain.mcp import MCPAdapter


async def load_tools_with_bearer(url: str) -> list:
    token = os.environ["CRM_MCP_TOKEN"]
    async with MCPAdapter(Client(url, auth=token)) as adapter:
        return await adapter.list_tools()
```

Token'ı verirken başına `Bearer ` yazmamıza gerek yok, FastMCP bunu kendisi ekliyor. Token'ı koda yazmak yerine bir ortam değişkeninden okuduğumuza da dikkat edelim. Küçük bir alışkanlık ama gizli bilgilerin yanlışlıkla repoya gitmesini engelliyor. Bir de şunu belirtmekte fayda var: bearer token sadece HTTP üzerinden bağlandığımız sunucularda işe yarıyor. Stdio sunucularında kimlik bilgilerini genelde `env` ile alt sürece veriyoruz.

İstersek string yerine FastMCP'nin `BearerAuth` sınıfını da kullanabiliyoruz. Davranış tamamen aynı, sadece ne yaptığımız kodda daha açık görünüyor:

```python
from fastmcp.client.auth import BearerAuth

client = Client(url, auth=BearerAuth(token=token))
```

`MCPConfig` ile birden fazla sunucuya bağlanıyorsak her girdiye ayrı bir `auth` değeri verebiliyoruz:

```python
config = {
    "mcpServers": {
        "crm": {"url": "https://crm.example.com/mcp", "auth": os.environ["CRM_TOKEN"]},
        "docs": {"url": "https://docs.example.com/mcp"},
    }
}
async with MCPAdapter(config) as adapter:
    tools = await adapter.list_tools()
```

### Özel şemalar: header ve `httpx.Auth`

Bazı sunucular bearer token yerine `X-API-Key` gibi kendine özel bir header bekliyor. Bu durumda `auth` yerine transport'un `headers` parametresini kullanabiliyoruz:

```python
from fastmcp.client.transports import StreamableHttpTransport

transport = StreamableHttpTransport(
    "https://api.example.com/mcp",
    headers={"X-API-Key": os.environ["API_KEY"]},
)
async with MCPAdapter(transport) as adapter:
    tools = await adapter.list_tools()
```

Bazen bundan daha fazlasına ihtiyacımız olabiliyor. Örneğin her istekte güncel token'ı bir kasadan (vault) okumak istiyorsak kendi `httpx.Auth` sınıfımızı yazabiliyoruz. FastMCP'nin güncel sürümleri HTTP tarafında `httpx2` kullandığı için örnekte de onu kullanıyoruz:

```python
import httpx2


class VaultTokenAuth(httpx2.Auth):
    """Her istekte token'ı güncel olarak bir kasadan okur."""

    def __init__(self, read_token):
        self.read_token = read_token

    def auth_flow(self, request):
        request.headers["Authorization"] = f"Bearer {self.read_token()}"
        yield request


client = Client("https://api.example.com/mcp", auth=VaultTokenAuth(read_from_vault))
```

Buradaki `auth_flow` metodu bir generator. İsteğe header'ı ekleyip `yield` ile gönderiyor. İstersek cevaba da bakabiliyoruz; örneğin `401` gelirse token'ı yenileyip isteği tekrar gönderebiliyoruz. FastMCP'nin `BearerAuth` ve `OAuth` sınıfları da aslında aynı yapıyı kullanıyor.

## OAuth 2.1

Kendi kimlik doğrulama sistemi olan bir sunucuya bağlanırken `auth="oauth"` yazmamız yeterli. Gerisini FastMCP hallediyor:

```python
async def load_tools_with_oauth(url: str) -> list:
    async with MCPAdapter(Client(url, auth="oauth")) as adapter:
        return await adapter.list_tools()
```

Bu tek satırın arkasında aslında epey bir iş dönüyor. Adım adım bakalım:

```text
1. Token kontrolü      : token_storage'da bu sunucu için geçerli token var mı?
2. Sunucu keşfi        : /.well-known/oauth-protected-resource → yetkilendirme sunucusu
                         /.well-known/oauth-authorization-server → endpoint'ler
3. İstemci kaydı       : client_id varsa atla; yoksa CIMD veya dinamik kayıt (RFC 7591)
4. Yerel callback      : http://localhost:<port>/callback adresinde geçici sunucu
5. Tarayıcı            : kullanıcı giriş yapar ve izinleri onaylar
6. Token değişimi      : authorization code + PKCE → access token (+ refresh token)
7. Token saklama       : token_storage'a yazılır
8. Yetkili istekler    : Authorization header otomatik eklenir
9. Yenileme            : access token süresi dolunca refresh token ile yenilenir
```

Bu adımlar arasında bence en ilginç olanı **dinamik istemci kaydı (Dynamic Client Registration)**. Normalde OAuth kullanırken önce yetkilendirme sunucusunda bir uygulama oluşturup bir `client_id` almamız gerekiyor. MCP'de ise istemci kendini çalışırken kaydedebiliyor, yani bizim önceden bir şey hazırlamamıza gerek kalmıyor. Bir agent'ın daha önce hiç bağlanmadığı bir MCP sunucusuna bağlanabilmesi de bu sayede mümkün oluyor.

### Token'ları saklamak

Varsayılan olarak token'lar bellekte tutuluyor. Yani uygulamayı her yeniden başlattığımızda tarayıcı tekrar açılıyor ve tekrar giriş yapmamız gerekiyor. Bunun önüne geçmek için `OAuth` sınıfına bir `token_storage` vermemiz gerekiyor:

```python
import os
from pathlib import Path

from cryptography.fernet import Fernet
from fastmcp.client import Client
from fastmcp.client.auth import OAuth
from key_value.aio.stores.filetree import (
    FileTreeStore,
    FileTreeV1CollectionSanitizationStrategy,
    FileTreeV1KeySanitizationStrategy,
)
from key_value.aio.wrappers.encryption import FernetEncryptionWrapper

token_dir = Path("~/.my-agent/oauth-tokens").expanduser()
token_dir.mkdir(parents=True, exist_ok=True)

file_store = FileTreeStore(
    data_directory=token_dir,
    key_sanitization_strategy=FileTreeV1KeySanitizationStrategy(token_dir),
    collection_sanitization_strategy=FileTreeV1CollectionSanitizationStrategy(token_dir),
)
encrypted_storage = FernetEncryptionWrapper(
    key_value=file_store,
    fernet=Fernet(os.environ["OAUTH_STORAGE_ENCRYPTION_KEY"]),
)

oauth = OAuth(scopes=["read"], token_storage=encrypted_storage)
client = Client("https://example.com/mcp", auth=oauth)

async with MCPAdapter(client) as adapter:
    tools = await adapter.list_tools()
```

Bu örnekte `FileTreeStore` token'ları diskte bir klasörde saklıyor. İstersek Redis ya da DynamoDB gibi başka depolama seçeneklerini de kullanabiliyoruz. `FernetEncryptionWrapper` ise saklanan token'ları şifreliyor ve bence bu kısım atlanmamalı. **Canlı ortamda token'ları mutlaka şifreli saklamak gerekiyor**, çünkü bir MCP istemcisi zamanla birçok sunucunun token'ını biriktirebiliyor. Bu klasör ele geçirilirse hepsine erişilebilir hâle geliyor. Bir de `OAuth`'u `Client(auth=...)` ile kullandığımızda sunucu adresini ayrıca vermemize gerek yok, transport bu bilgiyi zaten biliyor.

`OAuth` sınıfında en sık kullanacağımız parametreler şunlar:

| Parametre | Ne işe yarar? |
| --- | --- |
| `scopes` | İstenecek OAuth kapsamları (liste veya boşlukla ayrılmış string) |
| `token_storage` | Token'ların saklanacağı `AsyncKeyValue` backend'i; varsayılanı bellek |
| `client_name` | Dinamik kayıtta görünecek istemci adı (varsayılan `"FastMCP Client"`) |
| `client_id` | Önceden kayıtlı istemci kimliği; verilirse dinamik kayıt tamamen atlanır |
| `client_secret` | Önceden kayıtlı gizli istemciler için secret |
| `issuer` | `client_id`'yi kaydeden yetkilendirme sunucusu; secret yalnızca ona gönderilir |
| `client_metadata_url` | URL tabanlı istemci kimliği (CIMD) |
| `callback_port` / `callback_host` | Yerel callback sunucusunun portu ve host'u |
| `callback_timeout` | Tarayıcı dönüşünün bekleneceği süre (varsayılan 300 saniye) |

`client_secret` kullanıyorsak yanına **`issuer`'ı da eklemekte fayda var.** Hangi yetkilendirme sunucusunun kullanılacağını bize MCP sunucusu söylüyor. `issuer` vermezsek kötü niyetli ya da ele geçirilmiş bir sunucu bize kendi yetkilendirme sunucusunun adresini verip secret'ımızı ele geçirebilir. `issuer` verdiğimizde ise istemci, secret'ı göndermeden önce adresin doğru olup olmadığını kontrol ediyor.

FastMCP'de Auth0, WorkOS ve Okta gibi yaygın kimlik sağlayıcıları için hazır sınıflar da var ve hepsinde akış aynı şekilde işliyor.

Burada bir konuya da dikkat çekmek istiyorum. `auth="oauth"` kullandığımızda bir tarayıcı açılıyor ve bilgisayarımızda küçük bir callback sunucusu başlatılıyor. Bu, masaüstü uygulamalarında ve geliştirme yaparken gayet iyi çalışıyor. Ama **ekranı olmayan bir sunucuda çalışan uygulamalarda bu yöntem işe yaramıyor.** Böyle durumlarda aşağıda konuşacağımız kullanıcı bazlı yöntemi ya da makineler arası kimlik doğrulamayı (client credentials) kullanmamız gerekiyor.

## Her sunucu için ayrı kimlik bilgisi

Agent'ımız birden fazla sunucuyla konuşuyorsa her sunucu farklı bir kimlik doğrulama yöntemi isteyebilir. Biri OAuth isterken diğeri basit bir token isteyebilir. Bu durumda [bağlantı yönetimi yazısında](/blog/langchain-mcp-baglanti-yonetimi) gördüğümüz `ClientGroup` ile her sunucuya kendi bağlantısını veriyoruz ve `auth`'u her istemci için ayrı ayrı belirliyoruz:

```python
import os

from fastmcp.client import Client
from fastmcp.client.group import ClientGroup
from langchain.agents import create_agent
from langchain.mcp import MCPAdapter


async def agent_with_per_server_auth(billing_url: str, docs_url: str):
    group = ClientGroup(
        {
            "billing": Client(billing_url, auth="oauth"),
            "docs": Client(docs_url, auth=os.environ["DOCS_TOKEN"]),
        }
    )
    async with MCPAdapter(group) as adapter:
        tools = await adapter.list_tools()  # billing_..., docs_...
        return create_agent("openai:gpt-6.1-sol", tools)
```

Bu örnekte `billing` sunucusuna OAuth ile, `docs` sunucusuna ise bir token ile bağlanıyoruz. Her istemcinin kendi bağlantısı olduğu için kimlik bilgileri birbirine karışmıyor; `billing` için aldığımız token hiçbir zaman `docs` sunucusuna gitmiyor. Tool adları da yine `{sunucu}_{tool}` şeklinde geliyor.

Basit kurulumlarda `MCPConfig` içindeki `auth` alanı da iş görüyor. Ama sunucular farklı protokol dönemlerini de kullanıyor olabileceği için kimlik bilgileri farklılaştıkça `ClientGroup` kullanmak bence daha güvenli bir tercih.

## Her isteği kullanıcı adına çalıştırmak

Uygulamamızı canlıya aldığımızda sormamız gereken en önemli soru şu: agent MCP sunucusuna **kimin adına** bağlanıyor? Herkes için ortak tek bir hesap kullanırsak, her kullanıcı o hesabın görebildiği her şeyi görebilir hâle gelir. Doğru olan, **her isteğin MCP sunucusuna o isteği yapan kullanıcı olarak gitmesi.**

Bunu iki adımda yapıyoruz:

1. **İsteği yapan kullanıcıyı LangSmith Agent Server'da doğrulamak.** Burada yazdığımız bir auth handler gelen isteğe bakıp kullanıcının kim olduğunu buluyor. Her çalışma da bu bilgiyi kendi runtime'ından okuyabiliyor.
2. **O kullanıcı için bir token almak.** Graph factory içinde kullanıcının kim olduğuna bakıp MCP istemcisini o kullanıcıya ait bir token ile oluşturuyoruz. Böylece bağlantı o kullanıcının yetkileriyle kuruluyor.

İlk adım için Agent Server'da bir auth handler tanımlıyoruz. Detaylarını Agent Server yazısında konuşacağız, şimdilik basit hâli şöyle:

```python
# auth.py
from langgraph_sdk import Auth

auth = Auth()


@auth.authenticate
async def authenticate(authorization: str | None) -> Auth.types.MinimalUserDict:
    user_id = await verify_session(authorization)  # kendi doğrulama mantığımız
    return {"identity": user_id}
```

İkinci adım için de [bağlantı yönetimi yazısında](/blog/langchain-mcp-baglanti-yonetimi) gördüğümüz graph factory'yi kullanıcıyı dikkate alacak şekilde değiştiriyoruz:

```python
# agent.py
from fastmcp.client import Client
from fastmcp.client.auth import BearerAuth
from langchain.agents import create_agent
from langchain.mcp import MCPAdapter

CONFIG = {
    "mcpServers": {
        "docs": {"url": "https://example.com/mcp"},
    }
}


async def make_graph(runtime):
    user = runtime.user.identity if runtime.user is not None else "anonymous"
    auth = BearerAuth(token_for(user))  # kullanıcıya özel token
    async with MCPAdapter(Client(CONFIG, auth=auth)) as adapter:
        tools = await adapter.list_tools()
        return create_agent("openai:gpt-6.1-sol", tools)
```

`make_graph` her çalışmada çağrılıyor ve `runtime.user` üzerinden o çalışmayı başlatan kullanıcıyı öğreniyor. Koddaki `token_for(user)` fonksiyonunu kendi sistemimize göre yazmamız gerekiyor. Bu, kullanıcının oturumunu ona özel bir token ile değiştiren bir OAuth gateway'i olabilir ya da her kullanıcı için OAuth akışını yürüten bir `fastmcp.client.auth` sınıfı olabilir. Sonuçta MCP sunucusu her isteği gerçek kullanıcıdan geliyormuş gibi görüyor ve yetki kontrollerini ona göre yapıyor. Böylece agent, kullanıcının erişemediği bir veriye de erişemiyor.

### Cache'i kullanıcılara göre ayırmak

Kullanıcı bazlı çalışırken gözden kaçırması kolay bir risk var, o da [cache](/blog/langchain-mcp-baglanti-yonetimi). Sunucu farklı kullanıcılara farklı tool listeleri gösterebilir; örneğin bazı tool'lar sadece yöneticilere görünüyor olabilir. Ortak bir cache kullanıcıları birbirinden ayırmazsa, bir kullanıcı başka birinin tool listesini görebilir.

Bu yüzden cache'i **doğrulanmış kullanıcı bilgisine göre** bölmemiz gerekiyor:

```python
from fastmcp.client import Client
from fastmcp.client.auth import BearerAuth
from mcp.client.caching import CacheConfig

# SHARED_STORE: tüm replikaların paylaştığı store, ör. Redis üzerinde bir KeyValueResponseCacheStore


async def make_graph(runtime):
    user = runtime.user.identity if runtime.user is not None else "anonymous"
    cache = CacheConfig(store=SHARED_STORE, partition=f"user:{user}", target_id="docs")
    client = Client(CONFIG, auth=BearerAuth(token_for(user)), cache=cache)
    async with MCPAdapter(client) as adapter:
        tools = await adapter.list_tools()
        return create_agent("openai:gpt-6.1-sol", tools)
```

Burada `partition` değerini istekten gelen bir bilgiden ya da sunucu adresinden değil, Agent Server'ın doğruladığı kullanıcı bilgisinden üretiyoruz. Factory her çalışmada yeniden çağrıldığı için her kullanıcı zaten kendi istemcisini alıyor.

## Güvenlik kontrol listesi

Seri boyunca güvenlikle ilgili birçok konuya değindik. Hepsini bir arada görmek için bir tabloda topladım:

| Konu | Öneri |
| --- | --- |
| Sırlar | Token'ları koda gömmemek; ortam değişkeni veya kasa kullanmak |
| Token deposu | OAuth token'larını şifreli (`FernetEncryptionWrapper`) saklamak |
| `client_secret` | Her zaman `issuer` ile birlikte vermek |
| Kapsamlar | `scopes` ile yalnızca gereken yetkileri istemek |
| Kimin adına? | Deployment'ta paylaşılan hesap yerine kullanıcı bazlı token |
| Cache | Paylaşılan cache'i doğrulanmış kimliğe göre bölmek |
| Hedefler | String hedeflerin yalnızca URL olabildiğini hatırlamak ([ilk yazı](/blog/langchain-ile-mcp-kullanimi)) |
| Yıkıcı tool'lar | Annotation'larla human-in-the-loop onayı ([ikinci yazı](/blog/langchain-mcp-tool-yonetimi)) |

## Kapanış

Bu yazıda gördük ki `MCPAdapter` kimlik doğrulama için bize yeni bir yöntem öğretmiyor. Kimlik bilgisini bir `fastmcp.Client`'a veriyoruz, istemciyi de adapter'a veriyoruz. Basit bir token için string, kullanıcının giriş yapması gereken sunucular için `"oauth"`, daha özel ihtiyaçlar için de kendi `httpx.Auth` sınıfımız yetiyor. Birden fazla sunucuyla çalışırken `ClientGroup` sayesinde her sunucunun kimlik bilgisini ayrı tutabiliyoruz. Uygulamayı canlıya aldığımızda ise her isteği o isteği yapan kullanıcı adına çalıştırarak herkesin ortak bir hesabı kullanmasının risklerinden kurtuluyoruz.

Bu yazıyla birlikte LangChain'de MCP serisinin sonuna geldik. Serinin tüm yazıları:

1. [LangChain MCP Kullanımı: MCPAdapter ile Agent'a MCP Bağlamak](/blog/langchain-ile-mcp-kullanimi)
2. [LangChain MCP Tools: Çıktılar, Metadata, Onay ve Elicitation](/blog/langchain-mcp-tool-yonetimi)
3. [LangChain MCP Bağlantıları: MCPConfig, ClientGroup ve Cache](/blog/langchain-mcp-baglanti-yonetimi)
4. **LangChain MCP Kimlik Doğrulama: Bearer Token ve OAuth 2.1** (bu yazı)

Seride yüzeysel olarak değindiğimiz human-in-the-loop, LangGraph interrupt'ları ve Agent Server deployment'ı sıradaki yazıların konusu olacak. Bir sonraki yazıda görüşmek üzere.

## Kaynaklar

Burada anlatılan `langchain.mcp` API'si beta durumunda ve FastMCP'nin kimlik doğrulama ayrıntıları sürümlere göre değişebilir. Kullandığımız sürüme ait ayrıntıları resmi dokümantasyondan doğrulamak iyi bir alışkanlıktır.

- [LangChain – MCP Authentication](https://docs.langchain.com/oss/python/langchain/mcp/auth) – bearer, OAuth, sunucu ve kullanıcı bazlı auth
- [FastMCP – OAuth Authentication](https://gofastmcp.com/clients/auth/oauth) – OAuth akışı, `OAuth` parametreleri ve token saklama
- [FastMCP – Bearer Token Authentication](https://gofastmcp.com/clients/auth/bearer) – `BearerAuth` ve özel header'lar
- [MCP Authorization Specification](https://modelcontextprotocol.io/specification/draft/basic/authorization) – protokolün yetkilendirme modeli
- [LangSmith – Custom Authentication](https://docs.langchain.com/langsmith/auth) – Agent Server'da kullanıcı doğrulama
