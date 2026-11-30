# Dokumentasi Final PBL — IoT KABITA

TEK1314 Keamanan Siber | Kelompok 5, Kelas B

## Latar belakang

KABITA merupakan perangkat IoT genggam yang digunakan untuk membaca identitas melalui RFID dan mengukur suhu tubuh menggunakan sensor MLX90614. ESP32 mengolah hasil pembacaan, menampilkan informasi pada layar TFT, dan mengirimkan data melalui MQTT ke backend. Data disimpan dalam database dan dapat dipantau melalui dashboard.

Karena proses tersebut melibatkan komunikasi jaringan, penyimpanan data, dan akses ke server, keamanan backend menjadi bagian penting dari sistem. Dalam PBL ini, kami membangun replika backend di VirtualBox untuk menguji keamanan tanpa mengganggu perangkat atau server KABITA asli.

## Tujuan pengujian

- Mengetahui port dan informasi layanan yang dapat ditemukan dari jaringan penguji.
- Memeriksa apakah akses administrasi SSH masih menerima autentikasi password.
- Menguji deteksi aktivitas jaringan dan pembatasan HTTP request berlebihan.
- Memeriksa kembali fungsi layanan setelah kontrol keamanan diterapkan.

## Tech stack dan lingkungan pengujian

| Komponen | Sistem IoT asli | Replika PBL |
|---|---|---|
| Sistem operasi backend | Debian | Ubuntu Server |
| Database | PostgreSQL / TimescaleDB | MySQL |
| Komunikasi | MQTT (Mosquitto) | HTTP REST melalui PHP |
| Dashboard | Vue.js / ThingsBoard | Dashboard PHP dengan Nginx |

Replika disesuaikan dengan kemampuan VM dan kebutuhan pengujian keamanan backend. Pengujian HTTP pada replika tidak membuktikan keamanan komunikasi MQTT pada sistem asli.

| Perangkat | IP jaringan lab | Fungsi |
|---|---|---|
| Kali Linux | 10.5.11.10 | Node pengujian Red Team |
| Linux Router | 10.5.11.1 dan 10.5.12.1 | Menghubungkan dua subnet |
| Ubuntu Server | 10.5.12.10 | Target Nginx, PHP, MySQL dan SSH |
| Security Onion | Interface capture tanpa IP | Deteksi trafik dengan Snort dan analisis alert melalui Sguil |

Pengujian akhir dilakukan melalui jaringan lab 10.5.11.0/24 dan 10.5.12.0/24. Dashboard monitoring server digunakan untuk mengamati CPU, RAM, I/O wait, dan respons HTTP.

Lihat [deklarasi tech stack](../presentation-minggu9/tech_stack_declaration.md), [topologi final](../design/topology_final.md), dan [IP Plan](../design/ip_plan.md).

## Tahapan PBL

| Fase | Pekerjaan |
|---|---|
| Fase 1 — Build & Hardening | Menyiapkan lingkungan VM, topologi, IP Plan, serta dokumentasi keamanan awal. |
| Fase 2 — Attack & Incident Response | Menyiapkan replika target, menerapkan hardening, menguji skenario serangan, dan memeriksa hasil deteksi serta mitigasi. |
| Fase 3 — Finalization | Melengkapi pengujian akhir, Incident Report, video demo, presentasi, dan bukti pengujian di GitHub. |

Dokumentasi setiap fase: [Fase 1](../phase-1-baseline/baseline-report.md) | [Fase 2](../phase-2-va/README.md) | [Fase 3](../phase-3-incident/README.md).

## Pengamanan server

| Pengamanan | Hasil pemeriksaan |
|---|---|
| Akses SSH | Port 2222, autentikasi SSH Key aktif, login password dan root dinonaktifkan. |
| Layanan jaringan | UFW default deny incoming. Hanya port 80 dan 2222 terbuka dari Kali. Port 443 diizinkan firewall tetapi tidak ada layanan yang aktif pada port tersebut. |
| Database | MySQL hanya dapat diakses melalui localhost. |
| Monitoring | Security Onion mendeteksi pemindaian Nmap dan request HTTP berlebihan. Log SSH melengkapi hasil deteksi jaringan. |
| Aplikasi web | Nginx Rate Limiting membatasi request dengan laju 2 request/detik dan burst 2. Request yang melampaui batas mendapat HTTP 429. |

