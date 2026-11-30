# Dokumentasi Final PBL

Evaluasi Keamanan Replika Backend Sistem IoT KABITA — Kelompok 5, Kelas B.

## Hasil pengujian

| Skenario | Hasil |
|---|---|
| Reconnaissance | Port 80 dan 2222 terbuka; aktivitas Nmap terdeteksi oleh Security Onion. |
| Exploitation / Akses SSH | Hydra berhenti karena autentikasi password tidak didukung. Percobaan koneksi tercatat pada log SSH. |
| Availability | Sebelum mitigasi, 20 request mendapat HTTP 200. Setelah Rate Limiting, 3 mendapat HTTP 200 dan 17 mendapat HTTP 429. Akses normal tetap mendapat HTTP 200. |

## Dokumen final

- [Incident Report (PDF)](incident_report.pdf)
- [Presentasi final (PDF)](../presentation-final/slides.pdf)
- [Folder video demo (Google Drive)](https://drive.google.com/drive/folders/1jxk-mO1I9pwIkJj2yfqacR0iLwuG8atj?usp=sharing)
- [Purple Team Log](../purple-team-log.md)
- [Bukti pengujian](../evidence/README.md)

Video demo menunjukkan Purple Team Loop pada skenario Availability, mulai dari pengujian HTTP, deteksi dan analisis, penerapan Nginx Rate Limiting, hingga pengujian ulang dan verifikasi akses normal.

[Kembali ke README utama](../../README.md)
