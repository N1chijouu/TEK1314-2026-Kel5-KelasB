# Attack Plan Fase 2 (Red Team)
**Kelompok 5 - TEK1314 Keamanan Siber**
**Target Node Replika:** 10.5.12.10 (Ubuntu Server - Backend KABITA)

Rencana serangan ini disusun berdasarkan kerentanan potensial pada replika sistem IoT. Seluruh skenario menyasar Target Node replika yang terisolasi di lab virtual.

## Skenario 1: Reconnaissance (Pemetaan Jaringan)
- **Kategori:** Reconnaissance
- **Teknik:** Port/service scanning dan OS fingerprinting.
- **Tools:** Nmap, Wireshark.
- **Target:** IP 10.5.12.10 (Seluruh rentang port).
- **Tujuan:** Mengidentifikasi port yang terbuka, layanan yang berjalan, dan versi sistem operasi target.
- **Ekspektasi:** Menemukan port 2222 (SSH) dan port 80 (HTTP Nginx). Aktivitas ini akan memicu alert ET SCAN pada sensor Snort di Security Onion.
- **Relevansi:** Tahap awal untuk memetakan attack surface sebelum melakukan eksploitasi lebih lanjut.

## Skenario 2: Exploitation / Akses (SSH Brute-force)
- **Kategori:** Exploitation / Akses
- **Teknik:** Brute-force / Dictionary Attack pada layanan remote.
- **Tools:** Hydra.
- **Target:** Port 2222 (Layanan SSH) di 10.5.12.10.
- **Tujuan:** Mencoba menebak kredensial user untuk mendapatkan akses ke dalam server (Remote Access).
- **Ekspektasi:** Serangan akan gagal total. Server telah dikonfigurasi dengan `PasswordAuthentication no` dan mewajibkan SSH Key-based Authentication. Server akan merespons dengan `Permission denied (publickey)`.
- **Relevansi:** Menguji efektivitas mitigasi akses (Kategori A) yang telah diterapkan pada Fase 1.

## Skenario 3: Availability (Simulasi HTTP Request Berlebihan)
- Kategori: Availability (satu dari tiga skenario).
- Teknik aktual: pengujian HTTP terbatas pada lapisan aplikasi (simulasi HTTP Flood).
- Tools: cURL.
- Target: layanan HTTP Nginx pada 10.5.12.10, port 80.
- Tujuan: mengevaluasi deteksi trafik berlebihan dan efektivitas pembatasan request.
- Ekspektasi: alert Snort, HTTP 429 setelah mitigasi, akses normal tetap tersedia.
- Hasil awal: pembatasan dan deteksi teramati; gangguan layanan DoS tidak terbukti.
- Perubahan: rencana awal menggunakan SYN Flood pada lapisan transport; implementasi beralih ke HTTP karena relevan dengan backend web. Kategori tetap Availability. Persetujuan formal perubahan teknik belum terdokumentasi.
- Bukti dan status: [Purple Team Log](../docs/purple-team-log.md).

Catatan: ekspektasi skenario 1 dan 2 di atas tidak dianggap hasil aktual tanpa bukti.
