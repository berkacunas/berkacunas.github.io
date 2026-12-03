# VapourSynth ve x265 ile Video Encoding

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
Avisynth topluluğu ilerleyen yıllarda Avisynth'i geliştirilmeye devam etmiş ve Avisynth içerik olarak çok zenginleşmiştir. Buna rağmen, temel kod tabanı 32-bit ve tek iş parçacıklı (single-threaded) yazıldığından 2010'ların başında 64-bit'e geçildiğinde 32-bit üzerine yazılan eski eklentilerin bozulmaması için 64-bit'e geçiş yapılamadı. Avisynth'in sonu geliştirilmesinin sonlanmasından değil artık daha fazla yamanamaz hale gelmesi sonucu geldi. Yaşanan tıkanıklığı aşma çabalarından 2012'de VapourSynth ve 2013'te 64-bit multithreaded Avisynth+ doğdu.

VapourSynth, İsveçli elektrik mühendisi ve görüntü işleme uzmanı Fredrik Mellbin (internette bilinen adıyla Myrsloik) tarafından geliştirildi. VapourSynth çekirdeğini C++ ile yazarken kullanıcıların komut yazacağı arayüz dili olarak Python programlama dilini seçti.

> **TODO:**
> 1. Kurulum ve ortam hazırlığı
> 2. Örnek bir .vpy scripti
> 3. vspipe ve x265 komut satırı kullanımı