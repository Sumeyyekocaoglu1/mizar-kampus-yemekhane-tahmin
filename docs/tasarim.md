# Mizar · Kampüs Yemekhane — Tasarım Notları

## Görsel Kimlik ve Renk Paleti
- **Ana zemin:** Koyu ardıç / koyu zümrüt tonları (`#0d261e` – `#12352a`)
- **Kart yüzeyleri:** Yumuşak koyu yeşil/gri yüzeyler ve ince açık kenarlıklar
- **Vurgu:** Okunaklı açık metin ve `is_exam_week` satır/rozetleri için ayrı bir vurgu rengi

## Yerleşim ve Bileşen Planı
- **Üst başlık (Header):** Proje adı, ders bilgisi ve statik özet etiketi
- **Metrik & yöntem kartları:** Baseline vs. regresyon kıyas notu, **MAE**, RMSE ve tahmini israf azaltma (%) alanları
- **Karşılaştırma & veri tablosu:** Normal hafta ile `is_exam_week` ortalamalarının yan yana görünümü ve `data/sample_meals.csv` sütunları (`date`, `day_of_week`, `is_exam_week`, `menu_score`, `meals_served`); dar ekranlarda yatay kaydırılabilir yapı

## Görsel / Kapak Promptu (İsteğe Bağlı)
`Minimalist dark-slate and emerald-green editorial UI banner (16:9) for "MIZAR · Kampüs Yemekhane Tahmini", showing normal weekdays vs. is_exam_week comparison, MAE KPI card, and "Sample / Synthetic Data" badge, no watermarks.`

## Tasarım Kontrol Listesi
- [ ] `index.html` içindeki `css/style.css` bağlantısı çalışıyor mu?
- [ ] Normal hafta vs. `is_exam_week` kıyas kartı mobilde taşmadan hizalanıyor mu?
- [ ] Statik görünüm etiketi (canlı hesaplama olmadığı) arayüzde çelişki yaratmıyor mu?

