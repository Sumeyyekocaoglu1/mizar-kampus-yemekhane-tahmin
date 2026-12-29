# Mizar · Kampüs Yemekhane Tahmin Sistemi — Sunum Notları

## 1. 30 Saniyelik Proje Özeti (Giriş)
Kampüs yemekhanelerinde günlük yemek sayısını tahmin edememek hem ciddi gıda israfına hem de öğrencilerin yetersiz porsiyonla karşılaşmasına yol açıyor. **Mizar** takımı olarak, geçmiş tüketim verilerini ve özellikle **sınav haftası dinamiğini** hesaba katan bir yapay zekâ modeliyle günlük porsiyon tahmini yapıp israfı azaltmayı hedefliyoruz.

---

## 2. Sunum Akışı (6 Slaytlık Plan)

### Slayt 1: Kapak ve Ekip
* **Başlık:** Mizar · Kampüs Yemekhane Günlük Yemek Sayısı Tahmini
* **Ders:** Yapay Zekâya Giriş
* **Ekip:** Sümeyye Kocaoğlu (İçerik & Tasarım), Samet Sönmez (Kod & Modelleme)

### Slayt 2: Problem Tanımı
* Sabit/sezgisel yemek üretiminin iki sonucu: **gıda israfı** (fazla üretim) ve **mağduriyet** (eksik üretim).
* **Kritik Zorluk:** Sınav haftalarında (vize/final) öğrenci yoğunluğunun normal haftalardan farklı dalgalanması.

### Slayt 3: Veri Seti ve Özellikler (Features)
* Kullanılan değişkenler: `date`, `day_of_week`, `is_exam_week`, `menu_score`.
* Hedef değişken: `meals_served` (günlük yenilen porsiyon sayısı).
* Neden `is_exam_week` kritik? Modelin normal ve sınav haftası tüketim paternlerini birbirinden ayırmasını sağlar.

### Slayt 4: Yöntem ve Model Yaklaşımı
* Problem türü: **Regresyon** (sayısal tahmin).
* İş akışı: Veri temizleme -> Özellik mühendisliği -> Model eğitimi -> Tahmin ve karşılaştırma.

### Slayt 5: Değerlendirme Metrikleri ve Etki
* **MAE (Ortalama Mutlak Hata):** Günlük ortalama kaç porsiyon sapma olduğunu ölçer.
* **RMSE:** Büyük sapmaları öne çıkarır.
* **İsraf Azalması (%):** Tahmine dayalı üretimin sabit üretime göre kurtardığı porsiyon oranı.

### Slayt 6: Sonuç ve Gelecek Adımlar
* Sınav haftası duyarlı tahmin modeli ile daha sürdürülebilir yemekhane planlaması.
* Gelecek geliştirmeler: Hava durumu, akademik takvim tatilleri ve canlı menü puanlama verilerinin eklenmesi.