Rincian kontrol kategori A/B/C dan bukti hardening sebelumnya tersedia pada [Hardening Checklist](../blueteam/hardening_checklist.md).

## Hasil pengujian akhir

### 1. Reconnaissance — pemindaian port

Nmap digunakan untuk memeriksa port, versi layanan dan perkiraan sistem operasi target. Security Onion mendeteksi aktivitas pemindaian melalui alert ET SCAN.

Hasil pemindaian 65.535 port TCP:

- 2 port terbuka: HTTP 80 dan SSH 2222.
- 1 port tertutup: 443.
- 65.532 port berstatus filtered.

Firewall membatasi layanan yang terekspos, tetapi versi layanan masih dapat diketahui. IDS mendeteksi pemindaian, bukan memblokirnya.

[Bukti pengujian Reconnaissance](../evidence/reconnaissance/)

### 2. Exploitation — pengujian akses SSH

Pengujian menggunakan klien SSH dan Hydra untuk memeriksa apakah target menerima autentikasi password. Server hanya menawarkan autentikasi public key sehingga Hydra berhenti sebelum melakukan penebakan password.

Percobaan koneksi tercatat pada log SSH, tetapi tidak menghasilkan alert baru terkait pengujian tersebut di Sguil. Login administrasi menggunakan SSH Key tetap dapat dilakukan.

Pengamanan SSH dan firewall pada dua skenario pertama sudah diterapkan sebelum pengujian akhir. Pengujian tersebut merupakan verifikasi terhadap kontrol yang telah tersedia.

[Bukti pengujian SSH](../evidence/ssh_access/)

### 3. Availability — HTTP Request Flood

Sebelum mitigasi, 20 HTTP GET dikirim dari Kali dan seluruhnya mendapat HTTP 200. Snort mendeteksi request berlebihan melalui aturan deteksi khusus. Blue Team kemudian mengaktifkan Rate Limiting pada Nginx dan Red Team mengulang pengujian yang sama.

| Respons HTTP | Sebelum mitigasi | Sesudah mitigasi |
|---|---:|---:|
| HTTP 200 (berhasil) | 20 | 3 |
| HTTP 429 (dibatasi) | 0 | 17 |
| Total | 20 | 20 |

Pada pengujian ulang, 85% request dibatasi. Pemeriksaan akses normal tetap mendapat HTTP 200. Tidak ada gangguan layanan yang teramati pada beban pengujian ini.

[Bukti pengujian Availability](../evidence/availability/)

Rincian lima tahap Purple Team Loop untuk setiap skenario tersedia pada [Purple Team Log](../purple-team-log.md) dan [Attack Plan](../redteam/attack_plan.md).

## Video demo

Video menunjukkan satu siklus Purple Team Loop pada skenario Availability: pengujian awal, deteksi, analisis, penerapan mitigasi, dan pengujian ulang. Akses HTTP normal juga diperiksa setelah mitigasi.

[Folder video demo (Google Drive)](https://drive.google.com/drive/folders/1jxk-mO1I9pwIkJj2yfqacR0iLwuG8atj?usp=sharing)

## Kesimpulan dan rekomendasi

Hasil pengujian menunjukkan bahwa firewall membatasi port yang dapat diakses, autentikasi SSH Key mencegah percobaan login menggunakan password, serta Rate Limiting membatasi request berlebihan pada beban yang diuji. Tidak ditemukan bukti akses tanpa izin atau layanan berhenti selama pengujian.

Untuk sistem KABITA asli, kami menyarankan pembatasan port dan segmentasi jaringan, autentikasi SSH Key, pemantauan IDS dan log server, serta Rate Limiting yang disesuaikan dengan kebutuhan pengguna. Pengamanan komunikasi MQTT, MFA dashboard, dan pengelolaan kredensial juga perlu diperhatikan. Hasil pengujian replika tidak berarti seluruh sistem asli telah aman.

## Dokumen final

- [Incident Report (PDF)](incident_report.pdf)
- [Presentasi final (PDF)](../presentation-final/slides.pdf)
- [Folder video demo (Google Drive)](https://drive.google.com/drive/folders/1jxk-mO1I9pwIkJj2yfqacR0iLwuG8atj?usp=sharing)
- [Purple Team Log](../purple-team-log.md)
- [Indeks bukti pengujian (23 screenshot)](../evidence/README.md)

[Kembali ke README utama](../../README.md)
