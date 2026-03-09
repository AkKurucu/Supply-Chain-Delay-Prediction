🚚 Smart Supply Chain: Delivery Delay Prediction: 
Bu proje, DataCo Smart Supply Chain veri setini kullanarak, sipariş anındaki verilerle teslimat gecikmelerini 
önceden tahmin etmeyi amaçlayan bir uçtan uca makine öğrenmesi çalışmasıdır.

🎯 Projenin Amacı
Lojistik operasyonlarında gecikmeler, hem maliyet artışına hem de müşteri memnuniyetsizliğine yol açar. Bu projede:
Gerçek dünya verilerindeki "Data Leakage" (Veri Sızıntısı) problemleri tespit edilip çözülmüştür.
Lojistik risk yönetimi için kritik olan Recall (Duyarlılık) değerini maksimize eden bir model geliştirilmiştir.

🛠️ Kullanılan Teknolojiler & Kütüphaneler:

Python 3.x
Pandas & NumPy: Veri manipülasyonu ve temizliği.
Matplotlib & Seaborn: Keşifçi Veri Analizi (EDA).
Scikit-Learn: Model eğitimi, Label Encoding ve metrik analizi.
Random Forest Classifier: Tahminleme algoritması.

📊 Makine Öğrenmesi İş Akışı (Pipeline)

1. Veri Temizleme & Özellik Mühendisliği (Feature Engineering)
Müşteri isimleri, e-postalar ve görsel linkleri gibi model için gürültü yaratan sütunlar kaldırıldı.
order date sütunundan; sipariş ayı, günü ve saati gibi modelin mevsimselliği anlamasını sağlayacak yeni özellikler türetildi.
Data Leakage Önlemi: Tahmin anında (sipariş verildiğinde) bilinmesi imkansız olan shipping date ve delivery status gibi sütunlar eğitim setinden çıkarıldı.

2. Model Eğitimi ve Optimizasyon
Başlangıçta standart bir Random Forest modeli kurulmuş, ancak lojistik risklerin (gecikmelerin) yeterince iyi yakalanamadığı (düşük Recall) tespit edilmiştir.
Sınıf Dengelenmesi: class_weight='balanced' parametresi kullanılarak modelin gecikmeli siparişlere daha fazla odaklanması sağlandı.
Eşik Yönetimi: Karar eşiği optimize edilerek "kaçırılan gecikme" sayısı minimuma indirildi.

📈 Sonuçlar ve Performans
Modelin optimizasyon sonrası başarısı, lojistik operasyonlar için kritik olan yüksek duyarlılık (Recall) üzerine kurulmuştur:

Genel Doğruluk (Accuracy):                    %88
Gecikme Yakalama Oranı (Recall - Class 1):    %94
F1-Score (Class 1)                       :    %91

Analiz: Model, gerçek gecikmelerin %94'ünü başarıyla tespit edebilmektedir. 
Bu, tedarik zinciri yöneticilerine riskli siparişleri henüz yola çıkmadan müdahale etme şansı tanır.

🚀 Nasıl Çalıştırılır?
Veri setini (https://www.kaggle.com/datasets/shashwatwork/dataco-smart-supply-chain-for-big-data-analysis) üzerinden indirin.
Gereksinimleri yükleyin: pip install pandas scikit-learn matplotlib seaborn
Jupyter Notebook dosyasını çalıştırın.

Gelecek Geliştirmeler
[ ] XGBoost ve LightGBM gibi daha gelişmiş algoritmaların denenmesi.

[ ] Hyperparameter Tuning (Optuna veya GridSearchCV ile).

[ ] Modelin bir API (Flask/FastAPI) haline getirilerek canlı sisteme entegrasyon simülasyonu.
