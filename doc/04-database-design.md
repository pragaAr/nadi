# NADI
## 04. Database Design

**Versi:** 0.1
**Status:** Draft
**Referensi:** doc\02-product-requirements.md dan doc\03-system-architecture.md
**Kategori:** IT Asset Management & Infrastructure Monitoring

---

## 1. Tujuan Dokumen

Dokumen ini menjabarkan rancangan penyimpanan data NADI berdasarkan kebutuhan produk dan arsitektur sistem.

Dokumen mencakup:

- Entitas utama dan relasi.
- Data isolation antar-organisasi.
- Enums dan status.
- Constraint serta indexing.
- Retensi data monitoring.
- Strategi migration dan evolusi skema.

Keputusan implementasi database default:

- PostgreSQL sebagai database utama.
- UUID sebagai primary key untuk entitas lintas sistem.
- `organization_id` pada seluruh entitas tenant-scoped.
- Soft delete untuk data operasional yang penting.
- Timestamp menggunakan UTC dan disimpan dengan timezone.

## 2. Entity Relationship Diagram

```text
Organization
  |-- Branch
  |    '-- Location
  |-- User
  |-- Asset
  |    |-- Asset Assignment
  |    |-- Asset Movement
  |    '-- Maintenance
  '-- Service
       |-- Endpoint
       |    |-- Monitoring Result
       |    |-- Monitoring State
       |    '-- Incident
       '-- Service-Asset Relation <----> Asset

Incident
  |-- Incident Event
  '-- Notification Log
```

## 3. Convention

### 3.1 Naming

- Nama tabel menggunakan bentuk plural: `assets`, `services`, `incidents`.
- Nama kolom menggunakan snake_case.
- Foreign key menggunakan nama tabel tunggal ditambah `_id`, misalnya `organization_id`.
- Tabel pivot menggunakan urutan alfabetis ketika tidak memiliki status bisnis tambahan.
- Enum berorientasi nilai teknis yang stabil, dengan label ditampilkan pada translation layer.

### 3.2 Primary Key

UUID direkomendasikan untuk:

- `organizations`
- `users`
- `assets`
- `services`
- `endpoints`
- `incidents`
- `notification_logs`

Big integer dapat digunakan untuk data historis berukuran sangat besar apabila sudah terbukti membutuhkan efisiensi insert.

### 3.3 Timestamp

Kolom standar:

| Kolom | Penggunaan |
|---|---|
| `created_at` | Waktu data dibuat |
| `updated_at` | Waktu data diperbarui |
| `deleted_at` | Soft delete |
| `occurred_at` | Waktu kejadian bisnis |
| `checked_at` | Waktu pemeriksaan monitoring |

## 4. Core Tables

### 4.1 organizations

| Kolom | Tipe | Keterangan |
|---|---|---|
| `id` | uuid | Primary key |
| `name` | varchar(150) | Nama organisasi |
| `slug` | varchar(150) | Identifier unik |
| `status` | enum/string | ACTIVE, SUSPENDED |
| `timezone` | varchar(100) | Zona waktu operasional |
| `settings` | jsonb | Pengaturan organisasi |

Unique:

- `slug`

### 4.2 branches

| Kolom | Tipe | Keterangan |
|---|---|---|
| `id` | uuid | Primary key |
| `organization_id` | uuid | Foreign key |
| `name` | varchar(150) | Nama cabang |
| `code` | varchar(50) | Kode cabang |
| `is_active` | boolean | Status aktif |

Unique:

- `(organization_id, code)`

### 4.3 locations

| Kolom | Tipe | Keterangan |
|---|---|---|
| `id` | uuid | Primary key |
| `organization_id` | uuid | Foreign key |
| `branch_id` | uuid | Foreign key |
| `parent_id` | uuid nullable | Lokasi induk |
| `name` | varchar(150) | Nama lokasi |
| `code` | varchar(50) | Kode lokasi |

Unique:

- `(organization_id, code)`

## 5. User and Access Tables

### 5.1 users

Kolom minimum:

- `id`
- `organization_id`
- `name`
- `email`
- `password`
- `status`
- `email_verified_at`
- `last_login_at`

