# NADI
## 06. UI/UX Guidelines

**Versi:** 0.1
**Status:** Draft
**Referensi:** doc\01-product-overview.md dan doc\02-product-requirements.md

---

## 1. Tujuan Dokumen

Dokumen ini menentukan prinsip antarmuka dan pengalaman pengguna NADI agar konsisten, mudah dipelajari, dan mendukung operasi infrastruktur harian.

Target utama:

- Cepat menemukan aset, layanan, endpoint, atau insiden.
- Membaca status secara jelas.
- Mengurangi kesalahan pada proses operasional.
- Menyediakan konteks dan riwayat pada satu halaman.

## 2. Technology Direction

Baseline frontend:

- Laravel Livewire.
- Alpine.js untuk interaksi ringan.
- Tailwind CSS untuk styling.
- Component library internal atau package UI yang konsisten.

Direkomendasikan menggunakan server-driven UI untuk MVP agar pengembangan lebih cepat dan otorisasi dapat dipusatkan di backend.

## 3. Design Principles

### 3.1 Clarity

Gunakan label yang jelas dan hindari istilah teknis tanpa konteks.

Contoh:

- Gunakan `Status Penggunaan` dan `Kondisi Fisik` sebagai dua field terpisah.
- Gunakan `Gangguan` atau `Up / Down` dengan penjelasan tambahan.

### 3.2 Consistency

Seluruh halaman menggunakan:

- Layout navigasi yang sama.
- Component tombol, table, form, dialog, dan badge yang sama.
- Urutan aksi yang konsisten.
- Terminologi yang konsisten.

### 3.3 Progressive Disclosure

Tampilkan informasi utama terlebih dahulu.

Detail teknis, spesifikasi, riwayat, dan dokumentasi ditempatkan pada tab atau panel terpisah.

### 3.4 Feedback

Setiap aksi penting harus memberi feedback:

- Success notification.
- Inline validation.
- Loading state.
- Confirmation untuk aksi destruktif.

### 3.5 Data Density

Mode desktop dapat menampilkan tabel dengan informasi lebih banyak.

Mode mobile mempertahankan pembacaan data melalui:

- Card list.
- Field yang ringkas.
- Navigasi bertahap.
- Tabel yang dapat digulung atau diubah menjadi card.

## 4. Information Architecture

Navigasi utama direkomendasikan:

```text
Dashboard
Organization
  Branches
  Locations
Assets
  Asset List
  Categories
  Movements
  Maintenance
Services
  Service List
  Endpoints
  Monitoring
Incidents
Notifications
Reports
Users & Roles
Audit Log
Settings
```

Navigasi harus disembunyikan atau dinonaktifkan berdasarkan permission.

## 5. Color and Status

Status menggunakan warna dan teks. Warna tidak boleh menjadi satu-satunya indikator.

| Status | Warna | Label |
|---|---|---|
| Success / UP | Green | Normal |
| Warning | Yellow / Amber | Perlu perhatian |
| Failure / DOWN | Red | Gangguan |
| Neutral / Unknown | Gray | Belum diketahui |
| Information | Blue | Informasi |
| Retired / Disabled | Gray | Tidak aktif |

Gunakan kombinasi badge, ikon, dan teks untuk aksesibilitas.

## 6. Dashboard

Dashboard harus menampilkan ringkasan yang dapat langsung dipahami.

Komponen:

- Summary cards.
- Asset distribution chart.
- Service status overview.
- Endpoint problem list.
- Active incident list.
- Maintenance activity.
- Quick actions berdasarkan permission.

Dashboard tidak boleh menampilkan empty state sebagai error.

Contoh empty state:

- `Belum ada aset terdaftar`.
- `Belum ada endpoint yang dipantau`.
- `Tidak ada insiden aktif`.

## 7. Asset Screens

### 7.1 Asset List

Kolom rekomendasi:

- Asset code.
- Name.
- Category.
- Location.
- Usage status.
- Condition status.
- Assignee.
- Actions.

Fitur:

- Search.
- Filter berdasarkan category, location, status penggunaan, kondisi, dan assignee.
- Export pada Phase 2.
- Bulk action hanya untuk aksi yang aman.

### 7.2 Asset Detail

Gunakan tab:

- Overview.
- Assignment.
- Movement history.
- Maintenance.
- Documents.
- Related services.
- Audit activity.

### 7.3 Asset Form

Form direkomendasikan dibagi menjadi kelompok:

- Identitas aset.
- Kategori dan spesifikasi.
- Lokasi dan penggunaan.
- Kondisi dan garansi.
- Catatan.

Field yang wajib harus ditandai jelas.

### 7.4 Asset Movement

Form perpindahan harus menampilkan:

