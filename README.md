# PAÜ Gamelab — Topluluk Web Sitesi

![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-7-646CFF?logo=vite&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss&logoColor=white)
![PocketBase](https://img.shields.io/badge/PocketBase-Backend-B8DBE4?logo=pocketbase&logoColor=black)
![ESLint](https://img.shields.io/badge/ESLint-9-4B32C3?logo=eslint&logoColor=white)

Pamukkale Üniversitesi Dijital Oyun Geliştirme ve Tasarım Topluluğu **(PAÜ Gamelab)**'ın canlıda yayında olan resmi tanıtım sitesinin canlıya alınmadan önceki bir görünümü (snapshot). 

🔗 **Canlı Site:** [PAÜ Gamelab](https://paugamelab.com/) <br>
👤 **Rol:** Frontend ve Backend Geliştirici (Frontend + İçerik Altyapısı) <br>
🛠️ **Durum:** Production — aktif kullanımda

## Öne Çıkanlar

- **Headless içerik yönetimi:** Duyuru, etkinlik ve proje içeriklerini koda gömmek yerine **PocketBase**'i backend olarak entegre ettim; topluluk yöneticileri kod değişikliği veya yeniden deploy gerekmeden veri tabanına içerik ekleyip güncelleyebiliyor.
- **Sıfırdan slider bileşeni:** Hazır bir kütüphaneye bağımlı kalmak yerine, fare ve dokunmatik sürüklemeyi (drag threshold ile) destekleyen, sonsuz döngülü bir Carousel bileşenine sahip.
- **Uçtan uca akışkan responsive tasarım:** Sabit Tailwind breakpoint'leri yerine, arayüzün tamamında `clamp()` tabanlı akışkan boyutlandırma kullanarak tüm ekran genişliklerinde tutarlı bir görünüm sağladım.
- **Performans odaklı yükleme:** `React.lazy` + `Suspense` ile Carousel bileşenini code-splitting'e tabi tutarak ilk sayfa yükleme boyutu küçültüldü.
- **Kod/içerik ayrımı:** Navigasyon menüsü ve sosyal medya bağlantıları, doğrudan JSX içine gömülmek yerine merkezi bir JSON konfigürasyon dosyasından (`component-config.json`) besleniyor.
- **Tür bazlı dinamik UI:** Duyuru kartları, PocketBase'den gelen `Type` alanına göre çalışma zamanında farklı renk şemalarıyla render ediliyor.

## Teknoloji Yığını

| Katman | Kullanılan | Neden |
| --- | --- | --- |
| UI | React 19 | Bileşen tabanlı, geniş ekosistem |
| Build Tool | Vite 7 (SWC) | Hızlı HMR, düşük konfigürasyon maliyeti |
| Stil | Tailwind CSS 4 | Tutarlı tasarım sistemi, hızlı iterasyon |
| Backend / CMS | PocketBase | Tek dosyalık, self-hosted, gerçek zamanlı API'li backend |
| Slider | Swiper + özel Carousel | Karmaşık galeri için Swiper, hafif liste görünümü için özel çözüm |
| Lint | ESLint 9 (flat config) | react-hooks ve react-refresh kurallarıyla kod kalitesi |

## Mimari

Site, bölümler arası anchor navigasyonu ile çalışan **tek sayfalık (SPA)** bir yapıya sahiptir — Hakkımızda, Duyurular, Projeler ve İletişim aynı sayfada, `NavigationBar` üzerinden erişilir. İçerik katmanı tamamen backend'den (PocketBase) beslenir; bu sayede içerik güncellemeleri front-end deploy'undan bağımsızdır.

```
├── public/                     # Statik ikonlar
├── src/
│   ├── assets/                 # Özel fontlar (Pixeloid, Pixelon), logolar
│   ├── components/
│   │   ├── AnnouncementDashboard.jsx   # Duyuruları çeker, Carousel'e besler
│   │   ├── Background.jsx              # Kayan arka plan
│   │   ├── BurgerMenu.jsx              # Mobil navigasyon (outside-click hook'u)
│   │   ├── Carousel.jsx                # Sıfırdan yazılmış slider
│   │   ├── ContactBar.jsx              # Sosyal medya bağlantı barı
│   │   └── NavigationBar.jsx           # Sabit üst navigasyon
│   ├── data/component-config.json      # Nav + sosyal medya konfigürasyonu
│   ├── lib/pocketbase.js               # PocketBase istemci örneği
│   ├── pages/
│   │   ├── About.jsx                   # Hakkımızda + Etkinlikler + Duyurular
│   │   ├── Projects.jsx                # Proje portfolyösü
│   │   └── Contact.jsx                 # İletişim / katılım
│   └── App.jsx                         # Bölümleri birleştiren kök bileşen
└── vite.config.js
```

## Backend Şeması (PocketBase)

**`Items`** — duyurular ve projeler tek koleksiyonda, `Type` alanıyla ayrışıyor.

| Alan | Tip | Kullanım |
| --- | --- | --- |
| `Header`, `Content` | text | Kart başlığı/açıklaması |
| `Image`, `Media` | file / url | Görsel ve tıklama hedefi |
| `Type` | text | `Project` → Projeler; `Education/Fun/Notice` → duyuru rengi |
| `isArchived` | bool | Listeden gizleme |
| `projectPublished` | date | Varsa öncelikli tarih gösterimi |

**`AboutPageItems`** — etkinlik galerisi (`Header`, `Content`, çoklu `Images`).

## Yerel Geliştirme

```bash
git clone https://github.com/EmirCivil06/Gamelab-Website.git
cd Gamelab-Website
npm install
npm run dev
```

| Komut | Açıklama |
| --- | --- |
| `npm run dev` | HMR'li geliştirme sunucusu |
| `npm run build` | Üretim derlemesi |
| `npm run preview` | Derlenmiş çıktıyı önizleme |
| `npm run lint` | ESLint kontrolü |

## Sıradaki Geliştirmeler

- PocketBase bağlantı adresini ortam değişkenine (`VITE_POCKETBASE_URL`) taşımak
- Kullanılmayan bağımlılıkları (`react-router-dom`, `react-select`) temizlemek
- Placeholder görseli `public/`'ten `src/assets`'e taşımak

## Katkıda Bulunanlar

Katkıda bulunanlara teşekkürlerimi sunuyorum.
| Kişi | Rol |
| --- | --- |
| [Yusuf Enes Metin](https://github.com/0xREISUB) | Deployment |
| [Semih Bahadır Biçer](https://github.com/Semi-Bicer) | Frontend Tasarımı |
| [Ali Arhan Çatalbaş](https://github.com/a-arhanc) | Moderatörlük |

## Topluluk

[Instagram](https://www.instagram.com/paugamelab/) · [Discord](https://discord.gg/WJR96dUbP7) · [WhatsApp](https://chat.whatsapp.com/Ge8iLbuu2KaKe61hLGHRzq)
