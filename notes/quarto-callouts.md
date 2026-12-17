Evet, `::: {.callout-...}` bloğu doğrudan Quarto'nun yerleşik **Callout** bileşenidir.

### 1. Tüm Callout Türleri (5 Adet)

`note` ve `tip` dışında 3 tür daha vardır:

| Tür | Sınıf Adı | Renk / Amaç |
| --- | --- | --- |
| **Note** | `.callout-note` | Mavi — Genel bilgi ve ek notlar |
| **Tip** | `.callout-tip` | Yeşil — İpuçları ve pratik öneriler |
| **Warning** | `.callout-warning` | Turuncu — Dikkat edilmesi gereken uyarılar |
| **Caution** | `.callout-caution` | Sarı/Turuncu — Olası risk veya yan etkiler |
| **Important** | `.callout-important` | Kırmızı — Kritik, atlanmaması gereken bilgiler |

### 2. Görünüm ve Davranış Özellikleri

* **Özel Başlık (`title` veya `##`):** Varsayılan başlığı ("Note", "Tip" vb.) değiştirmek için iki yol vardır:
```markdown
::: {.callout-warning title="Sürüm Uyarısı"}
Buraya içerik gelir.
:::

```


*(Alternatif olarak bloğun ilk satırına `## Sürüm Uyarısı` yazmak da aynı işi görür.)*
* **Görünüm Stili (`appearance`):**
* `appearance="default"`: Renkli başlık bandı ve ikon (varsayılan).
* `appearance="simple"`: Başlık bandı rengini kaldırır, daha düz ve sade bir çerçeve kullanır.
* `appearance="minimal"`: Sadece solda ince bir renk çizgisi bırakır, çerçeve ve ikonu kaldırır.


* **İkonu Gizleme (`icon`):**
* `icon="false"` eklendiğinde başlık yanındaki ikon gösterilmez.


* **Açılır-Kapanır Kutu (`collapse`):**
* `collapse="true"`: Kutu sayfa açıldığında **kapalı** gelir, tıklanınca açılır (uzun teknik detaylar veya terminal çıktıları için çok kullanışlıdır).
* `collapse="false"`: Kutu **açık** gelir ama kullanıcı isterse tıklayıp kapatabilir.


* **Çapraz Referans (Cross-Reference):**
Bloğa türün kısaltmasıyla başlayan bir ID (`#nte-`, `#tip-`, `#wrn-`, `#cau-`, `#imp-`) verirsen metin içinde `@tip-kurulum` şeklinde bağlantı verebilirsin:
```markdown
::: {#tip-kurulum .callout-tip}
## Sanal Ortam
Komutları `.venv` aktifken çalıştırın.
:::

Detaylar için @tip-kurulum kutusuna bakın.

```



### 3. Belge veya Site Genelinde Varsayılan Ayarlar

Her kutuda tekrar yazmak yerine `_quarto.yml` veya yazının YAML başlığından tüm callout'ları tek seferde özelleştirebilirsin:

```yaml
callout-appearance: simple
callout-icon: false

```

### Birleşik Örnek

```markdown
::: {.callout-important title="Kritik Not" appearance="simple" collapse="true" icon="false"}
Bu kutu sade görünümlüdür, ikonsuzdur ve başlangıçta kapalı gelir.
:::

```