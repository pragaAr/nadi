# NADI
## 01. Product Requirements Document (PRD)

Versi: 0.1
Status: Draft  
Codename: NADI  
Kategori: IT Asset Management & Infrastructure Monitoring  
Model Produk: SaaS dan Self-Hosted  
Target Platform: Web Application

---

## 1. Gambaran Umum

NADI merupakan platform manajemen aset dan infrastruktur IT yang dirancang untuk membantu perusahaan mengelola inventaris perangkat, memantau layanan digital, serta mengetahui kondisi infrastruktur IT secara terpusat.

NADI menggabungkan dua kebutuhan utama:

1. **IT Asset Management** — pencatatan dan pengelolaan siklus hidup aset IT.
2. **Infrastructure Monitoring** — pemantauan ketersediaan dan kondisi layanan atau endpoint.

Keduanya saling terhubung sehingga perusahaan tidak hanya mengetahui perangkat apa yang dimiliki, tetapi juga memahami layanan apa yang bergantung pada perangkat tersebut.

## 2. Permasalahan yang Ingin Diselesaikan

Pengelolaan infrastruktur IT di banyak perusahaan masih tersebar di berbagai media, seperti spreadsheet, dokumen, aplikasi terpisah, atau bahkan pencatatan manual.

Beberapa permasalahan yang ingin dijawab NADI:

- Perusahaan kesulitan mengetahui jumlah dan lokasi aset IT secara akurat.
- Riwayat pemindahan, penggunaan, dan perawatan perangkat tidak terdokumentasi dengan baik.
- Tidak tersedia pemantauan terpusat terhadap layanan dan endpoint.
- Gangguan layanan sering diketahui setelah pengguna melaporkannya.
- Hubungan antara perangkat dan layanan yang bergantung padanya tidak terdokumentasi.
- Tim IT kesulitan menyusun laporan kondisi infrastruktur dan riwayat gangguan.

## 3. Visi Produk

Menjadi platform terintegrasi yang membantu perusahaan mengelola aset dan memantau infrastruktur IT secara terstruktur, terukur, dan mudah dipahami.

## 4. Tujuan Produk

NADI dikembangkan dengan tujuan:

- Menyediakan pusat data aset IT perusahaan.
- Mendokumentasikan siklus hidup setiap aset.
- Memantau ketersediaan layanan dan endpoint.
- Mendeteksi serta mencatat gangguan secara otomatis.
- Menghubungkan aset fisik dengan layanan digital.
- Menyediakan informasi yang membantu pengambilan keputusan tim IT.
- Mendukung perusahaan dengan satu lokasi maupun banyak cabang.

## 5. Ruang Lingkup Produk

### 5.1 IT Asset Management

Mengelola inventaris dan siklus hidup aset IT, meliputi:

- Komputer dan laptop.
- Server.
- Printer.
- Router dan switch.
- Access point.
- UPS.
- Perangkat jaringan lainnya.

Fitur utama:

- Registrasi dan kategorisasi aset.
- Kode aset dan QR Code.
- Lokasi dan penempatan aset.
- Penanggung jawab atau pengguna aset.
- Riwayat penempatan dan perpindahan.
- Riwayat perawatan dan perbaikan.
- Kondisi dan status aset.
- Dokumentasi dan lampiran aset.

### 5.2 Service Registry

Mencatat layanan digital dan hubungannya dengan infrastruktur.

Contoh layanan:

- Website perusahaan.
- API.
- Aplikasi internal.
- Database.
- Sistem ERP.
- Layanan jaringan internal.

Fitur utama:

- Registrasi layanan.
- Pengelompokan layanan.
- Registrasi endpoint.
- Relasi layanan dengan aset.
- Dokumentasi konfigurasi dan informasi operasional.

### 5.3 Infrastructure Monitoring

Melakukan pemeriksaan berkala terhadap endpoint dan layanan.

Metode pemeriksaan awal:

- HTTP / HTTPS.
- TCP connection.
- Response time.
- HTTP status code.
- Ketersediaan endpoint.

Hasil pemeriksaan digunakan untuk mengetahui apakah layanan berada dalam kondisi normal atau mengalami gangguan.

### 5.4 Incident Management

Mengelola gangguan yang ditemukan oleh sistem maupun dilaporkan secara manual.

Fitur utama:

- Pembuatan insiden otomatis.
- Pembuatan insiden manual.
- Status dan tingkat prioritas.
- Riwayat kejadian.
- Waktu mulai dan pemulihan.
- Relasi insiden dengan layanan dan aset.
- Notifikasi gangguan dan pemulihan.

### 5.5 Dashboard & Reporting

Menyediakan ringkasan kondisi infrastruktur IT.

Informasi yang ditampilkan antara lain:

- Total aset.
- Distribusi aset berdasarkan lokasi.
- Kondisi dan status aset.
- Ketersediaan layanan.
- Endpoint bermasalah.
- Insiden aktif.
- Riwayat gangguan.
- Ringkasan aktivitas pemeliharaan.

## 6. Hubungan Antar Modul

Salah satu nilai utama NADI adalah keterhubungan antara aset, layanan, dan monitoring.

