---
title: "VapourSynth ve x265 ile Video Encoding - Bölüm 5: VapourSynth Eklentilerinin Kullanımı"
owner: "Berk Acunas"
version: "1.0"
created-on: "2026-12-24"
last-edited: "2026-12-24"
format:
  html:
    include-in-header:
      - text: |
          <meta property="og:image" content="https://berkacunas.github.io/assets/images/encoding/video-encoding-with-vapoursynth-and-x265/part3/cover-of-vsrepo.jpeg">
---

## 2. Başlıca Plugin Kategorileri

| Kategori | Ne İşe Yarar? | Öne Çıkan Plugin'ler |
| --- | --- | --- |
| **Kaynak Okuyucular (Source)** | `.mkv`, `.mp4`, `.m2ts` gibi dosyaları indeksleyip kare hassasiyetiyle (frame-accurate) belleğe alır. | `lsmas` (L-SMASH-Works), `bestsource` (en tutarlı kare doğruluğu, yavaş ilk indeksleme), `ffms2`, `dgdecodenv` (NVIDIA donanım çözücülü) |
| **Gürültü Temizleme (Denoising)** | Hareket telafisi veya frekans analiziyle film greni ve dijital kumlanmayı temizler. | `mvtools` (hareket vektörleri), `bm3d` / `bm3dcuda` / `bm3dhip`, `dfttest`, `knlmeanscl` / `nlm_ispc` |
| **Deinterlacing & IVTC** | Taramalı (interlaced) TV/DVD kayıtlarını aşamalı (progressive) hale getirir veya 3:2 pulldown'ı geri alır. | `znedi3` / `nnedi3cl`, `eedi3`, `bwdif`, `vivtc`, `tivtc` |
| **Debanding & Restorasyon** | Renk geçişlerindeki bantlanmayı (banding) giderir, eski ölçeklemeleri geri alır, keskinleştirir. | `neo_f3kdb`, `libplacebo` (Vulkan tabanlı deband/tonemap/scale), `descale`, `cas`, `fmtconv` |
| **Altyazı & Metin** | `.ass`/`.srt` veya PGS/VobSub altyazılarını videoya kalıcı olarak (hardsub) işler. | `subtext` (libass tabanlı), `vsfiltermod` |
| **İleri Hesaplama & Yapay Zekâ** | Özel piksel ifadelerini LLVM ile derler veya sinir ağı modellerini çalıştırır. | `akarin` (çok hızlı `Expr` ve yardımcılar), `vs-mlrt` (TensorRT / ONNX / OpenVINO / ncnn ile AI büyütme ve temizleme) |

## AutoLoad Klasörü

```python
import vapoursynth

core = vs.core
```

Bir VapourSynth script dosyasının ilk satırlarında core nesnesi tanımlandığında VapourSynth çekirdeği başlatılır. Çekirdek her başlatıldığında otomatik olarak taranan özel eklenti klasörüne `autoload` klasörü denilir. Bu klasörün içinde bulunan tüm native eklenti dosyaları (`.dll`, `.so` dosyaları) `core.<namespace>` altına yüklenir.

### Nerede Bulunur?

Konumu işletim sistemine ve kurulum şekline göre değişiklik gösterir:

| | | 
* **Windows (Kullanıcı):** `%APPDATA%\VapourSynth\plugins64`
* **Windows (Sistem):** `C:\Program Files\VapourSynth\plugins`
* **Windows (Portable / `.venv` kurulumu):** `vapoursynth` paketinin veya taşınabilir klasörün içindeki `vs-plugins` / `plugins` dizini
* **Linux:** Genellikle `/usr/lib/vapoursynth`, `/usr/local/lib/vapoursynth` veya `~/.local/lib/vapoursynth` *(ek yollar `vapoursynth.conf` ile tanımlanabilir)*

## core.std.LoadPlugin Fonksiyonu
VapourSynth çekirdek kütüphanesinde bulunan LoadPlugin fonksiyonu isminden de anlaşılacağı gibi plugin yüklemekten sorumludur. LoadPlugin fonksiyonu yalnızca, bir önceki bölümde anlatılan native plugin'leri yüklemekte kullanılır. Klasik ve modern Python paketlerini yükleyemez.

Parametrik yapısı aşağıdaki gibidir:

```python
core.std.LoadPlugin(path: str | bytes, altsearchpath: bool = False, forcens: str | None = None) -> None
```

::: {.callout-note title="VapourSynth C API"} VapourSynth C API karşılığı şöyledir:

```c
path:data;altsearchpath:int:opt;forcens:data:opt;
```

Sanal ortamda `print(core.std.LoadPlugin.signature)` çalıştırılarak C API fonksiyon imzası elde edilebilir. 
:::

Fonksiyonun birinci parametresi koda yüklenecek, derlenmiş native eklenti dosyasının (.dll, .so, .dylib) yolunu alır. Sonraki parametreler, varsayılan değere sahiptir ve kullanımları opsiyoneldir. 

