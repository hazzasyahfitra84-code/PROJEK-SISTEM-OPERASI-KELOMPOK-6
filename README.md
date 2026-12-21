# PROYEK SISTEM OPERASI – KELOMPOK 6
### Membangun Hypervisor Mini (Simulasi Virtualisasi)

Proyek ini bertujuan membangun sistem virtualisasi sederhana menggunakan **QEMU/KVM dan libvirt** yang mampu menjalankan Virtual Machine (VM), mengatur alokasi CPU dan memori, serta melakukan pengujian performa antar-VM.

---

## Progress Pengerjaan

### Progress 1 – Perencanaan dan Penyusunan Proposal

**Status: Selesai**

Tahap awal pengerjaan proyek yang meliputi penyusunan proposal, penentuan tujuan, deskripsi proyek, output akhir, dan perencanaan tahapan pengerjaan.

**Dokumen Proposal:**

📄 [Proposal Projek Kelompok 6 (PDF)](Proposal_Projek_Kelompok6.pdf)

---

### Progress 2 – Instalasi Awal Sistem

**Status: Selesai**

Melakukan instalasi dan persiapan lingkungan virtualisasi menggunakan Ubuntu 24.04 LTS melalui Windows Subsystem for Linux (WSL 2).

**Kegiatan yang telah dilakukan:**

- Instalasi QEMU.
- Instalasi libvirt.
- Instalasi virt-manager.
- Konfigurasi akses KVM dan libvirt.
- Pemeriksaan dukungan virtualisasi CPU.
- Pemeriksaan perangkat KVM.
- Pengujian koneksi libvirt dan aplikasi virt-manager.

**Dokumentasi Progress 2:**

📁 [Lihat Laporan dan Dokumentasi Progress 2](progress2/README.md)

---

## Progress 3 – Pembuatan dan Konfigurasi Virtual Machine

Dokumentasi Progress 3 meliputi:
- Pembuatan dua Virtual Machine menggunakan QEMU/KVM.
- Instalasi Ubuntu Server 24.04.5.
- Konfigurasi CPU, RAM, dan penyimpanan.
- Konfigurasi jaringan NAT.
- Pengujian koneksi antar-VM.

**[Lihat Dokumentasi Progress 3](progress3/dokumentasi/progress3.md)**

### Laporan Progress 3

[📄 Lihat Laporan Progress 3 (PDF)](progress3/laporan/Laporan_Progress_3.pdf)

---

## Progress 4 – Pengujian dan Evaluasi Hypervisor Mini

**Status: Selesai**

Tahap pengujian dilakukan untuk mengevaluasi performa dan kestabilan dua Virtual Machine yang telah dibuat pada Progress 3.

**Kegiatan yang telah dilakukan:**

- Benchmark performa CPU menggunakan Sysbench.
- Benchmark kecepatan transfer memori pada masing-masing VM.
- Pengujian kestabilan CPU selama 60 detik.
- Pemeriksaan penggunaan RAM dan swap sebelum serta sesudah pengujian.
- Analisis dan perbandingan hasil pengujian VM1 dan VM2.

**Dokumentasi Progress 4:**

📁 [Lihat Dokumentasi Pengujian Progress 4](progress4/dokumentasi/progress4.md)

**Laporan Progress 4:**

📄 [Lihat Laporan Progress 4 (PDF)](progress4/laporan/LAPORAN_PROGRESS_4_KELOMPOK6.pdf)

**Hasil Pengujian:**

📁 [Lihat File Hasil Pengujian Sysbench](progress4/hasil-pengujian/)

**Screenshot Pengujian:**

📁 [Lihat Dokumentasi Screenshot](progress4/dokumentasi/screenshot/)
