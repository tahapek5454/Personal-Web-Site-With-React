---
title: "GPT-6.3 Astra Nedir? Video ve Ses Analizi, Fiyat ve Codex"
description: "GPT-6.3 Astra 11 Aralık 2026'da çıktı. Sesi doğrudan dinliyor, videoyu video_read ile kendisi geziyor. Yetenekler, fiyatlar, kullanım alanları ve Codex."
date: 2026-12-14
topic: ai
tags: [openai, gpt-6-3-astra, multimodal, video-analizi, ses-analizi, codex]
draft: false
---

Bir toplantı kaydını, bir ürün demosunu ya da bir müşteri çağrısını yapay zekaya analiz ettirmek istediğimizde bugüne kadar hep aynı yoldan geçiyorduk. Ses önce yazıya dökülüyor, videodan tek tek kareler çıkarılıyor, model de bu parçalar üzerinden yorum yapıyordu. Açıkçası bu yöntem çoğu zaman iş görüyordu ama arada bir şeyler hep kayboluyordu. OpenAI'ın 11 Aralık'ta duyurduğu GPT-6.3 Astra bu düzeni değiştiriyor. **Model sesi doğrudan dinleyebiliyor, videoyu ise nereye bakacağına kendisi karar vererek izliyor.** Son birkaç gündür herkesin konuştuğu konu da tam olarak bu.

Bu yazıda Astra 6.3'ü yakından tanıyoruz. Önce modelin ailedeki yerine bakacağız, sonra işin en çok merak edilen kısmına, yani video ve ses analizine geçeceğiz. En sonda da modeli Codex içinde nasıl kullanabileceğimizi konuşacağız.

> **Bu yazının kapsamı:** Modelin genel kimliği, ses ve video analizinin nasıl çalıştığı, fiyatlandırma, resmi kullanım örnekleri ve Codex tarafındaki kullanım. Kodlama benchmark'larına yalnızca kısaca değiniyoruz.

## Bir bakışta GPT-6.3 Astra

| Soru | Cevap |
|---|---|
| Çıkış tarihi | 11 Aralık 2026 |
| API model adı | `gpt-6.3-astra` |
| Bağlam penceresi | 1.050.000 token (en fazla 128K çıktı) |
| Girdi / çıktı | Metin, görsel, ses ve video (`video_read` ile) / yalnızca metin |
| Fiyat (1M token) | Girdi 8 $, çıktı 40 $ (272K token üstünde 16 $ / 60 $) |
| Nerede var? | ChatGPT (Plus, Pro, Business, Edu, Enterprise), Codex ve API |

## Astra 6.3 ailede nerede duruyor?

OpenAI'ın model sayfasında aile oldukça net ayrılmış. Astra en zor akıl yürütme ve kodlama işleri için amiral gemisi. Sol fiyat ile zekâ arasında denge kuruyor, Luna yüksek hacimli ve maliyete duyarlı işler için var, Terra ise hızlı görsel akıl yürütme ve bilgisayar kullanımına odaklanıyor. Bunu bir mutfağa benzetebiliriz. Astra zor tabakları üstlenen baş şef, Luna ise gün boyu aynı tabağı hızla çıkaran ekip.

Akıl yürütme seviyesini `low`, `medium`, `high`, `xhigh` ve `max` arasında seçebiliyoruz. Bunun üstüne bir de **persistent mode** geliyor. Bu modda model tek bir isteğe saatlerce, OpenAI'ın ifadesiyle bazen bir günden fazla çalışabiliyor. API tarafında bu özellik şimdilik beta ve 24 saate kadar uzayabiliyor. Hız tarafında da güzel bir haber var. OpenAI standart ve fast modlarda servis hızını %25 artırdığını, Astra 6.3'ün de bugüne kadarki en hızlı frontier modeli olduğunu söylüyor.

Burada küçük bir not düşmek istiyorum. Astra çıktıyı yalnızca metin olarak veriyor. Realtime, ses üretimi ve transkripsiyon endpoint'leri bu modelde yok. Yani Astra çok iyi bir dinleyici ve izleyici, ama karşımızda konuşan bir sesli asistan değil. Gerçek zamanlı sesli ajanlar için OpenAI'ın ayrı realtime modelleri devreye giriyor.

