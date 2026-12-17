---
title: "VapourSynth ve x265 ile Video Encoding - Bölüm 2: Python Ortamında VapourSynth Kurulumu"
owner: "Berk Acunas"
version: "1.0"
last-edited: "2026-12-17"
format:
  html:
    include-in-header:
      - text: |
          <meta property="og:image" content="https://berkacunas.github.io/assets/images/encoding/video-encoding-with-vapoursynth-and-x265/part2/cover-of-vapoursynth-installation-in-python-venv.jpeg">
---

![](/assets/images/encoding/video-encoding-with-vapoursynth-and-x265/part2/cover-of-vapoursynth-installation-in-python-venv.jpeg)

## Python ile Sanal Ortam Kurulumu
Bu yazıda paket yöneticisi ve sanal ortam aracı olarak, alternatiflerine kıyasla daha geniş bir çevre tarafından bilindiğini düşündüğüm `pip` ve `venv`'i kullanacağım. Böylece; `virtualenv`, `uv`, `poetry` gibi alternatif araçları tercih edenler burada yapacaklarımızın aynısını tercih ettikleri alternatif paket yöneticisi ve sanal ortam araçlarına uyarlamakta zorlanmayacaklardır.

### Python Kurulumu
Python [python.org/downloads](https://www.python.org/downloads/) adresinden indirilip kurulabilir.

### pip Kurulumu
Python kurulurken kurulum paketi içinde genellikle pip de kurulur. pip'in kurulup kurulmadığını komut satırından öğrenebiliriz.

```bash
python -m pip --version
```

Eğer kurulu değilse kurmak için aşağıdaki komut çalıştırılır:

```bash
python -m ensurepip --upgrade
```

Bazı durumlarda yukarıdaki komut ile pip kurulumunda sorun yaşanabilmektedir. Sorun yaşanması durumunda pip, Python kurulumundan bağımsız olarak, resmi kurulum script'i get-pip.py ile kurulabilir. İlk olarak kurulum script'i [https://bootstrap.pypa.io/get-pip.py](https://bootstrap.pypa.io/get-pip.py) adresinden indirilir ve komut satırından indirildiği dizine gidilerek aşağıdaki komut çalıştırılır.

```bash
python get-pip.py
```

pip versiyonu kontrol edildiğinde versiyon numarasını ekrana yazıyorsa artık pip sistemimize kurulmuştur.
```bash
python -m pip --version
```

### Sanal Ortam Kurulumu ve Çalıştırılması
venv, Python'un standard kütüphanesinde bulunan bir modül olduğundan Python kurulumu sırasında sisteme kurulur.

```bash
python -m venv --help
```

Artık venv ile VapourSynth kuracağımız sanal ortamı oluşturabiliriz. Sanal ortam ismi için .venv ismini kullanacağım.

```bash
python -m venv .venv
```

Kurulan sanal ortam aktifleştirelim. Sanal ortam Windows ve Linux sistemlerinde farklı şekilde aktifleştirilir.

::: {.panel-tabset group="os"}
## Windows (powershell)
```powershell
.\.venv\Scripts\activate
```

## Linux (bash)
```bash
source .venv/bin/activate
```
:::

Her iki sistemde de sanal ortamı kapatmak için aşağıdaki komut çalıştırılır. Komut zaten aktif durumdaki sanal ortam içinden çalıştırıldığından yol ifadesi yazmak gerekmez.

```bash
deactivate
```

Sanal Ortam artık hazır ve çalıştığına göre VapourSynth'i güvenle bu sanal ortamın içine kurabiliriz.

### VaporSynth Kurulumu

Sanal ortam aktifken aşağıdaki komutu çalıştıralım.

```bash
pip install vapoursynth
```

Kurulum tamamlandığında komut satırında `Successfully installed vapoursynth-82` yazısı görünür. (Sondaki 82 sayısı versiyon numarasıdır)

::: {.callout-warning title="Kurulum Şekli Hakkında"}
[VapourSynth resmi GitHub Releases](https://github.com/vapoursynth/vapoursynth/releases) sayfasında VapourSynth'in Windows için kurulum dosyası ve portable paketi bulunur. Biz bu çalışmamızda, VapourSynth'i Python sanal ortamı (`venv`) içine kurduğumuz yolu izleyeceğiz ve GitHub adresindeki kurulum ve portable pakete kesinlikle dokunmayacağız. .exe kurulumunda ve portable pakette, burada anlatılandan tamamen farklı bir işleyiş söz konusudur ve buradaki anlatım ile birlikte kullanılmaları, ileride plugin yükleyeceğimiz zaman çakışma yaşanmasına ve ileri seviye problemlerle vaktinden erken karşılaşılmasına neden olabilir.
:::

VapourSynth kurulduktan sonra `kurulum sonrası` (`post-install`) işlemlerin tamamlanması için aşağıdaki komutu çalıştıralım.

```bash
vapoursynth config
```

Bu komut Windows sistemlerde, `Visual Studio 2015–2026 Redistributable` paketi kurulu değilse kurulmasını isteyebilir.

Komutun çalışması başarı ile sonlandığında aşağıdaki gibi bir çıktı üretir.

```text
Configuration successfully written to 
C:\Users\<username>\AppData\Roaming\vapoursynth\vapoursynth.toml
```

Diğer uygulamaların VapourSynth kütüphanesine erişebilmesi için `VSSCRIPT_PATH` ortam değişkenini set etmek için aşağıdaki komut opsiyonel olarak çalıştırılabilir.

```bash
vapoursynth register-install
```

VapourSynth'in sanal ortama başarı ile kurulup kurulmadığını komut satırında edelim.

```bash
python -c "from vapoursynth import core; print(str(core))"
```

```text
python -c "from vapoursynth import core; print(str(core))"
VapourSynth Video Processing Library
Copyright (c) 2012-2026 Fredrik Mellbin
Core R82
API R4.3
Options: -
Number of Threads: 8
Max Cache Size: 12284
```

---

Bölüm 3'te VapourSynth paket yöneticisi ve paket deposu `VSRepo` ile devam edeceğiz.