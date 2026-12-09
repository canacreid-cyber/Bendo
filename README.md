# Bendo — Minimalist Vault (Offline App)

Aplikasi vault minimalis untuk menyimpan akun e-commerce & media sosial. Sekarang dikemas
sebagai aplikasi Android **100% offline** menggunakan [Capacitor](https://capacitorjs.com/).

## Struktur

```
www/                      # Aset web aplikasi (dibundel ke dalam APK)
  index.html              # Aplikasi (versi offline, semua aset lokal)
  vendor/                 # Tailwind, Lucide, dan font yang di-vendor
android/                  # Proyek native Android (Capacitor)
.github/workflows/        # CI: build APK otomatis via GitHub Actions
capacitor.config.json     # Konfigurasi Capacitor
```

Semua CDN (Tailwind, Google Fonts, Lucide) sudah diganti dengan file lokal di `www/vendor`,
sehingga aplikasi berjalan tanpa koneksi internet. Aplikasi bahkan **tidak meminta izin
INTERNET** di AndroidManifest.

Data disimpan di `localStorage` WebView (persisten selama aplikasi tidak di-uninstall).
Ekspor cadangan JSON memakai plugin native Filesystem + Share (tombol **Ekspor** akan membuka
dialog berbagi/simpan Android). Impor tetap lewat pemilih file Android.

## Download APK (langsung)

APK debug terbaru selalu tersedia di halaman Releases:

**https://github.com/canacreid-cyber/Bendo/releases/download/debug-latest/bendo-debug.apk**

Buka link itu di HP → unduh → install (aktifkan "Install from unknown sources").
Setelah terpasang, update berikutnya cukup unduh & install ulang APK tersebut — data tidak hilang.

## Build APK lewat GitHub Actions

Workflow `.github/workflows/android.yml` otomatis berjalan setiap push ke `main`, atau bisa
dijalankan manual:

```bash
gh workflow run "Build Android APK"
gh run watch
gh run download --name bendo-debug-apk
```

APK ada di `app-debug.apk` (debug build, cukup untuk pemakaian pribadi).

> Catatan: `android/bendo-debug.p12` di-commit ke repo agar semua build memakai
> keystore yang sama. Dengan begitu update APK bisa via `adb install -r` tanpa
> uninstall (data localStorage tetap aman). Ini keystore debug — jangan dipakai
> untuk publikasi Play Store.

## Install ke HP via ADB

```bash
adb devices                 # pastikan HP terdeteksi (USB debugging aktif)
adb install -r app-debug.apk
adb shell monkey -p com.canacreid.bendo -c android.intent.category.LAUNCHER 1
```

## Build lokal (opsional)

Butuh JDK 21 + Android SDK (compileSdk 37). Lalu:

```bash
npm install
npm run cap:sync
npm run android:apk
# hasil: android/app/build/outputs/apk/debug/app-debug.apk
```

## Pengembangan web

Buka `www/index.html` langsung di browser — tidak perlu server, semua aset lokal.
