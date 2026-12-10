# REMED API — Aplikasi Riwayat Rekam Medis

Mock REST API untuk aplikasi Flutter **REMED (Riwayat Rekam Medis)**.
Dibuat mengikuti pola **Modul Praktikum 8 (HTTP Request & Integrasi API)**:
semua komunikasi server ada di satu class service (`RemedService`), model punya
`fromJson()` / `toJson()`, widget hanya membaca lewat Provider + FutureBuilder.

> Data ini data dummy untuk praktikum, bukan data pasien asli.

## 2 Cara Pakai (pilih salah satu)

### Cara A — GitHub Pages (statis, GET saja, paling mudah untuk Flutter GET)
Aktifkan: repo Settings → Pages → Branch `main` / root → Save.
Base URL:
```
https://rohim110606.github.io/remed-api/api
```
Contoh:
| Method | URL | Isi |
|---|---|---|
| GET | `/users.json` | Semua user (admin/dokter/pasien) |
| GET | `/dokter.json` | Daftar dokter |
| GET | `/pasien.json` | Daftar pasien |
| GET | `/rekam-medis.json` | Semua rekam medis |
| GET | `/rekam-medis/1.json` | Detail rekam medis id=1 (detail penyakit pasien) |
| GET | `/rekam-medis-pasien-1.json` | Riwayat milik pasien id=1 saja |

URL lengkap contoh: `https://rohim110606.github.io/remed-api/api/rekam-medis.json`

### Cara B — Raw GitHub (tanpa Pages)
```
https://raw.githubusercontent.com/rohim110606/remed-api/main/db.json
https://raw.githubusercontent.com/rohim110606/remed-api/main/api/rekam-medis.json
```

### Cara C — json-server (CRUD penuh: GET/POST/PUT/DELETE, untuk Admin & Dokter)
```bash
npm install
npm start
# http://localhost:3000
```
| Method | Endpoint | Role |
|---|---|---|
| GET | `/users` `/dokter` `/pasien` `/rekam_medis` | admin, dokter |
| GET | `/rekam_medis?pasien_id=1` | pasien (miliknya sendiri), dokter, admin |
| GET | `/rekam_medis/1` | detail penyakit |
| POST | `/rekam_medis` | dokter, admin |
| PUT | `/rekam_medis/1` | dokter, admin |
| DELETE | `/rekam_medis/1` | admin |
| POST | `/pasien` `/dokter` `/users` | admin |

Di Flutter, ganti saja `baseUrl` di `RemedService` ke URL Cara A / B / C di atas.

## Akun Awal
Data dimulai kosong: tidak ada akun dokter/pasien dummy dan tidak
ada rekam medis contoh. Hanya dua akun awal:
| Role | Email | Password |
|---|---|---|
| Admin | admin@remed.id | admin123 |
| Admin Apoteker | apoteker@remed.id | apoteker123 |
Dokter didaftarkan admin di aplikasi; pasien mendaftar sendiri
lalu login.

## Hak Akses
- **Admin:** kelola user, dokter, pasien, semua rekam medis (CRUD penuh)
- **Dokter:** lihat pasien, buat & ubah rekam medis, isi diagnosa/resep/tindakan
- **Pasien:** HANYA lihat riwayat & detail penyakit miliknya sendiri (read-only, tidak bisa edit/hapus)

## Struktur Data
Lihat `db.json`. Koleksi: `users`, `dokter`, `pasien`, `rekam_medis`.
Setiap `rekam_medis` berisi objek `penyakit` (nama, kategori, deskripsi, penyebab,
gejala, komplikasi), `tanda_vital`, dan `resep[]` — inilah yang ditampilkan di
halaman Detail Rekam Medis pasien.