Email bersifat unik dalam organisasi. Pada model SaaS, constraint email global atau login global ditentukan saat implementasi autentikasi.

### 5.2 roles

Kolom:

- `id`
- `organization_id` nullable
- `name`
- `guard_name`
- `is_system`

Role bawaan adalah `Organization Owner`, `Organization Admin`, `IT Manager`, `IT Staff`, dan `Viewer`. Role sistem dapat dilindungi dari penghapusan.

### 5.3 permissions

Kolom:

- `id`
- `name`
- `guard_name`

Model hubungan role dan permission menggunakan tabel pivot bawaan Laravel Permission atau pembungkus yang setara.

### 5.4 model_has_roles dan model_has_permissions

Tabel pivot harus membatasi akses pada model yang dimiliki organisasi terkait.

Authorization tidak boleh hanya mengandalkan role; setiap query resource wajib memvalidasi `organization_id`.

## 6. Asset Tables

### 6.1 asset_categories

| Kolom | Tipe | Keterangan |
|---|---|---|
| `id` | uuid | Primary key |
| `organization_id` | uuid | Foreign key |
| `name` | varchar(100) | Nama kategori |
| `code` | varchar(50) | Kode kategori |
| `parent_id` | uuid nullable | Hierarki kategori |

Contoh kategori:

- Computer
- Server
- Printer
- Network
- UPS

### 6.2 assets

| Kolom | Tipe | Keterangan |
|---|---|---|
| `id` | uuid | Primary key |
| `organization_id` | uuid | Foreign key |
| `category_id` | uuid | Foreign key |
| `location_id` | uuid nullable | Lokasi saat ini |
| `asset_code` | varchar(100) | Kode aset unik |
| `name` | varchar(150) | Nama aset |
| `brand` | varchar(100) nullable | Merek |
| `model` | varchar(150) nullable | Model |
| `serial_number` | varchar(150) nullable | Nomor seri |
| `specifications` | jsonb | Spesifikasi aset |
| `usage_status` | enum/string | Status penggunaan |
| `condition_status` | enum/string | Kondisi fisik |
| `purchase_date` | date nullable | Tanggal pembelian |
| `warranty_end_date` | date nullable | Berakhir garansi |
| `notes` | text nullable | Catatan |

Unique:

- `(organization_id, asset_code)`
- `(organization_id, serial_number)` secara kondisional jika nomor seri wajib unik

Status penggunaan:

- `AVAILABLE`
- `IN_USE`
- `RESERVED`
- `UNDER_MAINTENANCE`
- `RETIRED`
- `DISPOSED`

Status kondisi:

- `GOOD`
- `MINOR_DAMAGE`
- `MAJOR_DAMAGE`
- `UNSERVICEABLE`

Status penggunaan dan kondisi tidak boleh disimpan dalam satu kolom.

### 6.3 asset_assignments

Tabel penempatan atau pengguna aset saat ini.

| Kolom | Tipe | Keterangan |
|---|---|---|
| `id` | uuid | Primary key |
| `organization_id` | uuid | Foreign key |
| `asset_id` | uuid | Foreign key |
| `assignee_id` | uuid nullable | Pengguna atau penanggung jawab |
| `location_id` | uuid nullable | Lokasi penempatan |
| `assigned_at` | timestamp | Waktu penetapan |
| `ended_at` | timestamp nullable | Waktu selesai |

### 6.4 asset_movements

Tabel riwayat perpindahan aset.

Kolom utama:

- `organization_id`
- `asset_id`
- `from_location_id`
- `to_location_id`
- `performed_by`
- `moved_at`
- `reason`
- `notes`

Setiap perpindahan harus membuat satu record atomik dan memperbarui lokasi aset saat ini.

### 6.5 maintenance_records

| Kolom | Tipe | Keterangan |
|---|---|---|
| `id` | uuid | Primary key |
| `organization_id` | uuid | Foreign key |
| `asset_id` | uuid | Foreign key |
| `type` | enum/string | PREVENTIVE, CORRECTIVE |
| `status` | enum/string | SCHEDULED, IN_PROGRESS, COMPLETED, CANCELLED |
| `scheduled_at` | timestamp nullable | Jadwal |
| `started_at` | timestamp nullable | Mulai |
| `completed_at` | timestamp nullable | Selesai |
| `description` | text | Uraian |
| `cost` | decimal nullable | Biaya |
| `performed_by` | varchar(150) nullable | Pelaksana |

