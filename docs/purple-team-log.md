# Purple Team Log — Kelompok 5 B

Status: dokumentasi awal berdasarkan catatan pengujian; lampiran bukti final belum lengkap.

## Skenario 1 — Reconnaissance
| Tahap | Catatan |
|---|---|
| Preparation | Baseline dan hardening terdokumentasi |
| Pengujian | Bukti aktual pemetaan layanan belum diaudit |
| Detection & Analysis | Checklist lama menyebut alert ET SCAN; file squil_detect_nmap.png tersedia tetapi belum diperiksa visual |
| Mitigasi | Kontrol attack surface terdokumentasi; hubungan dengan hasil uji belum diverifikasi |
| Verifikasi | Menunggu bukti pengujian ulang |

## Skenario 2 — Exploitation / Akses SSH
| Tahap | Catatan |
|---|---|
| Preparation | SSH port 2222, key-only, root login nonaktif telah diperiksa pada lab |
| Pengujian | Hasil aktual brute-force belum tersedia |
| Detection & Analysis | Log autentikasi dan hasil IDS belum tersedia |
| Mitigasi | Kontrol key-only sudah ada; urutan waktu sebelum/sesudah perlu bukti |
| Verifikasi | Login key dari Windows berhasil; bukan bukti siklus brute-force dari Kali |

## Skenario 3 — Availability
Tanggal uji awal: 28 November 2026. Target HTTP Nginx, 10.5.12.10. Teknik aktual berupa uji terbatas HTTP request, bukan SYN Flood.
| Tahap | Catatan |
|---|---|
| Preparation | Layanan web, IDS pasif, dashboard dan firewall disiapkan |
| Pengujian | Uji awal tanpa limiter menghasilkan HTTP 200; hasil perbandingan dengan beban setara dalam rekaman final belum diaudit |
| Detection & Analysis | Custom rule Snort SID 1000001; Sguil mencatat 15 event pada uji 20 request pukul 16:35:05 WIB (09:35:05 GMT), sumber 10.5.11.10, tujuan 10.5.12.10:80 |
| Mitigasi | Nginx membatasi laju request per IP dan mengembalikan HTTP 429 saat melampaui batas |
| Verifikasi | Uji awal setelah mitigasi: 3 HTTP 200, 17 HTTP 429; log limiting requests teramati. Akses normal HTTP 200 teramati pada pemeriksaan terpisah. |

Akar risiko: tidak ada pembatasan laju HTTP pada baseline. Dampak fungsional berupa outage tidak terbukti; dampak informasi tidak diamati. Alert merupakan indikator ambang lab, bukan bukti DoS berhasil. Hasil rekaman akhir harus dicatat terpisah dari uji awal. Jangan menyamakan jumlah alert dengan jumlah request ditolak.

[Bukti yang dibutuhkan](evidence/README.md)
