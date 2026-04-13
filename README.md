# 🔴 RedTeam Leaders Platform

Türkiye'nin seçkin red team ve CTF topluluğu için hazırlanmış, tamamen statik ve ücretsiz host edilebilir web platformu.

## 🚀 Ücretsiz Hosting Seçenekleri

### 1. GitHub Pages (Önerilen — Tamamen Ücretsiz)

```bash
git init
git add .
git commit -m "feat: initial platform launch"
git remote add origin https://github.com/KULLANICI_ADI/redteamleaders.git
git push -u origin main
```

Sonra GitHub reposunda:
**Settings → Pages → Branch: main → Save**

URL: `https://KULLANICI_ADI.github.io/redteamleaders`

---

### 2. Netlify (Sürükle-Bırak)
1. [netlify.com](https://netlify.com) → "Deploy manually"
2. `index.html` dosyasını sürükle-bırak → Anında canlı

### 3. Vercel (CLI)
```bash
npm i -g vercel
vercel
```

### 4. Cloudflare Pages
Dashboard → Pages → Connect Git repo → Build command boş bırak

---

## 📁 Dosya Yapısı
```
redteamleaders/
├── index.html    # Tüm platform tek dosyada
└── README.md
```

## ✨ Özellikler
- Leaderboard — puan tabanlı sıralama
- CTF Challenges — 4 zorluk seviyesi
- Writeups — teknik yazılar
- Team — üye profilleri
- Kayıt formu — terminal UI
- CRT scanline + grid arka plan efekti
- Tamamen responsive

## 🛠️ Özelleştirme
- Renk paleti → CSS `:root` değişkenleri
- Yeni challenge → `.challenge-card` kopyala
- Form backend → Formspree veya Netlify Forms ekle
