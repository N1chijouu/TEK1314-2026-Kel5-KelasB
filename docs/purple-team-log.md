# Purple Team Log — Kelompok 5 B

## Skenario 1 — Reconnaissance
Pengujian akhir: 29 November 2026, target 10.5.12.10.

| Tahap | Hasil |
|---|---|
| 1. Preparation | Routing, Nginx, SSH, UFW dan IDS aktif. Ping 4/4, HTTP 200. |
| 2. Pengujian | Nmap memeriksa tujuh port, versi layanan, OS dan seluruh 65.535 port TCP. |
| 3. Detection & Analysis | Sguil alert 3.1273, ET SCAN Possible Nmap User-Agent Observed, SID 2024364, count 8, pukul 23:32:04 WIB; paket HTTP memuat Nmap Scripting Engine. Pemindaian penuh memunculkan alert ET SCAN tambahan. |
| 4. Mitigasi | UFW default deny, port SSH dipindah, layanan tidak diperlukan tidak terekspos, MySQL bind localhost. Kontrol sudah diterapkan pada baseline. |
| 5. Verifikasi | Full scan: 80 dan 2222 open, 443 closed, 65.532 filtered; 190,72 detik. Nginx 1.28.3 dan OpenSSH 10.2p1 teridentifikasi. Perkiraan OS Linux, tanpa kecocokan persis. |

Risiko utama adalah tereksposnya layanan yang tidak diperlukan. Informasi versi layanan masih dapat ditemukan. Tidak ada gangguan fungsional atau akses data yang teramati. Bukti historis menunjukkan port 22 pernah terbuka; pengujian akhir memverifikasi hardening yang telah tersedia, bukan penerapan ulang semua kontrol.

## Skenario 2 — Exploitation / Akses SSH
Pengujian akhir: 29 November 2026, target SSH 2222.

| Tahap | Hasil |
|---|---|
| 1. Preparation | Port 2222, root login no, public key yes, password dan keyboard-interactive no. |
| 2. Pengujian | Klien SSH meminta autentikasi password. Hydra v9.7 diuji dengan dua nilai dummy pada lab. |
| 3. Detection & Analysis | Tidak ada alert baru terkait uji SSH/Hydra di Sguil. Journal SSH mencatat koneksi preauth; uji Hydra tercatat 23:48:39 WIB. |
| 4. Mitigasi | Autentikasi key-only dan root login nonaktif sudah diterapkan. |
| 5. Verifikasi | SSH hanya menawarkan publickey; Permission denied (publickey). Hydra berhenti karena password authentication tidak didukung. Log juga menunjukkan login administrasi sah menggunakan public key. |

Risiko yang diuji adalah akses dengan kredensial password. Hydra tidak sampai melakukan penebakan password. Tidak ada akses tanpa izin atau dampak fungsional yang teramati. Deteksi jaringan terbatas; log host menjadi bukti pelengkap. Bukti Fase 2 menunjukkan port 22 dan prompt password pada konfigurasi awal, serta login key pada tahap berikutnya.

## Skenario 3 — Availability
Rekaman pengujian: 29 November 2026 WIB (28 November GMT). Target HTTP 80.

| Tahap | Hasil |
|---|---|
| 1. Preparation | Layanan aktif, konfigurasi Nginx valid, limiter belum terpasang pada konfigurasi aktif; dashboard dan Sguil siap. |
| 2. Pengujian | 20 GET dari Kali, seluruhnya HTTP 200. Log server sekitar 05:20:03–04 WIB. |
| 3. Detection & Analysis | Alert PBL HTTP Excessive Requests, ID 3.1124, count awal 15, pukul 05:20:04 WIB / 22:20:04 GMT. Sumber 10.5.11.10, tujuan 10.5.12.10:80. |
| 4. Mitigasi | Nginx Rate Limiting 2 request/detik, burst 2 nodelay, status 429. Konfigurasi disalin, diuji dan di-reload. |
| 5. Verifikasi | 20 GET ulang: 3 HTTP 200 dan 17 HTTP 429. Access log dan error log mencatat pembatasan. Pemeriksaan HEAD normal mendapat HTTP 200 pukul 05:29:45 WIB. |

| Respons | Sebelum | Sesudah |
|---|---:|---:|
| HTTP 200 | 20 | 3 |
| HTTP 429 | 0 | 17 |
| Total | 20 | 20 |

Sebanyak 85% request dalam uji ulang ditolak oleh limiter. Count Sguil meningkat menjadi 60 secara kumulatif, bukan 60 request pada satu uji. Risiko awal adalah tidak adanya batas laju request. Gangguan layanan dan perubahan data tidak teramati. Dashboard menampilkan sampel resource serta trafik dalam jendela waktu berjalan, sehingga tidak digunakan sebagai pengukuran latensi eksperimen yang terkontrol.

[Indeks bukti](evidence/README.md)
