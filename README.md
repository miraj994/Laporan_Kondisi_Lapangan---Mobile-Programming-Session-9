# Laporan Kondisi Lapangan

Aplikasi mobile sederhana untuk mencatat kondisi di lapangan, dibuat dengan **React Native (Expo)** dan **TypeScript**. Data disimpan secara lokal di perangkat menggunakan **SQLite**, sehingga aplikasi tetap bisa dipakai tanpa koneksi internet.

## Fitur

- **Tambah laporan**: isi lokasi/titik pantau, status kondisi, dan catatan.
- **Lihat daftar laporan**: laporan terbaru tampil paling atas, lengkap dengan tanggal dan jam.
- **Edit laporan**: ubah data laporan yang sudah tersimpan.
- **Hapus laporan**: dengan dialog konfirmasi sebelum data dihapus.
- **Status kondisi berwarna**: `Aman` (hijau), `Perlu Perbaikan` (oranye), dan `Bahaya` (merah).
- **Penyimpanan offline**: data tetap ada setelah aplikasi ditutup.

## Teknologi

| Teknologi | Kegunaan |
| --- | --- |
| Expo (~58) | Framework dan tooling React Native |
| React Native 0.88 | Antarmuka mobile |
| TypeScript | Penulisan kode dengan tipe data |
| expo-sqlite | Database lokal di perangkat |

## Struktur Project

```
.
├── App.tsx          # Layar utama: form input dan daftar laporan
├── database.ts      # Koneksi SQLite dan fungsi CRUD
├── index.ts         # Entry point aplikasi
├── app.json         # Konfigurasi Expo
├── package.json     # Dependensi dan script
└── tsconfig.json    # Konfigurasi TypeScript
```

## Struktur Tabel

Tabel `laporan` pada database `laporan_lapangan.db`:

| Kolom | Tipe | Keterangan |
| --- | --- | --- |
| `id` | INTEGER | Primary key, auto increment |
| `lokasi` | TEXT | Nama lokasi atau titik pantau (wajib) |
| `kondisi` | TEXT | `Aman`, `Perlu Perbaikan`, atau `Bahaya` |
| `deskripsi` | TEXT | Catatan temuan di lapangan |
| `tanggal` | TEXT | Waktu laporan dibuat |

## Cara Menjalankan

### Prasyarat

- [Node.js](https://nodejs.org/) (disarankan versi LTS)
- Aplikasi **Expo Go** di HP, atau emulator Android/iOS

### Langkah

1. Clone repository ini:

   ```bash
   git clone https://github.com/miraj994/laporan-kondisi-lapangan.git
   cd laporan-kondisi-lapangan
   ```

2. Install dependensi:

   ```bash
   npm install
   ```

3. Jalankan aplikasi:

   ```bash
   npx expo start
   ```

4. Scan QR code yang muncul memakai Expo Go, atau tekan `a` untuk emulator Android dan `i` untuk simulator iOS.

> **Catatan:** Aplikasi ini ditujukan untuk Android dan iOS. Dukungan SQLite di web masih alpha dan butuh konfigurasi tambahan, jadi tidak disarankan untuk dijalankan lewat `npm run web`.

## Pengembangan

Cek tipe data dan lint sebelum commit:

```bash
npx tsc --noEmit
npx expo lint
```
## Screenshot Aplikasi

# Menu Awal
<img width="576" height="1280" alt="WhatsApp Image 2026-12-01 at 17 36 16" src="https://github.com/user-attachments/assets/a23d7113-4ca3-425b-b84e-ce1f55372db2" />

# Create
<img width="576" height="1280" alt="WhatsApp Image 2026-12-01 at 17 36 12 (1)" src="https://github.com/user-attachments/assets/c963c41b-7829-4653-a3a0-08a01be47c35" />

# Read
<img width="576" height="1280" alt="WhatsApp Image 2026-12-01 at 17 36 12 (2)" src="https://github.com/user-attachments/assets/fadb6c1d-f3f3-4c15-b440-f054de7c4421" />

# Update
<img width="576" height="1280" alt="WhatsApp Image 2026-12-01 at 17 36 13" src="https://github.com/user-attachments/assets/bcd31aa5-590c-4af8-9cf9-2ee489e500cd" />
<img width="576" height="1280" alt="WhatsApp Image 2026-12-01 at 17 36 14" src="https://github.com/user-attachments/assets/531ef65d-a99e-46b5-8ebb-6a9425aa9b42" />
<img width="576" height="1280" alt="WhatsApp Image 2026-12-01 at 17 36 14 (1)" src="https://github.com/user-attachments/assets/c37e0e7d-0107-42b8-b75a-bd73c07787ad" />

# Delete
<img width="576" height="1280" alt="WhatsApp Image 2026-12-01 at 17 36 15" src="https://github.com/user-attachments/assets/65ce7acc-3768-4491-a7a7-86046fef746a" />
<img width="576" height="1280" alt="WhatsApp Image 2026-12-01 at 17 36 12" src="https://github.com/user-attachments/assets/5d0e149c-06db-4052-8912-0bc8ed94c064" />

## Penulis

**Miraj Jamal Sidik**
Mahasiswa Informatika, Universitas Langlangbuana

- GitHub: [@miraj994](https://github.com/miraj994)
- LinkedIn: [Miraj Jamal Sidik](https://www.linkedin.com/in/miraj-jamal-sidik-204a0a349/)

## Lisensi

Lihat file [LICENSE](./LICENSE) untuk detailnya.
