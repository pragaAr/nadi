# NADI
## 07. Security and Deployment

**Versi:** 0.1
**Status:** Draft
**Referensi:** doc\02-product-requirements.md dan doc\03-system-architecture.md

---

## 1. Tujuan Dokumen

Dokumen ini menjabarkan baseline keamanan, deployment, backup, dan operasi NADI untuk model SaaS maupun Self-Hosted.

## 2. Security Principles

- Secure by default.
- Least privilege.
- Defense in depth.
- Tenant isolation pada setiap lapisan.
- Secret tidak disimpan dalam source control.
- Keamanan monitoring tidak boleh memungkinkan remote execution.

## 3. Authentication

### 3.1 Web Authentication

- Gunakan Laravel Authentication.
- Password di-hash dengan mekanisme bawaan Laravel yang diperbarui.
- Gunakan CSRF protection.
- Session menggunakan secure cookie pada HTTPS.
- Tambahkan session timeout dan logout saat credential berubah.

### 3.2 API Authentication

- Gunakan Laravel Sanctum untuk API pengguna.
- Token diperlakukan sebagai credential rahasia.
- Token dapat memiliki scope atau ability.
- Token dicabut saat pengguna dinonaktifkan.
- Endpoint sensitif memiliki rate limiting.

### 3.3 Monitoring Credentials

- Worker menggunakan service credential atau signed token.
- Probe menggunakan token unik dan dapat diputar.
- Token probe harus dapat dicabut.
- Public endpoints tidak boleh menerima hasil monitoring tanpa autentikasi.

## 4. Authorization

### 4.1 Role-Based Access Control

Role bawaan:

- Organization Owner.
- Organization Admin.
- IT Manager.
- IT Staff.
- Viewer.

### 4.2 Policy Enforcement

Setiap mutation harus melalui:

1. Authentication.
2. Tenant resolution.
3. Permission atau policy check.
4. Validation.
5. Audit logging.

UI hiding bukan authorization. Semua endpoint, action, dan job harus memvalidasi access.

### 4.3 Tenant Boundary

Tenant isolation diwajibkan pada:

- Query database.
- Service dan action.
- File storage.
- Queue payload.
- Dashboard dan report.
- Export.
- API response.
- Audit log.

Foreign key lintas tenant harus ditolak.

## 5. Data Security

### 5.1 Data in Transit

- HTTPS wajib untuk seluruh komunikasi publik.
- TLS versi lama tidak boleh digunakan.
- Internal service communication harus mengenkripsi data.
- Probe harus menggunakan outbound HTTPS.

### 5.2 Data at Rest

- Password menggunakan password hash.
- Secret disimpan pada environment atau secret manager.
- File storage dapat mengenkripsi data pada penyimpanan atau infrastruktur.
- Backup terenkripsi.

### 5.3 Sensitive Information

Tidak disimpan pada log atau audit:

- Password.
- API keys.
- Bot token.
- Session token.
- Secret full payload.
- Response body yang berisi credential.

## 6. Input and Output Security

- Validasi seluruh input.
- Gunakan parameterized query dan ORM.
- Sanitasi output sebagai perlindungan XSS.
- Batasi file type dan ukuran upload.
- Scan atau isolate uploaded files sesuai kebutuhan.
- Jangan menyertakan stack trace pada response produksi.
- Gunakan generic 404 untuk resource lintas tenant.

## 7. Monitoring Security

Monitoring Engine tidak boleh menyediakan:

- Remote shell.
- Arbitrary command execution.
- Akses credential OS melalui endpoint publik.
- Transfer file atau remote administration.

Untuk endpoint internal:

- Probe menghubungi NADI secara outbound.
- Probe tidak menerima perintah shell bebas.
- Probe hanya menerima konfigurasi check yang terotentikasi.
- Konfigurasi dan hasil komunikasi menggunakan HTTPS.

## 8. Audit and Security Logging

Sistem mencatat:

- Login dan logout.
- Perubahan pengguna dan role.
- Perubahan aset penting.
- Perubahan konfigurasi monitoring.
- Pembuatan dan penyelesaian insiden.
- Aktivitas administrasi organisasi.

Security log mencakup:

- IP address yang relevan.
- Timestamp UTC.
- Actor.
- Event.
- Correlation identifier.
- Hasil keberhasilan atau kegagalan.

Log aplikasi tidak boleh berisi secret.

## 9. Vulnerability and Dependency Management

- Jalankan dependency update secara berkala.
- Gunakan lock file untuk dependency.
- Jalankan security scanning pada CI.
- Terapkan patching untuk OS dan container.
- Gunakan image base yang dipelihara.
- Tidak menjalankan aplikasi sebagai root apabila dapat dihindari.

## 10. SaaS Deployment

### 10.1 Runtime Components

Komponen minimum:

- Web application container.
- Queue worker.
- Scheduler.
- PostgreSQL.
- Redis.
- Object storage.
- Monitoring engine.
- Reverse proxy.
- Mail atau notification provider.

