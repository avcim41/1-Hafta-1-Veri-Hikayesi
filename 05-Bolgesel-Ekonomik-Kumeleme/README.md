# 1 Hafta, 1 Veri Hikâyesi #05

## Türkiye'nin Ekonomik DNA'sı: 81 İl, 4 Ekonomik Profil

### Projenin Amacı

Türkiye'nin 81 ilini ekonomik ve demografik göstergeler
üzerinden incelemek ve benzer özelliklere sahip illeri
gözetimsiz makine öğrenmesi yöntemleriyle gruplandırmak.

## Kullanılan Göstergeler

- Kişi başına GSYH
- Nüfus yoğunluğu
- Net göç hızı
- Tarımın ekonomideki payı
- Sanayinin ekonomideki payı
- İnşaatın ekonomideki payı
- Kişi başına ihracat
- Bin kişi başına konut satışı

## Kullanılan Yöntemler

- Keşifsel veri analizi (EDA)
- Korelasyon analizi
- Logaritmik dönüşüm
- StandardScaler
- K-Means kümeleme
- Hiyerarşik kümeleme
- Elbow yöntemi
- Silhouette Score
- Davies-Bouldin Index
- Calinski-Harabasz Index
- Küme kararlılığı analizi
- Principal Component Analysis (PCA)
- Fisher Exact Test
- Coğrafi veri görselleştirme

## Türkiye'nin Ekonomik Profil Haritası

![Ekonomik Profil Haritası](visuals/15_ekonomik_profil_haritasi.png)

## Temel Bulgular

81 il, dört farklı ekonomik profil altında gruplandırılmıştır.

| Ekonomik Profil | İl Sayısı | Oran |
|---|---:|---:|
| İnşaat ağırlığı yüksek ekonomiler | 14 | %17,28 |
| Sanayi, ihracat ve ekonomik dinamizm merkezleri | 21 | %25,93 |
| Düşük ihracatlı, net göç veren iller | 16 | %19,75 |
| Karma ekonomiler | 30 | %37,04 |

## Ekonomik Profillerin Karşılaştırılması

![Küme Profilleri](visuals/12_cluster_heatmap.png)

![Ekonomik Karşılaştırma](visuals/14_cluster_comparison.png)

## PCA Analizi

İlk iki temel bileşen toplam varyansın %69,03'ünü,
ilk dört bileşen ise %84,24'ünü açıklamaktadır.

![PCA Analizi](visuals/11_pca_clusters_labeled.png)

## Deprem Bölgesi ve Ekonomik Profil İlişkisi

6 Şubat 2023 deprem bölgesindeki 11 ilin 9'u,
inşaat ağırlığı yüksek ekonomiler kümesinde yer almaktadır.

- Deprem bölgesindeki iller: %81,82
- Diğer iller: %7,14
- Odds Ratio: 58,50
- Fisher Exact Test p-değeri: 3,7065 × 10⁻⁷

![Deprem Bölgesi Analizi](visuals/16_deprem_bolgesi_analizi.png)

Bulgular, deprem bölgesinde bulunma ile inşaat ağırlıklı
ekonomik profile sahip olma arasında istatistiksel olarak
anlamlı bir ilişki olduğunu göstermektedir.

Deprem sonrası yeniden yapılanma faaliyetleri bu ilişkinin
olası açıklamalarından biridir. Ancak çalışma nedensellik
kanıtı sunmamaktadır.

## Veri Kaynakları

- TÜİK
- İl bazlı ihracat istatistikleri
- geoBoundaries (coğrafi sınır verileri)

## Kullanılan Teknolojiler

Python, Pandas, NumPy, Matplotlib, Seaborn,
Scikit-learn, SciPy, GeoPandas ve Jupyter Notebook.

## Kurulum

Python 3.11 ortamı önerilmektedir.

```bash
pip install -r requirements.txt
```

## Çalışmanın Sınırlılıkları

- Bulgular seçilen göstergeler ve referans dönemleriyle sınırlıdır.
- Kümeleme sonuçları veri ön işleme tercihlerine duyarlıdır.
- Küme isimleri göreli ekonomik özelliklere göre belirlenmiştir.
- İstatistiksel ilişki nedensellik anlamına gelmemektedir.
- Deprem öncesi ve sonrası dönemlerin karşılaştırılması,
  gelecekteki çalışmalar için önemli bir araştırma alanıdır.

## Proje Serisi

Bu çalışma, "1 Hafta, 1 Veri Hikâyesi" projesinin
beşinci haftası kapsamında hazırlanmıştır.

**Melih Avcı**
