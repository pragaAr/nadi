# NADI
## 05. Module Specification

**Versi:** 0.1
**Status:** Draft
**Referensi:** doc\02-product-requirements.md dan doc\03-system-architecture.md

---

## 1. Tujuan Dokumen

Dokumen ini menerjemahkan kebutuhan produk menjadi spesifikasi perilaku modul NADI.

Setiap modul mencakup:

- Tanggung jawab.
- Entitas yang dikelola.
- Use case utama.
- Aturan bisnis.
- Event dan dependency.
- Kriteria penerimaan.

## 2. Pola Implementasi Modul

Modular Monolith direkomendasikan menggunakan struktur berdasarkan domain:

```text
app/
  Modules/
    Organization/
    Asset/
    Service/
    Monitoring/
    Incident/
    Notification/
    Dashboard/
    Audit/
```

Setiap modul disarankan membagi:

- `Actions` atau `Services` untuk use case.
- `Models` untuk persistence.
- `Policies` untuk authorization.
- `Events` dan `Listeners` untuk integrasi.
- `Jobs` untuk pekerjaan asynchronous.
- `Requests` untuk validasi input.

Modul tidak boleh mengakses implementasi database internal modul lain secara langsung. Integrasi lintas modul dilakukan melalui service, event, atau contract.

## 3. Organization Module

### 3.1 Tanggung Jawab

- Mengelola organisasi.
- Mengelola cabang.
- Mengelola lokasi.
- Menentukan tenant context.
- Mengelola pengaturan organisasi.

### 3.2 Use Cases

| Use Case | Aktor | Hasil |
|---|---|---|
| Membuat organisasi | System / Owner | Organisasi tersedia |
| Mengubah organisasi | Owner / Admin | Informasi diperbarui |
| Menambah cabang | Admin | Cabang tersedia |
| Menambah lokasi | Admin | Lokasi tersedia |
| Menonaktifkan cabang | Admin | Cabang tidak dapat dipakai baru |

### 3.3 Rules

- Kode cabang unik dalam organisasi.
- Kode lokasi unik dalam organisasi.
- Lokasi tidak boleh menjadi child dari lokasi lintas-organisasi.
- Penghapusan cabang atau lokasi tidak boleh meninggalkan aset aktif tanpa lokasi.

### 3.4 Acceptance Criteria

- Pengguna hanya dapat mengelola organisasi yang diizinkan.
- Data cabang dan lokasi terisolasi antar-organisasi.
- Perubahan organisasi tercatat pada audit log.

## 4. User and Access Module

### 4.1 Tanggung Jawab

- Autentikasi pengguna.
- Pengelolaan pengguna.
- Role dan permission.
- Pembatasan aksi pada resource.

### 4.2 Use Cases

- Undangan atau pendaftaran pengguna.
- Aktivasi dan penonaktifan pengguna.
- Reset password.
- Penugasan role.
- Penetapan permission custom.

### 4.3 Rules

- Organization Owner tidak dapat dihapus dari organisasi.
- Permission harus konsisten dengan role.
- Pengguna tidak aktif tidak dapat login.
- API dan UI harus menggunakan policy yang sama.

### 4.4 Acceptance Criteria

- Pengguna Viewer tidak dapat melakukan mutation.
- Pengguna organisasi A tidak dapat mengubah pengguna organisasi B.
- Semua perubahan role dan permission tercatat.

## 5. Asset Management Module

### 5.1 Tanggung Jawab

- Registrasi aset.
- Klasifikasi aset.
- Dokumentasi aset.
- Pemeliharaan.
- Penempatan dan perpindahan.
- Pencarian dan laporan aset.

### 5.2 Use Cases

| Use Case | Input Utama | Hasil |
|---|---|---|
| Membuat aset | Category, name, code, specifications | Aset tersimpan |
| Memperbarui aset | Data aset | Perubahan tersimpan dan diaudit |
| Menempatkan aset | Location, assignee | Lokasi dan assignment diperbarui |
| Memindahkan aset | From, to, reason | Movement history tercatat |
| Menambah pemeliharaan | Schedule, type, notes | Maintenance tersimpan |
| Memensiunkan aset | Reason, date | Status menjadi RETIRED |
| Mengunggah dokumen | File, metadata | Dokumen tersimpan |

### 5.3 Asset Creation Flow

