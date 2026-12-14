---
title: "VapourSynth ve x265 ile Video Encoding - Bölüm 1"
owner: "Berk Acunas"
version: "1.0"
last-edited: "2026-12-14"
format:
  html:
    include-in-header:
      - text: |
          <meta property="og:image" content="https://berkacunas.github.io/assets/images/encoding/video-encoding-with-vapoursynth-and-x265-part1/video-encoding-with-vapoursynth-and-x265-part1-foundations-and-history.jpeg">
---

![video encoding with vapoursynth and x265 part1 foundations and history](/assets/images/encoding/video-encoding-with-vapoursynth-and-x265-part1/video-encoding-with-vapoursynth-and-x265-part1-foundations-and-history.jpeg)

## VapourSynth Nedir?
VapourSynth, Python tabanlı bir kare sunucusu (frame server) ve görüntü işleme motorudur. Bir `frame server` olması sayesinde videoyu işlerken diskte büyük boyutlu geçici dosyalar oluşturmaz, ürettiği görüntüyü doğrudan alacak yazılıma (örneğin bir encoder'a ya da oynatıcıya) kare kare gönderir. 

VapourSynth, geleneksel video düzenleme araçları ile karıştırılmamalıdır. Video kurgu araçlarındaki gibi bir zaman çizelgesine (timeline) sahip değildir ve doğrudan video kurgu için kullanılamaz.

Standart video düzenleme programlarının yetersiz kaldığı durumlarda piksel düzeyinde işlemler yapar ve video işleme süreçlerini otomatikleştirmek için kullanılır. VapourSynth, özellikle düşük kaliteli kaynak videoların temizlenmesinde —tarama çizgisi giderme (deinterlacing), kumlanma temizleme (denoising), keskinleştirme (sharpening)— çok güçlü algoritmalar kullanan araçlara sahiptir. 

## VapourSynth'in Tarihçesi
VapourSynth, öncülü Avisynth'in yetersiz kalmaya başlamasından sonra ortaya çıkan eksiklikleri ortadan kaldırmak, Avisynth ile eskiden yapılan işlemleri güncel teknoloji ve araçlarla yeniden yapabilmek için geliştirilmiştir.

### Kısaca VapourSynth'in Öncülü Avisynth
Avisynth, ilk olarak Mayıs 2000 tarihinde, o dönem UC Berkeley'de öğrenci olan Ben Rudiak-Gould tarafından geliştirilmiştir. Geliştirilme gerekçeleri o tarihte, geliştiricisi tarafından Usenet'te paylaştığı `Announcing Avisynth v0.1 - free GPL'd non-linear editing utility` başlıklı bir yazıda anlatılmıştır. Daha sonra bu yazı Avisynth topluluğu tarafından [Original Avisynth Announcement](http://avisynth.nl/index.php/Original_AviSynth_announcement) başlığıyla `Avisynth Wiki` arşivine eklenmiştir. Bu yazıda Rudiak-Gould, Avisynth'i özetle:

* devasa geçici dosyalardan kurtulmak için bir frame server olarak çalışması
* dönemin video işleme ve encoding yazılımlarının 2 GB'den büyük avi dosyalarını desteklememesi problemini çözmesi
* kesme/birleştirme gibi doğrusal olmayan (non-linear) kurgu işlemlerini basit komutlarla (.avs dosyalarıyla) otomatikleştirmesi
* dönemin tüm MPEG encoder'larıyla (TMPGEnc, CCE vb.) uyumlu çalışan ücretsiz bir araç olması

için geliştirdiğini yazmıştır.

### VapourSynth'in Doğuşu
Avisynth topluluğu ilerleyen yıllarda Avisynth'i geliştirmeye devam etmiş ve Avisynth içerik olarak çok zenginleşmiştir. Buna rağmen, temel kod tabanı 32-bit ve tek iş parçacıklı (single-threaded) yazıldığından 2010'ların başında 64-bit'e geçildiğinde 32-bit üzerine yazılan eski eklentilerin bozulmaması için 64-bit'e geçiş yapılamadı. Avisynth'in sonu geliştirilmesinin sonlanmasından değil artık daha fazla yamanamaz hale gelmesi sonucu geldi. Yaşanan tıkanıklığı aşma çabalarından 2012'de VapourSynth ve 2013'te 64-bit multithreaded Avisynth+ doğdu.

VapourSynth, İsveçli elektrik mühendisi ve görüntü işleme uzmanı Fredrik Mellbin (internette bilinen adıyla Myrsloik) tarafından geliştirildi. VapourSynth çekirdeğini C++ ile yazarken kullanıcıların komut yazacağı arayüz dili olarak Python programlama dilini seçti.

## Video Encoder'ların Kısa Tarihçesi
### Dijital Video Standartları

![](/assets/images/encoding/video-encoding-with-vapoursynth-and-x265-part1/history-of-digital-video-standards.jpeg)

#### İlk Standartlar (1980'ler)
Başlıca video kodlama standartları ITU-T (Uluslararası Telekomünikasyon Birliği) ve ISO/IEC (MPEG) tarafından yayınlanır. ITU-T, tüm telekomünikasyon standartlarını A'dan Z'ye kadar harf serilerine bölmüştür ve H serisini `Görsel-işitsel ve multimedya sistemleri`ne ayırmıştır. Tarihte yayınlanan ilk video standardı 1984'te H.120 seri numarası ile yayınlandı. Görüntü kalitesi çok düşüktü ancak dijital videonun 1.5 – 2 Mbps hızındaki hatlardan aktarılabileceğini kanıtladı. 1980'lerin sonuna doğru, önceki seri numaraları yetersiz kaldığından H.200'lü numaralar eklendi ve 260'lı numaraları sadece video kodlamaya ayrıldı.

1988 yılında bugün kullanılan tüm modern video encoder'ların atası sayılan H.261 standardı yayınlandı. Bu standart ile ilk kez DCT, Hareket Telafisi (Motion Compensation), Nicemleme (Quantization), Entropi Encoding'in birlikte kullanıldığı hibrit kodlama mimarisi tanıtıldı. 16x16 piksellik makroblok (macroblock) bu standartla ortaya çıktı.

#### MPEG-1 (1991 - 1993)
H.261'in üzerine, VCD (Video CD) formatı için geliştirildi. Hem önceki hem de sonraki karelere bakarak sıkıştırma yapan B-Kareleri (B-frames) bu standart ile ortaya çıktı.

#### MPEG-2 / H.262 (1995)
DVD ve Dijital televizyon yayınları için geliştirildi. Özellikle tüplü televizyonların kullandığı interlaced (taramalı) görüntüleri verimli şekilde kodlayabilmesiyle öne çıktı.

#### Cinepak, Intel Indeo, Sorenson ve Diğer Özel (Proprietary) Yazılımsal Encoder'lar (1990'lar)
İnternet ve CD-ROM oyunları için işlemciyi yormadan çalışan ilk özel PC codec'leri bu dönemde geliştirildi.

#### MPEG-4 Part 2, DivX ve XviD (1999 - 2001)
Bu dönem internetin yaygınlaştığı `scene kültürü`nün ilk kez ortaya çıktığı ve açık kaynaklı yazılımların yaygınlaşmaya başladığı bir dönem olarak tarihe geçti. 

1999'da Jerome Rota, Microsoft'un kendisine ait ASF formatına (container'ına) kilitlediği ve AVI formatı ile çalışmasını engellediği MPEG-4 v3 codec'ini tersine mühendislikle kırıp DivX;-) 3.11'i çıkardı ve dijital video tarihinin akışı değişti. Artık 4.7 GB'lik bir DVD, DivX codec'i ile sıkıştırılarak 700 MB'lik bir CD'ye sığabiliyordu. DivX'in Microsoft ile yaşaması olası telif hakları problemleri ve DivX'in ticarileşmesi açık kaynak kodlu XviD'i (2001) topluluğun ve `scene grupları`nın standardı haline getirdi.

#### H.264 / AVC (2003) ve x264 (2004) 
Değişken blok boyutları, daha hassas hareket tahmini, döngü içi blok giderme (in-loop deblocking) ve CABAC entropi kodlamasıyla sıkıştırma verimliliğinde dev bir sıçramaya neden oldu. Açık kaynaklı x264, Blu-ray'den YouTube'a kadar internet videosunun yeni standardı oldu.

#### H.265 / HEVC (2013) ve x265
H.264 ile aynı görüntü kalitesini %40 - %50 daha düşük bit hızında ve 10-bit HDR desteği ile sağlamak için geliştirildi. Ancak karmaşık patent lisanslama yapısı nedeniyle web tarayıcılarında yeterli şekilde standartlaşamadı.

#### VP9 ve AV1 (2018)
Google, Netflix, Mozilla, Intel vb., AOMedia çatısı altında telifsiz AV1 standardını geliştirdi. Bugün SVT-AV1 gibi yazılımsal encoder'lar, özellikle yüksek çözünürlüklü streaming yayınında yeni standart haline geliyor.

#### Donanımsal Encoder'lar (NVENC, QuickSync, AMF)
Canlı yayın (Twitch / YouTube) ve ekran kaydı ihtiyacının hızla artmasıyla, ekran kartlarının ve işlemcilerin içine sadece video sıkıştırmak için özel silikon devreler (ASIC) eklendi. Bu donanımlar gerçek zamanlı sıkıştırmada hız olarak bir numara olsalar da en yüksek kalite/boyut oranı için halen CPU-tabanlı yazılımsal encoder'lar (x264, x265, SVT-AV1) kullanılmaktadır.

### Akla Takılan Sorular
#### MPEG-3 neden listede yok?
MPEG-3, başlangıçta HDTV yayınları için düşünülmüştü ancak getirdiği yeniliklerin MPEG-2 içine eklenebildiği fark edildi ve öyle yapıldı. MPEG-3 hiçbir zaman yayınlanmadı ve MPEG-2'den doğrudan MPEG-4'e geçildi.

#### MP3 MPEG-3 müdür?
Encoder'larla ilgili yapılan en yaygın isim karışıklığıdır. MP3, aslında MPEG-1 Audio Layer III'ün kısaltmasıdır. Yani MPEG-1 standardının içindeki 3. ses katmanıdır ve MPEG-3 ile hiçbir ilgisi yoktur.

---
Bölüm 2'de Python ortamında VapourSynth kurulumuna ve ardından ilk .vpy script'ini yazmaya geçeceğiz.