# WebView_Application

Aplikasi Android sederhana yang menampilkan konten web menggunakan WebView. Proyek ini dikonfigurasi untuk memberikan pengalaman pengguna yang mulus dengan menangani status online/offline, skema URL eksternal, dan gestur kembali (back gesture).

## Fitur

- **Tampilan Layar Penuh**: Aplikasi menggunakan mode *edge-to-edge* untuk tampilan yang imersif, menyembunyikan bilah tindakan (action bar) default.
- **WebView Terintegrasi**: Memuat URL yang ditentukan (`https://example.com` sebagai placeholder) saat aplikasi dimulai.
- **Penanganan Konektivitas**:
    - Memeriksa ketersediaan jaringan internet.
    - Jika tidak ada koneksi, WebView akan mencoba memuat konten dari *cache* (`LOAD_CACHE_ELSE_NETWORK`).
    - Jika ada koneksi, WebView akan menggunakan perilaku *cache* default (`LOAD_DEFAULT`).
- **Penanganan Skema URL Eksternal**: Tautan yang mengarah ke aplikasi eksternal seperti WhatsApp, Instagram, Telegram, panggilan telepon (`tel:`), dan email (`mailto:`) akan dibuka di aplikasi yang sesuai, bukan di dalam WebView.
- **Navigasi Kembali (Back Navigation)**:
    - Menekan tombol kembali akan membawa pengguna ke halaman sebelumnya dalam riwayat WebView.
    - Jika tidak ada riwayat halaman sebelumnya, aplikasi akan ditutup.
- **Dukungan Tampilan Gelap/Terang**: Warna ikon bilah status (seperti jam dan baterai) secara otomatis menyesuaikan dengan tema sistem (terang atau gelap).

## Prasyarat

- Android Studio (versi terbaru direkomendasikan).
- Perangkat Android atau Emulator dengan API level 21 atau lebih tinggi.

## Konfigurasi & Penggunaan

### 1. Kloning Repositori

### 2. Buka di Android Studio

Buka proyek di Android Studio dan tunggu hingga proses sinkronisasi Gradle selesai.

### 3. Ubah Package Name

Secara default, package name diatur sebagai `com.mywebview`. Anda harus menggantinya agar unik untuk aplikasi Anda.

1.  Di panel proyek Android Studio, klik ikon gerigi (⚙️) dan nonaktifkan "Compact Middle Packages".
2.  Klik kanan pada direktori `mywebview`, lalu pilih **Refactor > Rename**.
3.  Ubah nama package sesuai keinginan Anda. Android Studio akan memperbarui semua referensi yang relevan secara otomatis.

### 4. Atur URL Target

Buka file `app/src/main/java/com/mywebview/MainActivity.kt` dan ubah URL placeholder di dalam metode `onCreate()`:


### 5. Tambahkan Izin (Permissions)

Pastikan Anda telah menambahkan izin yang diperlukan di dalam file `app/src/main/AndroidManifest.xml`:

### 6. Jalankan Aplikasi

Pilih perangkat target (emulator atau fisik) dan klik tombol **Run** (▶️) di Android Studio untuk membangun dan menjalankan aplikasi.

## Struktur Kode

-   `MainActivity.kt`:
    -   Menginisialisasi `WebView`.
    -   Mengatur tampilan *edge-to-edge* dan gaya bilah status.
    -   Mengkonfigurasi `WebViewClient` untuk menangani URL eksternal dan navigasi internal.
    -   Mengelola `cacheMode` berdasarkan status konektivitas jaringan.
    -   Mengimplementasikan logika navigasi kembali menggunakan `OnBackPressedCallback`.
-   `activity_main.xml`:
    -   Berisi tata letak (layout) utama dengan satu komponen `WebView` yang mencakup seluruh layar.