- Lokasi asal.
- Lokasi tujuan.
- Assignee sebelum atau sesudah jika relevan.
- Tanggal perpindahan.
- Alasan.
- Catatan.

Konfirmasi harus menampilkan ringkasan sebelum perubahan disimpan.

## 8. Service and Monitoring Screens

### 8.1 Service List

Informasi utama:

- Nama layanan.
- Kategori.
- Jumlah endpoint.
- Status agregat.
- Jumlah aset pendukung.
- Insiden aktif.

### 8.2 Endpoint Detail

Informasi utama:

- Protocol dan host.
- Interval dan timeout.
- Last check.
- Monitoring state.
- Response time.
- Failure threshold.
- Riwayat pemeriksaan.

### 8.3 Monitoring History

Riwayat dapat ditampilkan sebagai:

- Timeline.
- Status chart.
- Table dengan pagination.
- Filter berdasarkan rentang waktu.

Visualisasi tidak boleh menghapus akses ke hasil pemeriksaan mentah.

## 9. Incident Screens

### 9.1 Incident List

Kolom:

- Incident title.
- Service.
- Endpoint.
- Severity.
- Status.
- Started at.
- Resolved at.

Filter:

- Status.
- Severity.
- Service.
- Rentang waktu.

### 9.2 Incident Detail

Tab:

- Overview.
- Timeline.
- Related assets.
- Notifications.
- Audit or notes.

Status update harus memiliki aksi yang jelas dan komentar opsional.

## 10. Forms and Validation

Aturan:

- Validasi ditampilkan dekat field.
- Nilai tidak boleh hilang setelah validation error.
- Tidak boleh menggunakan browser alert sebagai satu-satunya notifikasi.
- Konfirmasi digunakan untuk delete, retire, dan perubahan status kritikal.
- File upload menampilkan jenis dan ukuran maksimum.
- Aksi membuat data harus memiliki state loading.

Pesan error harus membantu pengguna:

- Baik: `Kode aset ASA-2026-001 sudah digunakan.`
- Buruk: `The unique constraint failed.`

## 11. Tables

Tabel harus mendukung:

- Pagination.
- Sorting.
- Search.
- Filter.
- Empty state.
- Loading state.
- Responsive behavior.

Perbandingan data utama dapat ditambahkan sebagai quick view tanpa memaksa pengguna membuka detail.

## 12. Feedback and Notification

Terdapat dua jenis feedback:

1. In-app feedback untuk aksi pengguna.
2. Operational notification untuk gangguan dan pemulihan.

In-app feedback:

- Toast untuk hasil singkat.
- Banner untuk konflik atau informasi penting.
- Inline validation untuk form.

Operational notification:

- Menyertakan layanan atau endpoint terdampak.
- Menyertakan waktu gangguan.
- Menyertakan tautan ke detail insiden.
- Menyertakan status pemulihan.

## 13. Accessibility

Minimum requirement:

- Semua kontrol dapat digunakan melalui keyboard.
- Form memiliki label yang benar.
- Focus state terlihat.
- Warna tidak menjadi satu-satunya pembeda status.
- Ikon mempunyai accessible name atau aria-label.
- Dialog memiliki focus management.
- Kontras teks mengikuti standar yang layak.
- Pesan error dapat dibaca oleh screen reader.

## 14. Responsive Behavior

### Desktop

- Sidebar navigation.
- Data table penuh.
- Detail panel atau tab.

### Tablet

- Collapsible sidebar.
- Card atau tabel ringkas.
- Filter yang dapat dibuka sebagai panel.

### Mobile

- Bottom navigation atau menu utama.
- List card.
- Form satu kolom.
- Tombol aksi utama mudah dijangkau.
- Detail riwayat dipisahkan atau dipaginate.

## 15. Component Set Minimum

Komponen UI minimum:

- Button.
- Text input.
- Select.
- Date and datetime picker.
- Search.
- Filter panel.
- Badge.
- Alert.
- Toast.
- Modal.
- Data table.
- Pagination.
- Empty state.
- Loading state.
- File upload.
- QR preview.
- Status indicator.
- Breadcrumb.

## 16. UX Acceptance Criteria

MVP dinyatakan layak secara UX jika:

- Pengguna dapat melakukan alur create asset, move asset, register service, add endpoint, dan resolve incident tanpa instruksi teknis tambahan.
- Pengguna dapat membedakan status penggunaan dan kondisi aset.
- Pengguna dapat melihat status UP/DOWN dan insiden aktif dengan jelas.
- Pengguna dapat membatalkan aksi destruktif sebelum eksekusi.
- Halaman dapat digunakan pada resolusi desktop dan mobile dasar.
- Notifikasi dan error tidak mengungkapkan data lintas-organisasi.

**Akhir Dokumen doc\06-ui-ux-guidelines.md**