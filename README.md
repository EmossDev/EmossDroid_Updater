# EmossDroid Güncelleyici

> Geliştirici By EmossDev

Bu depo EmossDroid uygulamasının sürüm bilgisini ve güncelleme APK'larını tutar.

## Dosyalar

- `version.json` — uygulamanın okuduğu güncel sürüm bilgisi
- `EmossDroid-2.2.apk` — güncel güncelleme paketi (versionCode 6)
- `EmossDroid-2.1.apk` — önceki 2.1 sürümünün arşiv kopyası
- `EmossDroid_2.0.apk` — önceki 2.0 sürümünün arşiv kopyası

## version.json alanları

- `versionCode`: yeni sürümün Android sürüm kodu
- `versionName`: kullanıcıya gösterilen sürüm adı
- `downloadUrl`: APK'nın doğrudan indirme adresi
- `changelog`: güncelleme ekranında gösterilen kısa yenilik listesi

Uygulama açılışta ve öne geldiğinde bu dosyayı otomatik kontrol eder.
`versionCode` cihazdaki sürümden büyükse güncelleme paneli açılır.

## Güvenlik

Giriş bildirimleri sahip botu üzerinden gönderilir. APK'yı yalnızca bu
resmi depodan indirin.
