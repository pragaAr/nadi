# NADI
## 02. Product Requirements Document (PRD)

**Versi:** 0.1  
**Status:** Draft  
**Referensi:** doc\01-product-overview.md  
**Kategori:** IT Asset Management & Infrastructure Monitoring

---

## 1. Tujuan Dokumen

Dokumen ini mendefinisikan kebutuhan produk NADI dari sudut pandang pengguna dan operasional.

Dokumen menjadi acuan untuk:

- Menentukan fitur yang harus tersedia.
- Menentukan peran dan kebutuhan pengguna.
- Menetapkan perilaku sistem.
- Menentukan prioritas pengembangan.
- Menetapkan kriteria penerimaan fitur.
- Menjadi dasar penyusunan System Architecture dan Module Specification.

Dokumen ini tidak membahas implementasi teknis secara mendalam.

## 2. Ruang Lingkup Produk

NADI memiliki dua domain utama yang saling terintegrasi:

1. IT Asset Management.
2. Infrastructure Monitoring.

Kedua domain didukung oleh modul organisasi, pengguna, hak akses, notifikasi, insiden, dashboard, dan audit.

### 2.1 IT Asset Management

Mengelola informasi aset IT dari pertama kali didaftarkan sampai tidak lagi digunakan oleh organisasi.

### 2.2 Infrastructure Monitoring

Memantau ketersediaan layanan dan endpoint secara berkala, mencatat hasil pemeriksaan, serta mendeteksi gangguan.

### 2.3 Integrasi Antar-Domain

Menghubungkan aset fisik dengan layanan digital sehingga gangguan pada layanan dapat ditelusuri ke infrastruktur yang berkaitan.

## 3. Target Pengguna

NADI ditujukan untuk organisasi dengan kebutuhan pengelolaan infrastruktur IT, baik satu lokasi maupun banyak lokasi.

Segmentasi pengguna:

- Small Business.
- Medium Business.
- Enterprise.
- Managed Service Provider (MSP).

Prioritas validasi produk awal adalah perusahaan kecil hingga menengah yang memiliki sejumlah perangkat dan/atau beberapa lokasi operasional.

## 4. Aktor dan Hak Akses

NADI menggunakan pendekatan Role-Based Access Control (RBAC).

### 4.1 Organization Owner

Pemilik organisasi pada NADI.

Tanggung jawab:
- Mengelola informasi organisasi.
- Mengelola administrator organisasi.
- Mengatur akses pengguna.
- Melihat seluruh informasi organisasi.
- Mengakses pengaturan dan laporan.

### 4.2 Organization Admin

Administrator operasional organisasi.

Tanggung jawab:
- Mengelola cabang dan lokasi.
- Mengelola pengguna sesuai kewenangan.
- Mengelola aset dan layanan.
- Mengelola monitoring dan insiden.
- Mengakses laporan.

### 4.3 IT Manager

Pengelola aktivitas dan kondisi infrastruktur IT.

Tanggung jawab:
- Memantau kondisi aset dan layanan.
- Mengelola insiden.
- Mengelola pemeliharaan.
- Melihat laporan dan riwayat aktivitas.
- Mengelola konfigurasi operasional sesuai izin.

### 4.4 IT Staff

Petugas operasional IT.

Tanggung jawab:
- Mencatat aset.
- Memperbarui informasi aset.
- Mencatat pemindahan dan pemeliharaan.
- Melakukan tindak lanjut insiden.
- Melihat kondisi monitoring.

### 4.5 Viewer

Pengguna dengan hak akses baca.

Tanggung jawab:
- Melihat informasi aset.
- Melihat status layanan.
- Melihat dashboard dan laporan sesuai izin.

Catatan: Peran di atas merupakan peran bawaan. Sistem harus memungkinkan pengaturan permission yang lebih fleksibel, sehingga organisasi dapat menyesuaikan akses dengan struktur internalnya.

## 5. Functional Requirements

Setiap kebutuhan diberi kode agar dapat dirujuk dalam dokumen teknis dan proses pengujian.

### 5.1 Organization Management

**ORG — Pengelolaan Organisasi**

| ID | Kebutuhan | Prioritas |
|---|---|---|
| ORG-001 | Sistem dapat menyimpan informasi organisasi. | MVP |
| ORG-002 | Sistem dapat mengelola cabang organisasi. | MVP |
| ORG-003 | Sistem dapat mengelola lokasi di dalam cabang. | MVP |
| ORG-004 | Sistem dapat menghubungkan pengguna dengan organisasi. | MVP |
| ORG-005 | Sistem dapat mengatur pengguna dan hak akses. | MVP |
| ORG-006 | Sistem dapat mendukung banyak organisasi dalam satu instalasi SaaS. | MVP |

