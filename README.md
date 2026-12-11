# EmossDroid Güncelleme Deposu

Bu depo EmossDroid uygulamasının sürüm bilgisini ve güncelleme APK'sını tutar.

## Dosyalar

- `version.json` — uygulamanın okuduğu güncel sürüm bilgisi
- `EmossDroid-1.2.apk` — güncelleme paketi

## version.json alanları

- `versionCode`: yeni sürümün Android sürüm kodu
- `versionName`: kullanıcıya gösterilen sürüm adı
- `downloadUrl`: APK'nın doğrudan indirme adresi
- `changelog`: güncelleme ekranında gösterilen kısa yenilik listesi

Uygulama açılışta ve öne geldiğinde bu dosyayı otomatik kontrol eder.
`versionCode` cihazdaki sürümden büyükse güncelleme paneli açılır.

Geliştirici: EmossDev

## Güvenlik

APK içinde bot tokenı tutulmaz. Giriş bildirimi Vercel üzerindeki
`verifyLogin` uç noktasıyla sunucu tarafında gönderilir.
