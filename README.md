# Sistem Informasi Peringatan Dini Kebakaran Lahan Gambut (NIM Digit Akhir 1)

Aplikasi web statis untuk mengolah data pengamatan harian lahan gambut Sabangau (192 hari) menjadi informasi risiko kebakaran bagi **Pengelola / BPBD**, dengan konsep tampilan **Peringatan Dini 4 Langkah**.

## 1. Konsep Tampilan yang Dipilih
* **Digit Terakhir NIM:** `1`
* **Konsep:** **Peringatan Dini 4 Langkah**
* **Pengguna Sasaran:** Pengelola / BPBD
* **Fokus Utama:** Menampilkan linimasa status risiko untuk 4 langkah ke depan (`t+1` s.d. `t+4`) beserta banner peringatan per level dan rekomendasi tindakan, dilengkapi fitur wajib W1–W6.

## 2. Cara Menjalankan Aplikasi Secara Lokal
1. Pastikan file `index.html` dan `sabangau_sample.csv` berada dalam satu folder proyek.
2. Buka folder proyek di Visual Studio Code.
3. Buka terminal di VS Code (`Ctrl + ~` atau menu **Terminal**), lalu jalankan server statis lokal:
   ```bash
   npx --yes serve .