---
title: "LangChain MCP Tools: Çıktılar, Metadata, Onay ve Elicitation"
description: "LangChain'de MCP tool çıktıları, hatalar, annotation tabanlı insan onayı ve elicitation nasıl çalışır? Sorularına cevap arıyoruz."
date: 2026-12-01
topic: ai
tags: [langchain, mcp, agents, tools, human-in-the-loop, python]
draft: false
---

Bir MCP sunucusuna bağlanıp tool'ları agent'a vermek işin sadece başlangıcı. Asıl merak ettiğim sorular tool çalıştıktan sonra başlıyor. Sunucu bir ekran görüntüsü döndürdüğünde model bunu nasıl görüyor? Yapılandırılmış bir JSON döndüğünde bu veri nereye gidiyor? Sunucu hata verirse agent çöküyor mu? Peki veri silen bir tool'u çalışmadan önce kim onaylıyor? **Bu yazıda tüm bu soruların cevabını arıyoruz ve göreceğiz ki `MCPAdapter` aslında iki iş yapıyor: MCP'den gelen sonuçları LangChain'in `ToolMessage` yapısına çeviriyor ve sunucunun tool hakkında verdiği bilgileri bize metadata olarak taşıyor.**

[Serinin ilk yazısında](/blog/langchain-ile-mcp-kullanimi) `MCPAdapter`'ı, transport'ları ve ilk agent'ımızı konuşmuştuk. Bu yazıda tool'ların biraz daha içine giriyoruz. Çıktıların nasıl işlendiğine, metadata'ya, MCP annotation'larıyla insan onayı istemeye ve sunucunun tool çalışırken kullanıcıya soru sorduğu **elicitation** mekanizmasına bakacağız.

> **Bu yazının kapsamı:** Human-in-the-loop (HITL) middleware'ine ve LangGraph'taki `interrupt` mekanizmasına sadece MCP ile ilgili kısımlarıyla değineceğiz. Bu iki konuyu ilerleyen yazılarda ayrı ayrı ve detaylıca ele alacağız. Şimdilik bir agent'ı nasıl durdurup kaldığı yerden devam ettirdiğimizi görmemiz yeterli.

## MCP tool'unu agent'ta kullanmak

Önce kısa bir hatırlatma yapalım. `list_tools()` ile tool'ları alıyor ve `create_agent`'a veriyoruz. Agent bu tool'ları kendi yazdığımız tool'lardan ayırt etmiyor. Model bir tool seçiyor, LangChain onu çağırıyor ve sonuç `ToolMessage` olarak modele geri dönüyor.

```python
from langchain.agents import create_agent
from langchain.mcp import MCPAdapter


async def run_agent(server) -> dict:
    async with MCPAdapter(server) as adapter:
        tools = await adapter.list_tools()
        agent = create_agent("openai:gpt-6.1-sol", tools)
        return await agent.ainvoke(
            {"messages": [{"role": "user", "content": "Oslo için hava tahmini nedir?"}]}
        )
```

Bu yazıdaki örneklerde `server` parametresi yerine ilk yazıda gördüğümüz hedeflerden herhangi birini verebiliriz: bir URL, bir `Path`, bellek içi bir `FastMCP` sunucusu ya da hazır bir istemci.

## Tool çıktıları: content, artifact ve status

Bir MCP tool'u çalıştığında sunucu bize bir `CallToolResult` döndürüyor. Bu sonucun içinde bizim için önemli üç alan var ve adapter her birini `ToolMessage`'ın farklı bir yerine koyuyor:

| MCP sonucu | `ToolMessage` karşılığı | Kim kullanır? |
| --- | --- | --- |
| `content` (text, image, resource...) | `content` / `content_blocks` | Model |
| `structuredContent` (JSON) | `artifact["structured_content"]` | Uygulama |
| `isError` | `status="error"` | Model ve uygulama |

Bu ayrım, adapter'ın her tool'u `response_format="content_and_artifact"` ayarıyla oluşturmasından geliyor. Böylece modelin görmesi gereken bilgiyle uygulamamızın ihtiyaç duyduğu ham veri birbirine karışmıyor.

### Çok modlu içerik

