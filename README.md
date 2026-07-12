# Amazon Hindistan · Ürün Analizi Dashboard

Amazon Hindistan pazaryerinden 1.465 ürün ve 210 kategoriyi analiz eden Power BI raporu. Katalog yapısı, fiyatlandırma stratejisi, indirim örüntüleri ve müşteri yorumlarına odaklanır.

## Önizleme

![Kategori & Ürün Analizi](screenshots/01_kategori_urun.png)
![Fiyat & İndirim Analizi](screenshots/02_fiyat_indirim.png)
![Müşteri Yorumları](screenshots/03_musteri_yorumlari.png)

## Öne Çıkan Bulgular

- Elektronik + Bilgisayar kategorileri katalogun %67'sini oluşturuyor
- Ürünlerin %48,6'sı %50 üzerinde indirimli
- En yüksek ortalama indirim Bilgisayar aksesuarlarında (%58,3)
- Yüksek indirim ile puan arasında negatif korelasyon gözlemlendi
- Ürünlerin %80'i 4,0 ve üzeri puan alıyor

## Rapor Sayfaları

**1. Kategori & Ürün**
Katalog yapısı, ana kategori dağılımı, en fazla ürün barındıran alt kategoriler, fiyat aralıkları, puan dağılımı.

**2. Fiyatlandırma & İndirim**
İndirim seviyelerine göre dağılım, kategori bazlı indirim karşılaştırma, en yüksek indirimli 8 ürün, indirim × puan ilişkisi.

**3. Müşteri Yorumları**
Puan dağılımı, yorum sayısı analizi, en çok değerlendirilen ürünler, genel memnuniyet.

## Kullanılan Teknolojiler

- Power BI Desktop
- DAX (calculated column, measure, conditional formatting)
- Power Query (veri temizleme, kategori ayrıştırma)
- Veri seti: [Amazon Sales Dataset (Kaggle)](https://www.kaggle.com/datasets/karkavelrajaj/amazon-sales-dataset)