### 5.2 Asset Management

**AST — Pengelolaan Aset**

| ID | Kebutuhan | Prioritas |
|---|---|---|
| AST-001 | Sistem dapat mendaftarkan aset IT. | MVP |
| AST-002 | Sistem dapat mengelompokkan aset berdasarkan kategori. | MVP |
| AST-003 | Setiap aset memiliki kode identifikasi unik dalam organisasi. | MVP |
| AST-004 | Sistem dapat menyimpan spesifikasi dan informasi aset. | MVP |
| AST-005 | Sistem dapat menyimpan lokasi aset. | MVP |
| AST-006 | Sistem dapat mencatat pengguna atau penanggung jawab aset. | MVP |
| AST-007 | Sistem dapat mencatat perpindahan aset. | MVP |
| AST-008 | Sistem dapat menyimpan riwayat penempatan aset. | MVP |
| AST-009 | Sistem dapat membedakan status penggunaan dan kondisi fisik aset. | MVP |
| AST-010 | Sistem dapat menyimpan dokumentasi aset. | MVP |
| AST-011 | Sistem dapat menghasilkan QR Code untuk identifikasi aset. | MVP |
| AST-012 | Sistem dapat mencatat riwayat perawatan dan perbaikan. | Phase 2 |
| AST-013 | Sistem dapat mengelola informasi garansi. | Phase 2 |
| AST-014 | Sistem dapat mendukung stock opname. | Phase 2 |
| AST-015 | Sistem dapat mengelola penyusutan dan nilai aset. | Phase 3 |

Status penggunaan dan kondisi fisik harus menjadi dua informasi yang berbeda.

Contoh:
- Status: IN_USE.
- Kondisi: MINOR_DAMAGE.

Sebuah aset dapat tetap digunakan walaupun memiliki kerusakan ringan.

### 5.3 Service Registry

**SRV — Registrasi Layanan**

| ID | Kebutuhan | Prioritas |
|---|---|---|
| SRV-001 | Sistem dapat mendaftarkan layanan digital. | MVP |
| SRV-002 | Sistem dapat menyimpan nama dan deskripsi layanan. | MVP |
| SRV-003 | Sistem dapat mengelompokkan layanan. | MVP |
| SRV-004 | Sistem dapat mendaftarkan satu atau lebih endpoint layanan. | MVP |
| SRV-005 | Sistem dapat menghubungkan layanan dengan aset pendukung. | MVP |
| SRV-006 | Sistem dapat menampilkan relasi layanan dan aset. | MVP |
| SRV-007 | Sistem dapat menyimpan dokumentasi operasional layanan. | Phase 2 |
| SRV-008 | Sistem dapat mengelola dependensi antar-layanan. | Phase 2 |

Relasi layanan dan aset tidak boleh dibatasi satu banding satu.

Satu layanan dapat bergantung pada beberapa aset, dan satu aset dapat mendukung beberapa layanan.

### 5.4 Infrastructure Monitoring

**MON — Pemantauan Infrastruktur**

| ID | Kebutuhan | Prioritas |
|---|---|---|
| MON-001 | Sistem dapat melakukan pemeriksaan endpoint HTTP/HTTPS. | MVP |
| MON-002 | Sistem dapat melakukan pemeriksaan koneksi TCP. | MVP |
| MON-003 | Sistem dapat mengatur interval pemeriksaan. | MVP |
| MON-004 | Sistem dapat menyimpan hasil pemeriksaan. | MVP |
| MON-005 | Sistem dapat mencatat response time. | MVP |
| MON-006 | Sistem dapat mencatat status code dan informasi kegagalan. | MVP |
| MON-007 | Sistem dapat menampilkan status endpoint. | MVP |
| MON-008 | Sistem dapat mendeteksi endpoint yang mengalami gangguan. | MVP |
| MON-009 | Sistem dapat mendeteksi pemulihan endpoint. | MVP |
| MON-010 | Sistem dapat mengelola monitoring endpoint jaringan internal melalui probe. | Phase 2 |
| MON-011 | Sistem dapat memantau masa berlaku SSL. | Phase 2 |
| MON-012 | Sistem dapat memantau DNS. | Phase 2 |
| MON-013 | Sistem dapat mengelola aturan monitoring lanjutan. | Phase 2 |

