# Amazon E-Ticaret Veri Analizi ve Makine Öğrenmesi Modelleri

## Proje Amacı

Bu projenin amacı; Amazon e-ticaret satış, stok ve katalog verilerini bir araya getirerek veri kalitesini artırmak, detaylı Keşifsel Veri Analizi (EDA) gerçekleştirmek ve eğitilen **Regresyon Modelleri** ile satış tutarlarını/performansını tahmin etmektir.

## Kullanılan Veri Seti
Projede aşağıdaki e-ticaret veri dosyaları kullanılmıştır:
* **Veri Seti:** [Amazon E-Commerce Sales Dataset / Kaggle)](https://www.kaggle.com/code/harshilt512/amazon-e-commerce-sales-dataset)
* **Sale Report.csv:** Amazon sipariş ve satış detayları.
* **Stock.csv:** Ürün stok miktarları ve maliyet bilgileri.
* **Cloud Warehouse Compersion Chart.csv:** Ürün kataloğu, ağırlık ve boyut bilgileri.
  *(Not: Yetersiz ve tamamen boş olan bazı veri dosyaları analize dahil edilmemiştir.)*

## Uygulanan Yöntemler

1. **Veri Temizleme ve Birleştirme:** Boş satırlar temizlendi, eksik veriler dolduruldu ve veriler `SKU` anahtarı üzerinden birleştirildi.
2. **Özellik Mühendisliği (Feature Engineering):** Kâr marjı (`Profit Margin`), sipariş sıklığı (`SKU_Frequency`), aykırı değer göstergeleri ve tarihsel bileşenler (Ay, Gün) türetildi.
3. **Veri Ön İşleme:** Kategorik değişkenler encode edildi (Ordinal, Label, One-Hot Encoding); sayısal veriler `StandardScaler` ve `MinMaxScaler` ile ölçeklendi.
4. **Regresyon Modellemesi:** Satış/tutar tahmini yapmak amacıyla Regresyon modelleri (Linear Regression, Decision Tree, Random Forest vb.) kuruldu ve hiperparametre ayarlamaları ile değerlendirildi.
5. **Görselleştirme:** Kategori bazlı gelir/kâr analizleri, teslimat durumları ve model tahmin performansları grafiklerle incelendi.

## Elde Edilen Sonuçlar

* **Model Performansı:** Eğitilen regresyon modelleri ile satış tutarları ve gelir tahmininde başarılı sonuçlar/metrikler ($R^2$, MAE, RMSE) elde edildi.
* **Finansal & Operasyonel Analiz:** En çok gelir getiren, yüksek kâr marjına sahip kategoriler ve satışları en çok etkileyen faktörler tespit edildi.
* **Uçtan Uca Boru Hattı (Pipeline):** Ham e-ticaret verisinden başlayıp tahmin üreten makine öğrenmesi modeline kadar giden temiz bir veri akışı oluşturuldu.


## Benchmarking / Literatür Karşılaştırması

Amazon e-ticaret verileri üzerindeki çalışmalar incelendiğinde, **Jeevika Sharma** ham fiyat metinlerini temizleme ve indirim tutarlarını türetme gibi öznitelik mühendislikleriyle statik EDA ve indirim trendi analizine odaklanmaktadır. **Harshil Patel**, tarih ayrıştırma ve kategorik kodlama (encoding) adımlarının ardından Linear Regression ve Random Forest gibi temel algoritmaları kullanmış, satış ve lojistik performansını interaktif Plotly grafikleriyle sunmuştur. **Sanskriti Chaudhari** ise sipariş-teslimat gün farkı ve kar marjı özniteliklerini türeterek birden fazla regresyon modelini kıyaslamış, Zaman Serisi ve bölge bazlı trendleri interaktif Plotly görselleriyle değerlendirmiştir. İnceleyen çalışmalar genelinde Otomatik Hiperparametre Optimizasyonu (GridSearch/Optuna) kullanımının sınırlı kaldığı görülmektedir.
