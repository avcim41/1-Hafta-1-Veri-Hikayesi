# 1 Hafta, 1 Veri Hikâyesi | #04

## Türkiye'de Konut Kredisi Faizleri ve Konut Satışları

### Araştırma Sorusu

Konut kredisi faizleri yükseldiğinde konut satışları mı
azalıyor, yoksa satışların finansman biçimi mi değişiyor?

## 1. Projenin Amacı

Bu çalışmada Türkiye'de konut kredisi faiz oranları
ile konut satışları arasındaki ilişki incelenmiştir.

Toplam satışlar, ipotekli satışlar, diğer satışlar
ve ilk el - ikinci el konut satışları ayrı ayrı
değerlendirilmiştir.

## 2. Veri Kaynakları

| Kaynak | Veri |
|---|---|
| TCMB EVDS | Konut kredisi faiz oranları (TP.KTF12) |
| TÜİK | Satış şekline göre konut satış istatistikleri |

- TCMB EVDS: https://evds2.tcmb.gov.tr/
- TÜİK: https://data.tuik.gov.tr/

### Analiz Dönemi

- Tarihsel veri: Ocak 2013 - Ekim 2026
- Ana analiz: Ocak 2020 - Ekim 2026
- Ana analiz gözlem sayısı: 82 ay
- Ana analiz değişken sayısı: 53

Haftalık akım ağırlıklı ortalama konut kredisi faiz
oranları aritmetik ortalama yöntemiyle aylık frekansa
dönüştürülmüştür.

## 3. Kullanılan Yöntemler

- Veri temizleme ve kalite kontrolleri
- Matematiksel tutarlılık kontrolleri
- Zaman serisi birleştirme
- Özellik mühendisliği
- Hareketli ortalamalar
- Keşifsel veri analizi (EDA)
- Mevsimsellik incelemesi
- Faiz segmentasyonu
- Pearson korelasyon analizi
- Spearman korelasyon analizi
- Aylık ve yıllık değişim analizi
- Duyarlılık analizi
- Gecikmeli korelasyon analizi
- Veri görselleştirme

## 4. Temel Bulgular

Çok düşük ve çok yüksek faiz segmentlerinin karşılaştırılması:

| Gösterge | Çok Düşük Faiz | Çok Yüksek Faiz |
|---|---:|---:|
| Ortalama faiz | %11,26 | %42,14 |
| Gözlem sayısı | 9 | 26 |
| Ortalama toplam satış | 137.308 | 128.222 |
| Ortalama ipotekli satış | 59.715 | 15.602 |
| Ortalama diğer satış | 77.593 | 112.620 |
| Ortalama ipotekli satış payı | %40,96 | %11,91 |

### Segmentler Arasındaki Farklar

- Toplam konut satışları: -%6,62
- İpotekli konut satışları: -%73,87
- Diğer konut satışları: +%45,14
- İpotekli satış payı: -29,05 yüzde puan
- İlk el ipotekli satış payı: -32,71 yüzde puan
- İkinci el ipotekli satış payı: -27,21 yüzde puan

### Korelasyon Analizi

| Değişken | Pearson | Spearman |
|---|---:|---:|
| İlk el ipotekli satış payı | -0,75 | -0,88 |
| İpotekli satış payı | -0,70 | -0,80 |
| İkinci el ipotekli satış payı | -0,66 | -0,72 |
| İpotekli satış adedi | -0,51 | -0,62 |
| Diğer satış adedi | +0,26 | +0,25 |
| Toplam satış adedi | -0,03 | -0,06 |

### Duyarlılık Analizi

Faiz oranları ile ipotekli satış payı arasındaki
Spearman korelasyonu:

| Senaryo | Korelasyon |
|---|---:|
| 2013-2026 tüm dönem | -0,93 |
| 2020-2026 ana analiz | -0,80 |
| 2020 yaz ayları hariç | -0,77 |
| 2021-2026 dönemi | -0,72 |

Negatif ilişkinin farklı dönemlerde de korunduğu
gözlemlenmiştir.

## 5. Görselleştirmeler

### Konut Kredisi Faizleri ve İpotekli Satış Payı

![Faiz ve İpotekli Satış Payı](visuals/01_faiz_ipotekli_satis_payi.png)

### Faiz Segmentlerine Göre Ortalama Konut Satışları

![Faiz Segmentleri](visuals/02_faiz_segmentleri_satis.png)

### İlk El ve İkinci El İpotekli Satış Payları

![İlk ve İkinci El](visuals/03_ilk_ikinci_el_ipotekli_pay.png)

### Faiz ve İpotekli Satış Payı İlişkisi

![Korelasyon](visuals/04_faiz_ipotekli_pay_scatter.png)

### Gecikmeli Korelasyon Analizi

![Gecikmeli Korelasyon](visuals/05_gecikmeli_korelasyon.png)

## 6. Sonuç

Konut kredisi faiz oranları, incelenen dönemde
toplam konut satış hacminden ziyade satışların
finansman bileşimiyle daha güçlü ilişki göstermektedir.

Çok düşük ve çok yüksek faiz segmentleri arasında
ortalama ipotekli satış adedi yaklaşık %74
farklılaşırken toplam satış adedindeki fark
yaklaşık %7 seviyesinde kalmaktadır.

İlk el konut satışlarının ipotekli satış payı,
ikinci el konut satışlarına kıyasla faiz
oranlarıyla daha güçlü negatif ilişki göstermektedir.

## 7. Çalışmanın Sınırlılıkları

- Korelasyon nedensellik anlamına gelmemektedir.
- Enflasyon ve reel gelir kontrol edilmemiştir.
- Konut fiyatları ve konut arzı analize dahil edilmemiştir.
- Bankaların kredi kullandırım koşulları incelenmemiştir.
- Faiz segmentlerinin gözlem sayıları eşit değildir.
- Aylık faiz hesaplamasında haftalık oranların
  aritmetik ortalaması kullanılmıştır.
- Diğer satış kategorisi doğrudan nakit satış
  olarak yorumlanmamalıdır.
- Otokorelasyon ve durağanlık ayrıca modellenmemiştir.
- Yıllık değişim serileri örtüşen dönemler içermektedir.
- Gecikmeli korelasyon nedensel tepki süresini göstermez.

## 8. Kullanılan Teknolojiler

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook
- OpenPyXL
- SciPy

## 9. Kurulum

Gerekli kütüphaneleri yüklemek için:

    pip install -r requirements.txt

Proje klasöründeki Jupyter Notebook dosyasını açarak
analiz hücrelerini sırasıyla çalıştırabilirsiniz.

## 10. Proje Serisi

Bu çalışma, 12 haftalık "1 Hafta, 1 Veri Hikâyesi"
projesinin dördüncü çalışmasıdır.

Her hafta kamuya açık veri setleri kullanılarak
farklı bir araştırma sorusu veri bilimi yöntemleriyle
incelenmektedir.

---

**Yazar:** Melih Avcı

**GitHub:** https://github.com/avcim41