Untuk MVP, monitoring difokuskan pada endpoint yang dapat dijangkau dari infrastruktur monitoring NADI.

Dukungan endpoint privat melalui monitoring probe dikembangkan pada tahap berikutnya. Fondasi sistem harus tetap memungkinkan penambahan probe tanpa mengubah keseluruhan model monitoring.

### 5.5 Incident Management

**INC — Pengelolaan Insiden**

| ID | Kebutuhan | Prioritas |
|---|---|---|
| INC-001 | Sistem dapat membuat insiden secara otomatis dari hasil monitoring. | MVP |
| INC-002 | Sistem dapat membuat insiden secara manual. | MVP |
| INC-003 | Sistem dapat menyimpan waktu mulai gangguan. | MVP |
| INC-004 | Sistem dapat menyimpan waktu pemulihan. | MVP |
| INC-005 | Sistem dapat mengelola status insiden. | MVP |
| INC-006 | Sistem dapat menghubungkan insiden dengan layanan terkait. | MVP |
| INC-007 | Sistem dapat menghubungkan insiden dengan aset terkait. | MVP |
| INC-008 | Sistem dapat menyimpan kronologi dan aktivitas insiden. | MVP |
| INC-009 | Sistem dapat mengelola prioritas insiden. | MVP |
| INC-010 | Sistem dapat menyimpan catatan penyelesaian insiden. | Phase 2 |
| INC-011 | Sistem dapat menyediakan analisis historis insiden. | Phase 2 |

Sistem harus mencegah pembuatan insiden berulang untuk gangguan yang sama selama insiden sebelumnya masih aktif.

Pemulihan layanan harus tercatat sebagai bagian dari siklus insiden.

### 5.6 Notification

**NTF — Notifikasi**

| ID | Kebutuhan | Prioritas |
|---|---|---|
| NTF-001 | Sistem dapat memberikan notifikasi ketika insiden dibuat. | MVP |
| NTF-002 | Sistem dapat memberikan notifikasi ketika layanan pulih. | MVP |
| NTF-003 | Sistem dapat mengirim notifikasi melalui Telegram. | MVP |
| NTF-004 | Sistem dapat mencatat riwayat pengiriman notifikasi. | MVP |
| NTF-005 | Sistem dapat mengatur penerima notifikasi. | Phase 2 |
| NTF-006 | Sistem dapat mendukung kanal notifikasi tambahan. | Phase 2 |

### 5.7 Dashboard & Reporting

**DAS — Dashboard dan Laporan**

| ID | Kebutuhan | Prioritas |
|---|---|---|
| DAS-001 | Sistem menampilkan ringkasan jumlah aset. | MVP |
| DAS-002 | Sistem menampilkan distribusi aset berdasarkan lokasi. | MVP |
| DAS-003 | Sistem menampilkan status dan kondisi aset. | MVP |
| DAS-004 | Sistem menampilkan status layanan yang dimonitor. | MVP |
| DAS-005 | Sistem menampilkan endpoint bermasalah. | MVP |
| DAS-006 | Sistem menampilkan daftar insiden aktif. | MVP |
| DAS-007 | Sistem menampilkan ringkasan riwayat insiden. | MVP |
| DAS-008 | Sistem menyediakan laporan pemeliharaan aset. | Phase 2 |
| DAS-009 | Sistem menyediakan laporan historis ketersediaan layanan. | Phase 2 |
| DAS-010 | Sistem menyediakan ekspor laporan. | Phase 2 |

### 5.8 Audit & Activity Log

**AUD — Audit**

| ID | Kebutuhan | Prioritas |
|---|---|---|
| AUD-001 | Sistem mencatat aktivitas penting pengguna. | MVP |
| AUD-002 | Sistem mencatat perubahan informasi aset. | MVP |
| AUD-003 | Sistem mencatat aktivitas pengelolaan pengguna dan hak akses. | MVP |
| AUD-004 | Sistem mencatat perubahan konfigurasi monitoring. | MVP |
| AUD-005 | Sistem menyediakan riwayat aktivitas yang dapat ditelusuri. | MVP |

## 6. Non-Functional Requirements

Persyaratan berikut berlaku untuk keseluruhan sistem.

### 6.1 Security