### 6.6 asset_documents

Kolom utama:

- `organization_id`
- `asset_id`
- `disk`
- `path`
- `file_name`
- `mime_type`
- `file_size`
- `uploaded_by`

## 7. Service and Monitoring Tables

### 7.1 services

| Kolom | Tipe | Keterangan |
|---|---|---|
| `id` | uuid | Primary key |
| `organization_id` | uuid | Foreign key |
| `name` | varchar(150) | Nama layanan |
| `slug` | varchar(150) | Identifier |
| `category` | varchar(100) nullable | Kelompok layanan |
| `description` | text nullable | Deskripsi |
| `status` | enum/string | ACTIVE, INACTIVE |

Unique:

- `(organization_id, slug)`

### 7.2 endpoints

| Kolom | Tipe | Keterangan |
|---|---|---|
| `id` | uuid | Primary key |
| `organization_id` | uuid | Foreign key |
| `service_id` | uuid | Foreign key |
| `name` | varchar(150) | Nama endpoint |
| `protocol` | enum/string | HTTP, HTTPS, TCP |
| `host` | varchar(255) | Host atau alamat |
| `port` | integer nullable | Port |
| `path` | varchar(500) nullable | Path untuk HTTP |
| `interval_seconds` | integer | Interval pemeriksaan |
| `timeout_seconds` | integer | Timeout |
| `failure_threshold` | integer | Jumlah kegagalan sebelum insiden |
| `is_active` | boolean | Aktifasi monitoring |
| `probe_id` | uuid nullable | Probe khusus jaringan internal |

Constraint:

- `interval_seconds >= 10`
- `timeout_seconds > 0`
- `failure_threshold >= 1`
- Port harus berada dalam rentang 1–65535.

### 7.3 service_assets

Tabel pivot many-to-many.

Kolom:

- `organization_id`
- `service_id`
- `asset_id`
- `relationship_type`
- `created_at`

Relationship type dapat bernilai `HOSTS`, `DEPENDS_ON`, `NETWORK_ACCESS`, atau nilai operasional lain yang dikunci pada implementasi.

Unique:

- `(service_id, asset_id, relationship_type)`

### 7.4 monitoring_states

| Kolom | Tipe | Keterangan |
|---|---|---|
| `id` | uuid | Primary key |
| `organization_id` | uuid | Foreign key |
| `endpoint_id` | uuid | Foreign key |
| `status` | enum/string | UP, DOWN, UNKNOWN |
| `consecutive_failures` | integer | Jumlah kegagalan beruntun |
| `last_checked_at` | timestamp nullable | Pemeriksaan terakhir |
| `last_changed_at` | timestamp nullable | Perubahan status terakhir |

Unique:

- `endpoint_id`

### 7.5 monitoring_results

Kolom utama:

- `organization_id`
- `endpoint_id`
- `checked_at`
- `status` (`UP`, `DOWN`)
- `response_time_ms`
- `http_status_code`
- `error_message`
- `worker_id`

Kolom `error_message` disimpan dengan pembatasan panjang dan jangan menyimpan credential atau response body sensitif.

Rekomendasi partisi:

- Partition berdasarkan bulan pada PostgreSQL untuk data monitoring berukuran besar.
- Index pada `(endpoint_id, checked_at DESC)`.
- Index pada `(organization_id, checked_at DESC)`.

## 8. Incident and Notification Tables

### 8.1 incidents

| Kolom | Tipe | Keterangan |
|---|---|---|
| `id` | uuid | Primary key |
| `organization_id` | uuid | Foreign key |
| `service_id` | uuid nullable | Layanan terdampak |
| `endpoint_id` | uuid nullable | Endpoint sumber |
| `title` | varchar(200) | Judul insiden |
| `description` | text nullable | Deskripsi |
| `status` | enum/string | OPEN, INVESTIGATING, RESOLVED |
| `severity` | enum/string | LOW, MEDIUM, HIGH, CRITICAL |
| `started_at` | timestamp | Waktu gangguan |
| `resolved_at` | timestamp nullable | Waktu pemulihan |

