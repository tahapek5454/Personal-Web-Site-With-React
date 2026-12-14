---
title: "Gemini 4 Carbon, Neon, Hydrogen: Görüntü, Video ve Ses Analizi"
description: "Gemini 4 Carbon, Neon ve Hydrogen arasındaki fark ne, video ve ses analizini nasıl yapıyorlar, Antigravity'de nasıl kullanılıyorlar? Sorularına cevap arıyoruz."
date: 2026-12-15
topic: ai
tags: [gemini, gemini-4, multimodal, video-analizi, ses-analizi, antigravity]
draft: false
---

Gemini 4 ile birlikte Google'ın model isimleri de değişti. Artık Pro ya da Flash yok, onların yerine Carbon, Neon ve Hydrogen var. Carbon ailenin en güçlü modeli, Hydrogen en hızlısı, Neon da ikisinin arasında duruyor. Bu yazıda beni en çok ilgilendiren kısım ise **bu modellerin görüntüyü, videoyu ve sesi nasıl analiz ettiği.** Üçü de bunların hepsini aynı istekte alabiliyor, uzun bir videoda da her kareye bakmak yerine işine yarayan bölümleri seçip inceleyebiliyor.

Önceki yazıda [GPT-6.3 Astra'nın video ve ses analizini](/blog/gpt-6-3-astra-video-ses-analizi) konuşmuştuk. Bu yazıda ise Gemini 4 ailesini tanıyoruz. Görüntü, video ve ses tarafını inceledikten sonra modelleri Antigravity'de nasıl kullanabileceğimize bakacağız. En sonda da iki büyük duyuruyu yan yana koyup yapay zekanın nereye evrildiğini konuşacağız.

## Bir bakışta Gemini 4 ailesi

| | Carbon | Neon | Hydrogen |
|---|---|---|---|
| Rolü | En güçlü, uzun soluklu ve zor işler | Derinlik ile hız arasında denge | Hızlı ve ekonomik günlük model |
| Genel kullanım | 10 Kasım 2026 | 18 Kasım 2026 | 12 Kasım 2026 |
| Model adı | `gemini-4-carbon` | `gemini-4-neon` | `gemini-4-hydrogen` |
| Fiyat (1M token, girdi / çıktı) | 4 $ / 20 $ | 3 $ / 15 $ | 1,50 $ / 7,50 $ |
| Thinking seviyeleri | low, medium, high | low, medium, high, xhigh | low, medium, high, xhigh |
| Ücretsiz katman | Yok | Yok | Var |

Ortak özellikler de aslında tabloya sığıyor. Girdi ve çıktı 1.048.576 token'lık tek bir pencereyi paylaşıyor. Çıktı yalnızca metin. Google Search grounding, kod çalıştırma, computer use ve function calling üçünde de var. Önceki tepe model Gemini 4 Argon ise emekliye ayrılıyor. 15 Aralık 2026'dan sonra bu modele gelen istekler otomatik olarak Carbon'a yönlendiriliyor, yani Argon kullanan bir projemiz varsa şimdiden Carbon ile test etmekte fayda var.

## Hangisini ne zaman seçmeliyiz?

Google'ın kendi önerisi oldukça sade. En zor mimari, hata ayıklama, bilim ve güvenlik problemleri için Carbon, günlük kodlama ve ajan iş akışları için Hydrogen öneriliyor. Neon ise ikisinin arasında duruyor. Bence ailenin en dikkat çekici modeli de Neon. Google'ın ilk değerlendirmelerine göre Neon genel kalitede Carbon'a yetişiyor, hatta bazı yerlerde onu geçiyor ve bunu **3 kat hızla ve maliyetin %60'ıyla** yapıyor.

Pratikte modeller birlikte de kullanılıyor. Google Cloud'un paylaştığı örneklerde ekipler karmaşık koordinasyonu Neon'a, yüksek hacimli işleri Hydrogen'a veriyor. Bunu bir proje ekibine benzetebiliriz. Neon planı yapan takım lideri, Hydrogen ise aynı anda birçok işi yürüten geliştiriciler. Hydrogen ve Neon isteklerinin %75'ten fazlasının araçlar açıkken çalışması da bu modellerin daha çok ajan olarak kullanıldığını gösteriyor.

## Görüntü analizi: kutular, maskeler ve grafikler

Görsel tarafta Gemini 4 bir fotoğrafı yalnızca betimlemekle kalmıyor, içindekileri yapılandırılmış veri olarak da döndürebiliyor. Nesne tespitinde her nesne için `box_2d` koordinatları 0–1000 aralığına normalize edilerek geliyor. "Tüm yeşil nesneler" gibi kendi tarifimizi de verebiliyoruz. Segmentasyonda kutunun yanında bir maske de dönüyor. Bir istekte 3.600'e kadar görsel gönderilebiliyor ki bu, bir ürün kataloğunu ya da bir sahadan gelen yüzlerce fotoğrafı tek seferde işlemek için gayet yeterli.

Yoğun grafikleri okumak bu nesilde öne çıkan başlıklardan biri. Grafik okumayı ölçen Chartography'de Neon %73,5, Carbon %72,5, Hydrogen %66,6 alıyor. Görsel çözünürlüğünü de `low`, `medium`, `high` ve `ultra_high` arasında her görsel için ayrı ayrı ayarlayabiliyoruz. Dokümantasyon grafik ve yoğun doküman okumada çoğu zaman `high` seviyesinin gerektiğini söylüyor.

Burada küçük bir ayrım var. Gemini 4 modelleri görsel üretmiyor. Görsel üretimi ve düzenlemesi ayrı bir modelin, **Nano Banana 3**'ün işi.

## Video analizi: statik mod ve agentic mod

Video tarafında iki çalışma biçimi var ve hangisini seçeceğimiz büyük ölçüde videonun uzunluğuna bağlı.

**Statik mod** varsayılan. Video saniyede 1 kare ile ses birlikte işleniyor, model ses ve görüntü akışını beraber değerlendiriyor. 5 dakikanın altındaki kısa klipler ve videonun genel özeti için bu mod gayet yeterli. İstersek `start_offset` ve `end_offset` ile yalnızca bir aralığı kırpabiliyor, `fps` değerini 24'e kadar çıkarabiliyor ya da `content_layers` ile yalnızca kareleri, sesi veya transkripti seçebiliyoruz. Faturaya da sadece seçtiğimiz kısım yansıyor.

**Agentic mod** isteğe bağlı açılıyor ve asıl yenilik burada. Model önce transkripti okuyor, ardından yalnızca ihtiyaç duyduğu görüntü bölümlerini yüklüyor. Google bu modun uzun videolarda **%88'e kadar daha az token harcadığını ve yaklaşık %7 daha kaliteli sonuç verdiğini** söylüyor. 5–10 dakikadan uzun videolar ve "şu konunun geçtiği anı bul" türünden sorular için öneriliyor.

```python
from google import genai

client = genai.Client()
video_file = client.files.upload(file="sunum.mp4")

interaction = client.interactions.create(
    model="gemini-4-hydrogen",
    input=[
        # Agentic modu video parçası üzerinde açıyoruz
        {"type": "video", "uri": video_file.uri, "mime_type": video_file.mime_type,
         "processing": "agentic"},
        {"type": "text", "text": "Sunumdaki üç ana argüman nedir?"},
    ],
    background=True,
)
```

Bu tür istekler uzun sürebildiği için `background=True` ile arka planda çalışıyor, sonuç hazır olduğunda okunuyor. Modelin videoyu gerçekten gezip gezmediğini de cevaptaki `processing_call` ve `processing_result` adımlarından anlayabiliyoruz. Aynı istekte bir videoyu agentic, diğerini statik modda göndermek de mümkün.

Sınırlar tarafında 1M bağlamlı modeller düşük çözünürlükte yaklaşık 3 saate, yüksek çözünürlükte 1 saate kadar videoyu işleyebiliyor. Files API ile ücretli katmanda 20 GB'a kadar yükleme yapılabiliyor. Herkese açık YouTube videolarını da doğrudan URL ile verebiliyoruz. Uzun video sorularını ölçen LVBench'te Neon %89,0 alıyor. Bu skoru OpenAI'ın paylaştığı Astra sonucuyla doğrudan karşılaştırmamak gerekiyor, çünkü iki şirket ölçümü kendi düzenekleriyle yapıyor.

## Ses analizi: kim, ne zaman, hangi duyguyla?

Ses tarafında Gemini 4 bir kaydı yalnızca yazıya dökmüyor. Dokümantasyonda listelenen yetenekler şöyle: özetleme, transkripsiyon ve çeviri, **konuşmacı ayrımı**, **konuşmada ve müzikte duygu tespiti**, `MM:SS` biçiminde belirli bir bölümü analiz etme ve siren ya da kuş sesi gibi konuşma dışı sesleri anlama. Tek bir prompt'ta 9,5 saate kadar ses gönderilebiliyor. Bütün bir eğitim gününün kaydını tek seferde verebilmek bence oldukça rahatlatıcı.

Konuşmacı ayrımı ve duygu tespiti ayrı bir API değil, yapılandırılmış çıktı ile isteniyor. Örneğin her konuşma parçası için konuşmacı, zaman damgası ve `happy`, `sad`, `angry`, `neutral` gibi bir duygu alanı içeren bir şema tanımlayabiliyoruz. Bir çağrı merkezi kaydında müşterinin hangi anda sinirlendiğini bulmak için bu yaklaşım gayet kullanışlı.

## Gerçek zamanlı taraf: Gemini 4 Live

Carbon, Neon ve Hydrogen ses üretmiyor ve Live API'yi desteklemiyor. Gerçek zamanlı ses ve kamera için ayrı bir model var: 2 Aralık 2026'da çıkan **Gemini 4 Live**. Bu model ilk sese kadar geçen süreyi 0,39 saniyeye indiriyor, 2.000'den fazla hazır ses sunuyor ve **Proactive Video** özelliğiyle kamera ya da ekran akışını izleyip sahne değiştiğinde kendiliğinden konuşabiliyor. Yanında çıkan Gemini 4 Live Translate ise 70'ten fazla dilde konuşmadan konuşmaya çeviri yapıyor.

Bunun arkasında uzun süredir bilinen bir araştırma projesi var. Google, Project Astra'da denenen ekran paylaşımı, video anlama ve proaktif cevap gibi özellikleri adım adım Gemini Live'a, Search'e ve gözlüklere taşıdığını söylüyor.

## Antigravity'de Gemini 4

Gemini 4 ailesini geliştirici olarak en çok hissettiğimiz yer bence Antigravity. Carbon, Neon ve Hydrogen'ın üçü de burada kullanılabiliyor.

Antigravity'nin **Orchestrator** özelliği aynı oturum içinde Carbon ile Hydrogen arasında geçiş yapabiliyor. Zor bir planlama adımında Carbon devreye giriyor, tekrar eden ve hacimli işleri ise Hydrogen hızlıca bitiriyor. Carbon ya da Neon, paralel çalışan Hydrogen subagent'larını koordine edebiliyor. Google bu kurguyu Carbon ile birlikte önizlemeye açılan **`/swarm`** özelliğiyle bir adım daha ileri taşıyor. Tek bir prompt, gerçek zamanlı takip edebildiğimiz koordineli bir ajan ekibine dönüşüyor.

Rakamlar da bu kurgunun boşuna olmadığını gösteriyor. Zor yazılım görevlerini ölçen SWE-sweep'te Neon tek başına %12,8 alırken Antigravity içinde %39,0'a çıkıyor. Yani aynı model, iyi bir çalışma ortamı içinde bambaşka bir performans gösteriyor.

Ses tarafında da Antigravity'ye güzel bir yenilik geldi. Gemini 4 Live, Antigravity'nin hem masaüstü uygulamasında hem CLI'ında **yerleşik sesli modu** çalıştırıyor. Klavyeye dokunmadan ajanla konuşarak çalışmak artık mümkün. Kod yazarken bir yandan ekranı gösterip "şuradaki hata ne olabilir?" diye sormanın doğal bir akışa dönüşmesi bence önümüzdeki dönemin en çok kullanılacak özelliklerinden biri olacak.

## Yapay zeka neye evriliyor?

İki büyük duyuruyu yan yana koyduğumuzda ortak bir resim çıkıyor. Ben bunu birkaç başlıkta özetliyorum:

| Yön | Ne görüyoruz? |
|---|---|
| Doğuştan multimodal | Amiral gemisi modeller video ve sesi ek bir araç olmadan, doğrudan alıyor |
| Algı da ajan gibi çalışıyor | Astra'nın `video_read` aracı ve Gemini'nin agentic modu videoyu kendi kararıyla geziyor |
| Gerçek zamanlı ses ajanları | GPT-Live dinlerken konuşabiliyor, Gemini 4 Live sahne değişince kendiliğinden konuşuyor |
| Saatler süren görevler | Astra'da persistent mode, Antigravity'de `/swarm` ile koordineli ajan ekipleri |
| Katmanlı aileler | Carbon / Neon / Hydrogen ve Astra / Sol / Luna gibi, büyük model planlıyor küçük model uyguluyor |
| Görev başına maliyet | Benchmark tablolarında artık skorun yanında "görev başına maliyet" sütunu var |
| Dünya modelleri | DeepMind, Genie 4 ile dünyayı simüle etmeyi AGI yolunda kritik bir adım olarak görüyor |

Bunların içinde benim en çok dikkatimi çeken, algının da ajan gibi çalışmaya başlaması. Bir yıl önce modele bir video verdiğimizde onu baştan sona izlemesini bekliyorduk. Şimdi model önce sesi dinliyor, ilgili anı buluyor ve yalnızca oraya yakından bakıyor. Bu yaklaşım hem maliyeti düşürüyor hem de saatlerce süren kayıtları gerçekten kullanılabilir hâle getiriyor.

Stanford'un 2026 AI Index raporundaki bir veri bu tabloyu iyi özetliyor. Bilgisayar kullanımı görevlerini ölçen OSWorld'de ajanların başarısı %12'den yaklaşık %66'ya çıkmış. Yine de raporun hatırlattığı gibi bu ajanlar yapılandırılmış testlerde kabaca her üç denemeden birinde başarısız oluyor. Bu yüzden önemli işlerde insan onayını ve test adımlarını tasarımdan çıkarmamak gerekiyor.

## Kapanış

Gemini 4 ailesi bize tek bir model yerine bir ekip sunuyor. Carbon zor işleri, Neon dengeli üretimi, Hydrogen hızlı ve ekonomik çalışmayı üstleniyor, Gemini 4 Live ise gerçek zamanlı sesi ve kamerayı devralıyor. Video ve ses tarafında agentic mod, uzun kayıtları hem daha ucuz hem daha doğru analiz etmenin yolunu açıyor. Antigravity ise bu ekibi tek bir çalışma ortamında bir araya getiriyor.

GPT-6.3 Astra ile birlikte düşündüğümüzde yön oldukça net. Yapay zeka metin okuyan bir sohbet aracından, dünyayı görüp duyan ve uzun görevleri kendi başına yürüten ajanlara doğru ilerliyor. İlerleyen yazılarda bu modellerle gerçek bir video analiz akışı kurmaya göz atabiliriz. Bir sonraki yazıda görüşmek üzere.

## Kaynaklar

Burada anlatılan fiyatlar, limitler ve model adları hızla değişebilir. Özellikle token hesaplamalarında resmi sayfalar arasında küçük farklar bulunuyor, kullanmadan önce güncel dokümantasyonu kontrol etmeniz iyi bir alışkanlıktır.

- [Introducing Gemini 4 Neon](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/) – Neon duyurusu, benchmark'lar ve Antigravity sonuçları
- [Gemini 4 Carbon now available](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-carbon-now-available/) – Carbon'un genel kullanıma açılması ve `/swarm`
- [Introducing Gemini 4 Hydrogen](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-hydrogen/) – Hydrogen duyurusu ve Orchestrator
- [Gemini API – Video understanding](https://ai.google.dev/gemini-api/docs/video-understanding) – Statik ve agentic video işleme
- [Gemini API – Audio understanding](https://ai.google.dev/gemini-api/docs/audio) – Transkripsiyon, konuşmacı ayrımı ve duygu tespiti
- [Introducing Gemini 4 Live and Live Translate](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-live-gemini-4-live-translate/) – Gerçek zamanlı ses, Proactive Video ve Antigravity sesli modu
