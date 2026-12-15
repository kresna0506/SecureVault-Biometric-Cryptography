# SecureVault — Aplikasi Keamanan Data Berlapis & Autentikasi Biometrik

Proyek akhir mata kuliah Kriptografi yang membangun aplikasi keamanan informasi berbasis web menggunakan **Python** dan **Streamlit**. **SecureVault** menggabungkan mekanisme autentikasi multifaktor (*Multi-Factor Authentication*) dengan berbagai teknik kriptografi klasik maupun modern, steganografi citra, serta validasi integritas berbasis *blockchain*.

## Fitur Utama & Arsitektur Modul

Aplikasi ini dirancang secara modular dengan pemisahan fungsi keamanan pada setiap berkas:

* **Antarmuka Utama (`app.py`):** Mengelola alur navigasi, manajemen sesi pengguna (*session state*), dan tampilan interaktif berbasis Streamlit.
* **Autentikasi Multifaktor (`auth.py`, `face_auth.py`, `dongle.py`):**
  * **Kredensial Dasar (`auth.py`):** Validasi akun dan hashing kata sandi menggunakan algoritma **bcrypt**.
  * **Verifikasi Biometrik Wajah (`face_auth.py`):** Pengenalan wajah pengguna secara *real-time* menggunakan **OpenCV (LBPH Face Recognizer)**.
  * **Hardware Dongle (`dongle.py`):** Pengecekan kunci fisik eksternal (`securevault.key`) selama sesi berlangsung untuk mencegah akses tidak sah.
* **Kriptografi Teks (`crypto_text.py`):** Implementasi enkripsi dan dekripsi pesan teks menggunakan kombinasi algoritma klasik (**Caesar Cipher**) dan modern (**AES-GCM** / **RSA-2048 OAEP**).
* **Kriptografi Berkas (`crypto_file.py`):** Pengamanan dokumen dan file digital agar tidak dapat dibaca tanpa kunci dekripsi yang sesuai.
* **Penyimpanan Terenkripsi (`database.py`):** Pengelolaan catatan sensitif menggunakan basis data lokal **SQLite** dengan validasi hash **SHA-256**.
* **Steganografi Citra (`steganography.py`):** Penyisipan dan ekstraksi pesan rahasia di dalam piksel gambar menggunakan metode **Least Significant Bit (LSB)**.
* **Audit & Integritas Data (`blockchain.py`):** Pencatatan riwayat aktivitas dan verifikasi integritas data menggunakan struktur rantai hash (*blockchain-inspired hashing*).

## Teknologi yang Digunakan
* **Bahasa Pemrograman:** Python
* **Framework Antarmuka:** Streamlit
* **Kriptografi & Keamanan:** `cryptography` (AES-GCM, RSA), `bcrypt`, `hashlib` (SHA-256)
* **Computer Vision & Citra:** OpenCV (`opencv-contrib-python`), Pillow (PIL)
* **Database:** SQLite3

## Cara Menjalankan di Lokal
1. Clone repositori ini:
   ```bash
   git clone [https://github.com/kresna0506/SecureVault-Biometric-Cryptography.git](https://github.com/kresna0506/SecureVault-Biometric-Cryptography.git)