## Ses analizi: transkriptin kaçırdıkları

OpenAI bu değişikliği oldukça açık anlatıyor. Önceki modeller kayıtları analiz ederken araçlara yaslanıyordu. Konuşma yazıya çevriliyor ya da videodan kareler çıkarılıyordu. GPT-6.3 Astra ise sesi, tıpkı metin ve görsel gibi **doğrudan token olarak işliyor.**

Bunun pratikteki karşılığını düşünelim. Transkriptte hiç görünmeyen bilgiler de artık modele ulaşıyor. Konuşmacının ses tonundaki değişim, iki kişinin aynı anda konuşması, arka plandaki müzik ya da gürültü bunlara örnek. Bir müşteri çağrısında "tamam" kelimesi yazıda hep aynı görünüyor, ama sinirli bir tonla söylendiğinde bambaşka bir anlam taşıyor. Astra bu farkı yakalayabiliyor ve bence ses analizinde asıl kazanç burada.

Teknik tarafa kısaca bakalım. Ses API'ye `input_audio` olarak gidiyor. wav, mp3, m4a, webm ve ogg gibi yaygın formatların hepsi destekleniyor. Kayıt başına 20 dakikalık bir sınır var, daha uzun kayıtları parçalara bölmemiz gerekiyor. Konuşmacı ayrımı için ayrı bir özellik yok. Dokümantasyon bunun yerine prompt içinde rolleri anlatmayı, emin olunmayan konuşmacıyı da "unknown" diye işaretletmeyi öneriyor. Faturada ses saniyede 20 token sayılıyor, bu da dakikada 1.200 token ediyor.

## Video analizi: videoyu kendisi gezen bir model

Asıl ilginç kısım video tarafı. Astra videoyu baştan sona kare kare yutmuyor. Onun yerine `video_read` adında yerleşik bir araç kullanıyor ve **videonun hangi bölümüne, hangi kare hızıyla bakacağına kendisi karar veriyor.** Kareler birlikte encode edildiği için tek tek kare işlemeye göre daha az token harcanıyor. Model bir şeyi kaçırdığını düşünürse saatlik bir videonun birkaç saniyesine daha yüksek kare hızıyla geri dönebiliyor ya da kısa bir konuşmayı yeniden dinleyebiliyor.

Ses ve görüntü bu süreçte el ele çalışıyor. Dokümandaki örnek bunu çok güzel anlatıyor. Uzun bir sunumda fiyat değişikliğinin hangi anda ekrana geldiğini bulmak istediğimizi düşünelim. Model önce anlatıcının "fiyat değişti" dediği anı sesten buluyor, sonra yalnızca 12:29 ile 12:31 arasını saniyede iki kareyle inceliyor. Bütün videoyu yüksek çözünürlükte taramaya gerek kalmıyor. Biz de bir videoda bir şey ararken aşağı yukarı böyle yapıyoruz zaten. Önce kabaca nerede olduğunu buluyor, sonra o kısmı yavaşlatıp dikkatle izliyoruz.

OpenAI'ın tanıtımındaki tenis demosu da aynı fikre dayanıyor. Model tek kamera açısından çekilmiş bir ralli videosunda raket vuruşlarının sesini dinliyor, top ile oyuncuların hareketini izliyor. Sonra bu ikisini birleştirip topun üç boyutlu yolunu, fileyi ne kadar yüksekten geçtiğini ve nerede sektiğini yeniden çiziyor.

Videoyu modele iki yoldan verebiliyoruz:

- **Hosted:** Video Files API ile yükleniyor, okuma işini OpenAI yapıyor ve cevap tek seferde dönüyor.
- **Client execution:** Video bizim tarafımızda kalıyor. Model önce videonun bilgilerini, sonra belirli zaman aralıklarını istiyor, uygulamamız da kareleri ve ses parçalarını gönderiyor. Bölgesel veri kısıtı olan projeler için bu yol öneriliyor.

En basit hosted örnek şöyle görünüyor:

