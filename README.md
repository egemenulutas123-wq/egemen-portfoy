**Türkçe** / [English](README.en.md)

# Egemen Ulutaş — Proje Portföyü

**Piksel fiziği, dinamik ışık ve otonom drone sürüsü. Üç etkileşimli proje tek sayfada.**

[![Canlı demo · Vercel](https://img.shields.io/badge/Canl%C4%B1%20demo-Vercel-171717?style=for-the-badge&logo=vercel&logoColor=white)](https://egemen-portfoy.vercel.app)

`main` dalına yapılan her push, portföyün iki dil sürümünü Vercel’de otomatik olarak günceller.

![Portföyün masaüstü görünümü ve üç proje kartı](docs/screenshots/desktop.png)

## Projenin amacı

Portföy, geliştirdiğim üç tarayıcı uygulamasını ortak bir giriş noktasında topluyor. Her proje kartı gerçek uygulama ekran görüntüsü, kısa açıklama, teknoloji etiketleri ve doğrudan demo bağlantısı içeriyor. Böylece ziyaretçiler uygulamaları karşılaştırıp ilgilerini çeken projeyi hemen deneyebiliyor.

| Proje | Ne yapıyor? | Teknolojiler | Demo |
| --- | --- | --- | --- |
| **Elemental Sandbox** | 14 elementle parçacık fiziği, kimyasal tepkimeler ve ısı yayılımı deneyleri | TypeScript, Vite, Canvas 2D, TypedArray | [Aç ↗](https://elemental-sandbox-three.vercel.app) |
| **LumaSprite Studio** | Katmanlı piksel çizimi, animasyon, normal harita ve canlı ışık önizlemesi | TypeScript, Vite, Canvas 2D, WebGL2, GLSL | [Aç ↗](https://lumasprite-studio.vercel.app) |
| **SwarmGCS** | Waypoint, yasak bölge, formasyon ve canlı telemetriyle 12 drone simülasyonu | Python, FastAPI, WebSocket, React, TypeScript, Canvas 2D | [Aç ↗](https://swarmgcs.onrender.com) |

## Portföyün teknolojileri

- **HTML5** sayfa yapısını, proje kartlarını ve erişilebilir görsel açıklamalarını sağlar.
- **CSS** masaüstünde üç sütun, dar ekranda tek sütunlu düzeni oluşturur. Klavye odak göstergeleri ve azaltılmış hareket tercihi de CSS ile ele alınır.
- **JPEG** uygulamalardan alınmış ekran görüntülerini web için küçültülmüş biçimde sunar.
- **Vercel** statik portföyü HTTPS üzerinden yayınlar.

## Klasör yapısı

```text
egemen-portfoy/
├── index.html                 # Portföy içeriği ve demo bağlantıları
├── en/index.html              # İngilizce portföy
├── style.css                  # Tipografi, proje kartları ve mobil düzen
├── images/
│   ├── elemental.jpg          # Elemental Sandbox proje görseli
│   ├── lumasprite.jpg         # LumaSprite Studio proje görseli
│   └── swarm.jpg              # SwarmGCS proje görseli
├── docs/screenshots/
│   ├── desktop.png            # Türkçe masaüstü görünümü
│   ├── mobile.png             # Türkçe mobil görünüm
│   ├── desktop-en.png         # İngilizce masaüstü görünümü
│   └── mobile-en.png          # İngilizce mobil görünüm
├── README.md                  # Türkçe dokümantasyon
└── README.en.md               # İngilizce dokümantasyon
```

## Yerelde aç

```sh
git clone https://github.com/egemenulutas123-wq/egemen-portfoy.git
cd egemen-portfoy
```

Python kuruluysa proje klasöründe `python -m http.server 8000` çalıştır ve [yerel portföyü](http://127.0.0.1:8000) aç. Türkçe ve İngilizce sayfalar aynı statik CSS dosyasını ve görselleri kullanır.

## Mobil görünüm

<img src="docs/screenshots/mobile.png" alt="Canlı portföyün tek sütunlu mobil görünümü" width="390">

Canlı portföy masaüstü ve mobil Chrome’da kontrol edildi. Üç ekran görüntüsünün yüklendiği ve üç canlı demo adresinin başarılı yanıt verdiği doğrulandı.
