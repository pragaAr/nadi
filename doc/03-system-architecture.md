# NADI
## 03. System Architecture

**Versi:** 0.1  
**Status:** Draft  
**Referensi:** doc\02-product-requirements.md  
**Kategori:** IT Asset Management & Infrastructure Monitoring

---

## 1. Tujuan Dokumen

Dokumen ini menjelaskan rancangan arsitektur teknis NADI sebagai dasar pengembangan aplikasi.

Dokumen menjadi acuan untuk:

- Menentukan pendekatan arsitektur aplikasi.
- Menentukan pembagian tanggung jawab setiap komponen.
- Menentukan komunikasi antar-komponen.
- Menentukan pendekatan pengelolaan data.
- Menentukan mekanisme monitoring infrastruktur.
- Menentukan kebutuhan keamanan dan skalabilitas.
- Menjadi dasar penyusunan Database Design dan Module Specification.

Dokumen ini merupakan rancangan arsitektur tingkat sistem dan tidak membahas implementasi kode secara mendalam.

## 2. Prinsip Arsitektur

NADI dirancang menggunakan beberapa prinsip utama.

### 2.1 Modular Architecture

Setiap domain bisnis memiliki tanggung jawab yang jelas dan dipisahkan berdasarkan modul.

Pemisahan modul bertujuan untuk:

- Memudahkan pengembangan dan pemeliharaan.
- Mengurangi ketergantungan antar-modul.
- Mempermudah pengujian.
- Memungkinkan pengembangan fitur secara bertahap.

### 2.2 Modular Monolith

Arsitektur utama menggunakan pendekatan Modular Monolith.

Aplikasi utama berada dalam satu codebase dan satu deployment aplikasi, tetapi memiliki pemisahan domain dan business logic.

Pendekatan ini dipilih karena:

- Tidak membutuhkan kompleksitas microservices sejak awal.
- Lebih mudah dikelola oleh tim pengembang kecil.
- Memudahkan proses deployment.
- Memungkinkan pemisahan service tertentu apabila kebutuhan produk berkembang.

### 2.3 Separation of Concerns

Setiap komponen memiliki tanggung jawab masing-masing.

Contoh:

- Laravel menangani business logic dan operasional aplikasi.
- Database menyimpan data utama.
- Monitoring Engine menangani pemeriksaan endpoint.
- Notification Service menangani pengiriman notifikasi.
- Frontend menangani interaksi pengguna.

### 2.4 Deployment Flexibility

Arsitektur harus mendukung dua model penggunaan:

1. SaaS.
2. Self-Hosted.

Kedua model menggunakan fondasi aplikasi yang sama, dengan perbedaan pada konfigurasi dan infrastruktur deployment.

### 2.5 Independent Monitoring

Proses monitoring harus dapat berjalan secara independen dari aktivitas pengguna.

Gangguan pada monitoring engine tidak boleh menyebabkan modul pengelolaan aset dan administrasi aplikasi berhenti beroperasi.

## 3. Gambaran Umum Sistem

NADI memiliki dua domain utama:

1. IT Asset Management.
2. Infrastructure Monitoring.

Kedua domain terintegrasi melalui Service Registry dan Incident Management.

### 3.1 High-Level Architecture

```text
Pengguna
  |
  v
Web Browser
  |
  v
+--------------------------------------------------------------+
| NADI Application                                             |
|                                                              |
| Authentication / Authorization                               |
| Organization Management                                      |
| Asset Management <-----> Service Registry                   |
| Monitoring Management <--> Service Registry                  |
| Incident Management ------> Notification Provider            |
| Dashboard / Reporting                                        |
| Audit / Activity Log                                        |
+--------------------------------------------------------------+
  |              |                    |
  v              v                    v
Database     Cache / Queue      File Storage
                  |
                  v
          Monitoring Worker
                  |
                  v
          External Endpoints
```

Diagram tersebut merupakan gambaran konseptual hubungan antar-komponen.

### 3.2 Komponen Utama

| Komponen | Tanggung Jawab |
|---|---|
| Web Application | Antarmuka pengguna |
| Backend Application | Business logic dan pengolahan data |
| Database | Penyimpanan data utama |
| Cache / Queue | Cache dan pemrosesan asynchronous |
| File Storage | Penyimpanan dokumen dan lampiran |
| Monitoring Engine | Pemeriksaan endpoint |
| Notification Provider | Pengiriman notifikasi |
| Monitoring Probe | Pemeriksaan endpoint jaringan internal (Phase 2) |

