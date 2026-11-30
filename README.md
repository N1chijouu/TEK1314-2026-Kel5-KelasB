# TEK1314-2026-Kel5-KelasB

PBL Keamanan Siber — Kelompok 5, Kelas B

## Anggota
- Sebastian Boanerges (J0404241030) — Lead
- Ahmad Faliansyah (J0404241110) — Red Team
- Pandu Akmal Fauzan (J0404241047) — Blue Team
- Muhammad Fauzia (J0404241151) — Blue Team

## Proyek
Pengujian keamanan dilakukan pada replika backend IoT KABITA di VirtualBox. Target menggunakan Ubuntu Server, Nginx, PHP, dan MySQL. Kali Linux digunakan untuk pengujian, Linux Router menghubungkan dua subnet lab, dan Security Onion memantau trafik.

## Hasil pengujian
| Skenario | Deteksi | Hasil |
|---|---|---|
| Reconnaissance | ET SCAN pada Sguil | Dari 65.535 port TCP, 80 dan 2222 terbuka, 443 tertutup, 65.532 filtered. |
| Exploitation / Akses | Log SSH; tidak ada alert Sguil baru terkait uji | Hydra berhenti karena autentikasi password tidak didukung. |
| Availability | Custom rule Snort | Sebelum mitigasi 20 HTTP 200; sesudahnya 3 HTTP 200 dan 17 HTTP 429. Pemeriksaan HEAD normal mendapat HTTP 200. |

## Video Demo — Purple Team Loop (Availability)

[Folder video demo HTTP Request Flood (Google Drive)](https://drive.google.com/drive/folders/1jxk-mO1I9pwIkJj2yfqacR0iLwuG8atj?usp=sharing)

Demonstrasi pada replika backend IoT KABITA mencakup pengujian HTTP sebelum mitigasi, deteksi melalui Security Onion/Snort, penerapan Nginx Rate Limiting, pengujian ulang, dan verifikasi akses normal. Hasil pengujian ulang: 3 HTTP 200 dan 17 HTTP 429 dari 20 request.

## Dokumentasi
- Fase 1: [Baseline](docs/phase-1-baseline/baseline-report.md)
- Fase 2: [Vulnerability assessment](docs/phase-2-va/README.md), [deklarasi tech stack](docs/presentation-minggu9/tech_stack_declaration.md), [Attack Plan](docs/redteam/attack_plan.md), [Hardening Checklist](docs/blueteam/hardening_checklist.md)
- Fase 3: [Incident response](docs/phase-3-incident/README.md), [Purple Team Log](docs/purple-team-log.md)
- [IP Plan](docs/design/ip_plan.md), [Topologi final](docs/design/topology_final.md)
- [Logbook](LOGBOOK.md), [Indeks bukti](docs/evidence/README.md)
- [Status laporan dan video](docs/final/README.md), [Status presentasi](docs/presentation-final/README.md)

## Status artefak akhir
- 23 screenshot pengujian akhir tersedia pada [indeks bukti](docs/evidence/README.md).
- [Incident Report (PDF)](docs/final/incident_report.pdf) — tersedia.
- Presentasi akhir 12 slide telah disusun di Canva; PDF belum diunggah.
- Video demo tersedia melalui folder Google Drive di atas.