- NFR-SEC-001: Data antarorganisasi harus terisolasi.
- NFR-SEC-002: Akses fitur harus mengikuti permission pengguna.
- NFR-SEC-003: Password harus disimpan menggunakan mekanisme hashing yang aman.
- NFR-SEC-004: Komunikasi sistem harus menggunakan koneksi terenkripsi.
- NFR-SEC-005: Informasi kredensial dan secret tidak boleh disimpan dalam bentuk plaintext.
- NFR-SEC-006: Aktivitas penting harus memiliki jejak audit.
- NFR-SEC-007: Monitoring tidak boleh menyediakan eksekusi perintah shell bebas.

### 6.2 Performance

- NFR-PER-001: Halaman operasional harus memiliki waktu respons yang layak pada kondisi penggunaan normal.
- NFR-PER-002: Proses monitoring tidak boleh membuat aplikasi utama menjadi tidak responsif.
- NFR-PER-003: Pengolahan data historis monitoring harus memperhatikan efisiensi penyimpanan dan pengambilan data.
- NFR-PER-004: Proses berat harus dapat berjalan secara asynchronous.

Target angka performa akan ditentukan setelah baseline deployment dan pengujian beban tersedia.

### 6.3 Scalability

- NFR-SCA-001: Sistem harus mendukung penambahan organisasi.
- NFR-SCA-002: Sistem harus mendukung penambahan cabang dan lokasi.
- NFR-SCA-003: Sistem harus mendukung peningkatan jumlah aset dan endpoint.
- NFR-SCA-004: Komponen monitoring harus dapat ditingkatkan kapasitasnya secara terpisah dari aplikasi utama.

### 6.4 Maintainability

- NFR-MAI-001: Setiap domain harus memiliki tanggung jawab yang jelas.
- NFR-MAI-002: Perubahan pada satu modul sebisa mungkin tidak merusak modul lainnya.
- NFR-MAI-003: Fitur penting harus dapat diuji secara otomatis.
- NFR-MAI-004: Struktur kode harus mendukung pengembangan jangka panjang.

### 6.5 Availability & Recovery

- NFR-AVL-001: Sistem harus menyediakan mekanisme backup data.
- NFR-AVL-002: Sistem harus menyediakan prosedur pemulihan data.
- NFR-AVL-003: Kegagalan worker monitoring tidak boleh menghilangkan data historis yang telah tersimpan.
- NFR-AVL-004: Kegagalan pengiriman notifikasi tidak boleh menghapus catatan insiden.

Target uptime dan Recovery Point Objective (RPO) serta Recovery Time Objective (RTO) akan ditentukan berdasarkan model deployment.

## 7. Prioritas Pengembangan

Prioritas fitur dibagi menjadi tiga kategori:

**MVP**

Fitur minimum yang harus tersedia agar NADI sudah dapat digunakan untuk kebutuhan utama.

**Phase 2**

Pengembangan operasional yang meningkatkan kelengkapan, kemudahan, dan kemampuan monitoring.

**Phase 3**

Pengembangan lanjutan yang memperluas kemampuan produk dan mendukung kebutuhan organisasi yang lebih kompleks.

Prioritas dapat dievaluasi kembali berdasarkan hasil validasi produk.

## 8. Di Luar Ruang Lingkup MVP

Fitur berikut tidak menjadi target implementasi awal:

- Remote desktop.
- Remote administration.
- Eksekusi perintah shell pada perangkat pelanggan.
- Automatic network discovery.
- Automatic asset discovery.
- Software license management.
- Procurement management.
- Depreciation management.
- SLA management lanjutan.
- AI-based infrastructure analytics.
- Native Android dan iOS application.
- Integrasi WhatsApp.
- Advanced MSP billing.

Fitur-fitur tersebut dapat dipertimbangkan kembali setelah kebutuhan inti produk terbukti.

## 9. Kriteria Penerimaan MVP

MVP dinyatakan memenuhi kebutuhan dasar apabila skenario berikut berhasil dijalankan.

### Skenario A — Pengelolaan Aset

1. Pengguna membuat organisasi.
2. Pengguna membuat cabang dan lokasi.
3. Pengguna mendaftarkan sebuah perangkat.
4. Sistem menghasilkan identitas aset.
5. Pengguna menempatkan aset pada lokasi tertentu.
6. Pengguna memindahkan aset ke lokasi lain.
7. Riwayat perpindahan dapat ditampilkan.

**Hasil yang diharapkan:** informasi aset dan seluruh riwayat perpindahannya dapat ditelusuri.

### Skenario B — Registrasi Layanan

