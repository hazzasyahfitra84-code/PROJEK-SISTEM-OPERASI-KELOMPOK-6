# PROGRESS 4 — Pengujian dan Evaluasi Hypervisor Mini

## 1. Tujuan Pengujian

Progress 4 dilakukan untuk menguji kestabilan dan mengukur performa dua virtual machine (VM) yang telah dibuat pada Progress 3. Pengujian meliputi performa CPU, kecepatan transfer memori, serta kestabilan VM ketika diberikan beban kerja.

## 2. Lingkungan Pengujian

Pengujian dilakukan menggunakan QEMU/KVM dan libvirt pada Ubuntu 24.04 melalui WSL 2.

Spesifikasi virtual machine:

| Komponen | VM1 | VM2 |
|---|---|---|
| Sistem operasi | Ubuntu Server 24.04.5 | Ubuntu Server 24.04.5 |
| vCPU | 2 | 1 |
| RAM | 2 GB | 2 GB |
| Disk | 20 GB | 20 GB |
| Jaringan | NAT | NAT |

Perangkat lunak pengujian menggunakan Sysbench versi 1.0.20.

## 3. Metode Pengujian

Pengujian dilakukan melalui tiga tahap:

1. **Benchmark CPU:** Menggunakan Sysbench dengan batas bilangan prima 20.000 selama 30 detik. VM1 menggunakan 2 thread dan VM2 menggunakan 1 thread.
2. **Benchmark memori:** Menggunakan Sysbench untuk menguji transfer data sebesar 1 GiB dengan ukuran blok 1 KiB dan operasi write.
3. **Pengujian kestabilan:** Kedua VM diberikan beban CPU selama 60 detik. Kondisi uptime, penggunaan RAM, dan swap diperiksa sebelum dan sesudah pengujian.

Pengujian dilakukan secara bergantian pada masing-masing VM.

## 4. Hasil Pengujian

### 4.1 Benchmark CPU

| Parameter | VM1 | VM2 |
|---|---:|---:|
| Jumlah thread | 2 | 1 |
| Durasi | 30 detik | 30 detik |
| Events per second | 1.687,04 | 862,65 |
| Total events | 50.618 | 25.882 |
| Latency rata-rata | 1,18 ms | 1,16 ms |

VM1 menghasilkan throughput CPU lebih tinggi dibandingkan VM2. Hal ini sejalan dengan alokasi CPU VM1 yang memiliki dua vCPU, sedangkan VM2 memiliki satu vCPU.

### 4.2 Benchmark Memori

| Parameter | VM1 | VM2 |
|---|---:|---:|
| Data diuji | 1.024 MiB | 1.024 MiB |
| Operasi | Write | Write |
| Kecepatan transfer | 5.006,41 MiB/s | 4.995,79 MiB/s |
| Total waktu | 0,2030 detik | 0,2034 detik |

Hasil pengujian menunjukkan kecepatan transfer memori kedua VM hampir sama dengan selisih yang relatif kecil.

### 4.3 Pengujian Kestabilan

| Parameter | VM1 | VM2 |
|---|---:|---:|
| Durasi pengujian | 60 detik | 60 detik |
| Events per second | 1.732,88 | 875,75 |
| Penggunaan RAM setelah pengujian | 341 MiB | 337 MiB |
| RAM tersedia | 1,6 GiB | 1,6 GiB |
| Penggunaan swap | 0 B | 0 B |

Kedua VM berhasil menyelesaikan pengujian kestabilan selama 60 detik tanpa error. Penggunaan RAM dan swap juga tetap normal setelah pengujian.

## 5. Kesimpulan

Berdasarkan hasil pengujian, kedua virtual machine berhasil berjalan dan menyelesaikan seluruh pengujian CPU, memori, dan kestabilan. VM1 menghasilkan performa CPU lebih tinggi dibandingkan VM2 sesuai dengan alokasi vCPU yang diberikan. Sementara itu, kecepatan transfer memori kedua VM menunjukkan hasil yang hampir sama.

Selama pengujian kestabilan, kedua VM tetap berjalan normal tanpa penggunaan swap. Dengan demikian, konfigurasi virtualisasi menggunakan QEMU/KVM berhasil menjalankan dua virtual machine untuk kebutuhan simulasi dan pengujian performa.