Index:

- `(organization_id, status, started_at DESC)`
- `(endpoint_id, status)`

Unique partial index untuk mencegah duplicate insiden aktif:

- `(organization_id, endpoint_id)` dengan filter `resolved_at IS NULL`

### 8.2 incident_assets

Relasi many-to-many antara insiden dan aset.

Kolom:

- `organization_id`
- `incident_id`
- `asset_id`
- `impact_type`

### 8.3 incident_events

Kolom:

- `organization_id`
- `incident_id`
- `actor_id` nullable
- `event_type`
- `message`
- `occurred_at`
- `metadata` jsonb

### 8.4 notification_logs

Kolom:

- `organization_id`
- `incident_id`
- `channel`
- `recipient`
- `status`
- `attempt_count`
- `sent_at`
- `failed_at`
- `error_message`
- `payload` jsonb nullable

Payload tidak boleh berisi secret.

## 9. Audit and File Tables

### 9.1 audit_logs

Kolom:

- `organization_id`
- `user_id` nullable
- `event`
- `auditable_type`
- `auditable_id`
- `old_values` jsonb
- `new_values` jsonb
- `ip_address`
- `user_agent`
- `created_at`

Audit tidak boleh dapat dimodifikasi melalui endpoint pengguna. Audit retention dapat dipisahkan dari audit aktif.

## 10. Data Isolation

Setiap tabel tenant-scoped memiliki `organization_id`.

Seluruh query wajib menggunakan:

1. `organization_id` saat autentikasi tenant telah ditentukan.
2. Scope pada model, repository, atau query builder.
3. Validator foreign key agar relasi lintas-organisasi ditolak.

Contoh:

- Aset organisasi A tidak boleh ditambahkan ke layanan organisasi B.
- Insiden tidak boleh merujuk endpoint organisasi lain.
- Role pengguna tidak boleh berlaku lintas organisasi.

Global scope harus menjadi lapisan default, tetapi transaksi yang membutuhkannya secara khusus harus diperiksa dan diuji.

## 11. Indexing Policy

Minimum indexing:

- Semua foreign key.
- Kombinasi `(organization_id, status)`.
- Kombinasi `(organization_id, created_at DESC)`.
- Pencarian aset berdasarkan kode dan nama.
- Pencarian layanan berdasarkan slug dan nama.
- Monitoring berdasarkan endpoint dan waktu pemeriksaan.
- Insiden aktif berdasarkan tenant dan status.

Index tambahan harus didasarkan pada query produksi dan `EXPLAIN ANALYZE`, bukan hanya asumsi.

## 12. Retention and Archival

Data monitoring disarankan menggunakan retention bertahap:

| Periode | Kebijakan |
|---|---|
| 0–30 hari | Hasil detail penuh |
| 31–180 hari | Hasil detail atau aggregate harian sesuai kebutuhan |
| >180 hari | Aggregate uptime dan ringkasan insiden |

Kebijakan final harus dikonfigurasi per deployment dan dapat disesuaikan pada model self-hosted.

Data aset, insiden, audit, dan transaksi operasional tidak boleh dihapus otomatis tanpa kebijakan retention yang eksplisit.

## 13. Migration Strategy

- Setiap perubahan skema menggunakan migration.
- Perubahan kolom pada environment produksi dilakukan bertahap apabila berisiko.
- Foreign key dan constraint ditambahkan setelah verifikasi data lama.
- Index besar dibuat secara aman sesuai dukungan database.
- Migration seeder harus dapat dijalankan ulang tanpa mengganggu data organisasi.
- Seed hanya digunakan untuk role, permission, kategori bawaan, dan data development.

## 14. Consistency and Transaction

Operasi berikut harus atomik:

- Asset movement beserta pembaruan lokasi aset.
- Pembuatan atau pemulihan insiden.
- Penerimaan hasil monitoring beserta pembaruan monitoring state.
- Penggantian assignment aset.
- Pengubahan status maintenance beserta audit log.

Queue task harus melakukan retry secara aman dan tidak membuat data duplikat.

**Akhir Dokumen doc\04-database-design.md**