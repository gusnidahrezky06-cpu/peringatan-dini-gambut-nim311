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

   ## 3. Tangkapan Layar
* Tangkapan layar tampilan utama **Peringatan Dini 4 Langkah**, grafik & imputasi data, serta bagian **W6 — Metodologi dan Keterbatasan** telah diverifikasi pada URL publik `https://peringatan-dini-gambut-nim311.vercel.app`.
* *(Opsional: unggah gambar tangkapan layar aplikasi ke repositori lalu tautkan di sini, misalnya `![Tampilan Aplikasi](screenshot.png)`).*

## 4. Daftar Sumber / Pustaka
* Dataset pengamatan harian lahan gambut Sabangau, Kalimantan Tengah (192 hari: `Temperature`, `Water Table`, `Soil Moisture`, `Rainfall`).
* Peraturan Pemerintah Republik Indonesia Nomor 57 Tahun 2016 tentang Perubahan atas Peraturan Pemerintah Nomor 71 Tahun 2014 tentang Perlindungan dan Pengelolaan Ekosistem Gambut (ambang kritis muka air tanah `-0,4 m`).
* Mahdiyasa, A. W., et al. (2025). *Ecological Informatics*, doi:10.1016/j.ecoinf.2025.103532.
* Taufik, M., et al. (2022). *Agricultural and Forest Meteorology*, serta repositori rujukan keilmuan `peatfr` (`github.com/mellygsIn/peatfr`).
* Syam'ani (2025). *Pemrosesan Citra Penginderaan Jauh Berbasis Python dan Google Earth Engine, Vol. 1: Fundamentals*. ULM Press.

## 5. Ringkasan Satu Halaman
* **Metode Imputasi Terbaik:** Interpolasi linier diterapkan sebagai metode imputasi utama/wajib pada data deret waktu Sabangau (192 hari: `Temperature`, `Water Table`, `Soil Moisture`, `Rainfall`) dan dibandingkan dengan metode pembanding (`moving average`) melalui penyembunyian acak sekitar 10% titik data terisi menggunakan metrik evaluasi RMSE dan MAPE yang tampil pada antarmuka aplikasi.
* **Aturan Klasifikasi Risiko:** Menentukan empat kelas risiko (**Rendah**, **Sedang**, **Tinggi**, **Ekstrem**) secara transparan berdasarkan ambang muka air tanah kritis `-0,4 m` (PP No. 57 Tahun 2016) beserta variabel pendukung (`Soil Moisture` dan `Rainfall`), disertai satu rekomendasi tindakan untuk setiap kelas risiko.
* **Keterbatasan:** Akurasi dan interpretasi keluaran dipengaruhi oleh kelengkapan serta kualitas sensor lapangan, panjang data 192 hari, asumsi proyeksi jangka pendek ($h = 4$), dan variasi penyembunyian acak saat evaluasi. Aplikasi ini merupakan purwarupa akademik untuk keperluan UAS dan bukan alat peringatan dini resmi instansi maupun pengganti keputusan operasional BPBD atau otoritas kebencanaan.



Setelah itu tertempel dengan rapi, beri tahu saya supaya kita lanjut ke bagian **5. Ringkasan Satu Halaman**.
