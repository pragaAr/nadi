# NADI
## 08. Development Roadmap

**Versi:** 0.1
**Status:** Draft
**Referensi:** doc\01-product-overview.md sampai doc\07-security-and-deployment.md

---

## 1. Tujuan Dokumen

Dokumen ini menentukan urutan pengembangan NADI agar fitur MVP dapat diperoleh secara bertahap dengan hasil yang dapat diuji.

Roadmap berfokus pada:

- Fondasi teknis.
- Fitur inti.
- Validasi operasional.
- Penguatan Phase 2 dan Phase 3.
- Kesiapan SaaS dan Self-Hosted.

## 2. Prinsip Prioritas

Urutan pengembangan mengikuti prinsip:

1. Fondasi keamanan dan tenant isolation terlebih dahulu.
2. Alur aset dan layanan menjadi dasar integrasi.
3. Monitoring dan insiden dikembangkan setelah data target tersedia.
4. Dashboard menggunakan data yang telah stabil.
5. Fitur lanjutan tidak mengganggu stabilitas MVP.

## 3. Delivery Phases

```text
Phase 0: Foundation
      |
      v
Phase 1: MVP Core
      |
      v
Phase 2: Operations
      |
      v
Phase 3: Scale
```

## 4. Phase 0 — Foundation

### Tujuan

Menyiapkan proyek dan fondasi teknis yang dapat mendukung seluruh modul.

### Scope

- Setup Laravel.
- Setup database PostgreSQL.
- Setup Redis dan queue.
- Setup frontend Livewire, Alpine.js, dan Tailwind CSS.
- Struktur modul modular monolith.
- Authentication.
- Tenant context.
- Role dan permission dasar.
- Audit foundation.
- Logging dan environment configuration.
- Docker Compose untuk development.

### Deliverables

- Aplikasi dapat dijalankan melalui container.
- Pengguna dapat login.
- Organization context terbentuk.
- Permission dasar dapat diuji.
- Migration dan seed awal tersedia.
- Test pipeline dapat berjalan.

### Exit Criteria

- Pengguna organisasi A tidak dapat mengakses data organisasi B.
- Migration dapat dijalankan bersih pada database baru.
- CI menjalankan unit dan feature test.
- Environment, secret, dan log menggunakan konfigurasi yang aman.

## 5. Phase 1 — MVP Core

## 5.1 Milestone 1 — Organization and Asset

### Scope

- Organization management.
- Branch dan location.
- Asset categories.
- Asset registration.
- Asset detail.
- Asset assignment.
- Asset movement.
- Asset documents.
- QR identification.
- Basic audit.

### Acceptance

- Skenario pengelolaan aset pada PRD dapat dijalankan.
- Asset code unik dalam organisasi.
- Riwayat perpindahan dapat ditelusuri.
- Status penggunaan dan kondisi fisik terpisah.

## 5.2 Milestone 2 — Service Registry

### Scope

- Service registration.
- Endpoint HTTP, HTTPS, dan TCP.
- Service asset relation.
- Service detail.
- Endpoint configuration.

### Acceptance

- Satu layanan dapat terhubung dengan beberapa aset.
- Satu aset dapat mendukung beberapa layanan.
- Endpoint dapat ditampilkan pada detail layanan.

## 5.3 Milestone 3 — Monitoring MVP

### Scope

- Monitoring worker melalui Laravel Scheduler dan Queue atau Go pilot.
- Result storage.
- Monitoring state.
- Interval dan timeout.
- Failure threshold.
- Recovery detection.

### Acceptance

- HTTP dan HTTPS dapat dipantau.
- TCP dapat dipantau.
- Hasil pemeriksaan disimpan.
- Worker tidak mengganggu operasi aplikasi.

Pilihan Go sebagai service terpisah hanya dilakukan jika evaluasi pada pilot menunjukkan Laravel Scheduler atau Queue tidak memadai.

## 5.4 Milestone 4 — Incident and Notification

### Scope

- Incident otomatis.
- Incident manual.
- Incident status.
- Priority dan severity.
- Incident timeline.
- Telegram notification.
- Notification delivery log.
- Recovery notification.

### Acceptance

- Gangguan menghasilkan satu insiden aktif per endpoint.
- Pemulihan memperbarui status dan mencatat waktu selesai.
- Telegram dapat menerima insiden dan recovery.
- Pengiriman gagal dapat di-retry.

## 5.5 Milestone 5 — Dashboard

### Scope

- Total aset.
- Aset berdasarkan lokasi.
- Status dan kondisi aset.
- Endpoint status.
- Active incidents.
- Incident summary.

### Acceptance

- Dashboard menampilkan data tenant aktif.
- Empty state tersedia.
- Status dapat dibaca tanpa warna sebagai satu-satunya indikator.

## 5.6 MVP Exit Criteria

MVP dianggap selesai apabila seluruh skenario PRD A sampai F lulus:

- Pengelolaan aset.
- Registrasi layanan.
- Monitoring endpoint.
- Pengelolaan insiden.
- Isolasi organisasi.
- Dashboard.

Tambahan:

