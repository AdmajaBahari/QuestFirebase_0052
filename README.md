# QuestFirebase_0052

Aplikasi Android sederhana untuk mengelola data siswa (CRUD) dengan **Jetpack Compose** dan **Firebase Cloud Firestore**. Data tersimpan di cloud dan tampil secara real-time.

- **Nama**: Admaja Bahari
- **Program Studi**: Teknologi Informasi, Universitas Muhammadiyah Yogyakarta (UMY)
- **Repositori**: https://github.com/AdmajaBahari/QuestFirebase_0052

## Fitur

- Menampilkan daftar siswa dari Firestore
- Tambah siswa (nama, alamat, telepon)
- Lihat detail siswa
- Edit data siswa
- Hapus data siswa dengan dialog konfirmasi
- Validasi form: semua kolom wajib diisi
- Tampilan khusus saat data masih kosong

## Teknologi

- Kotlin
- Jetpack Compose (Material 3)
- Navigation Compose
- Firebase Cloud Firestore

## Struktur Data Firestore

Koleksi: `siswa`

| Field    | Tipe   | Contoh          |
|----------|--------|-----------------|
| `id`     | Number | -1304408747     |
| `nama`   | String | "Admaja Bahari" |
| `alamat` | String | "Yogyakarta"    |
| `telpon` | String | "08123456789"   |

## Tampilan Aplikasi

### 1. Halaman Utama (Data Kosong)
Saat belum ada data, aplikasi menampilkan pesan "Tidak ada data Siswa. Tap + untuk menambah data".

![Halaman Kosong](docs/images/01-halaman-kosong.png)

### 2. Tambah Siswa
Form berisi Nama, Alamat, dan Telepon. Tombol Submit nonaktif sampai semua kolom terisi.

![Tambah Siswa](docs/images/02-tambah-siswa.png)

### 3. Halaman Utama (Daftar Siswa)
Data yang sudah disimpan tampil dalam bentuk kartu.

![Daftar Siswa](docs/images/03-daftar-siswa.png)

### 4. Data di Firebase Firestore
Data tersimpan di koleksi `siswa` pada Firebase Console.

![Firestore](docs/images/04-firestore-database.png)

### 5. Detail Siswa
Menampilkan nama, alamat, dan telepon siswa, dilengkapi tombol Hapus dan tombol edit.

![Detail Siswa](docs/images/05-detail-siswa.png)

### 6. Edit Siswa
Form terisi data lama dan bisa diubah, lalu disimpan dengan tombol Submit.

![Edit Siswa](docs/images/06-edit-siswa.png)

### 7. Detail Siswa Setelah Diedit
Data pada halaman detail langsung berubah sesuai hasil edit.

![Detail Setelah Edit](docs/images/07-detail-setelah-edit.png)

### 8. Konfirmasi Hapus
Dialog "Perhatian!" muncul sebelum data dihapus, dengan pilihan Tidak atau Ya.

![Dialog Hapus](docs/images/08-dialog-hapus.png)

## Cara Menjalankan

1. Clone repositori:
   ```bash
   git clone https://github.com/AdmajaBahari/QuestFirebase_0052.git
   ```
2. Buka proyek di Android Studio.
3. Buat proyek di [Firebase Console](https://console.firebase.google.com), aktifkan **Cloud Firestore**, lalu tambahkan aplikasi Android dengan package name yang sama dengan proyek.
4. Unduh `google-services.json` dan letakkan di folder `app/`.
5. Sync Gradle, lalu jalankan aplikasi di emulator atau perangkat.