Adapter, modelin göreceği MCP içeriğini LangChain'in standart [content block'larına](https://docs.langchain.com/oss/python/langchain/messages#standard-content-blocks) çeviriyor. Mesela ekran görüntüsü döndüren bir tool'un sonucu modele bir `image` bloğu olarak ulaşıyor.

Bunu denemek için önce sunucu tarafında görsel döndüren basit bir tool yazalım:

```python
# screenshot_server.py
from fastmcp import FastMCP
from fastmcp.utilities.types import Image

mcp = FastMCP("ScreenshotServer")


@mcp.tool
def take_screenshot() -> Image:
    """Take a screenshot of the current screen."""
    return Image(path="screen.png")
```

İstemci tarafında ise `ToolMessage.content_blocks` üzerinden bloklara tek tek ulaşabiliyoruz:

```python
from langchain.agents import create_agent
from langchain.mcp import MCPAdapter
from langchain.messages import ToolMessage


async def access_multimodal_tool_content(server) -> dict:
    async with MCPAdapter(server) as adapter:
        tools = await adapter.list_tools()
        agent = create_agent("openai:gpt-6.1-sol", tools)
        result = await agent.ainvoke(
            {"messages": [{"role": "user", "content": "Ekran görüntüsü al."}]}
        )

    for message in result["messages"]:
        if not isinstance(message, ToolMessage):
            continue
        for block in message.content_blocks:
            if block["type"] == "text":
                print(f"Metin: {block['text']}")
            elif block["type"] == "image":
                print(f"Görsel mime tipi: {block.get('mime_type')}")
                print(f"Görsel base64: {block.get('base64', '')[:20]}...")

    return result
```

`content_blocks` bize sağlayıcıdan bağımsız, standart bir blok listesi veriyor. Bu sayede `text`, `image` ve `file` tiplerini aynı döngüde ele alabiliyoruz. Görsel bloklarında `base64` ve `mime_type` alanları geliyor; bunları bir arayüzde göstermek ya da bir yere kaydetmek için kullanabiliriz. Yalnız şunu unutmamak lazım: modelin görseli gerçekten "görebilmesi" için görsel desteği olan (vision) bir model kullanmamız gerekiyor. Aksi hâlde sağlayıcı bu bloğu kabul etmeyebilir.

Adapter'ın kaynak koduna baktığımızda MCP içerik tiplerinin şöyle dönüştürüldüğünü görüyoruz:

| MCP içerik tipi | LangChain bloğu |
| --- | --- |
| `TextContent` | `text` |
| `ImageContent` | `image` (`base64` + `mime_type`) |
| `ResourceLink` | `image` (mime `image/*` ise) veya `file` (`url` ile) |
| `EmbeddedResource` (metin) | `text` |
| `EmbeddedResource` (blob) | `image` (mime `image/*` ise) veya `file` (`base64` ile) |
| `AudioContent` | **Desteklenmiyor**; `NotImplementedError` |

Tablodaki son satıra dikkat edelim. Ses döndüren bir sunucuyla çalışıyorsak bu dönüşüm hata veriyor. Üstelik bu hata modele iletilmiyor, doğrudan bize fırlatılıyor ve agent'ın çalışması duruyor.

### Yapılandırılmış içerik

Bir tool yapılandırılmış veri döndürdüğünde adapter bu veriyi modelin okuyacağı metnin içine koymuyor, onun yerine `ToolMessage`'a **artifact** olarak ekliyor. FastMCP'de yapılandırılmış çıktı üretmek için tool'un dönüş tipini `dict`, dataclass ya da Pydantic modeli olarak belirtmemiz yeterli:

```python
# crm_server.py
from pydantic import BaseModel
from fastmcp import FastMCP

mcp = FastMCP("CRM")


class User(BaseModel):
    id: int
    name: str
    plan: str


@mcp.tool
def get_user(user_id: int) -> User:
    """Look up a user by id."""
    return User(id=user_id, name="Ada", plan="pro")
```

İstemci tarafında artifact'a şöyle ulaşıyoruz:

```python
from langchain.agents import create_agent
from langchain.mcp import MCPAdapter
from langchain.messages import ToolMessage


async def run_agent_structured(server) -> dict:
    async with MCPAdapter(server) as adapter:
        tools = await adapter.list_tools()
        agent = create_agent("openai:gpt-6.1-sol", tools)
        result = await agent.ainvoke(
            {"messages": [{"role": "user", "content": "42 numaralı kullanıcıyı bul."}]}
        )

    for message in result["messages"]:
        if isinstance(message, ToolMessage) and message.artifact is not None:
            structured = message.artifact["structured_content"]
            print(f"Yapılandırılmış içerik: {structured}")

    return result
```

Artifact aslında bir `MCPToolArtifact` (`TypedDict`) ve şimdilik içinde tek bir alan var: `structured_content`. Bu alan, sunucunun döndürdüğü `structuredContent` değerini taşıyor. Tool yapılandırılmış bir içerik döndürmezse `artifact` `None` oluyor. Yani artifact `None` değilse içinde mutlaka `structured_content` olduğundan emin olabiliriz.

Bu ayrım pratikte çok işe yarıyor. Modele kısa bir özet gidiyor, bizim arayüzümüz ise JSON'un tamamını alıp bir tablo ya da kart olarak gösterebiliyor. [Tool tanımlama yazısında](/blog/langchain-ile-tool-tanimlama) gördüğümüz `content_and_artifact` fikrinin MCP tarafındaki karşılığı da tam olarak bu.

### Hatalar

MCP'de her tool sonucunun bir `isError` bayrağı var. Sunucu `isError=True` döndürdüğünde adapter bunu `status="error"` olan bir `ToolMessage`'a çeviriyor ve sunucunun hata mesajını da içine koyuyor. Böylece model hatayı okuyup bir sonraki adımda kendini düzeltebiliyor.

FastMCP'de bir tool'dan hata döndürmenin en kolay yolu `ToolError` fırlatmak:

```python
# calc_server.py
from fastmcp import FastMCP
from fastmcp.exceptions import ToolError

mcp = FastMCP("Calc")


@mcp.tool
def divide(a: float, b: float) -> float:
    """Divide a by b."""
    if b == 0:
        raise ToolError("Division by zero is not allowed. Ask for a non-zero divisor.")
    return a / b
```

İstemci tarafında hatalı tool mesajlarını `status` alanına bakarak ayırt edebiliyoruz:

```python
async def divide_by_zero(server) -> dict:
    async with MCPAdapter(server) as adapter:
        tools = await adapter.list_tools()
        agent = create_agent("openai:gpt-6.1-sol", tools)
        result = await agent.ainvoke(
            {"messages": [{"role": "user", "content": "divide tool'u ile 10'u 0'a böl."}]}
        )

    for message in result["messages"]:
        if isinstance(message, ToolMessage) and message.status == "error":
            print(f"Tool bildirdi: {message.text}")

    return result
```

Burada her hatanın aynı şekilde ele alınmadığını bilmek önemli:

| Hata türü | Örnek | Davranış |
| --- | --- | --- |
| **Sunucunun bildirdiği hata** (`isError=True`) | Geçersiz argüman, iş kuralı ihlali | `ToolMessage(status="error")` olarak modele döner; agent devam eder |
| **Transport / oturum hatası** | Sunucu kapalı, bağlantı koptu | Exception fırlatılır; agent çalışması durur |
| **Dönüştürülemeyen içerik** | Ses içeriği | Exception fırlatılır |

Bunun sebebini düşününce mantıklı geliyor. Model "bu argüman geçersiz" gibi bir hatayı okuyup farklı bir argümanla tekrar deneyebilir. Ama "sunucuya ulaşılamıyor" bilgisiyle yapabileceği hiçbir şey yok. **Eski `langchain-mcp-adapters` paketindeki `handle_tool_errors` ayarının kaldırılmasının sebebi de bu; artık davranış sabit.** Bağlantı hatalarını yakalayıp kullanıcıya anlamlı bir mesaj göstermek istiyorsak bunu agent çağrısının etrafında ya da bir `wrap_tool_call` middleware'inde yapmamız gerekiyor.

Küçük bir detay daha var. Sunucu içeriği boş bir hata döndürürse adapter onun yerine açıklayıcı bir metin koyuyor, çünkü bazı model sağlayıcıları boş bir `ToolMessage`'ı kabul etmiyor.

## Tool metadata'sı

Adapter'ın ürettiği her tool, nereden geldiğine dair bilgileri `metadata` alanında, `mcp` anahtarının altında taşıyabiliyor:

```python
tool.metadata
# {
#     "mcp": {
#         "tool": {
#             "annotations": {
#                 "destructive_hint": True,
#                 "read_only_hint": False,
#             },
#             "_meta": {"origin": "crm"},
#         },
#         "server": {
#             "name": "crm",
#             "version": "2.1.0",
#         },
#     },
# }
```

| Alan | Kaynağı | İçeriği |
| --- | --- | --- |
| `mcp.tool.annotations` | Sunucudaki `annotations` | MCP davranış ipuçları, Python'a uygun `snake_case` adlarla |
| `mcp.tool._meta` | Sunucudaki `meta` | Sunucunun verdiği opak metadata; alan adı protokoldeki gibi korunuyor |
| `mcp.server` | Bağlantının sunucu bilgisi | Tool'u yayınlayan sunucunun adı ve sürümü |

Bu metadata'yı sunucu tarafında şöyle oluşturuyoruz:

```python
from fastmcp import FastMCP

mcp = FastMCP("crm", version="2.1.0")


@mcp.tool(
    annotations={"destructiveHint": True, "readOnlyHint": False},
    meta={"origin": "crm"},
)
def delete_customer(customer_id: int) -> str:
    """Permanently delete a customer record."""
    return f"Customer {customer_id} deleted"
```

MCP'nin tanımladığı annotation'lar şunlar. Sunucuda `camelCase` yazılan adlar LangChain tarafına `snake_case` olarak geliyor:

| Annotation (sunucu) | Metadata anahtarı (LangChain) | Anlamı |
| --- | --- | --- |
| `readOnlyHint` | `read_only_hint` | Tool ortamı değiştirmiyor |
| `destructiveHint` | `destructive_hint` | Tool yıkıcı değişiklik yapabilir |
| `idempotentHint` | `idempotent_hint` | Aynı argümanlarla tekrar çağırmanın ek etkisi yok |
| `openWorldHint` | `open_world_hint` | Tool dış dünyadaki varlıklarla etkileşime giriyor |
| `title` | `title` | İnsan okuyacağı başlık |

Burada dikkat etmemiz gereken bir nokta var: **bu alanların hiçbiri zorunlu değil.** Bir sunucu annotation, `_meta` ya da sunucu bilgisini gönderebilir, bunlardan sadece birkaçını gönderebilir veya hiçbirini göndermeyebilir. Bu yüzden metadata'yı okurken her adımda `.get()` ile varsayılan bir değer vermek iyi olur. Böylece eksik bir alan yüzünden kodumuz hata vermez:

```python
from langchain.tools import BaseTool


def is_destructive(tool: BaseTool) -> bool:
    """Read the MCP destructive hint off the adapter's tool metadata."""
    annotations = (
        (tool.metadata or {}).get("mcp", {}).get("tool", {}).get("annotations", {})
    )
    return annotations.get("destructive_hint", False)
```

Bir konuda da uyarmak istiyorum. Annotation'lar adı üzerinde birer **ipucu**. Bu bilgileri sunucu kendisi veriyor. Güvenmediğimiz bir sunucu bir tool için "ben sadece okuma yapıyorum" dese bile bu tek başına bir güvenlik garantisi sayılmaz. Annotation'lara bakarak kurallar yazmak mantıklı ama güvenmediğimiz sunucular için tool adlarına ya da argümanlara bakan ek kontroller eklemekte fayda var.

### Tool çağrılarını araya girerek izlemek

Eski paketteki `tool_interceptors` artık yok. Onun yerine LangChain'in `@wrap_tool_call` middleware'ini kullanıyoruz. Bu middleware sadece MCP tool'larını değil, agent'ın çalıştırdığı bütün tool'ları sarıyor. Ama metadata sayesinde hangisinin MCP tool'u olduğunu anlayabiliyoruz:

```python
from collections.abc import Awaitable, Callable

from langchain.agents import create_agent
from langchain.agents.middleware import wrap_tool_call
from langchain.mcp import MCPAdapter
from langchain.messages import ToolMessage
from langchain.tools.tool_node import ToolCallRequest


@wrap_tool_call
async def log_mcp_calls(
    request: ToolCallRequest,
    handler: Callable[[ToolCallRequest], Awaitable[ToolMessage]],
) -> ToolMessage:
    mcp_info = (request.tool.metadata or {}).get("mcp", {})
    server = mcp_info.get("server", {}).get("name", "yerel")
    print(f"[{server}] çağrılıyor: {request.tool_call['name']}")
    result = await handler(request)
    print(f"[{server}] bitti: {request.tool_call['name']} ({result.status})")
    return result


async def agent_with_interception(target):
    async with MCPAdapter(target) as adapter:
        tools = await adapter.list_tools()
        return create_agent("openai:gpt-6.1-sol", tools, middleware=[log_mcp_calls])
```

`request.tool_call` içinde modelin ürettiği çağrı (`name`, `args`, `id`) var; istersek argümanları burada değiştirebiliyoruz da. `request.tool` ise çağrılan `BaseTool` nesnesi, MCP bilgilerine de `metadata["mcp"]` üzerinden ulaşıyoruz. `handler(request)` asıl tool'u çalıştıran kısım. MCP tool'ları asenkron olduğu için middleware'i de `async def` olarak yazdık ve `handler`'ı `await` ile çağırdık.

Middleware'i ve `wrap_tool_call`'ı [tool tanımlama yazısının](/blog/langchain-ile-tool-tanimlama) hata yönetimi bölümünde daha detaylı konuşmuştuk.

## Human-in-the-loop: annotation'larla onay kapısı

Metadata'yı okuyabilmemizin bence en güzel faydası burada ortaya çıkıyor. Hangi tool'un onay gerektirdiğine karar vermek için tool adlarını tek tek koda yazmamız gerekmiyor. Bunun yerine **sunucunun tool hakkında söylediklerine** bakabiliyoruz. Yani tool'u MCP annotation'ı sınıflandırıyor, onay kuralını ise LangChain'in human-in-the-loop middleware'i uyguluyor.

Human-in-the-loop'u ayrı bir yazıda detaylıca inceleyeceğiz. Şimdilik şu kadarını bilmemiz yeterli: `HumanInTheLoopMiddleware`, belirli tool çağrılarından önce agent'ı bir **interrupt** ile durduruyor, o anki durumu bir **checkpointer** ile saklıyor ve bir insandan karar gelince kaldığı yerden devam ediyor.

```python
from langchain.agents import create_agent
from langchain.agents.middleware import HumanInTheLoopMiddleware
from langchain.agents.middleware.human_in_the_loop import InterruptOnConfig
from langchain.mcp import MCPAdapter
from langchain.tools import BaseTool
from langchain.tools.tool_node import ToolCallRequest
from langgraph.checkpoint.memory import InMemorySaver


def is_destructive(tool: BaseTool) -> bool:
    annotations = (
        (tool.metadata or {}).get("mcp", {}).get("tool", {}).get("annotations", {})
    )
    return annotations.get("destructive_hint", False)


async def gate_destructive_tools(server):
    async with MCPAdapter(server) as adapter:
        tools = await adapter.list_tools()

    # Metadata'yı keşif sırasında bir kez okuyoruz
    destructive = {tool.name for tool in tools if is_destructive(tool)}

    def needs_approval(request: ToolCallRequest) -> bool:
        return request.tool_call["name"] in destructive

    gate = InterruptOnConfig(
        allowed_decisions=["approve", "reject"],
        when=needs_approval,
    )
    interrupt_on: dict[str, bool | InterruptOnConfig] = {
        tool.name: gate for tool in tools
    }
    return create_agent(
        "openai:gpt-6.1-sol",
        tools,
        middleware=[HumanInTheLoopMiddleware(interrupt_on=interrupt_on)],
        checkpointer=InMemorySaver(),
    )
```

Kodu parça parça açalım. `interrupt_on`, tool adlarını onay ayarlarıyla eşleştiren bir sözlük. Buradaki değer `True` (varsayılan ayarlarla durdur), `False` (onay isteme) ya da bir `InterruptOnConfig` olabiliyor. Biz `InterruptOnConfig` kullandık ve `allowed_decisions` ile insanın verebileceği kararları sadece `approve` ve `reject` ile sınırladık. Yani onaylayan kişi argümanları düzenleyemiyor.

İşin asıl güzel kısmı `when` parametresi. Bu parametreye verdiğimiz fonksiyon bekleyen her tool çağrısını (`ToolCallRequest`) alıyor ve onay gerekip gerekmediğine karar veriyor. Biz aynı `gate` nesnesini bütün tool'lara verdik ve kararı bu fonksiyona bıraktık. Böylece sunucu yarın veri silen yeni bir tool eklese bile bizim kodumuzu değiştirmemize gerek kalmıyor.

Son olarak `checkpointer`'ı unutmamak lazım. Agent durduğunda o anki durumu saklayan şey bu. **Onay akışları checkpointer olmadan çalışmıyor.** Örnekte `InMemorySaver` kullandık ama canlı ortamda kalıcı bir checkpointer tercih etmemiz gerekiyor.

`InterruptOnConfig` ile izin verebileceğimiz kararlar şunlar:

| Karar | Etkisi |
| --- | --- |
| `approve` | Tool, modelin önerdiği argümanlarla çalışır |
| `edit` | Argümanlar çalıştırmadan önce değiştirilir |
| `reject` | Tool çalışmaz; modele reddedildiği bildirilir |
| `respond` | Tool çalışmaz; insanın cevabı tool sonucu gibi döner ("ask user" tool'ları için) |

Agent onay gerektiren bir tool'u çağırmak istediğinde çalışma duruyor. Kararı aynı `thread_id` ile gönderdiğimizde agent kaldığı yerden devam ediyor:

```python
from langgraph.types import Command

config = {"configurable": {"thread_id": "crm-1"}}

paused = await agent.ainvoke(
    {"messages": [{"role": "user", "content": "42 numaralı müşteriyi sil."}]},
    config,
)
print(paused["__interrupt__"])  # onay bekleyen çağrılar

resumed = await agent.ainvoke(
    Command(resume={"decisions": [{"type": "approve"}]}),
    config,
)
```

### Argümanlara göre koşullu onay

`when` fonksiyonu sadece tool'un adına değil, argümanlarına da bakabiliyor. Böylece bir tool güvenli girdilerle serbestçe çalışırken sadece riskli bir girdi geldiğinde onay istenebiliyor. Örneğin `delete_file` tool'u korumalı bir klasörü silmeye çalıştığında durmak istediğimizi düşünelim:

```python
PROTECTED = ("/etc/", "/var/lib/", "/home/")


def needs_approval(request: ToolCallRequest) -> bool:
    name = request.tool_call["name"]
    if name not in destructive:
        return False
    if name == "delete_file":
        path = request.tool_call["args"].get("path", "")
        return path.startswith(PROTECTED)
    return True
```

Burada iki kontrolü birleştirdik. Tool hem veri silen bir tool olarak işaretlenmişse hem de girdisi riskliyse onay istiyoruz. Bir noktaya dikkat etmek gerekiyor: **agent devam ettirildiğinde bu fonksiyon tekrar çalışıyor, bu yüzden aynı çağrı için her seferinde aynı sonucu döndürmesi gerekiyor.** Aksi hâlde verdiğimiz karar yok sayılabiliyor. Bu detayları human-in-the-loop yazısında daha ayrıntılı konuşacağız.

## Tool çalışırken sunucunun istekleri: elicitation

Çoğu tool işini istemciden hiçbir şey istemeden bitiriyor. Ama bazen sunucunun işin ortasında kullanıcıya bir şey sorması gerekiyor. "Rezervasyonu hangi tarihe yapalım?" ya da "Bu işlemi onaylıyor musunuz?" gibi. MCP'de buna **elicitation** deniyor.

`MCPAdapter` bu soruları bize bir LangGraph `interrupt`'ı olarak iletiyor. Akışı şöyle düşünebiliriz:

```text
Agent ──tools/call──► MCP Server
                         │ "tarih lazım" (InputRequiredResult)
                         ▼
          MCPAdapter interrupt() ile çalışmayı durdurur
                         │
         Uygulama soruyu kullanıcıya gösterir
                         │
     Command(resume={"responses": {...}}) ile devam
                         │
Agent ──tools/call (cevaplarla)──► MCP Server ──► Sonuç
```

Bu yaklaşımı sevmemin sebebi şu: agent'ın yaptığı işi zaten takip eden kişi, sunucunun sorusunu da aynı yerden cevaplıyor. Yani bir önceki bölümde gördüğümüz onay akışı ile elicitation aynı "durdur, sor, devam et" mantığıyla çalışıyor.

### Sunucu tarafı: guard pattern

MCP'nin yeni sürümünde (2026-07-28) sunucu, tool çalışırken istemciye ayrı bir istek gönderip cevabını bekleyemiyor. Çünkü protokol artık oturumsuz çalışıyor ve sunucunun istemciye geri dönebileceği açık bir kanal yok. Bunun yerine tool, neye ihtiyacı olduğunu bir `InputRequiredResult` olarak **geri döndürüyor**. İstemci cevabı ekleyip tool'u tekrar çağırıyor. Tool baştan çalışıyor, cevabı görüyor ve ya bir sonraki soruyu soruyor ya da sonucu döndürüyor. FastMCP bu yönteme **guard pattern** diyor:

```python
# booking_server.py
from fastmcp import FastMCP, Context
from mcp.types import InputRequiredResult, ElicitRequest, ElicitRequestFormParams

mcp = FastMCP("Booking")


def ask_date() -> InputRequiredResult:
    params = ElicitRequestFormParams(
        message="Hangi tarih için rezervasyon yapalım?",
        requested_schema={
            "type": "object",
            "properties": {"date": {"type": "string"}},
            "required": ["date"],
        },
    )
    return InputRequiredResult(
        result_type="input_required",
        input_requests={"date": ElicitRequest(method="elicitation/create", params=params)},
    )


@mcp.tool
async def book_table(party_size: int, ctx: Context) -> str | InputRequiredResult:
    """Book a restaurant table."""
    responses = ctx.input_responses
    if responses is None:
        return ask_date()

    answer = responses["date"]
    if answer.action != "accept":
        return "Rezervasyon iptal edildi."
    return f"{party_size} kişilik masa {answer.content['date']} için ayrıldı."
```

Tool ilk çağrıldığında `ctx.input_responses` `None` geliyor, çünkü henüz hiçbir şey sormadık. Bu durumda tarihi soruyoruz. Sonraki çağrıda ise istemcinin cevabı, istekte verdiğimiz anahtarla (`"date"`) birlikte geliyor. `requested_schema` beklediğimiz cevabın JSON şeması. MCP burada sadece string, sayı, boolean ve enum gibi **basit alanlardan** oluşan düz nesnelere izin veriyor. Bir de `content`'i okumadan önce `action` alanını kontrol etmek gerekiyor, çünkü kullanıcı reddettiyse ya da iptal ettiyse `content` hiç gelmiyor.

Eski protokolde aynı iş `await ctx.elicit(...)` ile yapılıyordu. FastMCP'nin dokümantasyonu iki yöntemi de detaylıca anlatıyor. LangChain tarafı ise yeni yöntem olan guard pattern ile çalışıyor.

### İstemci tarafı: interrupt'ı cevaplamak

LangChain tarafında elicitation **varsayılan olarak açık** geliyor, bizim ayrıca bir şey açmamız gerekmiyor. Tek ihtiyacımız, duran çalışmanın bekleyebileceği bir yer. Yani bir checkpointer ve her çağrıda aynı `thread_id`:

```python
from typing import Any

from langchain.agents import create_agent
from langchain.mcp import MCPAdapter
from langgraph.checkpoint.memory import InMemorySaver
from langgraph.types import Command


async def book_with_elicitation(server) -> dict:
    async with MCPAdapter(server) as adapter:
        tools = await adapter.list_tools()

        agent = create_agent("openai:gpt-6.1-sol", tools, checkpointer=InMemorySaver())
        config: Any = {"configurable": {"thread_id": "booking-1"}}

        paused = await agent.ainvoke(
            {"messages": [{"role": "user", "content": "4 kişilik masa ayırt."}]},
            config,
        )
        [interrupt] = paused["__interrupt__"]
        [question] = interrupt.value["requests"]
        print(question["message"])  # "Hangi tarih için rezervasyon yapalım?"

        # Gerçek uygulamada bu cevap kullanıcıdan gelir
        answer = {"action": "accept", "content": {"date": "2026-12-14"}}
        return await agent.ainvoke(
            Command(resume={"responses": {question["key"]: answer}}),
            config,
        )
```

`interrupt.value` ile aldığımız nesne bir `MCPElicitationInterrupt`. `langchain.mcp.elicitation` modülündeki tiplere baktığımızda içinde şu alanların olduğunu görüyoruz:

| Alan | Açıklama |
| --- | --- |
| `type` | Her zaman `"mcp_elicitation"`; interrupt'ın elicitation olduğunu ayırt etmek için |
| `tool_name` | Cevap bekleyen MCP tool'unun adı |
| `requests` | Bu turdaki tüm sorular, sorulması gereken sırayla |

`requests` içindeki her soru iki moddan birinde geliyor:

| Mod | Alanlar | Ne bekleniyor? |
| --- | --- | --- |
| `form` | `key`, `message`, `mode`, `requested_schema` | Şemaya uyan bir `content` ile cevap |
| `url` | `key`, `message`, `mode`, `url` | Kullanıcının bir adresi ziyaret etmesi; `content` olmadan onay |

Cevapları `Command(resume={"responses": {key: answer}})` ile gönderiyoruz. Buradaki `key`, **sunucunun soruyla birlikte gönderdiği anahtar**. Bu sayede agent beklerken bizim ayrıca bir şey saklamamıza gerek kalmıyor. Her cevapta şu üç aksiyondan biri bulunuyor:

| Aksiyon | Anlamı |
| --- | --- |
| `accept` | Form için şemaya uyan `content` gönderilir; URL modunda `content` olmadan tamamlandı bilgisi verilir |
| `decline` | Kullanıcı istenen bilgiyi vermeyi reddeder; tool çağrısı devam eder |
| `cancel` | Kullanıcı etkileşimi iptal eder; yalnızca soruyu değil tool çağrısını da bırakır |

Adapter cevabı sunucuya iletiyor, tool çağrısının nasıl biteceğine de sunucu karar veriyor. Adapter cevapları göndermeden önce kontrol de ediyor. Bir soruya cevap verilmemişse ya da `action` bu üçünden biri değilse `ValueError` fırlatıyor.

### Elicitation'da dikkat edilmesi gerekenler

Bence bu bölümün en önemli noktası şu: **agent'ı devam ettirdiğimizde tool baştan çalışıyor.** Sunucu soruyu herhangi bir iş yapmadan önce soruyorsa sorun yok. Ama önce bir iş yapıp sonra soru soruyorsa, o iş her turda tekrar ediliyor. Bu yüzden sorudan önce yapılan işlerin **tekrar çalıştırılmaya uygun (idempotent)** olması gerekiyor. Örneğin önce ödemeyi alıp sonra tarihi sormak, kullanıcıdan iki kere ödeme almak anlamına gelebilir.

Bilmemiz gereken diğer sınırlamaları bir tabloda topladım:

| Durum | Davranış |
| --- | --- |
| Hazır bir istemcinin kendi `elicitation_handler`'ı varsa | Adapter onu ezmiyor; o handler cevaplamaya devam ediyor |
| Sunucu sampling veya roots isterse | `NotImplementedError`; modern protokolde bunlar için geri kanal yok |
| Sunucu soru içermeyen bir "devam" turu döndürürse | `NotImplementedError`; uzun süren arka plan işleri bu yolla desteklenmiyor |
| Eski protokolde sunucu elicitation'ı push ederse | Interrupt ile cevaplanamıyor; kendi handler'ı olan bir istemci gerekiyor |

Tablonun son satırındaki durum için kendi handler'ımızı yazdığımız bir `fastmcp.Client` oluşturup adapter'a vermemiz yeterli. Adapter böyle bir istemciye dokunmuyor:

```python
from fastmcp import Client
from fastmcp.client.elicitation import ElicitResult


async def handler(message, response_type, params, ctx):
    # Örneğin bir CLI'da kullanıcıya sormak
    value = input(f"{message} ")
    return ElicitResult(action="accept", content=response_type(date=value))


client = Client("https://example.com/mcp", elicitation_handler=handler)
async with MCPAdapter(client) as adapter:
    tools = await adapter.list_tools()
```

Hangisini seçeceğimiz uygulamamıza bağlı. Agent'ı bir web arayüzünün ya da LangSmith Agent Server'ın arkasında çalıştırıyorsak interrupt yöntemi daha uygun, çünkü sunucunun sorusu kullanıcıya diğer onay istekleriyle aynı yerden ulaşıyor. Basit bir komut satırı uygulamasında ise kendi handler'ımızı yazmak daha pratik olabilir.

## Kapanış

Bu yazıda MCP tool'larının sonuçlarının LangChain tarafında nasıl karşılandığını gördük. Modelin okuyacağı içerik `content_blocks`'a, uygulamamızın kullanacağı yapılandırılmış veri `artifact`'a gidiyor. Sunucunun bildirdiği hatalar ise `status="error"` olarak modele dönüyor ve model kendini düzeltebiliyor. Sunucunun tool hakkında verdiği bilgilere `metadata["mcp"]` üzerinden ulaşabildiğimiz için, tool adlarını tek tek yazmadan insan onayı gibi kurallar kurabiliyoruz. Elicitation da aynı interrupt mantığını kullanarak sunucunun kullanıcıya soru sormasını sağlıyor.

Bir sonraki yazıda bağlantı tarafına geçiyoruz. Adapter'ın bağlantıyı ne zaman açıp kapattığını, birden fazla sunucuyu `MCPConfig` ve `ClientGroup` ile nasıl bir araya getirdiğimizi, çok sayıda isteğe cevap veren bir uygulamada neler yapabileceğimizi, cache'i ve protokol dönemlerini konuşacağız. Bir sonraki yazıda görüşmek üzere.

## Kaynaklar

Burada anlatılan `langchain.mcp` API'si beta durumunda ve sürümlere göre değişebilir. Kullandığımız sürüme ait ayrıntıları resmi dokümantasyondan doğrulamak iyi bir alışkanlıktır.

- [LangChain – MCP Tools](https://docs.langchain.com/oss/python/langchain/mcp/tools) – çıktılar, metadata, HITL ve elicitation
- [LangChain – Human-in-the-loop](https://docs.langchain.com/oss/python/langchain/human-in-the-loop) – `HumanInTheLoopMiddleware` ve `InterruptOnConfig`
- [langchain.mcp.elicitation Reference](https://reference.langchain.com/python/langchain/mcp/elicitation) – interrupt payload ve cevap tipleri
- [FastMCP – User Elicitation](https://gofastmcp.com/servers/elicitation) – sunucu tarafında `ctx.elicit()` ve guard pattern
- [MCP Specification – Tools](https://modelcontextprotocol.io/specification/draft/server/tools) – tool annotation'ları ve sonuç yapısı