## 4. Arsitektur Aplikasi

### 4.1 Backend Architecture

Backend menggunakan pendekatan Modular Monolith.

Setiap modul memiliki tanggung jawab berdasarkan domain bisnis.

| Modul | Tanggung Jawab |
|---|---|
| Core | Fondasi dan konfigurasi aplikasi |
| Organization | Organisasi, cabang, dan lokasi |
| User & Access | Pengguna, role, permission |
| Asset Management | Pengelolaan aset IT |
| Asset Assignment | Penempatan dan perpindahan aset |
| Maintenance | Perawatan dan perbaikan aset |
| Service Registry | Registrasi layanan digital |
| Monitoring | Konfigurasi dan hasil monitoring |
| Incident | Pengelolaan insiden |
| Notification | Pengiriman notifikasi |
| Dashboard | Ringkasan kondisi sistem |
| Reporting | Laporan operasional |
| Audit | Riwayat aktivitas pengguna |

Tidak semua modul harus dikembangkan sekaligus. Implementasi mengikuti prioritas pada Product Requirements Document.

### 4.2 Frontend Architecture

Frontend menggunakan pendekatan server-driven UI atau reactive frontend.

Antarmuka dirancang untuk:

- Menampilkan informasi aset.
- Mengelola data operasional.
- Menampilkan status monitoring secara berkala.
- Menampilkan daftar dan detail insiden.
- Menyediakan dashboard dan laporan.
- Mendukung penggunaan pada desktop dan perangkat mobile.

Pemilihan framework frontend harus mempertimbangkan kemudahan pemeliharaan dan integrasi dengan backend.

### 4.3 Internal Communication

Komunikasi antar-modul dilakukan melalui mekanisme internal aplikasi.

Pendekatan yang digunakan:

- Service atau Action untuk operasi bisnis.
- Event dan Listener untuk aktivitas yang membutuhkan respons lanjutan.
- Queue untuk pekerjaan asynchronous.
- API untuk komunikasi dengan komponen eksternal.

Setiap modul harus menghindari ketergantungan langsung terhadap implementasi internal modul lainnya.

## 5. Arsitektur IT Asset Management

### 5.1 Asset Management Domain

Modul Asset Management bertanggung jawab mengelola siklus hidup aset IT.

Alur pengelolaan aset:

```text
Asset Registration
        |
        v
Asset Identification
        |
        v
Asset Assignment
        |
        v
Asset Utilization <----> Asset Movement
        |                      |
        +------ Maintenance <---+
        |
        v
Asset Retirement
```

### 5.2 Asset Data Relationship

Setiap aset memiliki hubungan dengan beberapa informasi pendukung:

- Kategori aset.
- Organisasi.
- Cabang dan lokasi.
- Pengguna atau penanggung jawab.
- Riwayat penempatan.
- Riwayat pemeliharaan.
- Dokumentasi aset.

Informasi status penggunaan dan kondisi fisik harus dikelola secara terpisah.

### 5.3 Asset and Service Integration

Aset dapat dihubungkan dengan layanan digital melalui Service Registry.

Relasi tidak dibatasi satu banding satu.

Contoh:

- Satu server dapat mendukung beberapa layanan.
- Satu layanan dapat menggunakan beberapa server.
- Satu perangkat jaringan dapat mendukung beberapa layanan.

Relasi tersebut memungkinkan penelusuran dampak gangguan layanan terhadap infrastruktur pendukung.

## 6. Arsitektur Infrastructure Monitoring

### 6.1 Monitoring Architecture

Monitoring menggunakan komponen terpisah dari aktivitas utama aplikasi.

Laravel bertanggung jawab mengelola konfigurasi monitoring, sedangkan Monitoring Engine bertanggung jawab menjalankan pemeriksaan endpoint.

### 6.2 Monitoring Workflow