```text
IT Staff
   |
   | Submit asset data
   v
Asset Screen
   |
   | CreateAsset action
   v
Asset Module
   |
   | Validasi tenant, permission, dan kode aset
   v
Database
   |
   | Insert aset dalam satu transaksi
   v
Audit Module
   |
   | Catat aktivitas pembuatan aset
   v
Asset Screen menampilkan identitas aset yang berhasil dibuat
```

### 5.4 Rules

- Asset code unik dalam organisasi.
- Aset baru memiliki usage status dan condition status yang eksplisit.
- Status penggunaan dan kondisi fisik dapat berubah tanpa saling mengubah.
- Perpindahan aset memperbarui lokasi saat ini dan membuat riwayat.
- Perubahan aset penting menghasilkan audit log.
- Aset retired tidak boleh menerima assignment aktif baru.

### 5.5 Events

- `AssetCreated`
- `AssetUpdated`
- `AssetMoved`
- `AssetAssigned`
- `AssetRetired`
- `MaintenanceRecorded`

Event dapat digunakan oleh dashboard, reporting, atau integrasi masa depan.

## 6. Service Registry Module

### 6.1 Tanggung Jawab

- Mendaftarkan layanan digital.
- Mengelola endpoint.
- Mengelola relasi layanan dan aset.
- Menyediakan informasi dependensi.

### 6.2 Use Cases

- Membuat layanan.
- Menambah endpoint HTTP, HTTPS, atau TCP.
- Mengaktifkan dan menonaktifkan monitoring.
- Menghubungkan layanan dengan aset.
- Menghapus relasi tidak aktif.
- Melihat daftar layanan beserta status.

### 6.3 Rules

- Nama atau slug layanan unik dalam organisasi.
- Minimal satu endpoint tidak wajib pada saat registrasi, tetapi endpoint dapat ditambahkan kemudian.
- Relasi layanan-aset bersifat many-to-many.
- Endpoint harus memiliki protocol, host, interval, timeout, dan failure threshold.
- Endpoint privat memerlukan probe pada Phase 2.

### 6.4 Events

- `ServiceCreated`
- `EndpointCreated`
- `EndpointUpdated`
- `EndpointEnabled`
- `EndpointDisabled`

## 7. Monitoring Module

### 7.1 Tanggung Jawab

- Mengelola konfigurasi pemeriksaan.
- Menjadwalkan atau menugaskan pemeriksaan.
- Menerima hasil monitoring.
- Memperbarui monitoring state.
- Menyediakan histori endpoint.

### 7.2 Monitoring State Machine

```text
UNKNOWN
  | Pemeriksaan berhasil
  v
UP <----------------------+
  | Failure threshold       | Recovery confirmed
  v                         |
DOWN -----------------------+
  | Repeated failure         | UP repeated success
  +--> tetap DOWN

UNKNOWN
  | Failure threshold
  v
DOWN
```

### 7.3 Worker Flow

1. Worker mengambil konfigurasi endpoint aktif.
2. Worker menjalankan HTTP/HTTPS atau TCP check.
3. Worker menerapkan timeout dan retry sesuai konfigurasi.
4. Worker menyimpan hasil pemeriksaan.
5. Worker memperbarui monitoring state.
6. Worker mengevaluasi failure threshold.
7. Monitoring Module menghasilkan event insiden atau pemulihan.

### 7.4 Rules

- Satu kali kegagalan tidak boleh langsung menjadi insiden jika threshold lebih besar dari satu.
- Hasil pemeriksaan harus dicatat meskipun pembuatan insiden gagal.
- Duplicate result untuk job yang sama harus diabaikan secara aman.
- Response body sensitif tidak perlu disimpan.
- Timestamp hasil menggunakan waktu UTC.

### 7.5 Events

- `EndpointFailureDetected`
- `EndpointRecovered`
- `MonitoringResultRecorded`

## 8. Incident Module

### 8.1 Tanggung Jawab

- Membuat insiden otomatis dan manual.
- Mengelola status dan prioritas.
- Menyimpan kronologi.
- Menghubungkan insiden dengan layanan dan aset.
- Menutup insiden setelah pemulihan.

### 8.2 Incident Workflow

```text
Failure threshold reached
        |
        v
Insiden aktif tersedia?
  | Tidak                     | Ya
  v                            v
Create OPEN incident      Update existing incident
        |                            |
        +-------------+--------------+
                      |
                      v
              Recovery detected
                      |
                      v
                Set RESOLVED
                      |
                      v
              Notify recovery
```

