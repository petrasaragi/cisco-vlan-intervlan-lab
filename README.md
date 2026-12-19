# Hierarchical LAN Design, VLAN, Trunking & Inter-VLAN Routing

Simulasi jaringan LAN hierarkis menggunakan **Cisco Packet Tracer** (Modul II — 13S3122 Internetworking Laboratory) dengan segmentasi VLAN, pengalamatan VLSM, trunking 802.1Q, router-on-a-stick, serta ekspansi VLAN 50 (`RESEARCH`).

## Rencana VLAN & IP Addressing (VLSM)
| VLAN | Nama | Network / Prefix | Subnet Mask | Gateway | Broadcast |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 10 | AKADEMIK | `10.20.2.128/26` | `255.255.255.192` | `10.20.2.129` | `10.20.2.191` |
| 20 | ADMINISTRASI | `10.20.3.0/27` | `255.255.255.224` | `10.20.3.1` | `10.20.3.31` |
| 30 | LABORATORIUM | `10.20.2.192/26` | `255.255.255.192` | `10.20.2.193` | `10.20.2.255` |
| 40 | MAHASISWA | `10.20.2.0/25` | `255.255.255.128` | `10.20.2.1` | `10.20.2.127` |
| 50 | RESEARCH | `10.20.3.64/26` | `255.255.255.192` | `10.20.3.65` | - |
| 99 | MANAGEMENT | `10.20.3.32/28` | `255.255.255.240` | `10.20.3.33` | `10.20.3.47` |

## Ringkasan Pengujian
- **Intra-VLAN:** Komunikasi antar-PC dalam VLAN yang sama berjalan di Layer 2 tanpa melewati router.
- **Inter-VLAN:** Routing antar-subnet melalui subinterface `GigabitEthernet0/0.<vlan>` (`dot1Q`) terverifikasi dengan `ping` (0% loss).
- **Perintah cek utama:** `show vlan brief`, `show interfaces trunk`, `show ip interface brief`.
