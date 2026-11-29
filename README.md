# TEK1314 — Keamanan Siber | Kelompok 5 B

Proyek PBL: keamanan jaringan replika backend IoT KABITA.

- Sebastian Boanerges [J0404241030] (Lead)
- Ahmad Faliansyah [J0404241110] (Red Team)
- Pandu Akmal Fauzan [J0404241047] (Blue Team)
- Muhammad Fauzia [J0404241151] (Blue Team)

## Infrastruktur aktual
Lab VirtualBox menggunakan Kali Linux (10.5.11.10/24), Linux Router (10.5.11.1 dan 10.5.12.1), Ubuntu Server (10.5.12.10/24), serta Security Onion (Snort dan Sguil). Nginx, PHP dan MySQL menjalankan replika backend. Pengujian dilakukan pada replika terisolasi, bukan sistem mitra.

## Status skenario
| Kategori | Teknik | Status |
|---|---|---|
| Reconnaissance | Pemetaan layanan | Bukti siklus lengkap belum diverifikasi |
| Exploitation / Akses | Pengujian autentikasi SSH | Hardening tersedia; bukti siklus belum lengkap |
| Availability | Simulasi HTTP request berlebihan | Uji deteksi dan pembatasan berhasil; bukti rekaman final belum diaudit |

## Dokumentasi
- [IP Plan](docs/design/ip_plan.md)
- [Deklarasi tech stack](docs/presentation-minggu9/tech_stack_declaration.md)
- [Baseline](docs/phase-1-baseline/baseline-report.md)
- [Attack Plan](redteam/attack_plan.md)
- [Hardening Checklist](blueteam/hardening_checklist.md)
- [Purple Team Log](docs/purple-team-log.md)
- [Logbook](LOGBOOK.md)
- [Daftar bukti dan kekurangan](docs/evidence/README.md)
- [Artefak final](docs/final/README.md)
- [Presentasi final](docs/presentation-final/README.md)

Status: persiapan final, belum merupakan penyerahan lengkap.

## Riwayat desain awal (minggu 1–6)
## Deskripsi Skenario Perancangan Jaringan dan Pengujian Keamanan

### 1. Ringkasan Skenario
Pada perancangan arsitektur jaringan ini, dirancang sebuah lingkungan laboratorium simulasi keamanan siber yang beroperasi pada segmen IP *192.168.5.0/24. Skenario ini bertujuan untuk mensimulasikan aktivitas pengujian penetrasi (*penetration testing*) oleh pihak penyerang serta mekanisme pemantauan lalu lintas jaringan secara langsung (*real-time network monitoring) oleh pihak pemantau.

### 2. Skenario Penyerangan dan Pemantauan
* *Aktivitas Penyerangan (Red Team)*: 
  Node Penyerang (Attacker) mengoperasikan sistem operasi Kali Linux dengan alamat IP 192.168.5.100 melalui antarmuka FastEthernet0/1 pada sakelar (Switch). Penyerang melakukan pemindaian port (port scanning) dan identifikasi kerentanan pada Server Target (192.168.5.5) yang mengoperasikan Metasploitable 2 via antarmuka FastEthernet0/2. Fokus pengujian meliputi eksplorasi celah keamanan pada layanan yang aktif, seperti port 80/443 (HTTP/HTTPS), port 22 (SSH), dan port 3306 (MySQL).

* *Aktivitas Pemantauan Keamanan (Blue Team)*: 
  Node Pemantau (Monitoring) mengoperasikan Security Onion dengan alamat IP 192.168.5.200 yang terhubung pada port FastEthernet0/3. Sakelar (Switch) dikonfigurasi menggunakan fitur Port Mirroring (SPAN) untuk menduplikasi seluruh data lalu lintas yang berasal dari port FastEthernet0/1 dan FastEthernet0/2 ke port FastEthernet0/3. Hal ini memungkinkan Node Pemantau untuk menganalisis paket data, mencatat log aktivitas, serta mendeteksi indikasi serangan tanpa mengganggu alur komunikasi utama jaringan.

### 3. Detail Dokumentasi Arsitektur
Informasi lengkap mengenai rancangan topologi dan alokasi alamat IP dapat diakses pada direktori proyek berikut:
* [topology.png](docs/design/File%20Topology.png) (Diagram Visual Topologi Jaringan)
* [ip_plan.md](docs/design/ip_plan.md) (Spesifikasi Skema Alokasi IP Address dan Port Service)