Contoh skenario:

1. Perusahaan mendaftarkan sebuah server.
2. Server ditempatkan di lokasi tertentu.
3. Perusahaan mendaftarkan aplikasi internal.
4. Aplikasi tersebut dihubungkan dengan server terkait.
5. NADI melakukan monitoring terhadap endpoint aplikasi.
6. Ketika endpoint mengalami gangguan, sistem mencatat insiden.
7. Tim IT dapat melihat layanan yang bermasalah beserta aset yang berkaitan.

Dengan pendekatan ini, NADI tidak hanya menjadi aplikasi inventaris aset atau sekadar uptime monitor.

## 7. Target Pengguna

NADI dirancang untuk berbagai skala organisasi:

- Usaha kecil dan menengah.
- Perusahaan menengah.
- Perusahaan multi-cabang.
- Perusahaan besar.
- Managed Service Provider (MSP).

Target validasi dan pengguna awal diprioritaskan pada perusahaan kecil hingga menengah yang memiliki banyak perangkat atau beberapa lokasi operasional.

## 8. Model Distribusi

NADI direncanakan mendukung dua model penggunaan.

### 8.1 SaaS

- Aplikasi dikelola secara terpusat.
- Banyak organisasi menggunakan satu platform.
- Setiap organisasi memiliki ruang data terpisah.
- Pembaruan sistem dilakukan secara terpusat.
- Dapat dikembangkan dengan model berlangganan.

### 8.2 Self-Hosted

- Aplikasi dipasang pada infrastruktur milik pelanggan.
- Database dan penyimpanan berada di lingkungan pelanggan.
- Konfigurasi dapat disesuaikan dengan kebutuhan deployment.
- Pembaruan dan lisensi dikelola berdasarkan ketentuan produk.

Kedua model direncanakan menggunakan satu basis kode agar pengembangan dan pemeliharaan lebih konsisten.

## 9. Prinsip Pengembangan

NADI dikembangkan berdasarkan prinsip berikut:

1. **Modular** — setiap domain memiliki tanggung jawab yang jelas.
2. **Scalable** — fondasi dapat dikembangkan tanpa harus membangun ulang keseluruhan sistem.
3. **Secure** — akses, data, dan komunikasi antar-komponen harus terlindungi.
4. **Maintainable** — kode mudah dipahami, diuji, dan dipelihara.
5. **Practical** — fitur dikembangkan berdasarkan kebutuhan nyata, bukan sekadar menambah kompleksitas.
6. **Extensible** — memungkinkan penambahan modul dan integrasi di masa mendatang.

Arsitektur awal menggunakan pendekatan Modular Monolith.

## 10. Rencana Pengembangan

Pengembangan dilakukan secara bertahap.

### Phase 1 — Foundation & Core

- Struktur organisasi dan lokasi.
- Manajemen pengguna dan hak akses.
- Registrasi aset.
- Pengelolaan penempatan dan perpindahan aset.
- Service Registry.
- Monitoring endpoint dasar.
- Incident Management dasar.
- Dashboard awal.

### Phase 2 — Operational Enhancement

- Maintenance dan riwayat perbaikan.
- Monitoring probe untuk jaringan internal.
- Notifikasi lanjutan.
- Laporan dan analisis historis.
- Pengelolaan garansi.
- Peningkatan pengelolaan aset.

### Phase 3 — Advanced Features

- Automatic asset discovery.
- Network discovery.
- Software license management.
- SLA management.
- Integrasi eksternal.
- Analisis tren dan rekomendasi.
- Fitur lanjutan untuk MSP.

Prioritas dan cakupan setiap fase dapat berubah berdasarkan hasil pengujian serta masukan pengguna.

## 11. Batasan dan Prinsip Keamanan

NADI merupakan sistem pengelolaan dan pemantauan infrastruktur, bukan remote administration tool.

Sistem monitoring tidak dirancang untuk menjalankan perintah shell bebas atau mengambil alih perangkat pelanggan.

Komunikasi monitoring probe dirancang menggunakan koneksi keluar yang aman dan hanya menjalankan pemeriksaan yang telah diotorisasi.

Data antarorganisasi harus terisolasi. Setiap aktivitas penting perlu memiliki jejak audit.

## 12. Indikator Keberhasilan

NADI dianggap berhasil mencapai fondasi produk awal apabila:

- Perusahaan dapat mendaftarkan dan mengelola aset IT.
- Riwayat perpindahan dan perawatan aset dapat ditelusuri.
- Layanan dapat didaftarkan dan dihubungkan dengan aset.
- Endpoint dapat dimonitor secara berkala.
- Gangguan dapat dideteksi dan dicatat sebagai insiden.
- Tim IT dapat melihat kondisi aset dan layanan melalui dashboard.
- Sistem dapat dijalankan pada model SaaS maupun self-hosted sesuai rancangan deployment.

---

**Catatan:** Dokumen ini merupakan gambaran umum produk. Detail kebutuhan, alur kerja, hak akses, struktur database, arsitektur teknis, dan spesifikasi setiap modul akan disusun dalam dokumen terpisah.