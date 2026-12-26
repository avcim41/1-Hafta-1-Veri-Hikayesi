# 1 Hafta, 1 Veri Hikâyesi | #06

## Türkiye'de Ev Sahibi Olmak Ne Kadar Mümkün?
### Konuta Erişilebilirlik Analizi (2013–2026)

![Proje İnfografiği](visuals/31_linkedin_infografik.png)

## Projenin Amacı

Bu çalışmada Türkiye'de konut fiyatlarının, gelirlerin ve finansman
koşullarının zaman içerisindeki değişimi incelenerek farklı gelir
gruplarının konuta erişilebilirliği analiz edilmiştir.

Çalışma yalnızca konut fiyatlarına değil, satın alma gücüne,
bölgesel farklılıklara, gelir dağılımına ve krediye erişim
koşullarına da odaklanmaktadır.

## Veri Kaynakları

- TCMB – Konut Fiyat Endeksi
- TCMB – Konut Birim Fiyatları
- TCMB – Konut Kredisi Faiz Oranları
- TÜİK – Tüketici Fiyat Endeksi
- TÜİK – Gelir Dağılımı İstatistikleri
- TÜİK – Konut Satış İstatistikleri
- Asgari ücret verileri

## Analiz Kapsamı

- Genel ve bölgesel analiz: 2013–2026
- Gelir dağılımı analizi: 2013–2025
- Tarihsel finansman analizi: 2013–2025
- Türkiye, İstanbul, Ankara ve İzmir karşılaştırması
- Beş farklı gelir grubunun (Q1–Q5) incelenmesi
- 128 finansman senaryosu
- 1.664 gelir ve finansman kombinasyonu

## Metodoloji

- Veri temizleme ve ön işleme
- Aylık, çeyreklik ve yıllık veri entegrasyonu
- Özellik mühendisliği (Feature Engineering)
- Nominal ve reel değer analizi
- TÜFE ile deflasyon
- Baz dönemli endeks hesaplamaları
- Alınabilir konut alanı (m²) hesaplamaları
- Konut fiyatı / yıllık gelir oranı (PIR)
- Kredi taksiti / aylık gelir oranı (PTI)
- Konut finansmanı erişilebilirlik endeksi (HAI)
- Ortalama ve medyan gelir karşılaştırmaları
- Peşinat biriktirme süresi modellemesi
- Finansman senaryo analizi
- Pearson korelasyon analizi
- Veri görselleştirme ve kalite kontrolleri

## Temel Bulgular

### 1. Konut Satın Alma Gücü

2026 yılının üçüncü çeyreğinde bir yıllık asgari ücretle
teorik olarak alınabilecek konut alanı:

| Bölge | Alınabilir Konut Alanı |
|---|---:|
| Ankara | 6,85 m² |
| Türkiye | 6,26 m² |
| İzmir | 5,85 m² |
| İstanbul | 3,71 m² |

İstanbul'da asgari ücretlinin konut satın alma gücü,
Ankara'ya göre yaklaşık %46 daha düşüktür.

### 2. Gelir Dağılımı ve Konuta Erişim

2025 yılı ortalama gelirleri üzerinden hesaplanan
teorik konut satın alma gücü:

| Gelir Grubu | Alınabilir Konut Alanı |
|---|---:|
| Q1 – En düşük %20 | 6,96 m² |
| Q2 | 11,81 m² |
| Q3 | 17,21 m² |
| Q4 | 24,87 m² |
| Q5 – En yüksek %20 | 55,67 m² |

En yüksek gelir grubunun konut satın alma gücü,
en düşük gelir grubunun yaklaşık 8 katıdır.

Medyan gelirler üzerinden hesaplandığında bu oran
5,83 kattır.

### 3. Konut Finansmanı

2025 yılı referans finansman modeli:

| Gösterge | Değer |
|---|---:|
| Referans konut büyüklüğü | 100 m² |
| Referans konut fiyatı | 4.134.512,50 TL |
| Yıllık konut kredisi faizi | %40,00 |
| Aylık kredi taksiti | 97.427,01 TL |
| Gerekli aylık gelir | 324.756,70 TL |
| Taksit / gelir model eşiği | %30 |

### 4. Finansman Senaryo Analizi

128 farklı finansman senaryosu, 13 gelir göstergesi
üzerinden değerlendirilmiştir.

- Toplam kombinasyon: 1.664
- Erişilebilir kombinasyon: 94
- Erişilebilir kombinasyon oranı: %5,65
- Erişilemeyen kombinasyon oranı: %94,35

| Gelir Göstergesi | Erişilebilir Senaryo Oranı |
|---|---:|
| Q5 Ortalama Gelir | %42,97 |
| Q5 Medyan Gelir | %23,44 |
| Q4 Ortalama Gelir | %2,34 |
| Q4 Medyan Gelir | %2,34 |
| Genel Ortalama Gelir | %2,34 |
| Diğer Gelir Göstergeleri | %0,00 |

Bu oranlar gerçek kredi onay olasılıklarını değil,
oluşturulan model senaryolarının erişilebilirlik
kriterini karşılama oranlarını ifade etmektedir.

### 5. Faiz ve İpotekli Konut Satışları

Konut kredisi faiz oranları ile ipotekli konut
satışlarının toplam satışlar içerisindeki payı
arasında güçlü negatif korelasyon tespit edilmiştir.

Pearson korelasyon katsayısı: r = -0,868

Bu ilişki tek başına nedensellik göstermemektedir.

## Sonuç

Konut satın alma gücündeki iyileşme, konut finansmanına
erişimin de iyileştiği anlamına gelmemektedir.

Konuta erişilebilirliğin değerlendirilmesinde konut
fiyatları, gelir dağılımı, faiz oranları ve finansman
koşullarının birlikte ele alınması gerekmektedir.

## Varsayımlar ve Sınırlılıklar

Bu çalışma teorik ve betimsel bir veri analizi
niteliğindedir.

- Alınabilir konut alanı hesaplamalarında yıllık
  gelirin tamamının konuta ayrıldığı varsayılmıştır.
- Yaşam giderleri ve diğer zorunlu harcamalar
  dikkate alınmamıştır.
- Finansman hesaplamaları belirli model
  varsayımlarına dayanmaktadır.
- %30 PTI sınırı bir model kriteridir; bankaların
  gerçek kredi tahsis koşullarını temsil etmez.
- Senaryo oranları nüfusun konut kredisine erişim
  oranı olarak yorumlanmamalıdır.
- Korelasyon sonuçları nedensellik ifade etmez.
- Gelir dağılımı ve finansman analizleri 2025,
  bölgesel güncel analizler ise 2026 verilerine
  dayanmaktadır.

## Kullanılan Teknolojiler

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib

## Proje Klasör Yapısı

    06-Konuta-Erisilebilirlik-Analizi/
    ├── data/
    │   ├── raw/
    │   └── processed/
    ├── notebooks/
    │   └── konuta_erisebilirlik.ipynb
    ├── visuals/
    ├── README.md
    ├── requirements.txt
    └── .gitignore

## Proje Çıktıları

- 7 ham veri dosyası
- 17 işlenmiş veri dosyası
- 30 analitik grafik
- 1 özet infografik
- 1 Jupyter Notebook

## Yazar

Melih Avcı

**1 Hafta, 1 Veri Hikâyesi – Hafta #06**
