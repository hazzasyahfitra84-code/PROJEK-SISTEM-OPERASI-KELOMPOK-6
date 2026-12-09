# PROGRESS 2 – INSTALASI AWAL SISTEM

## 1. Deskripsi

Progress 2 merupakan tahap instalasi awal sistem virtualisasi dalam proyek Membangun Hypervisor Mini (Simulasi Virtualisasi).

Pengerjaan dilakukan menggunakan Ubuntu 24.04 LTS melalui Windows Subsystem for Linux (WSL 2).

## 2. Tujuan

Mempersiapkan lingkungan virtualisasi dengan menginstal dan mengonfigurasi perangkat lunak yang diperlukan untuk menjalankan Virtual Machine (VM).

## 3. Perangkat Lunak

- QEMU versi 8.2.2
- libvirt versi 10.0.0
- virt-manager versi 4.1.0
- Ubuntu 24.04 LTS
- WSL 2

## 4. Kegiatan Pengerjaan

1. Instalasi QEMU sebagai emulator virtualisasi.
2. Instalasi libvirt sebagai pengelola virtualisasi.
3. Instalasi virt-manager sebagai antarmuka grafis pengelolaan VM.
4. Konfigurasi akses pengguna terhadap KVM dan libvirt.
5. Pemeriksaan informasi CPU dan memori.
6. Pemeriksaan kemampuan virtualisasi KVM.
7. Pengujian koneksi dan aplikasi virt-manager.

## 5. Hasil Pengerjaan

Instalasi QEMU, libvirt, dan virt-manager berhasil dilakukan. Koneksi libvirt dapat diakses tanpa menggunakan sudo, perangkat KVM tersedia, dan aplikasi virt-manager berhasil dibuka.

Lingkungan virtualisasi telah dipersiapkan untuk melanjutkan ke tahap pembuatan dan konfigurasi Virtual Machine.

## 6. Dokumentasi

### Instalasi QEMU
![Instalasi QEMU](Install_Qemu.png)

### Instalasi libvirt
![Instalasi libvirt](Install_Libvirt.png)

### Pemeriksaan libvirt
![Pemeriksaan libvirt](Virsh.png)

### Instalasi virt-manager
![Instalasi virt-manager](Install_Virt-Manager.png)

### Tampilan Virtual Machine Manager
![Virtual Machine Manager](Virt-Manager.png)

### Pemeriksaan KVM
![Pemeriksaan KVM](Virt.png)

### Pemeriksaan kemampuan virtualisasi
![Kemampuan virtualisasi](Virt-2.png)

## 7. Dokumen Pendukung

- [Laporan Progress 2 (PDF)](LaporanP2_Kelompok6.pdf)
- [Catatan Terminal](terminal.txt)

## 8. Kesimpulan

Progress 2 berhasil diselesaikan dengan tersedianya lingkungan virtualisasi menggunakan QEMU/KVM, libvirt, dan virt-manager. Tahap selanjutnya adalah implementasi pembuatan Virtual Machine, konfigurasi jaringan, serta pengaturan alokasi CPU dan memori.
