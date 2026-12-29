# Mizar · Kampüs Yemekhane — İçerik Dokümanı

## Problem ve Çözüm
- **Problem:** Üretim miktarı talebe uymadığında yemek ya artıyor ya da yetmiyor.
- **Çözüm:** Geçmiş verilerden günlük porsiyon sayısını tahmin ederek fazla ve eksik üretimi dengelemek.

## Yöntem ve Başarı Ölçütü
- **Tahmin yaklaşımı:** Başlangıç (baseline) olarak aynı `day_of_week` ve `is_exam_week` değerine sahip geçmiş günlerin ortalaması alınır; bu sonuç regresyon modeliyle karşılaştırılır.
- **Başarı ölçütü:** Temel metrik **MAE** (Ortalama Mutlak Hata — *"tahmin günde ortalama kaç porsiyon şaşıyor?"*) ile izlenir; destekleyici olarak RMSE ve tahmini israf azaltma (%) raporlanır.
- **Veri yapısı ve notu:** `data/sample_meals.csv` (`date`, `day_of_week`, `is_exam_week`, `menu_score`, `meals_served`) **örnek/yapay veri** niteliğindedir. Sınav haftası (`is_exam_week`) etkisi normal haftalarla yan yana karşılaştırılır (örnek veri ortalamalarına göre artış/azalış yönü tablo ve kartlarda açıkça belirtilir).

## Sıkça Sorulan Sorular (SSS)
1. **Bu proje neyi amaçlıyor?** Yemekhanedeki günlük yemek sayısını öngörerek gıda israfını ve yetersiz porsiyon riskini azaltmayı.
2. **Tahmin nasıl yapılıyor?** `day_of_week` ve `is_exam_week` bazlı geçmiş ortalama başlangıcı ile regresyon yaklaşımı karşılaştırılır.
3. **Başarı nasıl ölçülüyor?** Başta **MAE** olmak üzere hata metrikleri üzerinden tahmin sapması değerlendirilir.
4. **Sınav haftaları neden ayrı ele alınıyor?** Vize ve final dönemlerinde kampüs içi yoğunluk değiştiği için `is_exam_week` normal haftalardan ayrı değerlendirilir; kullanılan veri örnek/yapay veridir.
5. **Arayüz (`index.html`) tahmini anlık hesaplıyor mu?** Hayır; canlı veritabanı veya model çalıştırması yoktur, önceden hazırlanmış özetleri, örnek veriyi ve metrikleri statik olarak gösterir.
6. **Kişisel veri işleniyor mu?** Hayır; gerçek öğrenci veya personel verisi kullanılmaz.

## Sunum ve Kontrol Listesi
- [ ] Problem ve çözüm cümlelerini ayrı ayrı net ifade et
- [ ] Baseline (ortalama) vs. regresyon farkını ve MAE tanımını söyle
- [ ] `data/sample_meals.csv` dosyasının örnek/yapay veri olduğunu ve `is_exam_week` kıyasını göster
- [ ] `index.html` ve `css/style.css` ekranının statik özet sunduğunu belirt
