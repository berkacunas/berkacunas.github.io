---
title: "VapourSynth ve x265 ile Video Encoding - Bölüm 4: VapourSynth Eklentilerinin Tarihçesi"
owner: "Berk Acunas"
version: "1.0"
created-on: "2026-12-15"
last-edited: "2026-12-24"
format:
  html:
    include-in-header:
      - text: |
        #   <meta property="og:image" content="https://berkacunas.github.io/assets/images/encoding/video-encoding-with-vapoursynth-and-x265/part4/cover-of-history-of-vsplugins.jpeg">
---

![](/assets/images/encoding/video-encoding-with-vapoursynth-and-x265/part4/cover-of-history-of-vsplugins.jpeg)

Video okuma, restorasyon, denoising, filtering ve ileri seviye görüntü işleme gibi işlemler için VapourSynth topluluğu tarafından aktif olarak geliştirilen eklentiler kullanılır. Eklentiler, **doğal (`native`) eklentiler** ve **Python script paketleri** olarak iki ana gruba ayrılır.

## 1. Doğal (Native) Eklentiler
Bu eklentiler C, C++, Rust ya da Zig dilleri ile yazılıp derlenmiş (`.dll / .so` uzantılı) dinamik kütüphane dosyalarından oluşur. `vs.core` ile doğrudan VapourSynth C API'si üzerinden konuşurlar. Koda eklendiklerinde `core.<namespace>` altına kendilerini kaydederler ve bu şekilde erişilirler (örneğin `core.lsmas`, `core.bm3d`).

## 2. Python Script Paketleri
Bu paketler, native eklentiler gibi tek bir iş yapmak yerine, birden çok native eklenti ve fonksiyonları kullanarak iş süreçlerini sarmalarlar ve kullanıcıya üst-seviye Python fonksiyonları sunarlar. Örneğin, `QTGMC` ya da `SMDegrain`; arka planda `mvtools`, `nnedi3`, `fmtconv` gibi birçok `native` eklentiyi kullanırlar. Script paketleri, paketlerin gelişim süreci devam ederken bulundukları döneme göre, klasik ve modern paketler olmak üzere iki gruba ayrılır.

### 2.1. Klasik Paketler: havsfunc (Avisynth portları), mvsfunc ve diğer port'lar
VapourSynth ilk yayınlandığında, o gün kullanımda yüzlerce Avisynth script'i bulunuyordu. Bu script'lerin VapourSynth'e nasıl taşınacakları probleminin çözülmesi gerekiyordu. Böyle bir dönemde, Avisynth script'leri iki ayrı büyük paket içinde VapourSynth'e port edildi. 