```text
1. Laravel menyimpan konfigurasi monitoring ke Database.
2. Monitoring Worker membaca target aktif dari Database.
3. Pada setiap interval:
   a. Worker memeriksa endpoint eksternal.
   b. Endpoint mengirim respons atau error.
   c. Worker menyimpan hasil ke Database.
   d. Incident Management mengevaluasi perubahan status.
```

### 6.3 Monitoring Methods

Metode pemeriksaan MVP:

| Method | Fungsi |
|---|---|
| HTTP | Memeriksa ketersediaan endpoint HTTP |
| HTTPS | Memeriksa ketersediaan endpoint HTTPS |
| TCP | Memeriksa konektivitas port TCP |

Informasi yang dihasilkan:

- Target endpoint.
- Waktu pemeriksaan.
- Status pemeriksaan.
- Response time.
- HTTP status code jika tersedia.
- Informasi kesalahan jika terjadi kegagalan.

### 6.4 Monitoring Engine

Monitoring Engine direkomendasikan menggunakan Go.

Pertimbangan:

- Efisien untuk concurrent processing.
- Relatif ringan dalam penggunaan resource.
- Mendukung proses background jangka panjang.
- Memiliki dukungan networking yang baik.
- Dapat dikembangkan sebagai service independen.

Namun, implementasi awal tidak harus langsung menggunakan Go.

Laravel Scheduler dan Queue dapat menjadi alternatif untuk membangun MVP dengan kompleksitas infrastruktur yang lebih rendah.

Pemilihan akhir perlu mempertimbangkan jumlah endpoint, interval pemeriksaan, dan kebutuhan resource.

### 6.5 Monitoring Probe

Monitoring Probe digunakan untuk pemeriksaan endpoint yang berada dalam jaringan internal pelanggan.

Fitur ini masuk Phase 2.

Konsep komunikasi:

```text
NADI Cloud
    |
    | Konfigurasi monitoring
    v
Monitoring Probe
    |
    | Jaringan internal pelanggan
    v
Internal Endpoint / Server
    |
    | Hasil pemeriksaan melalui koneksi HTTPS outbound
    v
NADI Cloud
```

Probe melakukan komunikasi outbound menuju server NADI melalui koneksi terenkripsi.

Probe tidak boleh menyediakan eksekusi perintah shell bebas atau remote administration.

## 7. Arsitektur Incident & Notification

### 7.1 Incident Management

Incident Management menerima informasi perubahan status dari monitoring.

Tanggung jawab:

- Membuat insiden ketika gangguan terdeteksi.
- Mencegah insiden duplikat untuk gangguan yang sama.
- Mencatat waktu mulai gangguan.
- Mencatat waktu pemulihan.
- Mengelola status dan prioritas insiden.
- Menghubungkan insiden dengan layanan dan aset terkait.

### 7.2 Incident Workflow

```text
Monitoring Result
        |
        v
Endpoint gagal?
  | Ya                         | Tidak
  v                            v
Evaluate failure threshold   Update normal state
        |
        v
Insiden aktif?
  | Tidak                     | Ya
  v                            v
Create incident           Update existing incident
        |                            |
        +-------------+--------------+
                      |
                      v
               Recovery detected
                      |
                      v
               Resolve incident
```

Pembuatan insiden harus mempertimbangkan threshold kegagalan agar satu kali kegagalan pemeriksaan tidak langsung menghasilkan insiden yang tidak diperlukan.

### 7.3 Notification Architecture

Notification Module bertanggung jawab mengirimkan informasi insiden kepada penerima.

Pada MVP, kanal notifikasi yang digunakan adalah Telegram.

Alur pengiriman:

1. Monitoring mendeteksi gangguan.
2. Incident Management membuat insiden.
3. Sistem menghasilkan event notifikasi.
4. Notification Module menerima event.
5. Sistem mengirimkan notifikasi.
6. Hasil pengiriman dicatat.

Pengiriman notifikasi dilakukan secara asynchronous agar tidak menghambat proses operasional aplikasi.

## 8. Arsitektur Data

### 8.1 Primary Database

Database utama menyimpan seluruh data operasional NADI.

Kelompok data:

| Domain | Data |
|---|---|
| Organization | Organisasi, cabang, lokasi |
| User | Pengguna, role, permission |
| Asset | Informasi dan spesifikasi aset |
| Assignment | Penempatan dan perpindahan aset |
| Maintenance | Riwayat pemeliharaan |
| Service | Layanan dan endpoint |
| Monitoring | Konfigurasi dan hasil pemeriksaan |
| Incident | Gangguan dan pemulihan |
| Notification | Riwayat pengiriman |
| Audit | Aktivitas dan perubahan data |

### 8.2 Data Isolation

Pada model SaaS, data setiap organisasi harus memiliki identitas tenant.

Aplikasi harus memastikan seluruh proses pengambilan, penambahan, perubahan, dan penghapusan data mengikuti batasan organisasi.

Pada model Self-Hosted, instalasi secara default digunakan oleh satu organisasi.

### 8.3 Monitoring Historical Data

Data hasil monitoring memiliki karakteristik pertumbuhan yang lebih tinggi dibandingkan data aset.

Oleh karena itu, penyimpanan harus mempertimbangkan:

- Indexing.
- Retention policy.
- Pengarsipan data historis.
- Efisiensi query.
- Pertumbuhan kapasitas database.

Strategi penyimpanan dan retensi akan ditentukan lebih lanjut pada Database Design.

### 8.4 File Storage

File pendukung disimpan menggunakan object storage atau local storage.

Contoh:

- Foto aset.
- Dokumen aset.
- Lampiran pemeliharaan.
- Dokumentasi layanan.
- Hasil ekspor laporan.

## 9. Arsitektur Keamanan

Keamanan diterapkan pada seluruh komponen aplikasi.

### 9.1 Authentication

Sistem menyediakan autentikasi pengguna melalui mekanisme yang aman.

### 9.2 Authorization

Sistem menggunakan Role-Based Access Control.

Akses pengguna ditentukan berdasarkan:

- Role.
- Permission.
- Organisasi.
- Ruang lingkup data yang dapat diakses.

### 9.3 Tenant Isolation

Setiap organisasi memiliki batas akses data masing-masing.

Penerapan isolasi harus dilakukan pada seluruh operasi data, bukan hanya pembatasan tampilan antarmuka.

### 9.4 Communication Security

- Komunikasi menggunakan HTTPS.
- Password disimpan menggunakan hashing.
- Secret dan token tidak disimpan dalam bentuk plaintext.
- API memiliki mekanisme autentikasi.
- Endpoint sensitif menggunakan rate limiting.
- Monitoring probe menggunakan token khusus.

### 9.5 Audit Logging

Aktivitas penting dicatat melalui Audit Module.

Pencatatan mencakup:

- Pengguna yang melakukan aktivitas.
- Jenis aktivitas.
- Data yang mengalami perubahan.
- Waktu aktivitas.
- Informasi pendukung yang diperlukan.

## 10. Model Deployment

NADI dirancang mendukung dua model deployment.

### 10.1 SaaS

Aplikasi dijalankan pada infrastruktur penyedia layanan NADI.

Karakteristik:

- Satu instalasi aplikasi melayani banyak organisasi.
- Database dapat digunakan bersama dengan isolasi tenant.
- Update aplikasi dikelola secara terpusat.
- Backup dikelola oleh penyedia layanan.
- Monitoring engine dikelola secara terpusat.

### 10.2 Self-Hosted

Aplikasi dijalankan pada infrastruktur pelanggan.

Karakteristik:

- Instalasi terpisah untuk organisasi pelanggan.
- Database dikelola pada infrastruktur pelanggan.
- Data berada di lingkungan pelanggan.
- Update dan pemeliharaan mengikuti kebijakan pelanggan.
- Monitoring berjalan pada infrastruktur pelanggan.

### 10.3 Hybrid Architecture

NADI memungkinkan kombinasi infrastruktur cloud dengan monitoring probe pada jaringan internal pelanggan.

Model ini memungkinkan aplikasi utama berada di cloud, sementara pemeriksaan endpoint internal dilakukan melalui probe di lingkungan pelanggan.

## 11. Skalabilitas dan Reliability

### 11.1 Scalability

Arsitektur harus mendukung pertumbuhan:

- Jumlah organisasi.
- Jumlah pengguna.
- Jumlah aset.
- Jumlah layanan.
- Jumlah endpoint monitoring.
- Volume hasil pemeriksaan.

Peningkatan kapasitas dapat dilakukan melalui:

- Optimasi query database.
- Penambahan worker.
- Peningkatan kapasitas server.
- Horizontal scaling.
- Pemisahan komponen tertentu jika diperlukan.

### 11.2 Reliability

Setiap komponen harus memiliki mekanisme penanganan kegagalan.

| Komponen | Strategi |
|---|---|
| Application | Error handling dan logging |
| Database | Backup dan recovery |
| Queue | Retry dan failure handling |
| Monitoring Engine | Timeout dan retry |
| Notification | Retry dan pencatatan status |
| File Storage | Backup dan retention |

Kegagalan satu komponen tidak boleh menghilangkan data yang telah tersimpan pada komponen lainnya.

### 11.3 Backup & Recovery

Sistem harus menyediakan mekanisme:

- Backup database.
- Backup file storage.
- Pemulihan data.
- Dokumentasi prosedur recovery.
- Pengujian backup secara berkala.

Target RPO dan RTO ditentukan berdasarkan kebutuhan model deployment.

## 12. Technology Stack

Bagian ini berisi rekomendasi teknologi untuk implementasi NADI.

Teknologi yang tercantum belum seluruhnya menjadi keputusan final. Pemilihan akhir mempertimbangkan kebutuhan produk, kompleksitas, biaya operasional, dan kemudahan pemeliharaan.

### 12.1 Backend

| Teknologi | Keterangan |
|---|---|
| Laravel | Rekomendasi utama untuk backend aplikasi |
| Symfony | Alternatif framework PHP |
| Go | Rekomendasi untuk Monitoring Engine |
| Node.js | Alternatif untuk service tertentu |

Laravel direkomendasikan karena mendukung pengembangan aplikasi bisnis, autentikasi, ORM, queue, scheduler, dan ekosistem package yang luas.

Go direkomendasikan untuk monitoring engine apabila kebutuhan concurrent monitoring semakin tinggi.

### 12.2 Frontend

| Teknologi | Keterangan |
|---|---|
| Livewire | Rekomendasi utama untuk frontend berbasis Laravel |
| Alpine.js | Interaksi frontend ringan |
| Tailwind CSS | Styling antarmuka |
| Inertia.js | Alternatif pendekatan frontend Laravel |
| Vue.js | Alternatif frontend reactive |
| React | Alternatif frontend berbasis JavaScript |

Rekomendasi awal adalah Laravel + Livewire + Alpine.js + Tailwind CSS.

Pendekatan ini mengurangi kompleksitas pemisahan frontend dan backend.

### 12.3 Database

| Teknologi | Keterangan |
|---|---|
| PostgreSQL | Rekomendasi utama |
| MySQL | Alternatif database relational |
| MariaDB | Alternatif database relational |

PostgreSQL direkomendasikan karena memiliki fitur relational database yang lengkap, dukungan indexing, JSONB, dan kemampuan pengembangan untuk kebutuhan data yang lebih kompleks.

MySQL atau MariaDB tetap dapat digunakan apabila pertimbangan kompatibilitas dan infrastruktur lebih dominan.

### 12.4 Cache & Queue

| Teknologi | Keterangan |
|---|---|
| Redis | Rekomendasi utama untuk cache dan queue |
| Database Queue | Alternatif untuk MVP |
| RabbitMQ | Alternatif message broker untuk kebutuhan lebih kompleks |

Redis direkomendasikan untuk pemrosesan asynchronous dan cache.

Database Queue dapat digunakan pada tahap awal apabila kebutuhan background processing masih terbatas.

### 12.5 Monitoring Engine

| Teknologi | Keterangan |
|---|---|
| Go | Rekomendasi utama |
| Laravel Scheduler + Queue | Alternatif untuk MVP |
| Node.js | Alternatif implementasi worker |

Go menjadi rekomendasi untuk monitoring engine independen.

Namun, Laravel Scheduler dan Queue dapat digunakan terlebih dahulu untuk validasi kebutuhan monitoring sebelum membangun service terpisah.

### 12.6 Authentication & Authorization

| Teknologi | Keterangan |
|---|---|
| Laravel Authentication | Autentikasi aplikasi |
| Laravel Sanctum | Autentikasi API |
| Spatie Laravel Permission | Role dan permission |
| Laravel Policies | Pembatasan akses berdasarkan resource |