### 8.3 Status Rules

| Status | Arti |
|---|---|
| OPEN | Gangguan tercatat |
| INVESTIGATING | Tim sedang menindaklanjuti |
| RESOLVED | Pemulihan telah dikonfirmasi |

Aturan:

- Insiden aktif tidak boleh memiliki duplikat untuk endpoint yang sama.
- Resolusi insiden menyimpan `resolved_at`.
- Insiden resolved tidak dapat diubah ke status investigasi tanpa proses yang ditentukan.
- Perubahan status penting menghasilkan incident event.

## 9. Notification Module

### 9.1 Tanggung Jawab

- Menerima event insiden dan pemulihan.
- Menentukan penerima.
- Mengirimkan notifikasi.
- Menyimpan hasil pengiriman.
- Melakukan retry.

### 9.2 MVP Channel

Kanal awal: Telegram.

Konfigurasi minimum:

- Telegram bot token.
- Chat identifier penerima.
- Template pesan pembukaan insiden.
- Template pesan pemulihan.

### 9.3 Rules

- Pengiriman dilakukan melalui queue.
- Notifikasi gagal tidak mengubah status insiden.
- Retry memiliki batas maksimum.
- Hasil pengiriman dicatat pada notification log.
- Secret tidak ditampilkan pada UI atau log.

## 10. Dashboard and Reporting Module

### 10.1 Dashboard Cards

- Total aset.
- Aset berdasarkan lokasi.
- Aset berdasarkan status dan kondisi.
- Jumlah layanan aktif.
- Endpoint UP/DOWN.
- Insiden aktif.
- Aktivitas pemeliharaan mendatang.

### 10.2 Reporting Phase 2

- Maintenance report.
- Asset movement report.
- Incident history.
- Service uptime.
- Export CSV/PDF.

### 10.3 Rules

- Dashboard hanya menampilkan data tenant aktif.
- Query dashboard menggunakan agregasi atau cache.
- Perubahan data monitoring tidak boleh menghambat halaman operasional.
- Nilai cache memiliki invalidation atau TTL yang jelas.

## 11. Audit Module

### 11.1 Tanggung Jawab

- Menyimpan perubahan penting.
- Menyediakan histori aktivitas.
- Mendukung investigasi insiden dan perubahan konfigurasi.

### 11.2 Minimum Audit Events

- Login dan logout.
- Perubahan data aset.
- Perubahan assignment dan movement.
- Perubahan pengguna dan role.
- Perubahan konfigurasi endpoint.
- Pembuatan, perubahan, dan penyelesaian insiden.

### 11.3 Rules

- Audit log harus menyertakan actor dan tenant.
- Audit log tidak boleh dapat dimodifikasi melalui UI.
- Nilai lama dan baru hanya menyimpan field yang relevan.
- Secret dan password tidak boleh ditulis ke audit log.

## 12. API Contract Direction

Pada tahap awal, UI dan backend dapat menggunakan server-driven Livewire. API tetap diperlukan untuk integrasi dan monitoring engine.

Konvensi:

- REST endpoint menggunakan path `/api/v1/...`.
- Sanctum digunakan untuk autentikasi pengguna API.
- Token khusus digunakan untuk service atau probe.
- Response menggunakan format JSON konsisten.
- Error memiliki kode, pesan aman, dan correlation identifier.

### Contoh Endpoint

| Method | Endpoint | Fungsi |
|---|---|---|
| GET | `/api/v1/assets` | Daftar aset |
| POST | `/api/v1/assets` | Membuat aset |
| GET | `/api/v1/services/{id}/endpoints` | Daftar endpoint |
| POST | `/api/v1/monitoring/results` | Menerima hasil monitoring |
| GET | `/api/v1/incidents` | Daftar insiden |

Endpoint mutasi hasil monitoring harus memiliki idempotency key atau identitas result untuk mencegah duplikasi.

## 13. Error Handling

- Validation error: HTTP 422.
- Unauthorized: HTTP 403 atau 401 sesuai konteks.
- Resource tidak ditemukan lintas tenant: jangan membocorkan keberadaan resource.
- Conflict: HTTP 409 untuk operasi konflik atau duplikasi.
- Internal failure: HTTP 500 tanpa detail stack trace ke klien.
- Background job failure dicatat dan dijadikan retryable atau failed sesuai konfigurasi.

**Akhir Dokumen doc\05-module-specification.md**