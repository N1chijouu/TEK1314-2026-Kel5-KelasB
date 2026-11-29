# IP Plan — Kelompok 5 B

## Fase 1
**Skenario:** Simulasi serangan & monitoring pada segmen jaringan terisolasi kelompok, menggunakan Kali Linux sebagai attacker dan Metasploitable 2 sebagai target, dipantau oleh Security Onion.

**Subnet kelompok:** `192.168.5.0/24`

| Hostname | IP Address | OS | Note/Port Target |
| :--- | :--- | :--- | :--- |
| **Target** | `192.168.5.5` | Metasploitable 2 | Port 22 (SSH), 80 (HTTP), 443 (HTTPS), 3306 (MySQL) |
| **Attacker** | `192.168.5.100` | Kali Linux | Attacker Node |
| **Monitoring** | `192.168.5.200` | Security Onion | IDS & Traffic Monitoring |

---

## Fase 2–3
| Perangkat | Hostname | Interface | IP | Jalur lab |
|---|---|---|---|---|
| Kali Linux | kali | eth1 | 10.5.11.10/24 | 10.5.12.0/24 via 10.5.11.1 |
| Linux Router | router-lab | enp0s8 | 10.5.11.1/24 | Segmen Kali |
| Linux Router | router-lab | enp0s9 | 10.5.12.1/24 | Segmen server |
| Ubuntu Server | serverproject | enp0s8 | 10.5.12.10/24 | 10.5.11.0/24 via 10.5.12.1 |
| Security Onion | SecOnion | eth0 | Tanpa IP | Capture pasif |
| Security Onion | SecOnion | eth1 | 192.168.0.1/24 | Management |

IP forwarding router aktif. Kali, router dan server memiliki adapter NAT untuk akses administrasi atau internet; jalur pengujian menggunakan subnet lab. Server menjalankan HTTP 80 dan SSH 2222. MySQL hanya listen pada localhost. UFW mengizinkan 443 untuk HTTPS, tetapi belum ada layanan yang listen pada port tersebut.

[Topologi final](topology_final.md) | [Indeks bukti](../evidence/README.md)
