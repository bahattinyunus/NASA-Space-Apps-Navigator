# 🌌 NASA Space Apps Navigator (NASA Uzay Uygulamaları Gezgini)

![NASA Space Apps Navigator Banner](./assets/banner.png)

[![Lisans: MIT](https://img.shields.io/badge/Lisans-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Derleme Durumu](https://img.shields.io/badge/derleme-ge%C3%A7ti-brightgreen.svg)](#)
[![NASA Açık Veri](https://img.shields.io/badge/NASA-A%C3%A7%C4%B1k%20Veri-blue.svg)](https://data.nasa.gov/)
[![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-blue.svg)](https://www.python.org/)

> **"Keşfetmek bizim doğamızda var. Göçebe olarak başladık ve hala göçebeyiz. Kozmik okyanusun kıyılarında yeterince uzun süre oyalandık. Sonunda yıldızlara yelken açmaya hazırız. Kozmos içimizde. Bizler yıldız tozundan yapıldık. Biz, kozmosun kendini tanımasının bir yoluyuz. Bu proje, modern bilişim ve açık veri merceğinden bu kendini keşfetme sürecini kolaylaştırmaya yönelik mütevazı bir girişimdir. Her satır kod, evrenin karmaşıklığını anlama çabamızın bir parçasıdır ve her veri noktası, sonsuzluktan bize gelen bir mektuptur."** — *Carl Sagan (Felsefi Niyetle ve Kozmik Derinlikle Genişletilmiştir)*

---

## 🚀 Proje Vizyonu ve Misyonu: Sonsuz Ufuklara Veriyle Bakmak

NASA Space Apps Navigator, NASA'nın sunduğu devasa, heterojen ve çoğu zaman teknik olarak karmaşık olan açık veri setleri arasında kaybolmadan, verinin en derin katmanlarına inmenizi sağlayan bütüncül bir **Keşif, Analiz ve Navigasyon Ekosistemi**dir. Geleneksel veri görüntüleme araçlarının ötesine geçerek, ham veriyi hikayeleştirilmeye hazır, bilimsel olarak analiz edilebilir ve görsel olarak çarpıcı bir formata dönüştürmeyi hedefler. Bu vizyon, sadece bir yazılım projesi değil, aynı zamanda insanlığın uzaydaki izini sürme arzusunun dijital bir tezahürü ve bilimsel merakın metodolojik bir metodolojisidir. Verinin demokratikleşmesi, bilginin evrenselleşmesi ve her bireyin birer uzay kaşifine dönüşebilmesi projemizin varlık sebebidir. Bilimsel veriyi sadece ulaşılabilir kılmıyor, onu anlamlı ve ilham verici bir deneyime dönüştürüyoruz.

### Temel Hedefler ve Stratejik Derin Bakış
- **Erişilebilirlik ve Veri Demokratikleşmesi:** Karmaşık NASA veri setlerini, sadece astrofizikçilerin değil, her seviyeden araştırmacının, öğrencinin ve meraklının anlayabileceği, yüksek düzeyde soyutlanmış ve optimize edilmiş bir API/arayüz yapısına büründürmek. Veriyi hapsetmek değil, onu özgür bırakarak küresel bir inovasyon dalgası başlatmak için buradayız. Bu süreçte, veri okuryazarlığını artırmayı ve bilimsel dökümantasyonu herkes için şeffaf hale getirmeyi önceliklendiriyoruz.
- **Derin Analitik ve Öngörüsel Modelleme:** Veriler arasındaki çoğu zaman gözle görülmeyen gizli korelasyonları, kaotik desenleri ve zamansal paternleri, modern makine öğrenimi algoritmaları, derin öğrenme mimarileri ve ileri istatistiksel yöntemlerle ortaya çıkarmak. Bir veri noktasının sadece bir sayı değil, bir yıldızın yaşam döngüsü, bir gezegenin atmosferik bileşimi veya evrenin genişleme hızı olabileceğini biliyoruz ve bu bilgiyi açığa çıkarıyoruz.
- **Estetik ve Büyüleyici Görselleştirme:** Uzayın sessiz, soğuk ve bazen ürkütücü verilerini, insan duyularına ve bilişsel algısına hitap eden, etkileşimli ve büyüleyici görsel hikayelere dönüştürmek. Görselleştirme bizim için sadece grafik çizmek değil, evrenin karmaşıklığını bir bakışta anlaşılır kılan, estetik kaygıları yüksek bir sanat formudur. Kullanıcılarımıza verinin içinde kaybolmak yerine, verinin rehberliğinde bir yolculuk sunuyoruz.

---

## 🛠️ Teknik Mimari ve Gelişmiş Tasarım Felsefesi

Proje, 'Separation of Concerns' (Sorumlulukların Ayrılması) prensibine sıkı sıkıya bağlı, modüler, hata toleranslı ve yüksek düzeyde ölçeklenebilir bir mimari üzerine inşa edilmiştir. Veri çekme (ingestion), işleme (transformation), analiz (analytics) ve sunum (presentation) katmanları arasındaki gevşek bağlılık (loose coupling), sistemin bir parçasını geliştirirken veya güncellerken diğer bileşenleri etkilemeden sürekli inovasyon yapmamıza olanak tanır. Mimari kararlarımızda 'High Cohesion, Low Coupling' (Yüksek Bağlılık, Düşük Bağımlılık) ilkesi ve mikro hizmet odaklı düşünce yapısı rehberimiz olmuştur. Her bileşen, kendi içinde bir mükemmeliyet merkezidir.

```mermaid
graph TD
    A[NASA Açık Veri API'leri] -->|JSON/CSV/HDF5/FITS| B(Veri Alım Katmanı: Async Fetchers & WebSockets)
    B --> C{İşleme Motoru: Çok İş parçacıklı Vektörleştirilmiş Mantık}
    C -->|Normalizasyon & Veri Temizliği| D[Verimli Veritabanı/Redis Önbellek & Sürüm Kontrolü]
    C -->|Gelişmiş Analiz & ML Tahminleme| E[PyTorch/Scikit-Learn/TensorFlow Modelleri]
    D --> F[Navigasyon Arayüzü: GraphQL/RESTful API Mesh]
    E --> F
    F -->|Gerçek Zamanlı WebGL Görselleştirme| G[Kullanıcı Paneli: Glassmorphism UI & Dashboards]
```

### Kullanılan Teknolojiler ve Derinlemesine Tercih Nedenleri
- **Ana İşlem Motoru (Core Engine):** Python 3.10+ sürümünün sunduğu en son asenkron özellikler ve tip güvenliği. Pandas, NumPy ve SciPy'nin sağladığı vektörize edilmiş işlem gücü sayesinde, merkezi işlem birimlerini zorlamadan milyonlarca satırlık astronomik veriyi milisaniyeler içinde işleyebiliyoruz.
- **Frontend ve Kullanıcı Deneyimi:** Modern Web UI prensipleri doğrultusunda, Glassmorphism estetiğiyle harmanlanmış, kullanıcıyı yormayan ama onu görsel bir şölenin içine çeken interaktif bir deneyim. React/Next.js gibi modern kütüphanelerin reaktif ve sunucu taraflı işleme (SSR) yetenekleri, uzay verilerinin akıcılığını ve anlık güncelliğini sağlar.
- **Zengin Veri Kaynakları:** NASA Open Data Portal'ın sunduğu muazzam kütüphaneler (Exoplanet Archive, Near Earth Object Web Service - NeoWs, Mars Rover Photos, NASA Image and Video Library vb.). Bu kaynaklarla kurulan dinamik ve hata toleranslı (retry mechanisms) bağlantılar, projenin her zaman en taze ve doğrulanmış veriyle beslenmesini garanti altına alır.
- **Yüksek Performanslı ve İnteraktif Görselleştirme:** D3.js, Plotly ve Three.js kütüphaneleri kullanılarak oluşturulan, GPU hızlandırmalı interaktif haritalama ve grafikler. WebGL tabanlı render teknikleri ile en karmaşık yıldız kümelerini veya yörünge mekaniklerini bile tarayıcıda akıcı ve takılmasız bir şekilde sunuyoruz.

---

## 🧪 Veri Bilimi ve Makine Öğrenimi: Evrenin Kodlarını Çözmek

NASA Navigator, sadece veri sunan statik bir araç değil, ham veriyi işleyerek anlamlı tahminler ve çıkarımlar üreten dinamik bir yapay zeka ve analitik motorudur.

- **Gelişmiş Veri Normalizasyon Hattı:** Farklı uzay görevlerinden (Kepler, Hubble, TESS, Spitzer vb.) gelen heterojen ve farklı formatlardaki veriler, özel asenkron işleyiciler tarafından standart bir şemaya oturtulur. Veri setlerindeki gürültüler (noise) gelişmiş filtreleme teknikleriyle temizlenir ve eksik veriler 'K-Nearest Neighbors' veya 'Iterative Imputer' algoritmalarıyla bilimsel hassasiyetle tamamlanır.
- **Öngörücü Gök Cismi Analizi:** Özellikle ötegezegen (exoplanet) veri setleri üzerinde eğitilmiş Random Forest ve Gradient Boosting modelleri, yeni keşfedilen gök cisimlerinin potansiyel kütle, atmosferik bileşim ve yaşanabilirlik olasılıklarını hesaplar. Bu modeller, NASA'nın geçmiş verilerinden öğrenerek gelecekteki keşifler için birer fener görevi görür.
- **Zaman Serisi ve Anomali Tespiti:** Yıldızların parlaklık değişimlerini (light curve) takip eden LSTM (Long Short-Term Memory) ağları, alışılmadık düşüşleri ve periyodik değişimleri izler. Bu sayede, potansiyel bir ötegezegen geçişi veya nadir bir astronomik olay saniyeler içinde tespit edilerek sistem tarafından otomatik olarak işaretlenir.

---

## 🛣️ Gelecek Yol Haritası: Bilimin ve Teknolojinin Sınırlarını Zorlamak

Projemiz statik bir ürün değil, sürekli büyüyen ve evrilen yaşayan bir organizmadır. Gelecek vizyonumuz, en yeni teknolojileri en eski merakımızla birleştirmektir.

- **Q1 2026: James Webb (JWST) Entegrasyonu:** James Webb teleskobundan gelen yüksek çözünürlüklü kızılötesi verilerin ve spektroskopi sonuçlarının sisteme dahil edilmesi. Bu, evrenin en kökenlerine dair verilerin kullanıcılarımıza ulaştırılması anlamına geliyor.
- **Q2 2026: Sürükleyici AR/VR Deneyimi:** Veriyi sadece ekranda görmekle yetinmeyip, VR başlıkları ile 3 boyuta taşıyarak "verinin içinde yürümek". Kullanıcıların galaksiler arasında fiziksel olarak dolaşıyormuş gibi hissedeceği bir uzay navigator modülü.
- **Q3 2026: Küresel Bilim Topluluğu Portalı:** Araştırmacıların kendi analiz sonuçlarını, modelleme çıktılarını ve özelleştirilmiş görselleştirmelerini paylaşabileceği, iş birliğine dayalı bir bulut platformu. "Citizen Science" (Vatandaş Bilimi) hareketini teknolojiyle birleştiriyoruz.
- **Q4 2026: Otonom Veri Tahminleme Ajanları:** Veri setlerinde sürekli dolaşarak insan gözünün kaçırabileceği desenleri arayan ve ilginç bulguları otomatik olarak raporlayan yapay zeka tabanlı "Dijital Astronomlar".

---

## 📂 Proje Yapısı ve Organizasyonel Verimlilik

Repo yapımız, temiz kod (clean code) prensipleri ve profesyonel yazılım geliştirme standartları (industrial standards) doğrultusunda, her bileşenin yerinin belli olduğu ve kolayca genişletilebildiği bir mimariyle kurgulanmıştır.

```text
NASA-Space-Apps-Navigator/
├── assets/             # Görsel varlıklar, UHD bannerlar, marka kimliği ve ikon setleri
├── docs/               # Mimari dokümanlar, API referansları, matematiksel modeller ve kullanıcı kılavuzları
├── scripts/            # Veri çekme botları, CI/CD otomasyonları, veritabanı migration scriptleri
├── src/                # Projenin kalbi; iş mantığı, ML modelleri ve veri işleme katmanı
├── tests/              # %100 kapsama hedefli birim, entegrasyon ve performans testleri
├── .gitignore          # Derleme çıktıları ve hassas yerel ayarların yoksayılma kuralları
├── LICENSE             # MIT Lisansı - Özgürce kullanım ve paylaşım için hukuki güvence
├── CONTRIBUTING.md     # Katkıda bulunmak isteyenler için hazırlanan teknik ve etik rehber
└── README.md           # Projenin kapsamlı dökümantasyonu ve teknik manifestosu
```

---

## 🔒 Güvenlik, Veri Gizliliği ve Standartlar

Açık kaynak projelerinde güvenlik, sadece kodu korumak değil, aynı zamanda kullanıcıların ve sistemin verisini güvence altına almaktır.

- **Hassas Bilgi ve Sır Yönetimi:** API anahtarları, veritabanı bağlantı dizeleri ve diğer hassas bilgiler asla kaynak kod içine yazılmaz. `.env.example` şablonu üzerinden, çevresel değişkenlerle ve `python-dotenv` kütüphanesiyle güvenli bir şekilde yönetilir.
- **Uçtan Uca Şifreli Veri İletişimi:** NASA sunucuları ve istemci arasındaki tüm veri trafikleri, en güncel TLS 1.3 protokolü üzerinden, man-in-the-middle (Ortadaki Adam) saldırılarına karşı tam korumalı olarak gerçekleştirilir.
- **Sürekli Güvenlik Denetimi:** Proje, GitHub Dependabot ve `safety` gibi otomatik araçlarla sürekli taranır. Üçüncü taraf kütüphanelerdeki herhangi bir zafiyet, keşfedildiği anda yamalanarak sistemin bütünlüğü korunur.

---

## 📦 Kurulum, Konfigürasyon ve Hızlı Başlangıç

### Teknolojik Ön Gereksinimler
- **Python 3.10+:** En güncel dil özelliklerinden faydalanmak için gereklidir.
- **Git:** Versiyon kontrolü ve repo yönetimi için.
- **NASA API Key:** Limitlere takılmadan veri akışı sağlamak için [api.nasa.gov](https://api.nasa.gov/) üzerinden ücretsiz alınmalıdır.

### Adım Adım Kurulum Prosedürü
1.  **Repo Klonlama:** 
    ```bash
    git clone https://github.com/bahattinyunus/NASA-Space-Apps-Navigator.git
    cd NASA-Space-Apps-Navigator
    ```
2.  **Ortam Hazırlığı:** 
    ```bash
    python -m venv venv
    source venv/bin/activate  # Windows: venv\Scripts\activate
    ```
3.  **Bağımlılık Yönetimi:** 
    ```bash
    pip install --upgrade pip
    pip install -r requirements.txt
    ```
4.  **Uygulama İcrası:** 
    ```bash
    python src/main.py --env development
    ```

---

## ❓ Sıkça Sorulan Sorular (SSS) ve Yanıtlar

**S: NASA API anahtarı kullanmak zorunlu mu?**
C: Teknik olarak zorunlu değil (DEMO_KEY kullanılabilir) ancak NASA'nın uyguladığı düşük istek limitleri nedeniyle gerçek zamanlı veri analizlerinde aksamalar yaşayabilirsiniz. Professional bir deneyim için bireysel anahtar almanız önerilir.

**S: Proje üzerinde yaptığım değişiklikleri ticari bir üründe kullanabilir miyim?**
C: Kesinlikle. MIT Lisansı projenin her türlü ticari, akademik veya kişisel amaçla değiştirilerek kullanılmasına ve dahi satılmasına izin verir. Sadece lisans metnini korumanız yeterlidir.

**S: Veri doğruluğunu nasıl garanti ediyorsunuz?**
C: Navigator, verileri doğrudan NASA'nın kurumsal API'lerinden çeker. Biz veriyi sadece bilimsel yöntemlerle normalize ediyoruz; temel astronomik veri NASA'nın kendi veritabanından geldiği için %100 NASA güvencesindedir.

---

## 🧑‍💻 Geliştirici ve Vizyoner Bilgileri

**Bahattin Yunus Çetin**
*   **Unvan:** BT Mimarı, Full-Stack Geliştirici & Veri Bilimcisi
*   **Akademik & Profesyonel Profil:** Trabzon'un Of ilçesinde eğitim hayatına devam eden Bahattin, sistem mimarileri, büyük veri işleme ve yapay zeka alanlarında uzmanlaşmaktadır. Teknolojiyi sadece bir araç değil, karmaşık dünya (ve uzay) problemlerini çözmek için bir kaldıraç olarak görmektedir.
*   **Tutku Alanları:** Otonom sistemler, kuantum bilişim, uzay mekaniği ve temiz kod mimarileri.
*   **İletişim Kanalları:** Profesyonel bağlantılar için [LinkedIn Profilim](https://www.linkedin.com/in/bahattinyunus/) veya açık kaynak projelerim için [GitHub](https://github.com/bahattinyunus) adresimi ziyaret edebilirsiniz.

---
<p align="center">
  <strong>"Ad Astra Per Aspera" — Zorluklarla Yıldızlara.</strong><br>
  Bu proje, NASA Space Apps Challenge topluluğuna, tüm uzay meraklılarına ve bilginin peşinde koşan özgür ruhlara adanmıştır. 🌠
</p>
ਊ瀼愠楬湧∽散瑮牥㸢 㰠畳㹢敄楳湧戠⁹猼牴湯㹧牁瑡䐠湹浡捩㱳猯牴湯㹧⼼畳㹢㰊瀯ਾ

---

<!-- ARAT-DYNAMICS-BRAND -->
<div align="center">

<h3>NASA Space Apps Navigator — HAVACILIK &amp; UZAY</h3>

<p>
  <i>Gökyüzü ve uzay teknolojileri için tasarlanan ileri mühendislik projesi.</i>
</p>

<p>
  <a href="https://github.com/ARAT-DYNAMICS">
    <img src="https://img.shields.io/badge/ARAT_DYNAMICS-ENGINEERING-0B1F3A?style=for-the-badge" alt="Arat Dynamics Engineering" />
  </a>
  <a href="https://github.com/bahattinyunus/NASA-Space-Apps-Navigator#readme">
    <img src="https://img.shields.io/badge/PROJECT%20FOCUS-HAVACILIK%20%26%20UZAY-C8102E?style=for-the-badge" alt="PROJECT FOCUS: HAVACILIK & UZAY" />
  </a>
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/OPEN_SOURCE-ARAT_DYNAMICS-1E293B?style=for-the-badge" alt="Open source by Arat Dynamics" />
  </a>
</p>

<p>
  <strong>Building What Comes Next</strong><br/>
  <sub>Tasarım &amp; Mühendislik: <a href="https://github.com/ARAT-DYNAMICS"><strong>Arat Dynamics</strong></a> &nbsp;·&nbsp; <a href="https://github.com/bahattinyunus"><strong>Bahattin Yunus ÇETİN</strong></a></sub>
</p>

<p>
  <sub><a href="https://github.com/bahattinyunus/NASA-Space-Apps-Navigator#readme">↑ Başa Dön</a></sub>
</p>

</div>
<!-- /ARAT-DYNAMICS-BRAND -->
