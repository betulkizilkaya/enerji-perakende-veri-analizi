````markdown
# Enerji Perakende Veri Analizi

Bu proje, **ACV İTÜ SEM İleri Veri Analitiği Eğitimi** kapsamında hazırlanan ikinci case study çalışmasıdır.

Amasya iline bağlı Hamamözü, Gümüşhacıköy ve Göynücek ilçelerindeki elektrik tüketim ve tahsilat verileri analiz edilmiştir. Çalışmada veri keşfi, veri kalitesi kontrolleri, görselleştirme, müşteri segmentasyonu ve tahsilat riski analizi gerçekleştirilmiştir.

## Projenin Amacı

Bu çalışmanın temel amaçları:

- Elektrik tüketim ve tahsilat verilerinin yapısını incelemek
- Eksik, tekrarlı, negatif ve aykırı değerleri analiz etmek
- İlçeler ve hesap sınıfları arasındaki tüketim farklılıklarını karşılaştırmak
- Aylık tüketim eğilimlerini ve ödeme davranışlarını görselleştirmek
- Müşterileri tüketim ve ödeme davranışlarına göre segmentlere ayırmak
- Segmentlere uygun veri destekli iş önerileri geliştirmek

## Veri Seti

Analizde kullanılan Excel dosyası beş farklı sayfadan oluşmaktadır:

| Sayfa | Açıklama |
|---|---|
| `Tahsilat` | Ödeme işlemleri ve ödeme kanalları |
| `Tahsilat 1` | Fatura tutarları ve ödeme zamanlaması |
| `Tahakkuk` | Hamamözü tüketim verileri |
| `Tahakkuk 1` | Gümüşhacıköy tüketim verileri |
| `Tahakkuk 2` | Göynücek tüketim verileri |

Veri dosyası yaklaşık 137 MB boyutundadır. Dosya boyutu ve veri gizliliği nedeniyle GitHub reposuna dahil edilmemiştir.

Projeyi çalıştırmak için `elektrik_veri_hashed.xlsx` dosyasının Google Colab oturumuna manuel olarak yüklenmesi gerekir.

## Proje Yapısı

