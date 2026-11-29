# Hardening Checklist

Target: Ubuntu Server, 10.5.12.10. Referensi: [bukti hardening Fase 2](../../blueteam/evidence/).

| Kategori | Kontrol | Hasil pemeriksaan |
|---|---|---|
| A | SSH port 2222 | Aktif; port 22 tidak terbuka dari Kali. |
| A | Root login | PermitRootLogin no. |
| A | SSH key authentication | Public key aktif, password dan keyboard-interactive nonaktif; login sah tercatat. |
| B | Audit layanan | CUPS dan mDNS tidak terlihat pada audit port; hanya HTTP dan SSH terbuka dari Kali. |
| B | Firewall UFW | Aktif, default deny incoming; izin 80, 2222 dan 443. HTTPS belum listen. |
| B | Update paket | Update/upgrade pernah dijalankan; bukti lama menunjukkan empat paket tertunda karena phasing. Tidak berarti seluruh paket terkini. |
| B | Akun database aplikasi | Akun webapp non-root teramati; penggantian seluruh kredensial default belum terverifikasi. |
| C | Least privilege database | Percobaan DROP TABLE oleh webapp ditolak; daftar lengkap privilege belum diperlihatkan. |
| C | Validasi input | Input suhu nonnumerik ditolak pada uji lama. |
| C | Prepared statements | Pengujian pencarian lama tidak menghasilkan data untuk masukan uji; penggunaan prepared statements tercatat pada checklist Fase 2. |
| C | Monitoring IDS | Snort/Sguil mendeteksi Nmap dan HTTP berlebihan; tidak ada alert baru terkait uji Hydra. |
| C | Database lokal | Port 3306 dan 33060 listen di 127.0.0.1. |

## Kontrol tambahan
- Nginx Rate Limiting: 2 request/detik, burst 2, respons 429 untuk request yang melampaui batas.
- Custom rule Snort HTTP: mendeteksi request berlebihan pada ambang pengujian.
- Fail2Ban tidak diterapkan; MFA dashboard dan pengelolaan secret belum terverifikasi.

[Indeks bukti](../evidence/README.md) | [Purple Team Log](../purple-team-log.md)
