<div align="center">

# Ekstre — Akıllı Banka Ekstresi & AI Finansal Analiz Platformu

**Banka ekstrelerinizi (PDF & CSV) otomatik ayrıştıran, Google Gemini yapay zekası ile işlemleri derinlemesine anlamlandıran ve mat kurumsal bankacılık arayüzüyle finansal durumunuzu görselleştiren modern web uygulaması.**

[![Ruby on Rails](https://img.shields.io/badge/Rails-8.1-CC0000?style=flat-square&logo=rubyonrails&logoColor=white)](https://rubyonrails.org/)
[![Ruby](https://img.shields.io/badge/Ruby-4.0.6-CC342D?style=flat-square&logo=ruby&logoColor=white)](https://www.ruby-lang.org/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-17-336791?style=flat-square&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-v4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![Hotwire](https://img.shields.io/badge/Hotwire-Turbo_%26_Stimulus-FF7700?style=flat-square)](https://hotwired.dev/)
[![Gemini AI](https://img.shields.io/badge/Google_Gemini-3.5_Flash_Lite-8E75B2?style=flat-square&logo=google&logoColor=white)](https://ai.google.dev/)

[Ekran Görüntüleri](#-ekran-görüntüleri) · [Özellikler](#-öne-çıkan-özellikler) · [Mimari](#-veritabanı-ve-proje-mimarisi) · [Kurulum](#-kurulum-ve-çalıştırma) · [Testler](#-test-ve-kalite-güvencesi)

</div>

---

## Ekran Görüntüleri

### Finansal Kontrol Paneli (`KPI'lar, 6 Aylık Trend & Kategori Dağılımı`)
![Ekstre Finansal Kontrol Paneli](docs/screenshots/dashboard.png)

<details open>
<summary><b>Ekstre Listesi, İşlem Detayı & Mobil Görünüm</b></summary>

| Yüklenen Ekstreler (`6 Banka`) | Ekstre İnceleme & AI Analiz Tablosu |
| :---: | :---: |
| ![Yüklenen Ekstreler](docs/screenshots/statements.png) | ![Ekstre Detay](docs/screenshots/statement-detail.png) |

<p align="center">
  <img src="docs/screenshots/mobile-dashboard.png" alt="Ekstre Mobil Kontrol Paneli" width="240" />
</p>

</details>

---

## Genel Bakış

**Ekstre**, Türkiye'deki bankaların (Garanti BBVA, İş Bankası, Yapı Kredi, Akbank, QNB Finansbank, Enpara vb.) e-ekstre PDF ve CSV dosyalarını içe aktaran, karmaşık POS ve kurum kodlarını yapay zeka ile temizleyen ve harcamalarınızı anlamlı içgörülere dönüştüren modern bir bütçe takip platformudur.

```mermaid
flowchart LR
    A["Banka Ekstresi (PDF / CSV)"] --> B["Poppler pdftotext / CSV Parser"]
    B --> C["CategorizeTransactionsJob"]
    C --> D["Gemini 3.5 Flash Lite<br/>(yoksa yerel kural motoru)"]
    D --> E[("PostgreSQL<br/>Temiz Satıcı + Kategori + Analiz")]
    E --> F["Finansal Kontrol Paneli<br/>(Chart.js + Turbo Streams)"]
```

---

## Öne Çıkan Özellikler

### 1. Hibrit Ekstre Ayrıştırma Motoru (`PDF & CSV`)
- **Poppler `pdftotext` Motoru:** Tablo düzenini koruyarak banka PDF e-ekstrelerinden satır satır veri çıkarımı.
- **Otomatik Banka Tespiti:** Ekstre başlık ve formatından bankayı otomatik tanır.
- **Borç / Alacak & Türkçe Format Desteği:** Pozitif gelir ve negatif gider tutarlarını, Türkçe ondalık/binlik ayracı (`1.250,50 ₺`) ve döviz kodlarını doğru biçimde ayrıştırır.

### 2. Gemini 3.5 Derin Semantik Analiz
- **Model:** `gemini-3.5-flash-lite` (`GEMINI_MODEL` ile değiştirilebilir).
- **Yapılandırılmış JSON Çıktı:** `merchant_name` (temiz satıcı adı), `ai_analysis` (1 cümle Türkçe açıklama) ve `confidence_score`.
- **Kesintisiz Fallback Motoru:** API anahtarı tanımlı olmadığında veya kota dolduğunda yerel Türkçe finansal kural motoru sınıflandırmayı sürdürür.

### 3. Etkileşimli Bankacılık Kontrol Paneli
- **KPI Kartları:** Aylık toplam gider, toplam gelir, net nakit akışı / bakiye, ağırlıklı harcama kategorisi ve aydan aya tasarruf oranı.
- **Aylık Harcama & Gelir Trendi (Chart.js):** Tıklanabilir seri filtreleriyle son 6 aylık nakit akışı grafiği.
- **Kategori Dağılımı Halka Grafiği (Doughnut):** Üzerine gelinen kategori dilimi dışa doğru genişler (`hoverOffset: 20`) ve merkezde tutarı gösterir.

### 4. Hotwire Turbo Streams ile Satır İçi Düzenleme
- Ekstre tablosunda kategori değiştirildiğinde sayfa yenilenmeden arka planda kaydedilir ve işlem rozeti anlık olarak güncellenir.

### 5. Profesyonel Mat Bankacılık Tasarımı
- **Mat derin grafit (`#111215`)**, **antrasit kartlar (`#18191E`)**, **vişne kırmızısı (`#B91C1C`)**, rakam hizalama için `tabular-nums` ve **`Inter`** tipografisi.

---

## Teknoloji Yığını

| Katman | Teknoloji | Açıklama |
| :--- | :--- | :--- |
| **Backend** | Ruby `4.0.6` / Rails `8.1` | Modern Rails mimarisi, Propshaft, Solid Queue |
| **Veritabanı** | PostgreSQL `16+` / `17` | İlişkisel finansal veri modeli ve indeksler |
| **Frontend** | Hotwire (Turbo & Stimulus) | JavaScript SPA yükü olmadan reaktif arayüz |
| **Stil / Tasarım** | Tailwind CSS `v4` | Mat kurumsal bankacılık paleti ve duyarlı düzen |
| **Grafikler** | Chart.js | Trend çizgi ve dinamik halka grafikleri |
| **Yapay Zeka** | Google Gemini API | `gemini-3.5-flash-lite` ile işlem analizi |
| **PDF Ayrıştırıcı** | Poppler `pdftotext` | Tablo düzeni korumalı metin çıkarma |

---

## Veritabanı ve Proje Mimarisi

```text
Ekstre/
├── docs/screenshots/                   # Masaüstü ve mobil ekran görüntüleri
├── app/
│   ├── controllers/
│   │   ├── dashboard_controller.rb     # KPI'lar, trendler ve halka grafik verisi
│   │   ├── statements_controller.rb    # PDF/CSV yükleme ve otomatik yönlendirme
│   │   ├── transactions_controller.rb  # Turbo Stream satır içi kategori güncelleme
│   │   └── categories_controller.rb    # Kategori listesi
│   ├── javascript/controllers/
│   │   └── chart_controller.js         # Chart.js etkileşimleri ve filtreler
│   ├── jobs/
│   │   └── categorize_transactions_job.rb # Asenkron AI sınıflandırma işi
│   ├── models/                         # Category, Statement, Transaction
│   ├── services/
│   │   ├── gemini_categorizer.rb       # Gemini 3.5 semantik analiz ve kural motoru
│   │   └── statement_parsers/          # CSV ve Poppler tabanlı PDF ayrıştırıcılar
│   └── views/                          # Dashboard, Ekstre ve İşlem görünümleri
├── db/
│   ├── migrate/                        # PostgreSQL şema taşıma dosyaları
│   ├── samples/sample_bank_statement.csv # Örnek banka ekstresi CSV dosyası
│   └── seeds.rb                        # 11 kategori, 6 aylık ekstre ve 88 işlem
└── test/                               # 29 birim ve entegrasyon testi
```

---

## Kurulum ve Çalıştırma

### 1. Sistem Gereksinimleri
- **Ruby** `4.0+`
- **PostgreSQL** `16+`
- **Poppler Utils** (PDF e-ekstre ayrıştırma için):
  ```bash
  # Ubuntu / Debian
  sudo apt install poppler-utils -y

  # macOS (Homebrew)
  brew install poppler
  ```

### 2. Depoyu Klonlayın ve Bağımlılıkları Yükleyin

```bash
git clone https://github.com/Ahmetdemirci17/Ekstre.git
cd Ekstre
bundle install
```

### 3. Ortam Değişkenleri (`.env`)

```env
GEMINI_API_KEY=your_google_gemini_api_key_here
GEMINI_MODEL=gemini-3.5-flash-lite
```

> API anahtarı tanımlanmadığında yerel Türkçe kural motoru sayesinde uygulama eksiksiz çalışır.

### 4. Veritabanını Hazırlayın ve Başlatın

```bash
bin/rails db:prepare db:seed
bin/dev
# veya
bin/rails server
```

`db:seed` komutu **11 kategori**, son 6 aya ait (Nisan–Eylül 2026) **6 Türk bankası ekstresi** ve **88 gerçekçi işlemi** veritabanına yükler. Ardından tarayıcınızda **`http://localhost:3000`** adresini açın.

---

## Test ve Kalite Güvencesi

```bash
bin/rails test
```

Test paketi toplam **29 test (`112 assertion`)** içerir:
- Model doğrulamaları ve bakiye hesaplamaları
- CSV ve PDF ayrıştırıcılarının Türkçe karakter / sayı formatı testleri *(PDF testleri için sistemde `poppler-utils` / `pdftotext` kurulu olmalıdır; bu ortamda `pdftotext` olmadan `26/29` test geçmektedir)*
- Gemini AI yanıt ve çevrimdışı kural motoru testleri
- Ekstre yükleme, ayrıştırma ve asenkron kategorilendirme entegrasyon akışı