```text
enerji-perakende-veri-analizi/
│
├── README.md
├── requirements.txt
├── .gitignore
│
├── data/
│   └── README.md
│
├── notebooks/
│   ├── 01_veri_kesfi.ipynb
│   ├── 02_veri_gorsellestirme.ipynb
│   └── 03_veri_hikayesi.ipynb
│
└── outputs/
    ├── figures/
    │   ├── aylik_tuketim_trendi.png
    │   ├── hesap_sinifi_dagilimi.png
    │   ├── ilce_karsilastirma.png
    │   ├── kwh_boxplot.png
    │   ├── kwh_histogram.png
    │   ├── musteri_segmentleri.png
    │   ├── odeme_davranisi.png
    │   ├── riskli_hesap_siniflari.png
    │   ├── segment_ilce_dagilimi.png
    │   └── tahsilat_dagilimi.png
    │
    └── tables/
        └── hesap_sinifi_istatistikleri.csv
````

## Notebook İçerikleri

### 1. Veri Keşfi ve Tanımlayıcı İstatistik

`notebooks/01_veri_kesfi.ipynb`

Bu notebookta:

* Veri setleri yüklendi ve veri tipleri incelendi
* Tarih ve müşteri kimliği alanları düzenlendi
* Eksik ve tekrarlı kayıt kontrolleri yapıldı
* İlçe bazında benzersiz müşteri sayıları hesaplandı
* Tahakkuk tabloları birleştirildi
* Negatif, sıfır ve aykırı kWh değerleri analiz edildi
* Hesap sınıfı bazında ortalama, medyan ve standart sapma değerleri hesaplandı

### 2. Veri Görselleştirme

`notebooks/02_veri_gorsellestirme.ipynb`

Bu notebookta:

* Üç ilçenin hesap sınıfı dağılımları karşılaştırıldı
* Aylık ortalama elektrik tüketimi görselleştirildi
* İlçe ve şube bazında tahsilat dağılımları incelendi
* Zamanında, geç ve kısmi ödeme davranışları analiz edildi
* kWh dağılımı histogram ve box plot ile gösterildi
* Aykırı değerlerin ilçe bazındaki oranları karşılaştırıldı

### 3. Veri Hikayesi ve Müşteri Segmentasyonu

`notebooks/03_veri_hikayesi.ipynb`

Bu notebookta:

* İlçeler müşteri sayısı, tüketim ve hesap sınıfı yapısına göre karşılaştırıldı
* Müşteri bazında tüketim ve ödeme özellikleri oluşturuldu
* Tüketim ve geç ödeme oranlarına göre kural tabanlı segmentasyon yapıldı
* Segmentlerin ilçe ve hesap sınıfı dağılımları incelendi
* Tahsilat açısından riskli müşteri grupları belirlendi
* Her segment için iş önerileri geliştirildi

## Çıktılar

Analiz sırasında oluşturulan temel grafikler ve özet tablolar `outputs/` klasöründe saklanmaktadır.

### Görseller

* `hesap_sinifi_dagilimi.png`
  İlçelere göre en yaygın hesap sınıflarını gösterir.

* `aylik_tuketim_trendi.png`
  İlçelerin aylık ortalama elektrik tüketim eğilimlerini karşılaştırır.

* `tahsilat_dagilimi.png`
  Tahsilat kayıtlarının ilçe ve şube bazındaki dağılımını gösterir.

* `odeme_davranisi.png`
  Fatura kayıtlarını ödeme davranışına göre dört ayrı kategoride gösterir.

* `kwh_histogram.png`
  kWh tüketim değerlerinin yüzde 99'luk görünümdeki dağılımını gösterir.

* `kwh_boxplot.png`
  İlçelere göre kWh dağılımını IQR sınırları içinde karşılaştırır.

* `ilce_karsilastirma.png`
  İlçelerin ortalama tüketimlerini ve toplam tüketimdeki paylarını gösterir.

* `musteri_segmentleri.png`
  Müşterileri ortalama tüketim ve geç ödeme oranına göre görselleştirir.

* `segment_ilce_dagilimi.png`
  Müşteri segmentlerinin ilçeler içindeki oranlarını karşılaştırır.

* `riskli_hesap_siniflari.png`
  Riskli segmentlerde en yaygın hesap sınıflarını gösterir.

### Tablolar

* `hesap_sinifi_istatistikleri.csv`
  Hesap sınıflarına göre kayıt sayısı, müşteri sayısı, ortalama, medyan, standart sapma, minimum, maksimum ve toplam tüketim istatistiklerini içerir.

## Öne Çıkan Bulgular

* Üç tahakkuk tablosu toplam **1.185.698 tüketim kaydı** içermektedir.
* Birleşik veri setinde **28.290 benzersiz müşteri** bulunmaktadır.
* Gümüşhacıköy, **18.190 müşteri** ile en büyük müşteri tabanına sahiptir.
* Toplam tüketimin yaklaşık **%67,85'i Gümüşhacıköy** ilçesine aittir.
* Tüketim kayıtlarının yaklaşık **%86,58'i Mesken** hesap sınıfındadır.
* Genel ortalama tüketim **92,64 kWh**, medyan tüketim ise **46,62 kWh** olarak hesaplanmıştır.
* Ortalama ve medyan arasındaki fark, tüketim dağılımının sağa çarpık olduğunu göstermektedir.
* IQR yöntemine göre kayıtların yaklaşık **%4,09'u aykırı değer** olarak sınıflandırılmıştır.
* Üç ilçede de en yüksek aylık ortalama tüketim **Temmuz ayında** gerçekleşmiştir.
* Fatura kayıtlarının yaklaşık **%72,60'ında yalnızca zamanında veya erken ödeme** görülmektedir.
* Müşterilerin yaklaşık **%6,76'sı Yüksek Tüketim - Riskli** segmentindedir.
* Bu segment, toplam tüketimin yaklaşık **%23,71'ini** temsil etmektedir.
* Yüksek tüketimli iki segment birlikte toplam tüketimin yaklaşık **%72,77'sini** gerçekleştirmektedir.

## Müşteri Segmentleri

| Segment                      | Açıklama                                                       |
| ---------------------------- | -------------------------------------------------------------- |
| Yüksek Tüketim - Riskli      | Yüksek tüketim ve yüksek geç ödeme oranına sahip müşteriler    |
| Yüksek Tüketim - Düzenli     | Yüksek tüketimli ve ödeme davranışı düzenli müşteriler         |
| Düşük/Orta Tüketim - Riskli  | Düşük veya orta tüketimli ancak sık geç ödeme yapan müşteriler |
| Düşük/Orta Tüketim - Düzenli | Düşük veya orta tüketimli ve düzenli ödeme yapan müşteriler    |
| Ödeme Verisi Bulunmayan      | Tüketim kaydı olup ödeme davranışı eşleştirilemeyen müşteriler |

## İş Önerileri

* Yüksek tüketimli riskli müşteriler için erken uyarı ve kişiselleştirilmiş ödeme planları uygulanabilir.
* Düşük veya orta tüketimli riskli müşteriler için otomatik ve düşük maliyetli hatırlatma süreçleri kurulabilir.
* Düzenli ödeme yapan yüksek tüketimli müşterilere sadakat ve enerji verimliliği programları sunulabilir.
* İlçelere göre farklılaşan segment dağılımları için bölgesel tahsilat stratejileri geliştirilebilir.
* Ödeme verisi bulunmayan müşteriler için veri eşleştirme ve veri kalitesi kontrolleri yapılabilir.

## Kullanılan Teknolojiler

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* OpenPyXL
* Google Colab
* GitHub Desktop

## Kurulum

Gerekli kütüphaneleri yüklemek için:

```bash
    pip install -r requirements.txt
