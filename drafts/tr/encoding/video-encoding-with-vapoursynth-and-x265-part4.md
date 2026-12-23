---
title: "VapourSynth ve x265 ile Video Encoding - Bölüm 4: VapourSynth Eklentilerine Giriş"
owner: "Berk Acunas"
version: "1.0"
created-on: "2026-12-15"
last-edited: "2026-12-23"
format:
  html:
    include-in-header:
      - text: |
          <meta property="og:image" content="https://berkacunas.github.io/assets/images/encoding/video-encoding-with-vapoursynth-and-x265/part3/cover-of-vsrepo.jpeg">
---
## Eklentiler
VapourSynth eklentilerinin, bilinçli olarak vs.core çekirdeğinin dışında bırakıldıklarını bir önceki bölümde işlemiştik. Artık bu eklentilere giriş yapabiliriz. vs.core kütüphanesi modüler ve hafif kalması için kendi içine dahil etmediği; video okuma, restorasyon ve ileri seviye görüntü işleme gibi işlemler, VapourSynth topluluğu tarafından aktif olarak geliştirilen işte bu eklentiler ile yapılır. Eklentiler, `Doğal (native)` eklentiler ve `Python Script Paketleri` olarak ikiye ayrılırlar.

### 1. Doğal (Native) Eklentiler
Bu eklentiler C, C++, Rust ya da Zig ile yazılıp derlenmiş (`.dll / .so` uzantılı) dinamik kütüphanelerden oluşur. `vs.core` ile doğrudan VaporSynth C API'si üzerinden konuşurlar. Koda eklendiklerinde `core.<namespace>` altında bulunurlar. (örneğin `core.lsmas`, `core.bm3d` gibi) 

### 2. Python Script Paketleri
Bu paketler native eklentiler gibi tek bir iş yapmazlar. Onun yerine; karmaşık iş akışlarını, farklı eklentiler ve çekirdek fonksiyonları kullanarak sarmalayıp kullanıcıya üst-seviye Python fonksiyonları sunan Python script kütüphaneleridir. Örneğin, `QTGMC` ya da `SMDegrain`; arka planda `mvtools`, `nnedi3`, `fmtconv` gibi bir çok `native` eklentiyi kullanır. Script paketleri, klasik ve modern paketler olmak üzere tasarımlarına göre ikiye ayrılır:

