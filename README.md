# Burak Sadıkoğlu İnşaat — Website

Statik HTML prototipi. Mehmet Sadıkoğlu İnşaat'ın (sadikoglu.com.tr) yeni kuşak devamı.
Çift dilli (TR primary / EN secondary).

## Domainler

Burak Sadıkoğlu'na ait (hazır):
- `buraksadikoglu.com.tr` — birincil domain (TR default)
- `buraksadikoglu.com` — ikincil domain

Instagram: `@bs.insaat` (planlanan)

## Dosya yapısı

```
/
├── anasayfa-prototip.html       # Ana sayfa (TR)
├── hakkimizda.html              # Hakkımızda + grup bağlantısı
├── projeler.html                # Projeler index (Tamamlanan + Devam Eden)
├── proje-hurriyet-apartmani.html  # Tekil proje detayı
├── hizmetler.html               # Konut / Ticari / Taahhüt + süreç
├── iletisim.html                # İletişim + harita yeri
├── 404.html                     # Hata sayfası
├── vercel.json                  # Deployment config
├── en/                          # English versions
│   ├── index.html
│   ├── about.html
│   ├── projects.html
│   ├── project-hurriyet-apartmani.html
│   ├── services.html
│   └── contact.html
└── assets/
    ├── styles.css               # Paylaşımlı CSS (TR + EN)
    ├── script.js                # Hamburger nav + fade-in + yıl
    ├── head.html                # Ortak <head> referansı
    ├── og-image.jpg             # Sosyal paylaşım görseli
    ├── logos/                   # BS logosu + Mehmet Sadıkoğlu logosu + favicon
    └── projects/
        └── hurriyet-apartmani/  # Hürriyet Apartmanı görselleri
```

## Palet ve tipografi

- **Midnight Navy** `#1A2B4A` — institutional
- **Graphite** `#2C2C2A`, **Steel** `#5F5E5A`, **Concrete** `#B4B2A9` — neutrals
- **Warm Sand** `#E8DDC9` — warm light
- **Signal Red** `#C8102E` — accent only (logodaki kırmızı kareden)
- Serif: Cormorant Garamond (başlık, logo)
- Sans: Inter (gövde, UI)

## Dil (i18n)

- TR root'ta (`/anasayfa-prototip.html` vb.)
- EN `/en/` altında (`/en/index.html` vb.)
- Her sayfada nav'da TR/EN toggle
- Her sayfada `<link rel="alternate" hreflang="...">` SEO için
- `<html lang="tr">` ve `<html lang="en">` doğru

## Yayınlama (Vercel)

```bash
# Vercel CLI ile
cd "Burak Sadıkoğlu İnşaat"
vercel        # preview deploy
vercel --prod # production

# veya git push ile otomatik deploy (GitHub bağlı ise)
```

Deploy sonrası:
- `buraksadikoglu.com.tr` → Vercel'de Production domain olarak ekle
- `buraksadikoglu.com` → `buraksadikoglu.com.tr`'ye redirect (ya da aynı site)
- SSL otomatik (Vercel)

## Yapılacaklar

### Acil (içerik)
- [ ] Gerçek telefon, mail, adres bilgilerini yerleştir (iletisim.html + footerlar)
- [ ] Gerçek istatistikleri (yıl deneyimi, m², proje sayısı) güncelle
- [ ] Birlik / Çınar / Köşem projelerine fotoğraf ve detay ekle
- [ ] Tamamlanan projeler arşivini doldur
- [ ] Hürriyet için nihai fotoğrafları ve kat planlarını değiştir

### Önerilen iyileştirmeler
- [ ] İletişim formuna backend bağla (Vercel Function + mail)
- [ ] İletişim sayfasına Google Maps iframe ekle
- [ ] Favicon'u SVG versiyona taşı (keskin ekranlarda daha iyi)
- [ ] sitemap.xml ve robots.txt ekle
- [ ] Google Analytics / Plausible ekle