```

## Çalıştırma

1. Repoyu klonlayın:

```bash
    git clone https://github.com/betulkizilkaya/enerji-perakende-veri-analizi.git
```

2. Analizde kullanılan `elektrik_veri_hashed.xlsx` dosyasını Google Colab oturumuna manuel olarak yükleyin.

3. Notebookları aşağıdaki sırayla çalıştırın:

```text
01_veri_kesfi.ipynb
02_veri_gorsellestirme.ipynb
03_veri_hikayesi.ipynb
```

Notebooklarda kullanılan varsayılan dosya yolu:

```python
/content/elektrik_veri_hashed.xlsx
```

## Veri Gizliliği

Veri setindeki müşteri hesap numaraları, tarafıma sağlanan dosyada hashlenmiş olarak yer almaktadır. Ham veri dosyası boyut ve gizlilik nedeniyle GitHub reposuna dahil edilmemiştir.

`.gitignore` dosyası Excel ve CSV veri dosyalarının yanlışlıkla repoya yüklenmesini engelleyecek şekilde düzenlenmiştir. Analiz sonucunda oluşturulan `outputs/tables/` altındaki özet CSV dosyaları ise projeye dahil edilmiştir.

## Yöntem Notları

* Aykırı değerler IQR yöntemiyle tespit edilmiştir.
* Yüksek tüketim değerleri sanayi, tarım, belediye ve lisansız üretici gibi gerçek müşteri gruplarından kaynaklanabileceği için otomatik olarak silinmemiştir.
* Ödeme zamanlaması alanlarında aynı kayıtta hem zamanında hem geç tahsilat bulunabildiği için ödeme davranışları birbirini dışlayan dört kategoriye ayrılmıştır.
* Segmentasyon eşikleri veri dağılımının çeyreklikleri kullanılarak belirlenmiştir.
* Segmentasyon bir makine öğrenmesi modeli veya kesin kredi riski tahmini değildir. Sonuçlar, mevcut veri dağılımına dayalı kural tabanlı operasyonel müşteri gruplarıdır.

## Hazırlayan

**Betül Kızılkaya**

ACV İTÜ SEM İleri Veri Analitiği Eğitimi
Case Study 02
