# Topologi Fase 2–3

```mermaid
flowchart LR
    K["Kali Linux<br/>10.5.11.10/24"]
    R["Linux Router<br/>10.5.11.1 / 10.5.12.1"]
    S["Ubuntu Server<br/>10.5.12.10/24<br/>HTTP 80 / SSH 2222"]
    O["Security Onion<br/>eth0 capture pasif<br/>eth1 192.168.0.1/24"]
    K <-->|10.5.11.0/24| R
    R <-->|10.5.12.0/24| S
    R -. trafik lab yang dipantau .-> O
```

Diagram logis jalur pengujian. Interface NAT administrasi tidak ditampilkan. Security Onion memantau trafik secara pasif, bukan sebagai perangkat pemblokir inline.

[IP Plan](ip_plan.md) | [Topologi Minggu 9](topology_minggu9.png)