Fonksiyonun bool türden altsearchpath isimli ikinci parametresi ile, ilk parametre ile yüklenen plugin'in bağımlı olduğu ek kütüphaneler varsa bu kütüphanelerin ilk parametrede girilen adreste aranmaları sağlanır. Varsayılan değeri False'tur. Bağımlılıkların plugin ile aynı klasörde aranması bazı eklentiler için zorunlu olabilir. Bu eklentilerde, kendi eklenti klasörlerinde ek kütüphane dosyaları bulunabilir (Örneğin, libfftw3f-3.dll, OpenCL/CUDA ya da derleyici runtime dll'leri). Eğer, fonksiyonun altsearchpath isimli ikinci parametresine False varsayılan değeri atanırsa, Windows bu bağımlı dll'leri python.exe klasöründe ya da sistem PATH'inde arar; bulamazsa plugin yüklenemez. altsearchpath parametresine True değeri geçildiğinde Windows bağımlılıkları önce plugin'in kendi klasöründe arar, bulamazsa sistem klasörlerine ve PATH'e bakar.

::: {.callout-note title="Sistem Programcısı Notu"}
İkinci parametreye True değeri geçildiğinde VapourSynth, Windows API'sindeki `LoadLibraryExW` çağrısına `LOAD_WITH_ALTERED_SEARCH_PATH` bayrağını ekler. 
:::

::: {.callout-warning title="Mutlak Yol Kullanımı"} Windows'ta `LOAD_WITH_ALTERED_SEARCH_PATH` bayrağı yalnızca path mutlak yol (absolute path) olduğunda çalışır, göreli yol (relative path) kullanılırsa fonksiyonun davranışı tanımlanmamıştır.
:::

::: {.callout-warning title="İşletim Sistemine Özgü Fark"} 
LoadPlugin fonksiyonun ikinci parametresi yalnızca Windows İşletim Sisteminde çalışır. Linux'te (ya da MacOS'ta) çalışmaz.
:::

Fonksiyonun str türden forcens isimli üçüncü parametresi, yüklenen eklentinin isim çakışması riski varsa bu problem çözmeyi amaçlar. Her native eklenti, kendi C, C++, Rust kaynak kodunda tanımlı varsayılan bir isim alanıyla (namespace) çekirdeğe kaydolur. İki farklı eklenti aynı namespace ismini kullanıyorsa çekirdek çakışma hatası verir. forcens parametresi, eklentinin farklı bir isim ile yüklenmesini sağlar.

### Örnek Kullanımı

L-SMASH-Works plugin'i video dosyalarını açmak için kullanılan native plugin'lerden biridir. Bu plugin [GitHub Releases](https://github.com/HomeOfAviSynthPlusEvolution/L-SMASH-Works/releases) .dll dosyası olarak indirilebilir. İndirilen .7z paketi içinden `LSMASHSource.dll` isminde bir dosya olarak çıkar. Bilgisayarımızda, Native VapourSynth Plugin'lerimize ait .dll'leri toplayacağımız bir klasör yaratabiliriz. Örneğin, C:\vs-libs ismindeki bu klasörün içine LSMASHSource.dll dosyasını kopyalayalım. C:\video-files altında da video.mkv adında VapourSynth script'imizle açacağımız ilk .mkv uzantılı video dosyamız yer alsın.

```python
core.std.LoadPlugin(path=r"C:\vs-libs\LSMASHSource.dll", altsearchpath=False, forcens="my_lsmas")
clip = core.my_lsmas.LWLibavSource(source=r"C:\video-files\video.mkv")
```

Video dosyasını açtık ve clip nesnesine yükledik.

---

vsrepo ise hem native eklentileri hem de klasik Python paketlerini kurar. Modern Python paketleri (JET vb.) pip install ile kurulur.
En sade ayrım şu:
Diske kurmak için: vsrepo (native + klasik Python) veya pip (modern Python) ya da manuel indirme.
Kodun içine almak için: Native ise LoadPlugin (veya otomatik yükleme), Python paketi ise normal import.













---

## Eklentilerin Koda Eklenmesi
VapourSynth eklentilerinin sisteme kurulumları ve kodun içine yüklenmeleri eklentiden eklentiye farklılıklar gösterebilir. Ait oldukları gruba göre farklı şekillerde eklenirler.

### Native Plugin'ler

#### Kurulum

Native plugin'ler aşağıdaki yöntemlerden biri kullanılarak sisteme kurulurlar:

- vsrepo (ileride anlatılacak) ile
- GitHub Releases'dan kurulum dosyası ya da .dll/.so dosyası ile
- Linux sistemlerde sistem paket yöneticisi ile kaynak koddan derlenerek

sisteme kurulurlar. 


#### Koda Yükleme

1. **Native Plugin'ler (`.dll` / `.so` / `.dylib`)**
* **Kurulum:** `vsrepo`, manuel indirme (GitHub Releases vb.) veya Linux/macOS'ta sistem paket yöneticisi / kaynak koddan derleme.
* **Koda Yükleme:** Autoload klasöründeyse otomatik (doğrudan `core.<namespace>`), farklı bir klasördeyse `core.std.LoadPlugin()` veya `core.std.LoadAllPlugins()`.


2. **Klasik Python Paketleri (`havsfunc`, `mvsfunc` vb.)**
* **Kurulum:** `vsrepo` veya GitHub'dan `.py` dosyasını manuel indirip proje/`site-packages` dizinine kopyalama.
* **Koda Yükleme:** Standart Python `import` komutu (`import havsfunc as haf`). *(`LoadPlugin` çalışmaz.)*


3. **Modern Python Paketleri (JET: `vstools`, `vsdenoise`, `vsscale` vb.)**
* **Kurulum:** Python paket yöneticisi (`pip install`, `uv` vb.).
* **Koda Yükleme:** Standart Python `import` komutu (`from vstools import ...`). *(`LoadPlugin` çalışmaz.)*