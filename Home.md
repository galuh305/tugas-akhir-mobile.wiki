Welcome to the tugas-akhir-mobile wiki!
# Dokumentasi Tugas Akhir Mobile

Proyek ini dibuat oleh:
- Galuh Saputra (2220014)
- Silvy Adinda Putri (2220006)
- Martha Dino Asyura (2220008)
- Suci Meri Andesmitha (2220023)

---

## Deskripsi Proyek
Aplikasi **Booking Lapangan** berbasis **Laravel** (backend) & **Flutter** (frontend) untuk:
- Booking lapangan online
- Pengelolaan data lapangan
- Form pemesanan & pembayaran

---

## Link Repository
 [Repo GitHub](https://github.com/galuh305/tugas-akhir-mobile.git)

---

## Cara Clone & Jalankan

```bash
# Clone repository
git clone https://github.com/galuh305/tugas-akhir-mobile.git

# Masuk ke folder backend Laravel
cd backend

# Jalankan server Laravel
php artisan serve

# Masuk ke folder Flutter
cd ../flutter

# Jalankan Flutter
flutter run
```

---

## Struktur Folder

- `/backend` → File Laravel (API, Database)
- `/flutter` → File Flutter (lib, assets)
- `/lib/` → Kode halaman Flutter
- `/assets/` → Gambar/icon aplikasi
- `.gitignore` → Mengabaikan file build & env

---

## Alur Kerja Git

-Buat **Branch** baru untuk fitur/bugfix  
-Lakukan **Commit** setiap perubahan logis  
-Push ke remote branch di GitHub  
-Buat **Pull Request (PR)** → tunggu **Code Review**  
-Resolve **Merge Conflict** jika ada  
-PR disetujui → **Merge** ke `main`

---

## Contoh History Commit

- `flutter ui/ux hanya lib&assets (anthrnavy)`
- `menambahkan form booking & pembayaran (dnasyyy)`
- `login token api (galuh305)`
- `crud master & transaksi (galuh305)`

---

## Istilah Penting

- **Branch:** Cabang pengembangan (contoh: `feature-login`)
- **Commit:** Catatan snapshot perubahan
- **PR:** Gabungkan branch ke `main`
- **Protected Branch:** `main` di-protect, merge via PR
- **Merge Conflict:** Konflik saat merge → diselesaikan manual
- **Rebase:** Merapikan riwayat commit
- **Fetch:** Ambil update branch tanpa merge
- **Stash:** Simpan perubahan lokal sementara
- **Cherry-pick:** Ambil commit tertentu

---

## Issue & Project Board

- **Issue:** Catat bug/fitur (contoh: validasi booking error)
- **Milestone:** Versi rilis, contoh: `Beta 1.0`
- **Project Board:** Alur `To Do` → `In Progress` → `Done`

---

## Deployment & CI/CD

- **Actions:** Bisa dibuat untuk auto-test & auto-deploy
- **Deploy Key:** Server bisa auto-pull repo

---

## Hak Akses

- **Admin:** Atur branch protection, deploy key, repo setting
- **Anggota:** Commit, PR, Code Review

---

## Tampilan Fitur

-  **Login & Register**
-  **Dashboard**
-  **Form Lapangan**
-  **Form Pemesanan**
-  **Pembayaran**
-  **CRUD Data**

---

