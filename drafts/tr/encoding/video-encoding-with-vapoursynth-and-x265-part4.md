---
title: "VapourSynth ve x265 ile Video Encoding - Bölüm 4: vsrepo"
owner: "Berk Acunas"
version: "1.0"
last-edited: "2026-12-15"
format:
  html:
    include-in-header:
      - text: |
          <meta property="og:image" content="https://berkacunas.github.io/assets/images/encoding/video-encoding-with-vapoursynth-and-x265/part3/cover-of-vsrepo.jpeg">
---
## Eklentiler
VapourSynth eklentileri, bilinçli olarak vs.core çekirdeğinin dışında bıraktığı video okuma, video restorasyon ve ileri seviye görüntü işleme algoritmalarını içeren modüler bileşenlerdir. `Doğal (native)` eklentiler ve `Python Script Paketleri` olarak ikiye ayrılırlar.

1. Doğal (Native) Eklentiler
Bu eklentiler C, C++, Rust ya da Zig ile yazılıp derlenmiş (`.dll / .so` uzantılı) dinamik kütüphanelerdir. Çekirdekle doğrudan VaporSynth C API'si üzerinden iletişim kurarlar. Yüklendiklerinde `core.<namespace>` altında (örneğin `core.lsmas`, `core.bm3d` gibi) yer alırlar.

2. Python Script Paketleri
Tek bir iş yapmazlar. Karmaşık iş akışlarını, birden fazla native eklenti ve çekirdek fonksiyonunu kullanılarak sarmalayıp tek bir fonksiyon ile arayüzünü sunan Python script kütüphaneleridir.




Kendi başlarına piksel işlemezler; birden fazla yerel eklentiyi ve çekirdek fonksiyonunu bir araya getirip karmaşık iş akışlarını tek fonksiyona indirgeyen üst seviye Python kütüphaneleridir. Örneğin tek satırda çağrılan QTGMC veya SMDegrain arka planda mvtools, nnedi3, fmtconv gibi onlarca yerel eklentiyi koordine eder.

    Klasik paketler: havsfunc (AviSynth efsanelerinin portları), mvsfunc.

    Modern ekosistem (JET — Jaded Encoding Thaumaturgy): vstools, vsdenoise, vsdeband, vsdehalo, vsmasktools, vsscale gibi daha sıkı tiplenmiş ve aktif geliştirilen modüler paketler.



VapourSynth eklentileri, çekirdeğin (vs.core) bilinçli olarak dışarıda bıraktığı video okuma, restorasyon ve ileri seviye görüntü işleme yeteneklerini sisteme kazandıran modüler bileşenlerdir. Ekosistem tek tip değildir; teknik olarak iki farklı katmandan oluşur.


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
