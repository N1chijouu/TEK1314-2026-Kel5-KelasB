# Attack Plan

Target: replika backend KABITA (10.5.12.10). Pengujian terbatas pada lab kelompok.

| Skenario | Teknik dan tools | Ekspektasi | Hasil aktual |
|---|---|---|---|
| Reconnaissance | Port scanning, service/version detection, OS fingerprinting (Nmap); analisis paket di Sguil | Port 80 dan 2222 teridentifikasi, aktivitas scan terdeteksi | Dua port terbuka, 443 closed, 65.532 filtered; alert ET SCAN muncul. OS diperkirakan Linux, tanpa kecocokan persis. |
| Exploitation / Akses | Pengujian autentikasi SSH dan Hydra terbatas | Password ditolak oleh server key-only | Hydra melaporkan password authentication tidak didukung. Koneksi tercatat pada log SSH; tidak ada alert Sguil baru terkait percobaan. |
| Availability | Simulasi HTTP request berlebihan dengan cURL pada port 80 | Alert Snort; request berlebihan ditolak setelah Rate Limiting | Sebelum 20 HTTP 200, sesudah 3 HTTP 200 dan 17 HTTP 429; pemeriksaan akses normal 200. |

Skenario Availability menggunakan HTTP pada lapisan aplikasi, menggantikan SYN Flood pada rencana awal. Pengujian tidak menunjukkan layanan berhenti. Wireshark tidak digunakan sebagai bukti pengujian akhir; analisis paket dilakukan melalui Sguil.

[Purple Team Log](../purple-team-log.md) | [Bukti](../evidence/README.md) | [Rencana awal](../../redteam/attack_plan.md)