1. Pengguna mendaftarkan layanan digital.
2. Pengguna menambahkan endpoint.
3. Pengguna menghubungkan layanan dengan aset pendukung.
4. Sistem menampilkan informasi relasi layanan dan aset.

**Hasil yang diharapkan:** layanan dapat ditelusuri ke aset pendukungnya.

### Skenario C — Monitoring Endpoint

1. Pengguna mengaktifkan monitoring endpoint.
2. Sistem melakukan pemeriksaan berkala.
3. Sistem menyimpan hasil pemeriksaan.
4. Sistem menampilkan status endpoint.
5. Ketika endpoint gagal diakses, sistem mendeteksi gangguan.
6. Ketika endpoint kembali normal, sistem mendeteksi pemulihan.

**Hasil yang diharapkan:** kondisi endpoint dapat diketahui tanpa pemeriksaan manual oleh pengguna.

### Skenario D — Pengelolaan Insiden

1. Monitoring mendeteksi kegagalan endpoint.
2. Sistem membuat insiden.
3. Sistem mencatat waktu dan informasi gangguan.
4. Sistem mengirim notifikasi.
5. Endpoint kembali normal.
6. Sistem mencatat pemulihan dan memperbarui status insiden.

**Hasil yang diharapkan:** satu siklus gangguan dan pemulihan tercatat secara utuh tanpa membuat insiden duplikat untuk gangguan yang sama.

### Skenario E — Isolasi Organisasi

1. Organisasi A dan B terdaftar pada sistem.
2. Masing-masing organisasi memiliki pengguna dan aset.
3. Pengguna organisasi A mengakses aplikasi.
4. Pengguna organisasi A tidak dapat melihat atau mengubah data organisasi B.

**Hasil yang diharapkan:** data organisasi terisolasi sesuai hak akses.

### Skenario F — Dashboard

1. Pengguna masuk ke dashboard.
2. Sistem menampilkan ringkasan aset.
3. Sistem menampilkan kondisi layanan.
4. Sistem menampilkan insiden aktif.
5. Informasi dashboard sesuai dengan data operasional.

**Hasil yang diharapkan:** pengguna memperoleh gambaran kondisi aset dan layanan dari satu halaman.

## 10. Asumsi dan Keputusan yang Masih Terbuka

Beberapa hal belum dikunci dan memerlukan pembahasan pada dokumen berikutnya:

1. Apakah satu organisasi dapat memiliki beberapa unit bisnis atau entitas hukum?
2. Apakah struktur cabang dan lokasi perlu mendukung hierarki yang lebih dalam?
3. Bagaimana pengelolaan aset yang digunakan bersama oleh beberapa pengguna?
4. Bagaimana pengelolaan aset yang mendukung beberapa layanan sekaligus?
5. Apakah satu endpoint dapat memiliki beberapa aturan monitoring?
6. Bagaimana kebijakan retensi data hasil monitoring?
7. Bagaimana model pengelolaan akun Telegram dan penerima notifikasi?
8. Bagaimana mekanisme lisensi dan pembatasan fitur pada SaaS dan self-hosted?
9. Bagaimana pengelolaan probe pada jaringan internal?
10. Apakah MSP memerlukan isolasi data pelanggan di dalam satu organisasi penyedia layanan?

Keputusan tersebut tidak harus diselesaikan sekaligus. Setiap keputusan akan dikunci ketika dibutuhkan oleh desain sistem atau implementasi.

---

## 11. Hubungan dengan Dokumen Lain

| Dokumen | Hubungan |
|---|---|
| doc\01-product-overview.md | Menjadi dasar arah dan tujuan produk. |
| doc\03-system-architecture.md | Menerjemahkan kebutuhan menjadi rancangan komponen sistem. |
| doc\04-database-design.md | Menerjemahkan kebutuhan data menjadi struktur penyimpanan. |
| doc\05-module-specification.md | Menjabarkan setiap requirement menjadi alur dan perilaku modul. |
| doc\06-ui-ux-guidelines.md | Menentukan bagaimana kebutuhan ditampilkan dan digunakan. |
| doc\07-security-and-deployment.md | Menentukan penerapan keamanan dan deployment. |
| doc\08-development-roadmap.md | Menentukan urutan implementasi kebutuhan. |

**Akhir Dokumen doc\02-product-requirements.md**

Dokumen ini merupakan baseline kebutuhan produk NADI versi 0.1. Setiap perubahan kebutuhan harus dievaluasi dan diperbarui pada dokumen terkait.