```python
from openai import OpenAI

client = OpenAI()

# Videoyu önce Files API'ye yüklüyoruz
video = client.files.create(file=open("ralli.mp4", "rb"), purpose="user_data")

response = client.responses.create(
    model="gpt-6.3-astra",
    tools=[{"type": "video_read", "execution": "server"}],
    input=[{"role": "user", "content": [
        {"type": "input_video_reference", "execution": "server", "file_id": video.id},
        {"type": "input_text", "text": "Her vuruştan sonraki ilk sekmenin zamanını yazar mısın?"},
    ]}],
)
print(response.output_text)
```

Gördüğünüz gibi `video_read` aracını açmamız ve videoyu `input_video_reference` ile bağlamamız yeterli. Cevapla birlikte modelin hangi aralıkları okuduğunu gösteren `video_read_call` kayıtları da geliyor, yani modelin videoda nerelere baktığını sonradan görebiliyoruz. Video okuması için ayrı bir ücret ödemiyoruz. İşlenen kare ve ses token'ları standart girdi fiyatından faturalanıyor, aynı bölüm tekrar okunursa o da ayrıca sayılıyor.

## Sonuçlar ne söylüyor?

Saatlik videolar üzerine soru soran LVBench'te GPT-6.3 Astra %90,6 doğruluğa ulaşıyor. Önceki sürüm GPT-6.2 Astra'da bu oran %89,5'ti. İlk bakışta küçük bir artış gibi duruyor ama asıl çarpıcı olan maliyet tarafı. Cevap başına tahmini maliyet 5,11 $'dan 0,26 $'a düşmüş. Doğruluk biraz artarken maliyetin yaklaşık yirmide bire inmesi, modelin videoyu seçerek okumasının pratikte gerçekten işe yaradığını gösteriyor.

Genel benchmark'larda da tablo benzer. OpenAI'ın paylaştığı karşılaştırmada Astra, Terminal-Bench 4.1'de %67,3 ile Gemini 4 Neon ve Claude Fable 5.2'nin önünde yer alıyor ve bunu Fable'ın görev başına maliyetinin onda biri civarında yapıyor.

## Nerede kullanabiliriz?

Resmi dokümanlar ve müşteri örnekleri birkaç alanı öne çıkarıyor:

| Alan | Örnek |
|---|---|
| Sesli ajan kalite kontrolü | Ajanın arayanın sözünü kestiği anları, uzun sessizlikleri ve ton uyumsuzluklarını bulmak (LiveKit, Fin) |
| Ürün demosu ve eğitim videoları | Anlatımın ekrandaki adımlarla eşleşip eşleşmediğini kontrol etmek |
| Müşteri çağrıları | Uzun çağrılarda iade taleplerini zaman damgalarıyla çıkarmak |
| Video prodüksiyonu | Dudak senkronu, konuşmacı ataması ve kamera hareketi analizi (Adobe) |
| Saha denetimi | Doküman ve spesifikasyonları fotoğraf ve videoyla eşleştirmek (Ramp Inspect) |
| Mühendislik | Simülasyon araçlarını yöneterek tasarımı iyileştirmek (Mazda) |

Fin'in paylaştığı sonuç özellikle dikkatimi çekti. Model 215 klibin 204'ünde insan değerlendirmesiyle aynı sonuca varmış, telefonla sıkıştırılmış 30 klibin ise hepsini doğru bilmiş. Telefon kalitesindeki sesin ne kadar zorlayıcı olabildiğini düşününce bu gayet iyi bir sonuç.

Kullanmaya başlamadan önce iki konuyu akılda tutmakta fayda var. Birincisi, resmi dokümanda en uzun video süresi ve yükleme boyutu için net bir sınır verilmemiş. Çok uzun kayıtlarla çalışacaksak önce küçük bir denemeyle başlamak iyi olur. İkincisi, OpenAI yüklenen ses ve videoların transkriptlerini ve seçilmiş karelerini güvenlik açısından tarıyor. Hassas kayıtlarla çalışırken veri politikasına bir göz atmak gerekiyor.

## Codex'te Astra 6.3

