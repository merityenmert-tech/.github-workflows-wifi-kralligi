# ⚔ Wi-Fi Krallığı

Aynı Wi-Fi'daki telefonların birlikte oynadığı, internetsiz yerel MMORPG prototipi.

- `wifi-kralligi/` — oyun sunucusu ve web istemcisi (saf Node.js, paket kurulmaz)
- `android/` — oyunu tam ekran açan Android uygulaması (APK)
- `.github/workflows/android.yml` — APK'yı GitHub Actions'ta derler

## APK nasıl alınır

1. Depoya bu dosyaları yükle; `Actions` sekmesinde **Wi-Fi Krallığı APK** çalışır
   (elle başlatmak için *Run workflow*).
2. İş bitince sayfanın altındaki **Artifacts → WifiKralligi-apk** dosyasını indir, zip'ten çıkar.
3. `app-debug.apk` dosyasını telefona kur ("bilinmeyen kaynaklardan yükleme" izni gerekir).

## Oynamak için

1. Sunucu telefonda Termux ile çalışır:
   ```bash
   pkg install nodejs -y
   cd ~/wifi-kralligi && node server.js
   ```
2. Sunucunun yazdığı adresi (ör. `192.168.43.1:3000`) APK'daki bağlantı ekranına yaz.
   Sunucu telefonu için "Bu telefon" düğmesi yeterli.
3. Geri tuşu oyundan bağlantı ekranına döner.

Ayrıntılı oyun ve Termux kurulumu: `wifi-kralligi/README.md`.

## Not

Bu APK bir **istemcidir**; sunucuyu içinde barındırmaz. Sunucu da APK'nın içine gömülsün
istenirse (nodejs-mobile ile) bir sonraki adım olarak eklenebilir.