#### **havsfunc**
Bunlardan ilki `havsfunc` paketi (HolyWu's Avisynth Functions), HolyWu isimli geliştirici tarafından port edildi. HolyWu, Avisynth'e ait onlarca hazır script'i Python'a çevirdi ve `havsfunc.py` isimli dev bir dosyanın içinde topladı. Böylece, artık onlarca satır kod yazmadan sadece `haf.QTGMC(clip)` fonksiyonunu çağırarak eski Avisynth'e ait QTGMC filtresi ve diğer Avisynth filtrelerinin önemli bir bölümü VapourSynth üzerinde kullanılabilir hale geldi.

::: {.callout-note title="havsfunc GitHub Sayfası"}
havsfunc'a [havsfunc GitHub Sayfası](https://github.com/HomeOfVapourSynthEvolution/havsfunc) üzerinden erişilebilir.

havsfunc geliştiricisi, Kasım 2025'te havsfunc.py dosyasındaki fonksiyonların tamamına yakınını dosyadan kaldırarak depoyu sadeleştirmişti. Eski monolitik versiyon deponun geçmiş release'lerinde halen bulunmaktadır.
:::

::: {.callout-note title="Eski havsfunc.py Dosyasına Online Erişim"}
Eğer havsfunc.py dosyasının eski dev dosya halini görmek isterseniz GitHub deposu üzerinden bu dosyaya erişmek mümkün. Bunun için, deponun eski release/tag'lerine ulaşmak gerekiyor. Örneğin, havsfunc.py'nin eski halini içeren r31 versiyonuna aşağıdaki linkten ulaşılabilir.

[r31/havsfunc.py](https://github.com/HomeOfVapourSynthEvolution/havsfunc/blob/r31/havsfunc.py)
:::


::: {.callout-note title="Eski havsfunc.py Dosyasına Yerelde Erişim"}
Eğer dosyayı bilgisayarınıza indirmek isterseniz depoyu klonlamanız gerekir.

```bash
git clone https://github.com/HomeOfVapourSynthEvolution/havsfunc.git
cd havsfunc
```

Sonra r31 versiyonuna gidelim.

```bash
git checkout r31
```

Şimdi dizin içindeki havsfunc.py dosyasını bir kod/metin editöründe açarak dosyanın eski halini bilgisayarınızda inceleyebilirsiniz.
:::

#### **mvsfunc**
Diğer yandan, aynı dönemde mawen1250 isimli geliştirici `mvsfunc` isimli paketi geliştirdi. Bu paketin içerdiği `mvsfunc.py` isimli dosya ile kullanıcılar, alt-seviye işlemlerle uğraşmadan renk uzayı dönüşümleri, bit derinliği ayarları ve BM3D gibi gürültü temizleyicileri VapourSynth üzerinde kolayca kullanabilir hale geldiler.



::: {.callout-note title="mvsfunc GitHub Sayfası"}
mvsfunc'a [mvsfunc GitHub Sayfası](https://github.com/HomeOfVapourSynthEvolution/mvsfunc) üzerinden erişilebilir.
:::

::: {.callout-note title="Eski mvsfunc.py Dosyasına Online Erişim"}
Modern paketlerin gelişmesi ve dominant hale gelmesi ile mvsfunc paketinin, havsfunc paketinde olduğu gibi geliştiricisi tarafından içi boşaltılmadı ancak artık geliştirilmiyor. Son versiyonu r10 ismi ile 2023'te yayınlandı.

[mvsfunc.py dosyası](https://github.com/HomeOfVapourSynthEvolution/mvsfunc/blob/master/mvsfunc/mvsfunc.py)
:::

Zamanla, VapourSynth ile Python programlama dili kullanılarak yapılan video encoding işlemleri, geliştirme ortamlarını doğrudan modern bir programlama dilinin içine kurmuş olmalarının faydalarını gördüler. Yazılım mühendisliğinin yazılım geliştirme süreçlerine ait paradigmaları, VapourSynth ile video encoding dünyasına sızmış oldu. Böylece, 2000'lerde yazılan Avisynth script'lerinin ve VapourSynth'e port edilen ilk nesil script paketlerinin zayıf yönleri daha belirgin şekilde açığa çıktı.
  
#### Eski Script ve Paketlerin Zayıf Yönleri Nelerdi?

- **Tek parça (Monolitik) yapı:** `havsfunc.py` içinde birbiriyle ilgisi bulunmayan onlarca filtre (deinterlace, denoise, sharpen, dehalo...) aynı 5000 satırlık dosyada bir arada bulunuyordu. Tek bir filtre için bile tüm dosya gerekiyordu.

- **Eski Avisynth Script Kod Yazım Alışkanlıkları:** Kod, programlama dillerine ait temel araçları (sınıflar, tür tanımları) kullanmak yerine eski Avisynth fonksiyonlarının birebir çevirisi gibi yazılmıştı. Bu yüzden, VS Code gibi bir editörde açıldıklarında fonksiyonların hangi parametrelerinin ne türden değerler aldıkları ile ilgili büyük zorluklar yaşanıyordu.

- **Kod Bakım Zorluğu:** Tüm kod tek bir geliştiriciye ait olduğundan güncellenme ve hata ayıklama sürecinde zorluklar vardı.

Bu aşamada JET (Jaded Encoding Thaumaturgy) encoder ekibi, VapourSynth'in ilk dönemine ait bu eski nesil klasik paketleri modern yazılım mühendisliği kuralları ile yeniden kurguladı.

### 2.2. Modern Paketler

Modern paketler [JET (Jaded Encoding Thaumaturgy)](https://github.com/Jaded-Encoding-Thaumaturgy) grubu tarafından geliştirildi. Bu aşamada, eski Avisynth script'lerinden modern programlama paradigmalarına tam geçiş sağlandı. JET grubu geliştirdiği paketleri `vstools`, `vsdenoise`, `vsdeband`, `vsdehalo`, `vsmasktools`, `vsscale` şeklinde isimlendirdi. Bu paketler tam olgunluğa sahip bir Python paketinin tüm özelliklerine sahiptir. Günümüzde aktif olarak geliştirilmektedirler.

## Eski (Klasik) ve Yeni (Modern) Nesillerin Karşılaştırması

İki nesili aşağıdaki şekilde karşılaştırılabilir:

| Özellik | Eski Nesil (`havsfunc` / `mvsfunc`) | Modern Nesil (`JET` Paketleri) |
| --- | --- | --- |
| **Paket Tasarımı** | Tüm script'lerin tek bir büyük `.py` dosyasında yer aldığı monolitik yapı | Her işin ayrı pakete bölündüğü modüler yapı (`vsdenoise`, `vsscale`, `vsdeband`, `vstools`) |
| **Kurulum** | Dosyayı indirip kopyalama veya `vsrepo` | Python paket yöneticisi ile kurulum: `pip install` |
| **Kod Tasarımı** | Fonksiyonlar, zayıf tür bilgisi | Nesne yönelimli (sınıflar / arayüzler), tam tür güvenliği ve IDE otomatik tamamlama |
| **Görevi** | Native eklentiler kullanılarak yapılan alt-seviye işlemleri sarmalayıp üst-seviye arayüz sunmak | Aynı görev, ancak daha temiz, güncel ve bakımı kolay bir tasarımla |

---
v0.1 beta