# PROGRESS 3
## Pembuatan dan Konfigurasi Virtual Machine

### 1. Tujuan
Membuat dua Virtual Machine (VM) menggunakan QEMU/KVM,
menginstal sistem operasi Ubuntu Server, mengatur alokasi
CPU dan memori, serta mengonfigurasi jaringan antar-VM.

### 2. Spesifikasi Virtual Machine

| Komponen | VM1 | VM2 |
|---|---|---|
| Nama | ubuntu24.04 | ubuntu24.04-2 |
| Sistem Operasi | Ubuntu Server 24.04.5 | Ubuntu Server 24.04.5 |
| RAM | 2 GB | 2 GB |
| CPU Virtual | 2 vCPU | 1 vCPU |
| Disk | 20 GB | 20 GB |
| IP Address | 192.168.122.85 | 192.168.122.240 |
| Virtualisasi | KVM | KVM |
| Jaringan | NAT | NAT |

### 3. Konfigurasi Jaringan
Kedua VM menggunakan jaringan virtual default dengan
mode NAT dan adapter Virtio.

### 4. Pengujian
- Kedua VM berhasil berjalan secara bersamaan.
- SSH dari WSL ke masing-masing VM berhasil.
- Ping VM1 ke VM2 berhasil.
- Ping VM2 ke VM1 berhasil.
- Kedua VM menggunakan virtualisasi KVM.

### 5. Kesimpulan
Pembuatan dan konfigurasi dua Virtual Machine berhasil
dilakukan. Kedua VM dapat berjalan secara bersamaan,
memiliki alokasi sumber daya masing-masing, dan dapat
berkomunikasi melalui jaringan virtual NAT.

### 6. Konfigurasi Penyimpanan
Kedua VM menggunakan virtual disk berkapasitas 20 GB
dengan format QCOW2.

- VM1: /var/lib/libvirt/images/ubuntu24.04.qcow2
- VM2: /var/lib/libvirt/images/ubuntu24.04-2.qcow2

### 7. Detail Adapter Jaringan
Kedua VM menggunakan adapter Virtio pada jaringan
virtual default dengan mode NAT.

- VM1: vnet1
- VM2: vnet6

### 8. Dokumentasi Bukti
Bukti pelaksanaan Progress 3 disimpan dalam folder
dokumentasi/screenshot, meliputi:
- Status kedua VM.
- Spesifikasi VM1 dan VM2.
- Alamat IP masing-masing VM.
- Pengujian koneksi antar-VM.
- Verifikasi penggunaan KVM.

### Laporan Progress 3

[Lihat Laporan Progress 3 (PDF)](../laporan/Laporan_Progress_3.pdf)
