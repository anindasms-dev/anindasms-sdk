# Güncelleme Notları

AnindaSMS REST API v1 ve resmi SDK'lardaki önemli değişiklikler burada listelenir.
En yeni sürüm üstte. Sürümler [Semantic Versioning](https://semver.org/lang/tr/) kuralına uyar.

## v1.2.0 — 11.12.2026

> ⚠️ SMS Doğrulama uç noktalarında değişiklik var. Güncellemeden önce **Uyumsuz değişiklikler** bölümünü inceleyin.

### ✨ Yenilikler
- **`GET /countries?service=wa`** — seçilen servis için ülkeleri listeler (sitedeki liste ile aynı). SDK: `countries(service)`.
- **Teklifler:** `GET /prices?service=wa&country=TR` artık sitedeki gibi **tüm teklifleri** ("Servis 1", "Servis 2" …) fiyat ve stokla döndürür.
- **`POST /order` için `offer` parametresi** — `/prices` yanıtındaki teklifi seçerek sipariş verirsiniz. Boş bırakırsanız en ucuz stoklu teklif alınır.
- **Siteyle aynı fiyat:** API fiyatları sitedeki sağlayıcı/servis kârını ve **VIP kademe indiriminizi** içerir; sipariş de aynı tutardan tahsil edilir.
- **VIP kademesine göre limit:** dakikalık API limitiniz VIP kademenize göre belirlenir (sınırsız tanımlı kademelerde limit yoktur).
- **Tüm API yanıtları ve hata mesajları artık İngilizce.**
- **USD fiyat:** tüm fiyatlar artık USD olarak da döner (price_usd, price_from_usd, cost_usd, alance_usd, ormatted_usd ve usd_try_rate). Ücret yine TL bakiyenizden, sitedeki kurla düşülür — sizin tarafınızda kur çevirmesine gerek yok.

### 🔁 Değişenler (uyumsuz)
- `GET /prices` artık `service` ve `country` parametrelerinin **ikisini de** ister (ülkeleri listelemek için `/countries`).
- SMS ülke kodları artık sağlayıcıya özel sayısal ID (ör. `62`) yerine **ISO-2** (`TR`, `US`, `GB` …).
- `createOrder(service, country, offer?)` eski `operator` argümanının yerine geçti (sunucu `operator` alanını takma ad olarak kabul etmeye devam eder).
- `/services` sitedeki katalogun aynısını döner.
- API anahtarı olmayan istekler IP başına günde 3 ile sınırlıdır ve `401` döner.

### 🧩 SDK'lar (PHP · Python · Node.js · C# · Go)
- `countries(service)` eklendi; `prices(service, country)` artık zorunlu ülke alır; `createOrder(..., offer)`.
- Go: `Countries()` ve `Prices()` eklendi; `OrderResponse` yapısına `offer` alanı eklendi.
- Paket sürümleri **1.2.0** yapıldı.

### 🔒 Değişmeyenler
- Kiralama (Rent), Proxy, eSIM ve Mail uç noktalarının istek biçimi aynı (mesajlar artık İngilizce).

## v1.1.0
- Tüm SDK'lara (PHP, Python, Node.js, C#, Go) Numara Kiralama (Rent), Proxy, eSIM ve Geçici Mail API'leri eklendi.

## v1.0.0
- REST API v1 ve PHP, Python, Node.js, C#, Go SDK'larının ilk sürümü.