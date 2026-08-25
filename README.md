# Gamelab-Website (React + Vite) — Taslak

Bu depo, Gamelab için hazırlanmış React + Vite tabanlı bir proje taslağıdır. Önemli: bu proje tek başına canlı bir web sayfası olarak çalışmıyor — bu taslaktan yola çıkarak canlı site farklı bir repoda oluşturuldu ve yayımlandı. Canlı siteye ait depo veya dağıtım URL'si için lütfen depo sahibiyle iletişime geçin.

Bu README, projeyi yerel olarak çalıştırmak, geliştirmeye devam etmek veya projeyi başka bir repoya taşımak isteyenler için hızlı rehber sunar.

## Öne çıkanlar

- React + Vite ile hızlı geliştirme (HMR)
- Bazı temel ESLint kuralları ve proje yapılandırma dosyaları
- Bu repo bir "taslak"/şablondur — üretim kullanımı için eksiklikler ve adaptasyon gereksinimleri olabilir.

> Not: Orijinal Vite React eklentileri:
> - `@vitejs/plugin-react` (Babel tabanlı)
> - `@vitejs/plugin-react-swc` (SWC tabanlı)
>
> React Compiler hâlen SWC ile tam uyumlu değildir — ilgili ilerleme için Vite/plugin-React sorunlarına bakabilirsiniz.

## Teknoloji yığını

- React
- Vite
- JavaScript
- CSS

(Depodaki dil dağılımı: JavaScript, CSS, HTML)

## Hızlı başlangıç

Ön koşullar:
- Node.js (LTS önerilir, en az v16+)
- npm veya yarn / pnpm

Yerel geliştirme:

1. Depoyu klonlayın veya zip'ten açın

   git clone https://github.com/EmirCivil06/Gamelab-Website.git

2. Paketleri yükleyin

   npm install

3. Geliştirme sunucusunu başlatın

   npm run dev

4. Üretim paketi oluşturun

   npm run build

5. Üretim paketini yerel olarak önizleyin

   npm run preview

Not: Projedeki `package.json` içindeki script isimleri farklıysa (`dev`, `build`, `preview`, `lint` vb.) ona göre çalıştırın.

## Proje yapısı (örnek)

- src/ — uygulama kaynak kodu
- public/ — statik dosyalar (favicon, index.html vb.)
- index.html — Vite giriş noktası
- package.json — bağımlılıklar ve script'ler
- vite.config.js — Vite yapılandırması

(Detaylar repo içeriğine göre değişebilir.)

## Deploy & Canlı Site Hakkında

Bu repo bir taslaktır ve canlı web sitesi burada yer almamaktadır. Canlı site bu taslaktan türetilmiş ve farklı bir repoda/ortamda barındırılmaktadır. Eğer canlı site deposuna veya dağıtım bilgilerine erişmeniz gerekiyorsa, repo sahibi veya proje sahibinden URL/repoya dair bilgi isteyin.

## Katkıda bulunma

- Hataları ve önerileri Issues bölümünde bildirebilirsiniz.
- Değişiklik yapmak isterseniz forkladıktan sonra bir Pull Request açın.
- Kodlama standartları ve linter kuralları proje içinde yer alan konfigürasyon dosyalarına göre ayarlanmalıdır.

## Bilinen notlar / tavsiyeler

- Bu depo, bir başlangıç/örnek taslağıdır; üretime taşırken erişim kontrolleri, çevresel değişken yönetimi, performans ve güvenlik incelemeleri yapılmalıdır.
- Eğer bu taslaktan canlı siteye taşımak istiyorsanız, canlı repoya taşıma, CI/CD ayarları ve domain/deploy adımlarını planlayın.

## Lisans

Bu repoda henüz bir lisans dosyası yoksa, kullanım koşullarını netleştirmek için bir `LICENSE` dosyası eklemeyi düşünebilirsiniz (ör. MIT, Apache-2.0 vb.).

---

Eğer isterseniz, README'i canlı siteye ait depoya referans verecek şekilde güncellemem veya README'e eksik gördüğünüz detayları (ör. canlı site repo URL'si, demo linki, özel kurulum adımları) eklemem için bilgileri verin — ben bunları dosyaya eklerim.