# EmossDroid Güncelleyici

> Geliştirici By EmossDev

Bu depo EmossDroid uygulamasının sürüm bilgisini ve güncelleme APK'larını tutar.

## Dosyalar

- `version.json` — uygulamanın okuduğu güncel sürüm bilgisi
- `EmossDroid-2.1.apk` — güncel güncelleme paketi (versionCode 5)
- `EmossDroid_2.0.apk` — önceki 2.0 sürümünün arşiv kopyası

## version.json alanları

- `versionCode`: yeni sürümün Android sürüm kodu
- `versionName`: kullanıcıya gösterilen sürüm adı
- `downloadUrl`: APK'nın doğrudan indirme adresi
- `changelog`: güncelleme ekranında gösterilen kısa yenilik listesi

Uygulama açılışta ve öne geldiğinde bu dosyayı otomatik kontrol eder.
`versionCode` cihazdaki sürümden büyükse güncelleme paneli açılır.

## Güvenlik

APK içinde bot tokenı tutulmaz. Giriş bildirimi Vercel üzerindeki
`verifyLogin` uç noktasıyla sunucu tarafında gönderilir.
