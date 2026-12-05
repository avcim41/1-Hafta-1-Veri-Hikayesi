# 03 - Türkiye'de Enflasyonun Bileşenleri

## 1 Hafta, 1 Veri Hikâyesi | #03

### Projenin Amacı

Türkiye'de enflasyonun harcama gruplarına göre nasıl
farklılaştığını ve hangi grupların genel enflasyona
daha fazla katkı yaptığını incelemek.

Temel araştırma sorusu:

En çok pahalanan harcama grubu, enflasyona en fazla
katkıyı yapan grup mudur?

### Veri Kaynakları

- TÜİK - Ana harcama gruplarına göre TÜFE endeksleri
- TCMB EVDS - TÜFE ana grup ağırlıkları
- Sınıflandırma: COICOP 2018
- Endeks baz yılı: 2025 = 100

### Analiz Dönemi

- Ham TÜFE verisi: Ocak 2005 - Ekim 2026
- Ağırlık verisi: 2016 - 2026
- Birleştirilmiş veri: Ocak 2016 - Ekim 2026
- Kümülatif analiz: Ocak 2020 - Ekim 2026
- Harcama grubu sayısı: 13
- Birleştirilmiş gözlem sayısı: 130

### Kullanılan Teknolojiler

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

### Analiz Yöntemleri

- Veri temizleme ve dönüştürme
- Veri kalitesi kontrolü
- Zaman serisi analizi
- Veri setlerinin birleştirilmesi
- Aylık ve yıllık enflasyon hesaplamaları
- Endeks normalizasyonu
- Kümülatif enflasyon analizi
- Ağırlıklı yaklaşık katkı analizi
- Veri görselleştirme

### Temel Bulgular

Ekim 2026 itibarıyla:

| Gösterge | Değer |
|---|---:|
| Genel yıllık enflasyon | %29,77 |
| Eğitim yıllık enflasyonu | %48,86 |
| Sağlık yıllık enflasyonu | %43,29 |
| Konut yıllık enflasyonu | %40,24 |
| Gıda yıllık enflasyonu | %27,73 |
| Gıdanın yaklaşık yıllık katkısı | 6,78 yüzde puan |
| Ulaştırmanın yaklaşık yıllık katkısı | 6,05 yüzde puan |
| Konutun yaklaşık yıllık katkısı | 4,59 yüzde puan |

Ocak 2020 - Ekim 2026 döneminde:

| Harcama Grubu | Kümülatif Enflasyon |
|---|---:|
| Eğitim | %1.369,14 |
| Lokanta ve konaklama | %1.246,84 |
| Konut | %1.108,08 |
| Gıda | %1.078,15 |
| Ulaştırma | %1.004,36 |
| Genel TÜFE | %903,70 |

### Temel Sonuç

En yüksek fiyat artışına sahip harcama grubu,
genel enflasyona en fazla katkıyı yapan grup
olmak zorunda değildir.

Ekim 2026 itibarıyla eğitim en yüksek yıllık
enflasyona sahipken, gıda yüksek sepet ağırlığı
nedeniyle hesaplanan yaklaşık yıllık katkıda
ilk sırada yer almaktadır.

### Görselleştirmeler

1. Harcama gruplarına göre yıllık enflasyon
2. Harcama gruplarının kümülatif enflasyonu
3. Enflasyona yaklaşık yıllık katkılar
4. Sepet ağırlığı ve enflasyon ilişkisi
5. Seçilmiş harcama gruplarının fiyat değişimi

### Proje Klasörleri

- data/: Ham ve işlenmiş veri setleri
- visuals/: Analiz grafikleri
- requirements.txt: Python bağımlılıkları
- README.md: Proje dokümantasyonu

### Kurulum

```bash
pip install -r requirements.txt
```

### Sınırlılıklar

- Katkı hesaplamaları sepet ağırlığı ile enflasyon
  oranının çarpımına dayanan yaklaşık hesaplamalardır.
- Hesaplanan katkılar TÜİK'in resmi katkı
  hesaplamalarıyla birebir aynı olmayabilir.
- Sepet ağırlıkları yıllara göre değişmektedir.
- Genel TÜFE bireysel yaşam maliyetlerini
  doğrudan temsil etmemektedir.

### Proje Serisi

Bu çalışma, 12 haftalık 1 Hafta, 1 Veri Hikâyesi
projesinin üçüncü çalışmasıdır.
