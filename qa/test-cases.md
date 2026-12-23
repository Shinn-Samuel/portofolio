# Test Cases - Portofolio Shinn

| ID | Judul | Langkah | Hasil yang Diharapkan | Hasil |
| --- | --- | --- | --- | --- |
| TC-01 | Tombol GitHub terbuka ke profil yang benar | 1. Buka portofolio 2. Klik tombol GitHub | Terbuka halaman profil GitHub Shinn | PASS |
| TC-02 | Link README mengarah ke halaman Pages | 1. Buka README di GitHub 2. Klik link Pages | Terbuka halaman portofolio yang live | PASS |
| TC-03 | Tampilan di layar HP 375px tidak berantakan | 1. Buka portofolio di ukuran 375px 2. Scroll atas sampai bawah | Semua elemen rapi, tidak ada yang keluar layar | PASS |
| TC-04 | Teks judul & deskripsi tidak terpotong | 1. Buka portofolio di HP dan laptop 2. Cek semua judul | Semua teks kebaca full, tidak terpotong | PASS |
| TC-05 | Tidak ada link yang mengarah ke halaman login | 1. Buka portofolio di Incognito 2. Cek semua tombol & link | Semua link bisa dibuka tanpa login | PASS |

## Negative Test Case

Dites pada: 21 Desember 2026

Lingkungan: Firefox (versi: 162.0.1), Windows

| ID | Judul | Langkah | Hasil yang diharapkan | Hasil sebenarnya | Status |
|---|---|---|---|---|---|
| TC-06 | Tampilan di layar sangat kecil (320px) | 1. Buka portofolio. 2. Tekan Ctrl+Shift+M, aktifkan Responsive Design Mode. 3. Atur lebar 320px. 4. Scroll dari atas ke bawah. | Teks tidak terpotong, tombol tidak keluar layar, tidak ada scroll ke samping | Semua teks terbaca dan tidak terpotong, badge HTML dan CSS sebaris dengan JavaScript di bawahnya, tombol Lihat Proyek Saya muat di dalam layar, tidak ada scroll ke samping. Dicek juga di HP asli, halaman tidak bisa digeser kiri-kanan | PASS |
| TC-07 | Zoom browser 200% | 1. Buka portofolio. 2. Tekan Ctrl dan + sampai zoom 200%. 3. Scroll seluruh halaman. | Konten tetap terbaca, tidak ada elemen yang menumpuk | Konten tetap terbaca di zoom 200%, tidak ada elemen yang menumpuk atau terpotong, tombol tetap terlihat utuh | PASS |
| TC-08 | Halaman lokal dibuka tanpa internet | 1. Matikan internet di laptop. 2. Buka file index.html dari folder. | Halaman tampil lengkap (CSS dan tampilan normal) | File lokal index.html tetap tampil lengkap tanpa internet. | PASS |
| TC-09 | Navigasi hanya dengan keyboard | 1. Buka portofolio. 2. Tekan Tab berulang kali. 3. Tekan Enter pada tombol. | Fokus berpindah ke tombol secara berurutan dan terlihat jelas, Enter membuka link | Fokus Tab berpindah ke tombol Lihat Proyek Saya dengan garis biru tipis yang terlihat, Enter membuka halaman GitHub | PASS |
| TC-10 | JavaScript dimatikan | 1. Matikan JavaScript di browser. 2. Muat ulang halaman. | Halaman tetap tampil dan terbaca | Halaman tetap tampil lengkap dan terbaca tanpa JavaScript, tidak ada perubahan karena belum ada fitur JavaScript di halaman | PASS |
| TC-11 | Klik link eksternal saat offline | 1. Buka file index.html lokal. 2. Matikan internet. 3. Klik tombol Lihat Proyek Saya. | Browser menampilkan pesan error standar, halaman asal tidak rusak | Klik tombol membuka tab baru ke GitHub, browser menampilkan pesan standar Unable to connect karena offline. Tombol Back di tab baru tidak bisa dipakai karena tab baru belum punya riwayat. Halaman portofolio di tab asal tetap utuh setelah tab error ditutup | PASS |

**Catatan TC-09:** Garis fokus pada tombol terlihat, tetapi tipis. Di layar terang atau bagi pengguna dengan penglihatan kurang, garis setipis ini bisa sulit dilihat. Saran perbaikan: tebalkan garis fokus lewat CSS `:focus`. Status tetap PASS karena hasil yang diharapkan terpenuhi.

## Ringkasan Hasil Tes
Sebanyak 11 test case (TC-01 sampai TC-11) dijalankan pada 21-23 Desember 2026 di Firefox pada Windows, dengan hasil 11 PASS dan 0 FAIL. Selain itu dilakukan 4 pemeriksaan exploratory testing (print preview, aksesibilitas, validasi HTML, dan landscape HP), dengan validasi HTML berstatus Pending retest karena validator W3C sedang offline.

## Exploratory Testing

### Print Preview
- Print preview (Ctrl+P, Firefox): konten muat 1 halaman dan terbaca lengkap, tetapi background badge dan tombol tidak ikut tercetak sehingga tombol tampak seperti teks biasa.
### Aksesibilitas
- Pemeriksaan aksesibilitas Firefox DevTools (All Issues): tidak ditemukan masalah kontras. Satu peringatan keyboard pada `div.notranslate`, yang berasal dari ekstensi penerjemah, bukan kode halaman (terbukti tidak muncul di private window).

### Validasi HTML
- Status: Pending retest
- Validator W3C belum dapat digunakan karena layanan sedang offline berdasarkan halaman status W3C.
- Validator.nu juga mengembalikan error 502 saat pengujian dilakukan.
- Sebagai pemeriksaan sementara, digunakan freeformatter dan hasilnya: No errors found.
- Validasi perlu diulang menggunakan W3C setelah layanannya kembali normal.

### Landscape HP
- Tampilan landscape HP: layout tetap rapi dan di tengah, teks membungkus normal, badge keterampilan sejajar, tidak ada scroll menyamping, tombol terlihat utuh di bagian bawah halaman.