### 12.7 File Storage

| Teknologi | Keterangan |
|---|---|
| S3 Compatible Storage | Rekomendasi untuk SaaS |
| MinIO | Alternatif object storage Self-Hosted |
| Local Storage | Alternatif deployment sederhana |

### 12.8 Web Server & Infrastructure

| Teknologi | Keterangan |
|---|---|
| Nginx | Rekomendasi web server |
| Apache | Alternatif web server |
| Docker | Rekomendasi containerization |
| Docker Compose | Pengelolaan deployment multi-container |
| Linux | Sistem operasi server |
| Caddy | Alternatif web server dengan pengelolaan HTTPS otomatis |

### 12.9 Monitoring & Logging Infrastructure

| Teknologi | Keterangan |
|---|---|
| Laravel Log | Logging aplikasi |
| Prometheus | Monitoring metrik infrastruktur |
| Grafana | Visualisasi metrik |
| Loki | Pengelolaan log terpusat |

Prometheus, Grafana, dan Loki merupakan rekomendasi untuk observability infrastruktur NADI sendiri, bukan pengganti fitur Infrastructure Monitoring yang menjadi produk utama.

Penggunaan komponen tersebut dapat ditambahkan sesuai kebutuhan operasional.

### 12.10 Rekomendasi Stack Awal

Untuk implementasi awal, kombinasi yang direkomendasikan:

| Komponen | Rekomendasi |
|---|---|
| Backend | Laravel |
| Frontend | Livewire + Alpine.js |
| Styling | Tailwind CSS |
| Database | PostgreSQL |
| Cache | Redis |
| Queue | Redis |
| Monitoring Engine | Go atau Laravel Scheduler untuk MVP |
| Authentication | Laravel Sanctum |
| Authorization | Spatie Permission |
| Storage | S3 Compatible |
| Web Server | Nginx |
| Container | Docker |
| OS | Linux |

Rekomendasi tersebut menjadi baseline awal dan dapat dievaluasi kembali selama proses pengembangan.

## 13. Asumsi dan Keputusan yang Masih Terbuka

Beberapa keputusan teknis masih memerlukan pembahasan lebih lanjut:

1. Apakah monitoring engine MVP langsung menggunakan Go atau Laravel Scheduler?
2. Apakah PostgreSQL menjadi database wajib untuk seluruh model deployment?
3. Apakah SaaS dan Self-Hosted menggunakan codebase yang sepenuhnya sama?
4. Bagaimana mekanisme update aplikasi pada Self-Hosted?
5. Bagaimana strategi isolasi tenant pada SaaS?
6. Bagaimana mekanisme komunikasi antara Laravel dan Monitoring Engine?
7. Apakah monitoring worker menggunakan database polling atau message queue?
8. Bagaimana strategi penyimpanan dan retensi hasil monitoring?
9. Apakah monitoring probe membutuhkan mekanisme registrasi dan aktivasi khusus?
10. Apakah dibutuhkan sistem observability terpisah untuk memonitor infrastruktur NADI sendiri?

Keputusan akan dikunci berdasarkan kebutuhan implementasi dan hasil validasi teknis.

## 14. Hubungan dengan Dokumen Lain

| Dokumen | Hubungan |
|---|---|
| doc\01-product-overview.md | Menjelaskan arah dan tujuan produk. |
| doc\02-product-requirements.md | Menjadi dasar kebutuhan fungsional dan non-fungsional. |
| doc\04-database-design.md | Menentukan struktur database, tabel, relasi, dan constraint. |
| doc\05-module-specification.md | Menjabarkan tanggung jawab dan perilaku setiap modul. |
| doc\06-ui-ux-guidelines.md | Menentukan rancangan antarmuka dan pengalaman pengguna. |
| doc\07-security-and-deployment.md | Menentukan implementasi keamanan dan deployment. |
| doc\08-development-roadmap.md | Menentukan tahapan dan urutan pengembangan. |

---

**Akhir Dokumen doc\03-system-architecture.md**

Dokumen ini merupakan baseline rancangan arsitektur NADI versi 0.1. Perubahan arsitektur harus dievaluasi berdasarkan kebutuhan produk, hasil pengujian teknis, dan perkembangan implementasi.