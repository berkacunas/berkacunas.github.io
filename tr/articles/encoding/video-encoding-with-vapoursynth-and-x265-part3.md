---
title: "VapourSynth ve x265 ile Video Encoding - Bölüm 3: Çekirdek VapourSynth Kütüphanesi"
owner: "Berk Acunas"
version: "1.0"
created-on: "2026-12-18"
last-edited: "2026-12-18"
format:
  html:
    include-in-header:
      - text: |
        #   <meta property="og:image" content="https://berkacunas.github.io/assets/images/encoding/video-encoding-with-vapoursynth-and-x265/part3/cover-of-core-vapoursynth-library.jpeg">
---

![](/assets/images/encoding/video-encoding-with-vapoursynth-and-x265/part3/cover-of-core-vapoursynth-library.jpeg)

## core Kütüphanesi
VapourSynth kendi yerleşik, `core` isimli çekirdek (built-in) kütüphanesi ile birlikte gelir. Ancak bu kütüphane ile, harici plugin'ler kullanılmadan tek bir .mp4 ya da .mkv dosyasını bile açmak mümkün değildir. Bu bilinçli bir tasarım kararıdır. VapourSynth hafif ve modüler olması için tasarlanmıştır. Asıl işi plugin'lere bırakır.

![](/assets/images/encoding/video-encoding-with-vapoursynth-and-x265/part3/vs-core-architecture.jpeg)

## VapourSynth Script Dosyası
VapourSynth script dosyaları `.vpy` uzantısı ile isimlendirilir. Önceden oluşturduğumuz Python sanal ortamında test amaçlı, proje kök dizininde .vpy uzantılı bir dosya oluşturup yerleşik core kütüphanesini bu dosya içine dahil edelim.

core kütüphanesi konvansiyonel olarak iki farklı şekilde koda eklenebilir. Tercih programcıya aittir.

```python
import vapoursynth as vs
core = vs.core
```

Ya da doğrudan:

```python
from vapoursynth import core
```

Çalıştırdığımızda hata vermediyse sanal ortamımız VapourSynth script'i geliştirmeye tamamen hazır demektir. 

Aslında, adet olduğu üzere burada ekrana "Hello VapourSynth!" basan bir script yazıp çalıştırmamız gerekirdi. "Hello VapourSynth!" script'ini bu yazıda gene yazacağız ancak bu yazının sonunda yazacağız çünkü VapourSynth ile Merhaba yazısını komut satırına değil boş bir klibe yazacağız ve bunun için aşağıdaki konuları da işlememiz gerekiyor.

## Programcı Bakış Açısı ile Çekirdek Kütüphane Tasarımı ve core Nesnesi
core aslında gerçek türü `_CoreProxy` olan bir singleton proxy nesnesidir. core nesnesi, kendi üzerinden attribute olarak çağrıldıklarında `__getattr__` ile dinamik olarak döndürülen `Plugin` türünden `core.std`, `core.resize` ve `core.text` eklenti nesnelerine sahiptir.

`core.std.Crop` ve `core.resize.Bicubic` ise `Plugin` nesnesi üzerinden dinamik olarak üretilen, `Function` türünden çağrılabilir (callable) filtre nesneleridir.

Bunları bilmek, VapourSynth script'i yazarken aşağıdaki hatalar meydana geldiğinde hatayı anlamak için önemlidir.

```python
from vapoursynth.core import std        # Hata
from vapoursynth.core.std import Crop   # Hata
```

