---
title: "Git Dosya Geçmişi Yönetimi: Log, Show, Diff ve Restore Komutları"
owner: "Berk Acunas"
version: "1.0"
created-on: "2026-12-18"
last-edited: "2026-12-21"
# format:
#   html:
#     include-in-header:
#       - text: |
#           <meta property="og:image" content="https://berkacunas.github.io/assets/images/encoding/video-encoding-with-vapoursynth-and-x265/part3/cover-of-vsrepo.jpeg">
---

## Dosya Versiyon Geçmişi Listeleme

Git ile versiyonlanmış bir dosyanın tüm versiyonlarının listelenmesi için aşağıdaki komut kullanılır.

```bash
git log --oneline <dosya_yolu>
```

Örnek çıktısı:

```text
a1b2c3d (HEAD -> main) Yazım hataları düzeltildi
e4f5a6b Giriş bölümü eklendi
9c8d7e6 İlk taslak
```

Çıktıda sol sıradaki değerler o commit'in hash numarasıdır ve dosyanın geçmiş versiyonlarına erişmek için o commit'in hash numarası kullanılır. Geri dönmek istediğimiz versiyonun hash numarasını bir kenara not alalım.

## Dosyanın Geçmiş Bir Versiyonunun Okunması
Dosyanın önceden commit'lenmiş geçmiş bir versiyonunu değiştirmeden komut satırı üzerinde okumak için `git show` komutu kullanılır. Geçmiş versiyona o commit'in hash numarası ile erişilir. Sentaksı aşağıdaki gibidir:

```bash
git show <commit_hash>:<dosya_yolu>
```

Örneğin:

```bash
git show e4f5a6b:src/main.py
```

## Dosyanın Şu Anki Versiyonu ile Eski Versiyonunu Karşılaştırma
Dosyanın şu anki halini eski versiyonu ile karşılaştırmak için `git diff` komutu kullanılır. `git diff` komutuna argüman olarak dosyanın eski versiyonuna ait hash numarası ve dosya yolu geçilir.

```bash
git diff <commit_hash> <dosya_yolu>
```

Örneğin:

```bash
git diff e4f5a6b src/main.py
```

## Dosyayı Önceki Versiyona Geri Döndürme
Dosyayı commit history'sinden geçmiş bir versiyonuna geri döndürmek için o commit'in hash numarası ve `git restore` komutu kullanılır.

Sentaksı:

```bash
git restore --source=<commit_hash> <dosya_yolu>
```

Örneğin:

```bash
git restore --source=e4f5a6b src/main.py
```

::: {.callout-note title="git restore ve commit"}
`git restore`, çalışma dizinindeki (working tree) kopyayı güncelleyerek dosya içeriğini önceki versiyona geri döndürür. Yeni bir commit atmaz. Değişikliğin kalıcı olması için `git add` ve `git commit` gerekir.
:::

### Son Versiyona Geri Dönme
`git restore` ile dosya istenen eski bir versiyonuna geri döndürüldükten sonra henüz commit atılmadan güncel versiyonuna geri alınmak istenirse `git restore` komutuna sadece dosya yolunun parametre olarak geçilmesi yeterlidir.

```bash
git restore src/main.py
```