#### 2.1. Klasik Paketler: havsfunc (AviSynth portları), mvsfunc, vb...
VapourSynth ilk yayınladığında halihazırda kullanılan yüzlerce Avisynth script'i bulunuyordu ve bu script'lerin VapourSynth'te nasıl kullanılacakları probleminin çözülmesi gerekiyordu. Böyle bir zamanda, AviSynth scriptleri iki ayrı paket içinde VapourSynth'e port edildi. Bunlardan ilki, `havsfunc` paketinde (HolyWu's AviSynth Functions), HolyWu isimli geliştirici, Avisynth'e ait önemli onlarca hazır script'i Python'a çevirdi ve `havsfunc.py` isimli dev dosyanın içinde topladı. Böylece artık onlarca satır kod yazmadan `haf.QTGMC(clip)` yazarak eski Avisynth'e ait QTGMC filtresi ve daha onlarca filtre VapourSynth'ten artık kullanılabilir hale geldi.

::: {.callout-note title="havsfunc GitHub Sayfası"}
havsfunc'a [havsfunc GitHub Sayfası](https://github.com/HomeOfVapourSynthEvolution/havsfunc)'ndan erişilebilir.
:::

Diğer yandan, aynı dönemde mvsfunc isimli geliştirici mvsfunc isimli paketi geliştirdi. Bu paket, `mvsfunc.py` isimli dosya kullanıcıların alt-seviye işlemlerle ilgilenmeden renk uzayı dönüşümleri, bit derinliği ayarları ve BM3D gibi zorlu gürültü temizleyicilerini kolayca kullanabilmelerini sağladı.

Zaman içinde, VapourSynth ile yapılan video encoding işlemleri, geliştirme ortamlarını doğrudan Python Programlama Dili'nin içine kurmuş olmalarının önemli bir faydasını gördüler. Programlama paradigmaları ve prensiplerinden faydalanmak şeklinde kendini gösteren bu fayda 2000'lerde yazılan Avisynth script'lerinin ve VapourSynth'e port edilen yukarıda anlatılan paketlerin zayıf yönlerini daha belirgin şekilde hissettirdi.
  
##### Eski Script ve Paketlerin Zayıf Yönleri Nelerdi?

- **Tek parça (Monolitik) yapı:** `havsfunc.py` içinde birbiriyle alakasız onlarca filtre (deinterlace, denoise, sharpen, dehalo...) aynı 5.000 satırlık dosyada üst üste yığılmıştı. Sadece küçük bir filtreye ihtiyacın olsa bile tüm dosyayı taşıyordun.
- **Eski AviSynth Script Kod Yazım Alışkanlıkları:** Kodlar Python'un ve modern programlama dillerinin temel özelliklerinden (sınıflar, tür tanımları) faydalanmak yerine, eski AviSynth fonksiyonlarının birebir çevirisi gibi yazılmıştı. Bu yüzden VS Code gibi bir editörde açıldıklarında hangi parametrenin ne aldığı ile ilgili ciddi zorluk yaşanıyordu.
- **Kod Bakım Zorluğu:** Tek bir geliştiriciye ait olduklarından güncellenme ve hata ayıklama zorlaştı.

Bu aşamada [JET (Jaded Encoding Thaumaturgy)](https://github.com/Jaded-Encoding-Thaumaturgy) encoder ekibi işte VapourSynth'in ilk dönemine ait bu klasik paketleri modern yazılım mühendisliği ile baştan kurguladı.

#### 2.2. Modern Paketler

(JET — Jaded Encoding Thaumaturgy) tarafından geliştirilen `vstools`, `vsdenoise`, `vsdeband`, `vsdehalo`, `vsmasktools`, `vsscale` gibi tür tanımları yapılmış ve aktif geliştirilen modüler paketler.


## VSRepo Nedir?
VSRepo, VapourSynth eklentilerini (.dll / binary plugin'ler) ve yardımcı Python script'lerini tek komutla indirip kurmaya, güncellemeye ve bağımlılıklarını yönetmeye yarayan resmi, durumsuz (stateless) bir paket yöneticisi ve paket deposudur. VapourSynth'in yaratıcısı Fredrik Mellbin (Myrsloik) tarafından tasarlanıp geliştirilmiştir. İlk olarak 11 Temmuz 2018'de Doom9 forumunda [VSRepo - the official easy plugin manager](https://forum.doom9.org/showthread.php?p=1846537) başlığıyla topluluğa sunulmuş, 22 Temmuz 2018'de resmi VapourSynth blogunda [VSRepo - A simple package repository for VapourSynth](https://www.vapoursynth.com/2018/07/22/vsrepo-a-simple-package-repository-for-vapoursynth) yazısıyla duyurulmuştur.

AviSynth döneminden miras kalan en büyük problem, eklenti kurulumunun tamamen manuel ve dağınık olmasıydı. VSRepo; 

* DLL arama ve doğru dizine kopyalama
* bağımlılık cehennemini (dependency hell) otomatik olarak çözme
* Versiyon takibi ve güncelleme

problemlerini çözmek için ortaya çıkmıştır.




::: {.callout-note title="VSRepo'nun Gelişimi ve Geleceği"}
VSRepo ilk yayınlandığında, Windows kurulumu için kurulumla birlikte gelen bir vsrepo.py script'i olarak çalışıyordu. VapourSynth R74'ten itibaren CSRepo, pip ortamına taşındı ve PyPI üzerinden kurulabilen bir paket (pip install vsrepo - v2.0+) haline geldi.

Fredrik Mellbin, uzun vadede tüm eklenti ve script'lerin doğrudan pip üzerinden dağıtılmasını ve VSRepo'nun zamanla devreden çıkmasını hedeflediğini açıklamıştır. Ancak pek çok klasik C++ eklentisi henüz PyPI paketine dönüşmediği için, VSRepo bugün hala modern Python ortamı ile klasik VapourSynth eklentileri arasında aracı görevi görmektedir.
:::




::: {.callout-note title="Linux Kullanıcıları İçin Not"}
Resmi VSRepo veritabanı ağırlıklı olarak Windows için derlenmiş eklentiler (`.dll`) ve platformdan bağımsız Python script'leri için tasarlanmıştır. Bu nedenle `vsrepo install lsmas` gibi komutlar Linux'te hazır derlenmiş `.so` eklentilerini indirmez. Linux ortamında `lsmas` veya `ffms2` gibi C++ eklentilerini kullanılan Linux dağıtımına ait paket yöneticisi ile (`apt`, `pacman`/AUR vb.), kaynak koddan derleyerek ya da R74+ sonrası gelen `pip` paketleri ile kurmak gerekir.
:::
