# ANAY AI — Flutter starter

Ini adalah **prototipe UI dan source starter**, bukan APK siap instal dan belum terhubung ke model AI sungguhan.

## Menjalankan
1. Install Flutter SDK dan Android Studio.
2. Buat proyek Flutter kosong: `flutter create anay_ai`
3. Ganti `pubspec.yaml` dan folder `lib/` dengan isi dari paket ini.
4. Jalankan `flutter pub get`
5. Jalankan di perangkat/emulator: `flutter run`
6. Untuk membuat APK debug: `flutter build apk --debug`
7. APK hasil build biasanya berada di `build/app/outputs/flutter-apk/app-debug.apk`.

## Status fitur
- Dashboard, navigasi, halaman Studio, Proyek, Setelan: prototipe UI.
- Chat RAKA: demo lokal; belum memanggil AI.
- Video/image/voice generation: belum terhubung.
- Login pribadi, penyimpanan proyek, dan backend: perlu implementasi.

## Arsitektur produksi yang disarankan
Android Flutter app -> HTTPS API backend -> AI provider(s).
Simpan API key hanya di backend, jangan di source APK. Gunakan autentikasi pribadi, rate limit, validasi input, dan penyimpanan file privat.

## Konfigurasi sebelum rilis
- Tambahkan login pribadi (mis. Firebase Authentication atau backend auth).
- Buat backend API untuk chat dan generasi media.
- Simpan riwayat proyek pada database.
- Tambahkan penyimpanan privat untuk gambar/audio/video.
- Tambahkan kebijakan privasi dan mekanisme hapus data.
- Uji di perangkat Android dan build release dengan signing key milik pemilik aplikasi.

## Build APK using an Android phone only
This repository includes `.github/workflows/build-android-apk.yml`.
1. On your Android phone, create/sign in to a GitHub account.
2. Create a **private** repository named `anay-ai`.
3. Upload the contents of this project ZIP to the repository root (not the parent folder).
4. Open the repository's **Actions** tab and allow workflows if prompted.
5. Open **Build ANAY AI Android APK** and tap **Run workflow** (or push to `main`).
6. Wait for the run to finish successfully. Open that run, find **Artifacts**, and download `anay-ai-debug-apk`.
7. Extract the ZIP artifact on your phone, tap `app-debug.apk`, and approve Android's install-from-this-source prompt if asked.

This first APK is a debug build for private testing, not a signed production release. GitHub Actions builds it in the cloud; the APK is not produced until you run the workflow in your GitHub account. Keep the repository private and never upload provider API keys or signing passwords.
