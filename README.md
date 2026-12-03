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

## Görünüm

Oyun WebGL ile **3B** çizilir (karakterler, canavarlar, ağaçlar, kamp ateşi, ışık ve gölge). Cihaz WebGL
desteklemezse otomatik olarak eski 2B görünüme düşer. Elle 2B için adrese `?flat=1` eklenebilir.

## Oynamak için

**Tek başına:** APK'yı aç, **Tek başıma oyna**'ya bas. İnternet, Termux ya da sunucu gerekmez;
oyun mantığı telefonun içinde (WebView'da) çalışır.

**Arkadaşlarla (aynı Wi-Fi):** Bir telefonda Termux ile sunucuyu çalıştır:
```bash
pkg install nodejs -y
cd ~/wifi-kralligi && node server.js
```
Sunucunun yazdığı adresi (ör. `192.168.43.1:3000`) APK'daki bağlantı ekranına yaz.

Geri tuşu oyundan ana ekrana döner. Ayrıntılı oyun ve Termux kurulumu: `wifi-kralligi/README.md`.

## Geliştirici notu

`wifi-kralligi/public/local-server.js`, `server.js` içindeki oyun mantığından otomatik
üretilir. `server.js` değişirse yeniden üret:
```bash
python3 wifi-kralligi/tools/make-local-server.py
node wifi-kralligi/tools/solo-test.js
```
