# Tugas Jarkom

File simulasi Cisco Packet Tracer (dibuat dengan versi 9.0.1):

| File | Isi |
|---|---|
| `Tugas Jarkom - Soal 12.pkt` | Soal 12: analisis IP address 172.16.45.130/26 |
| `Tugas Jarkom - VLSM.pkt` | VLSM 10.0.0.0/24 untuk 3 departemen |

---

## Soal 12: Analisis IP Address 172.16.45.130/26

| Bagian | Pertanyaan | Jawaban |
|---|---|---|
| a | Kelas dan mask default | Kelas B, mask default 255.255.0.0 (/16) |
| b | Subnet mask baru | 255.255.255.192 |
| c | Network address | 172.16.45.128 |
| d | Broadcast address | 172.16.45.191 |
| e | Range host valid | 172.16.45.129 - 172.16.45.190 |
| f | Jumlah host maksimum | 2^6 - 2 = 62 host |

### Topologi dan pengalamatan

| Perangkat | Interface | IP Address | Subnet Mask | Gateway | Keterangan |
|---|---|---|---|---|---|
| R-Soal12 | G0/0 | 172.16.45.129 | 255.255.255.192 | - | Gateway subnet .128/26 |
| R-Soal12 | G0/1 | 172.16.45.65 | 255.255.255.192 | - | Gateway subnet pembanding .64/26 |
| PC0 | Fa0 | 172.16.45.130 | 255.255.255.192 | 172.16.45.129 | IP yang ditanyakan di soal |
| PC1 | Fa0 | 172.16.45.190 | 255.255.255.192 | 172.16.45.129 | Host terakhir subnet .128/26 |
| PC2 | Fa0 | 172.16.45.100 | 255.255.255.192 | 172.16.45.65 | Host di subnet lain (.64/26) |

### Hasil uji dari PC0 (172.16.45.130)

| Perintah | Hasil | Arti |
|---|---|---|
| `ipconfig` | IP 172.16.45.130, mask 255.255.255.192, gateway 172.16.45.129 | Konfigurasi sesuai jawaban b |
| `ping 172.16.45.190` | 4/4 reply, TTL=128 | Satu subnet, tidak lewat router |
| `ping 172.16.45.100` | 3/4 reply, TTL=127 | Beda subnet, lewat router (timeout pertama karena ARP) |

---

## VLSM 10.0.0.0/24

Kebutuhan: Dept A (HRD) 50 host, Dept B (Keuangan) 25 host, Dept C (IT) 10 host. Alokasi dimulai dari kebutuhan host terbesar.

| Dept | Network | Subnet Mask | Prefix | Host Range | Broadcast | Jumlah host |
|---|---|---|---|---|---|---|
| A (HRD) | 10.0.0.0 | 255.255.255.192 | /26 | 10.0.0.1 - 10.0.0.62 | 10.0.0.63 | 62 |
| B (Keuangan) | 10.0.0.64 | 255.255.255.224 | /27 | 10.0.0.65 - 10.0.0.94 | 10.0.0.95 | 30 |
| C (IT) | 10.0.0.96 | 255.255.255.240 | /28 | 10.0.0.97 - 10.0.0.110 | 10.0.0.111 | 14 |

Terpakai 112 dari 256 alamat; sisa 10.0.0.112 - 10.0.0.255 (144 alamat) untuk pengembangan.

### Tabel pengalamatan

| Perangkat | Interface | Dept | IP Address | Subnet Mask | Default Gateway |
|---|---|---|---|---|---|
| R-Kantor | G0/0 | A (HRD) | 10.0.0.1 | 255.255.255.192 | - |
| R-Kantor | G0/1 | B (Keuangan) | 10.0.0.65 | 255.255.255.224 | - |
| R-Kantor | G0/2 | C (IT) | 10.0.0.97 | 255.255.255.240 | - |
| PC0 (Switch0) | Fa0 | A (HRD) | 10.0.0.2 | 255.255.255.192 | 10.0.0.1 |
| PC1 (Switch0) | Fa0 | A (HRD) | 10.0.0.3 | 255.255.255.192 | 10.0.0.1 |
| PC6 (Switch3) | Fa0 | A (HRD) | 10.0.0.25 | 255.255.255.192 | 10.0.0.1 |
| PC7 (Switch4) | Fa0 | A (HRD) | 10.0.0.48 | 255.255.255.192 | 10.0.0.1 |
| PC2 | Fa0 | B (Keuangan) | 10.0.0.66 | 255.255.255.224 | 10.0.0.65 |
| PC3 | Fa0 | B (Keuangan) | 10.0.0.67 | 255.255.255.224 | 10.0.0.65 |
| PC4 | Fa0 | C (IT) | 10.0.0.98 | 255.255.255.240 | 10.0.0.97 |
| PC5 | Fa0 | C (IT) | 10.0.0.99 | 255.255.255.240 | 10.0.0.97 |

HRD membutuhkan 62 host, sedangkan satu switch 2960-24TT hanya punya 24 port, jadi Switch0 dikaskade ke Switch3 dan Switch4 dengan kabel cross-over.

### Verifikasi

- `show ip interface brief` di R-Kantor: G0/0, G0/1, G0/2 berstatus up/up.
- Dari PC7 (HRD, Switch4): ping 10.0.0.2 (TTL=128), 10.0.0.66 dan 10.0.0.98 (TTL=127) berhasil.
- Dari PC5 (IT): ping 10.0.0.2 dan 10.0.0.66 berhasil.