core bir nesne olduğundan elemanlarına (attribute'lerine) nokta operatörüyle erişilmelidir. 

Aşağıdaki ilk VapourSynth script'imiz ile bunu doğrulayabiliriz. Proje klasöründe `print_core_attributes_types.vpy` isminde bir dosya açalım ve aşağıdaki kodu içine yazalım.

```python
import vapoursynth as vs

print(type(vs), type(vs.core), type(vs.core.std), type(vs.core.std.Crop), sep='\n')
```

Script çalıştırıldığında aşağıdaki çıktıyı döndürecektir.

```text
<class 'module'>
<class 'vapoursynth._CoreProxy'>
<class 'vapoursynth.Plugin'>
<class 'vapoursynth.Function'>
```

::: {.callout-note title="VSCode IDE ve .vpy Uzantısı"}
VS Code gibi bir IDE ile ilk kez `.vpy` dosyasını `F5` ile çalıştırdığımızda Python eklentisi henüz aktive olmadığından dosya tanınmayabilir ve çalışmayabilir. Uzantıyı geçici olarak `.py` olarak değiştirip bir Python script'i olarak çalıştırabiliriz. Daha sonra, bir defa başarı ile çalıştıktan sonra uzantı mutlaka yeniden .vpy yapılmalıdır. (ya da komut satırından doğrudan `python <dosya_adı>.vpy` komutuyla sorunsuz çalışacaktır)

Kalıcı çözüm için IDE ayarlarında `*.vpy` uzantısını Python ile ilişkilendirmemiz gerekir ya da .vscode dizini altında settings.json dosyasına aşağıdaki ayarı yazabiliriz:

```json
"files.associations": {
  "*.vpy": "python"
}
```
:::

Özetle Python tarafında elimizde bir Cython modülü (vapoursynth), onun içinde bir singleton proxy nesnesi (core) ve o nesnenin `__getattr__` ile C++ çekirdeğine bağladığı dinamik Plugin / Function nesneleri vardır.

## core İçindeki Plugin Kütüphaneleri
Genel bir fikir vermesi için yerleşik çekirdek VapourSynth kütüphanesi aşağıdakileri içerir.

| Ad Alanı | Kapsamı | Örnek İşlemler |
| --- | --- | --- |
| **`core.std`** | Temel video işleme, kurgu, maskeleme ve piksel matematiği | `BlankClip` (sentetik tuval/video üretme), `Trim` (kesme), `Crop` (kırpma), `AddBorders`, `StackHorizontal`/`StackVertical` (A/B karşılaştırma), `ShufflePlanes` (renk kanalları), `Levels`, `Convolution`, `Median`, `BoxBlur`, `MaskedMerge`, `Expr` (özel piksel formülleri), `FrameEval` / `ModifyFrame` (kare bazlı dinamik Python mantığı). |
| **`core.resize`** | Yüksek hassasiyetli ölçekleme ve renk/bit dönüşümü (`zimg` motoru) | `Bicubic`, `Spline36`, `Lanczos`, `Point` ile yeniden boyutlandırma; 8-bit → 16-bit → 10-bit dönüşümleri, dithering, RGB ↔ YUV ve renk uzayı (BT.709, BT.2020 vb.) dönüşümleri. |
| **`core.text`** | Görüntü üzerine temel bilgi ve metin yazdırma | `Text`, `FrameNum` (kare numarası), `ClipInfo` (çözünürlük/format bilgisi), `FrameProps` (kare metadata'ları). |

Buraya kadar yerleşik VapourSynth kütüphanesinin hafif ve modüler olduğunu, bunun karşılığında bu kütüphane ile bir dosya bile açamadığımızı gördük. VapourSynth ile yapılabilecek işlemlerin çok büyük bir bölümü VapourSynth için geliştirilmiş harici plugin'lerle yapılır. VapourSynth bu konuda öncülü AviSynth'in mirasını almış ve bunun üzerine geliştirmiştir. Çok zengin ve güçlü algoritmalardan oluşan ve topluluk tarafından aktif olarak geliştirilen plugin arşivi bulunur.

## "Hello VapourSynth!" Programı

Bilmediğimiz yerleri şimdilik görmezden gelebiliriz. Proje klasöründe hello_vapoursynth.vpy adında bir dosya oluşturup aşağıdaki kodu yazalım.

```python
import vapoursynth as vs

core = vs.core

clip = core.std.BlankClip(width=640, height=360, format=vs.YUV420P8, length=120, fpsnum=24, fpsden=1)
clip = core.text.Text(clip, text="Hello VapourSynth!", alignment=5, scale=2)

clip.set_output()
```

Programı çalıştırmak için sistemimizde vlc, ffmpeg ile kurulan ffplay ya da mpv gibi bir oynatıcının bulunması gerekir. Komut satırından aşağıda kendi oynatıcımıza uyan komutu çalıştıralım.

::: {.panel-tabset group="player"}
## ffplay
```bash
vspipe -c y4m hello_vapoursynth.vpy - | ffplay -i -
```

## vlc
```bash
vspipe -c y4m hello_vapoursynth.vpy - | "C:\Program Files\VideoLAN\VLC\vlc.exe" -
```

## mpv
```bash
vspipe -c y4m hello_vapoursynth.vpy - | mpv -
```
:::

![](/assets/images/encoding/video-encoding-with-vapoursynth-and-x265/part3/ffplay_hello_vapoursynth.png)

---

Bölüm 4'te VSRepo ile tanışacağız ve ardından harici plugin'lere giriş yapacağız.

---

v1.0