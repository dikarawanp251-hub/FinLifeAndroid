# FinLife Android

Aplikasi Android awal: keuangan pribadi + produktivitas, offline, penyimpanan lokal.

## Fitur
- Dashboard pemasukan/pengeluaran dan saldo bersih
- Pencatatan transaksi Rupiah
- To-do list, deadline, prioritas, status selesai
- Target tabungan dan progres
- Ekspor/impor backup JSON
- Penyimpanan offline di perangkat

## Cara mendapatkan APK tanpa Android Studio (GitHub Actions)
1. Buat akun GitHub bila belum punya, lalu buat repository baru misalnya `FinLifeAndroid`.
2. Ekstrak ZIP ini dan upload seluruh isi folder ke repository, termasuk folder `.github/workflows`.
3. Buka tab **Actions**. Pilih workflow **Build FinLife APK** lalu tekan **Run workflow** (atau push ke branch `main`).
4. Setelah selesai, buka hasil run dan bagian **Artifacts**, unduh `FinLife-debug-APK.zip`.
5. Ekstrak ZIP artifact dan ambil `app-debug.apk`. Pindahkan ke HP Android, buka file, lalu izinkan instalasi dari sumber tersebut jika diminta.

## Build lokal
Buka folder project di Android Studio, pastikan Android SDK Platform 35 tersedia, lalu Build > Build APK(s). Hasil debug APK ada di `app/build/outputs/apk/debug/app-debug.apk`.

Catatan: APK belum dikompilasi langsung di lingkungan ini karena Android SDK/Gradle build tools tidak tersedia. Workflow GitHub Actions disertakan untuk membangun APK otomatis. Versi ini belum punya sinkronisasi cloud, PIN/biometrik, atau notifikasi sistem.