Astra 6.3 yalnızca API'de değil, Codex'te de kullanılabiliyor. Modeli seçmek için Codex'teki model seçiciyi ya da `/model` komutunu kullanabiliyoruz. Ses ve video anlama da Codex tarafına açıldı. Bir video ya da ses kaydını sohbete bırakıp onun hakkında soru sorabiliyoruz.

Bence Codex tarafındaki en ilginç değişiklik, modelin artık **kendi yaptığı şeyi izleyip dinleyebilmesi.** OpenAI de bunu, modelin ürettiği şeyi izleyip dinleyerek sonucu iyileştirebildiği şeklinde anlatıyor. Bir arayüz animasyonu, bir oyun sahnesi ya da sesli bir uygulama yazdırdığımızı düşünelim. Model sadece kodun çalışıp çalışmadığına bakmıyor, ortaya çıkan sonucu da kontrol edebiliyor. Ramp'in paylaştığı bir örnekte Astra, kimse istemeden yaptığı işin bir tanıtım videosunu bile hazırlamış.

Persistent mode da Codex'te var. Akıl yürütme seviyesi kaydırıcısının yanındaki sonsuzluk (∞) düğmesiyle açılıyor. Bu mod, gece boyu sürecek bir kod taşıma işi ya da uzun bir optimizasyon denemesi gibi saatler sürebilecek görevler için düşünülmüş. Mazda örneğinde Astra, Codex skill'leri üzerinden simülasyon araçlarını yönetmiş ve bir çarpışma parçasını onlarca deneme boyunca iyileştirmiş.

Plus, Pro ve Business kullanıcıları için kullanım limiti de GPT-6.2 Astra'ya göre üç katına çıkarıldı. Yani Astra'yı yalnızca zor işlere saklamak zorunda değiliz, gündelik işlerde de rahatça deneyebiliriz. Günlük kullanım için `medium` seviyesini denemenizi öneririm. OpenAI de bu seviyede en yüksek skorları en düşük görev başına maliyetle aldığını söylüyor.

## Kapanış

GPT-6.3 Astra ile video ve ses analizi, "önce yazıya çevir, sonra yorumla" yaklaşımından çıkıp modelin doğrudan dinlediği ve izlediği bir yapıya geçiyor. Bence en önemli değişiklik, modelin videoda nereye bakacağına kendisinin karar vermesi. Bu sayede hem doğruluk artıyor hem de maliyet ciddi biçimde düşüyor. Codex tarafında ise model artık yazdığı kodun ortaya çıkardığı sonucu görüp duyabiliyor.

Bir sonraki yazıda aynı konuya Google tarafından bakıyoruz: [Gemini 4 Carbon, Neon ve Hydrogen](/blog/gemini-4-carbon-neon-hydrogen) modellerinin görüntü, video ve ses analizini inceleyip yapay zekanın nereye gittiğini konuşacağız. Bir sonraki yazıda görüşmek üzere.

## Kaynaklar

Burada anlatılan fiyatlar, limitler ve desteklenen özellikler model yeni sürümler aldıkça değişebilir. Kullanmadan önce resmi dokümantasyondan doğrulamanız iyi bir alışkanlıktır.

- [Introducing GPT-6.3 Astra](https://openai.com/index/introducing-gpt-6-3-astra/) – Duyuru, benchmark'lar, LVBench ve tenis demosu
- [GPT-6.3 Astra model sayfası](https://developers.openai.com/api/docs/models/gpt-6.3-astra) – Bağlam penceresi, fiyatlar, endpoint'ler ve limitler
- [Video understanding rehberi](https://developers.openai.com/api/docs/guides/tools-video-understanding) – `video_read` aracı, hosted ve client execution
- [Audio understanding rehberi](https://developers.openai.com/api/docs/guides/audio-understanding) – Ses formatları, limitler ve uzun çağrı analizi
- [What's new: GPT-6.3 Astra](https://learn.chatgpt.com/docs/whats-new/gpt-63-astra) – ChatGPT ve Codex'te kullanım, persistent mode
- [GPT-6.3 Astra System Card](https://deploymentsafety.openai.com/gpt-6-3-astra) – Güvenlik değerlendirmeleri
