# 🍽️ Mizar · Kampüs Yemekhane Günlük Yemek Sayısı Tahmini

**Yapay Zekâya Giriş** dersi kapsamında **Mizar** takımı olarak geliştirdiğimiz bu proje, kampüs yemekhanesindeki günlük yemek tüketimini tahmin ederek **gıda israfını azaltmayı** ve **porsiyon planlamasını optimize etmeyi** amaçlar.

---

## 🎯 Problem Tanımı
Üniversite yemekhanelerinde günlük yemek sayısının sabit veya sezgisel olarak belirlenmesi iki büyük soruna yol açar:
* **Fazla üretim:** Gıda israfı ve gereksiz maliyet.
* **Eksik üretim:** Öğrencilerin mağduriyeti.

### ⚠️ Kritik Zorluk: Sınav Haftaları
Kampüs yemekhanesindeki yoğunluk normal eğitim haftalarıyla aynı değildir. Vize ve final dönemlerinde öğrenci katılımı ders programlarından bağımsız şekilde dalgalandığı için, modelimizin özellikle **sınav haftalarını (`is_exam_week`)** ayırt edecek şekilde tasarlanması hedeflenmiştir.

---

## 💡 Çözüm Yaklaşımı
Geçmiş tüketim verileri ile takvim ve bağlamsal özellikleri birleştirerek günlük porsiyon tahmini yapan bir makine öğrenmesi (regresyon) yaklaşımı kullanılmaktadır.

### Kullanılan Temel Özellikler (Features)
`veri/sample_meals.csv` veri setinde yer alan temel sütunlar:
* `date`: Tarih bilgisi
* `day_of_week`: Haftanın günü
* `is_exam_week`: Sınav haftası göstergesi (`0` / `1`)
* `menu_score`: Günün menüsünün tahmini tercih edilirlik puanı
* `meals_served`: Gerçekleşen günlük yemek sayısı *(hedef değişken)*

---

## 📊 Değerlendirme Metrikleri
Modelin başarımı şu metriklerle ölçülür:
* **MAE (Ortalama Mutlak Hata):** Günlük ortalama kaç porsiyon sapma olduğunu gösterir.
* **RMSE (Kök Ortalama Kare Hata):** Büyük tahmin sapmalarını daha ağır cezalandırır.
* **Tahmini İsraf Azalması (%):** Sabit/sezgisel tahmine kıyasla kurtarılan porsiyon oranını ifade eder.

---

## 📁 Depo Yapısı
```text
mizar-kampus-yemekhane-tahmin/
├── README.md
├── requirements.txt
├── veri/
│   └── sample_meals.csv
└── belgeler/
    └── sunum_notlari.md
    
git clone [https://github.com/Sumeyyekocaoglu1/mizar-kampus-yemekhane-tahmin.git](https://github.com/Sumeyyekocaoglu1/mizar-kampus-yemekhane-tahmin.git)
cd mizar-kampus-yemekhane-tahmin
pip install -r requirements.txt
Takım ve İş Bölümü (Mizar)
Takım Başkanı: Yiğit Özkan

İçerik, Tasarım ve Dokümantasyon: Sümeyye Kocaoğlu (Sumeyyekocaoglu1 dalı)

Kod, Veri ve Modelleme: Samet Sönmez (sametsonmez643 dalı)

Git / Dal (Branch) Akışı
ana: Projenin temiz ve teslim edilecek ana sürümü.

Sumeyyekocaoglu1: Dokümantasyon, README.md, sunum notları ve tasarım içerikleri.

sametsonmez643: Veri işleme, model eğitimi ve tahmin kodları.

    