- Backup database tersedia.
- Security deployment checklist terpenuhi.
- Test penting memiliki automation.
- Dokumentasi operasi tersedia.

## 6. Phase 2 — Operational Enhancement

### 6.1 Scope

- Maintenance history yang lengkap.
- Warranty management.
- Stock opname.
- Notification recipient configuration.
- Slack atau kanal lain.
- Monitoring probe untuk jaringan internal.
- SSL certificate monitoring.
- DNS monitoring.
- Advanced monitoring rules.
- Service dependency.
- Operational documentation.
- Incident history analysis.
- Maintenance report.
- Uptime report.
- Export laporan.

### 6.2 Probe Milestone

1. Registrasi probe.
2. Aktivasi dan rotasi credential.
3. Pembacaan konfigurasi endpoint dari cloud.
4. Pemeriksaan endpoint internal.
5. Pengiriman hasil melalui HTTPS.
6. Status probe dan token expiration.

### 6.3 Phase 2 Exit Criteria

- Probe dapat dipasang dan dicabut.
- Hasil probe dapat ditelusuri ke endpoint dan organisasi.
- Maintenance dan laporan dapat dipakai secara operasional.
- Notifikasi dapat dikonfigurasi per penerima.
- Retensi monitoring diuji.

## 7. Phase 3 — Scale and Advanced Product

### 7.1 Scope

- Asset depreciation.
- Procurement workflow.
- MSP customer isolation.
- Advanced role scope.
- SLA tracking.
- Advanced retention.
- API publik yang stabil.
- Integrasi eksternal.
- Multi-region deployment.
- High-volume monitoring partitioning.
- Mobile atau native application apabila kebutuhan terbukti.

### 7.2 Scale Criteria

Peningkatan kompleksitas dilakukan setelah baseline menunjukkan kebutuhan:

- Volume monitoring tinggi.
- Jumlah tenant besar.
- Worker queue menjadi bottleneck.
- Deployment membutuhkan horizontal scaling.
- Retensi atau partitioning menjadi kebutuhan produksi.

## 8. Workstreams

Roadmap dibagi menjadi workstream yang dapat berjalan paralel setelah fondasi tersedia:

| Workstream | Fokus |
|---|---|
| Platform | Tenancy, auth, audit, deployment |
| Asset | CRUD, movement, maintenance, document |
| Service | Registry, relationship, endpoint |
| Monitoring | Worker, state, result, probe |
| Incident | Workflow, notification, history |
| Experience | Dashboard, UI, accessibility |
| Reliability | Backup, queue, observability |

## 9. Testing Strategy

### 9.1 Foundation

- Unit test untuk action dan policy.
- Feature test untuk authorization dan tenant isolation.
- Database test untuk constraint dan relasi.

### 9.2 Core Modules

- Asset movement transaction test.
- Service-aset relation test.
- Monitoring threshold test.
- Incident duplicate prevention test.
- Notification retry test.

### 9.3 End-to-End

- Login dan dashboard.
- Create, move, and retire asset.
- Create service and endpoint.
- Monitoring failure and recovery.
- Telegram notification.
- Tenant isolation.

### 9.4 Release Test

- Migration staging.
- Backup dan restore.
- Smoke test production.
- Queue worker failure recovery.
- Monitoring worker failure recovery.

## 10. Suggested Sprint Grouping

| Sprint Group | Output |
|---|---|
| 1 | Project foundation dan Docker |
| 2 | Organization, authentication, RBAC |
| 3 | Asset CRUD, category, location |
| 4 | Movement, assignment, document |
| 5 | Service registry dan asset relation |
| 6 | Monitoring MVP dan result storage |
| 7 | Incident dan Telegram |
| 8 | Dashboard dan MVP hardening |
| 9 | Maintenance dan Phase 2 pilot |
| 10+ | Probe, reporting, dan scale |

Durasi sprint bergantung pada ukuran tim dan tidak dianggap tetap.

## 11. Open Decisions

Keputusan yang perlu dikunci sebelum atau selama implementasi:

1. Monitoring worker MVP menggunakan Laravel Queue atau Go.
2. Database PostgreSQL wajib atau mendukung MySQL/MariaDB.
3. Model tenant SaaS menggunakan shared database atau isolated database.
4. Model distribusi update Self-Hosted.
5. Mekanisme activation probe.
6. Batas retention monitoring.
7. Kebutuhan real-time UI untuk dashboard.
8. Channel notification tambahan setelah MVP.
9. Definisi MSP customer isolation.
10. Target RPO dan RTO produksi.

## 12. Definition of Done

Suatu fitur dinyatakan selesai apabila:

- Kebutuhan dan acceptance criteria terpenuhi.
- Authorization dan tenant isolation diuji.
- Migration dapat dijalankan dan rollback strategy tersedia.
- Unit atau feature test ditambahkan.
- UI dan empty state telah diperiksa.
- Audit activity tercatat bila relevan.
- Log dan error handling aman.
- Dokumentasi teknis diperbarui.
- Tidak ada secret atau data sensitif yang tercatat.

**Akhir Dokumen doc\08-development-roadmap.md**