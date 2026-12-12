# REMED API — Aplikasi Riwayat Rekam Medis (Lima Akun)

Mock REST API untuk aplikasi Flutter **REMED 3015** dengan lima akun:
Admin, Dokter, Perawat, Apoteker, dan Pasien. Mengikuti pola Modul
Praktikum 8: semua komunikasi server ada di satu class service
(`RemedService`), model punya `fromJson()` / `toJson()`.

> Data ini data awal praktikum, bukan data pasien asli. Daftar
> dokter, perawat, pasien, dan rekam medis dimulai kosong; admin
> yang mendaftarkannya dari aplikasi. Poli, ruangan, dan stok obat
> awal sudah diisi sebagai data referensi.

## Cara Pakai

### Raw GitHub (yang dipakai aplikasi)

Base URL:

```
https://raw.githubusercontent.com/rohim110606/remed-api/main/api
```

| Method | URL | Isi |
|---|---|---|
| GET | `/users.json` | Akun lima peran + status aktif/nonaktif |
| GET | `/dokter.json` | Daftar dokter |
| GET | `/perawat.json` | Daftar perawat |
| GET | `/pasien.json` | Daftar pasien (status, poli, penanggung, jadwal kontrol, rawat inap) |
| GET | `/rekam-medis.json` | Rekam medis (diagnosis, resep, koreksi diagnosis, rencana, konsultasi, lab, tindak lanjut, verifikasi dan penyerahan obat) |
| GET | `/poli.json` | Data poli |
| GET | `/ruangan.json` | Data ruangan |
| GET | `/jadwal-dokter.json` | Jadwal dokter |
| GET | `/obat.json` | Persediaan/stok obat apoteker |
| GET | `/catatan-keperawatan.json` | Tanda vital dan catatan perawat |
| GET | `/laboratorium.json` | Permintaan dan hasil laboratorium |
| GET | `/notifikasi.json` | Notifikasi pemeriksaan pasien |

Riwayat per pasien dan detail rekam medis disaring aplikasi dari
`rekam-medis.json`; file per pasien/per rekam sudah tidak dipakai.

### json-server (CRUD penuh lokal)

```bash
npm install
npm start
# http://localhost:3000
```

Endpoint mengikuti kunci `db.json`: `/users`, `/dokter`, `/perawat`,
`/pasien`, `/poli`, `/ruangan`, `/jadwal_dokter`, `/obat`,
`/catatan_keperawatan`, `/laboratorium`, `/notifikasi`,
`/rekam_medis`.

## Akun Awal

Hanya admin dan apoteker tetap yang sudah ada. Dokter, perawat, dan
pasien dibuat admin dari aplikasi (Firebase Authentication +
password sementara), jadi tidak ada akun dummy tenaga medis/pasien
di API ini.
