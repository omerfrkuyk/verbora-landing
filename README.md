# Verbora Landing Page

Verbora'nın tanıtım/bekleme listesi sayfası. Bu branch (`landing-page`) sadece bu statik
siteyi içerir, oyunun Flutter kodundan tamamen ayrıdır.

## GitHub Pages ile yayınlama

1. GitHub'da repo → **Settings → Pages**
2. **Source**: `Deploy from a branch`
3. **Branch**: `landing-page` / `root`
4. Kaydet, birkaç dakika içinde şu adreste yayında olur:
   `https://omerfrkuyk.github.io/verbora/`

## Dosya yapısı

```
index.html       → Ana sayfa (tek dosya, tüm CSS/JS gömülü)
images/           → Hero, feature, testimonial, avatar görselleri (JPEG, optimize edilmiş)
```

## Güncelleme

Görsel değiştirmek için `images/` klasöründeki ilgili dosyanın üzerine aynı isimle
yeni dosyayı koy, commit + push yeterli — `index.html` içindeki referanslar otomatik
güncel görseli kullanır.
