# Bostanlı Kalkış — Android

Bostanlı İskele hafta içi kalkış saatlerini gösteren, internetsiz çalışan Android uygulaması.
Sayfa `app/src/main/assets/www/` altında; saatler `index.html` içindeki `RAW` listesinde.

## APK almanın iki yolu

**A) GitHub (bilgisayara bir şey kurmadan)**
1. GitHub'da yeni bir depo açın ve bu klasörün içeriğini yükleyin (`.github` klasörü dahil).
2. Depoda **Actions** sekmesinde "APK derle" çalışır (~3-4 dk).
3. Biten çalıştırmanın altındaki **Artifacts › BostanliKalkis-apk** dosyasını indirin, zip'in içindeki `app-debug.apk`'yı telefona atın.

**B) Android Studio**
1. Android Studio › Open › bu klasör.
2. Build › Build App Bundle(s) / APK(s) › Build APK(s).
3. Çıktı: `app/build/outputs/apk/debug/app-debug.apk`.

## Telefona kurulum
APK'yı telefonda açın; "Bilinmeyen kaynaklardan yükleme" izni istenirse verin.

## Saatleri güncellemek
`app/src/main/assets/www/index.html` içindeki `RAW` bölümünde ilgili hattın `wk:` satırını değiştirip yeniden derleyin.