### 10.2 Isolation

- Shared application dengan tenant isolation melalui `organization_id`.
- Redis key dan queue payload harus mencakup tenant atau worker aman dari leakage.
- Object storage menggunakan prefix tenant atau signed URL terbatas.
- Tenant suspensi harus menghentikan akses dan monitoring jika kebijakan mensyaratkan.

### 10.3 Operations

- Container image immutable.
- Secret dari secret manager.
- Database migration melalui deployment pipeline.
- Queue worker dan scheduler dipantau.
- Background job failure memiliki alert.

## 11. Self-Hosted Deployment

### 11.1 Packaging

Pilihan deployment:

- Docker Compose untuk instalasi tunggal.
- Kubernetes pada pelanggan yang memiliki platform tersebut.
- Release bundle dengan dependency yang didokumentasikan.

### 11.2 Customer Responsibilities

Pelanggan bertanggung jawab atas:

- HTTPS dan certificate.
- Backup database.
- Backup file storage.
- OS dan dependency patching.
- Network access ke endpoint internal.
- Penyimpanan dan rotasi secret.

### 11.3 Updates

- Migration aman dari versi lama.
- Backup wajib sebelum upgrade.
- Deployment dapat dilakukan tanpa kehilangan data.
- Rollback plan mencakup database compatibility.
- Release notes mencantumkan perubahan migration dan breaking change.

## 12. Baseline Docker Architecture

```text
Internet
    |
    v
Nginx
    |
    v
Laravel Application
    |       |       |
    v       v       v
PostgreSQL Redis  Object Storage
    ^       |
    |       v
Monitoring Engine <----> Queue Worker
    |
    v
Laravel Scheduler ---> Redis Queue
```

Komponen dapat digabung pada MVP dan dipisahkan saat kapasitas atau reliability membutuhkan.

## 13. Environment

Environment minimum:

- `local`
- `staging`
- `production`
- `test`

Environment production tidak boleh menggunakan:

- Debug mode aktif.
- Database development.
- Test credential.
- Local file storage untuk data penting bila object storage tersedia.

## 14. CI/CD

Pipeline minimum:

1. Install dependencies.
2. Run code formatting and lint.
3. Run unit dan feature test.
4. Run static analysis.
5. Build frontend.
6. Build container image.
7. Push image ke registry.
8. Jalankan migration dengan approval.
9. Deploy application dan worker.
10. Jalankan smoke test.

Migration yang tidak backward compatible memerlukan deployment bertahap.

## 15. Backup and Recovery

### 15.1 Database Backup

- Backup database terjadwal.
- Backup dienkripsi.
- Backup diuji secara berkala.
- Retention backup disesuaikan dengan kebutuhan.

### 15.2 File Storage Backup

- Backup dokumen aset.
- Backup lampiran maintenance.
- Versioning object storage pada model SaaS.

### 15.3 Recovery Targets

Nilai awal harus ditetapkan sebelum production. Contoh parameter:

- RPO: maksimal kehilangan data 24 jam pada instalasi awal.
- RTO: durasi pemulihan harus disetujui berdasarkan model deployment.

Nilai tersebut bersifat target awal dan dapat dikunci setelah pilot.

### 15.4 Recovery Procedure

1. Putuskan trafik.
2. Validasi scope kegagalan.
3. Pulihkan database dan file storage.
4. Jalankan integrity check.
5. Jalankan migration jika diperlukan.
6. Uji tenant isolation dan login.
7. Kembalikan trafik secara bertahap.

## 16. Monitoring NADI Itself

Observability untuk platform mencakup:

- HTTP latency.
- Queue latency dan failure.
- Database connection dan query latency.
- Storage availability.
- Monitoring worker throughput.
- Notification delivery failure.
- Container health.

Baseline dapat menggunakan Laravel Log, Prometheus, Grafana, dan Loki sesuai kebutuhan.

## 17. Incident Response

Prosedur minimum:

1. Tetapkan severity.
2. Identifikasi tenant dan scope dampak.
3. Lindungi credential dan isolate komponen bermasalah.
4. Terapkan mitigasi.
5. Catat timeline.
6. Pulihkan layanan.
7. Jalankan post-incident review.
8. Buat corrective action.

## 18. Deployment Checklist

Sebelum release:

- [ ] Semua environment secret telah dikonfigurasi.
- [ ] Migration telah diuji terhadap data staging.
- [ ] Backup tersedia.
- [ ] Queue worker dan scheduler aktif.
- [ ] HTTPS aktif.
- [ ] Tenant isolation test lulus.
- [ ] Rate limit aktif.
- [ ] File upload validation aktif.
- [ ] Log tidak memuat secret.
- [ ] Smoke test dashboard, aset, layanan, monitoring, dan insiden lulus.
- [ ] Rollback dan recovery procedure tersedia.

**Akhir Dokumen doc\07-security-and-deployment.md**