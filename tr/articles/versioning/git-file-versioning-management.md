---
title: "Git Dosya Geçmişi Yönetimi: Log, Diff ve Restore Komutları"
owner: "Berk Acunas"
version: "1.0"
created-on: "2026-12-18"
last-edited: "2026-12-18"
format:
  html:
    include-in-header:
      - text: |
          # <meta property="og:image" content="https://berkacunas.github.io/assets/images/encoding/video-encoding-with-vapoursynth-and-x265/part3/cover-of-vsrepo.jpeg">
---

# Dosya Versiyon Geçmişi Listeleme

Git ile versiyonlanmış bir dosyanın tüm versiyonlarının listelenmesi için aşağıdaki komut kullanılır.

```bash
git log --oneline <filename>
```

Örnek çıktısı:

```text
a1b2c3d (HEAD -> main) Yazım hataları düzeltildi
e4f5g6h Giriş bölümü eklendi
9i8u7y6 İlk taslak
```

Çıktıda sol sıradaki değerler o commit'in hash numarasıdır ve dosyanın geçmiş versiyonlarına erişmek için o commit'in hash numarası kullanılır. Geri dönmek istediğimiz versiyonun hash numarasını bir kenara not alalım.

# Dosyanın Geçmiş bir Versiyonunun Okunması
Çalışma dizininde bulunan dosyanın önceden commit'lenmiş geçmiş bir versiyonunu değiştirmeden komut satırı üzerinde okumak için `git show` komutu kullanılır. Geçmiş versiyona o commit'in hash numarası ile erişilir. Bulunulan dizin `./` sentaksıyla komutta gösterilmelidir Sentaksı aşağıdaki gibidir:

```bash
git show <commit_hash>:./<filename>
```

Örneğin:

```bash
git show f21b051:./README.md
```

::: {.callout-note title="git show ve Çalışılan Dizin (Current Working Dir)"}
git show komutu yalnızca çalışılan dizindeki dosyalar üzerinde kullanılabilir. Yol ifadesi (path) girildiğinde hata verir.
:::

# Dosyanın Şu Anki Versiyonu ile Eski Versiyonunu Karşılaştırma
Dosyanın şu anki halini eski versiyonu ile karşılaştırmak için `git diff` komutu kullanılır. git diff komutuna argüman olarak dosyanın eski versiyonuna ait hash numarası ve dosyanın ismi geçilir. Çalışılan dizinde bulunma zorunluluğu bulunmaz.

```bash
git diff <dosya_geçmiş_versiyon_hash> <filename>
```

Örneğin:

```bash
git diff 63ee9fe src/main.py
```

# Dosyayı Önceki Versiyona Geri Döndürme
Dosyayı commit history'sinden geçmiş bir versiyonuna kalıcı olarak geri döndürmek için o commit'in hash numarası ve `git restore` komutu kullanılır.

Sentaksı:

```bash
git restore --source=<hash> <filename>
```

Örneğin:

```bash
git restore --source=63ee9fe src/MainWindow.py
```

::: {.callout-note title="git restore ve commit"}
git restore dosya içeriğini önceki versiyona geri döndürür. Otomatik olarak yeni bir commit atmaz.
:::

## Son Versiyona Geri Dönme
Dosya git restore ile eski versiyona geri döndürüldükten sonra henüz commit atılmadan dosya güncel haline tekrar geri döndürülmek istenirse komuta sadece dosyanın ismi girilerek dosya güncel haline geri döndürülebilir.

```bash
git restore dosya.md
```

---
v1.0