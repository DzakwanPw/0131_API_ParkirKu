# ParkirKu API

REST API untuk aplikasi **ParkirKu: Aplikasi Reservasi dan Pencatatan Parkir Kendaraan Kampus Berbasis Android Menggunakan Jetpack Compose**.

Repository aplikasi Android: [0131_ParkirKu](https://github.com/DzakwanPw/0131_ParkirKu)

| | |
|---|---|
| Mata kuliah | Pengembangan Aplikasi Mobile (TI505) |
| Nama | Dzakwan |
| NIM | 20240140131 |
| Kelas | C |

## Gambaran

API ini menjadi perantara antara aplikasi Android dan database MySQL. Aplikasi memanggil file PHP lewat HTTP dan menerima data dalam format JSON.

```
Aplikasi Android (Compose, MVVM)  <--JSON-->  API PHP (XAMPP)  <-->  MySQL
```

## Teknologi

- PHP dan MySQL, dijalankan dengan XAMPP (Apache dan MySQL)
- Format data: JSON
- Autentikasi: JWT dan refresh token (rencana)

## Database

Skema ada di `database/schema.sql`. Entitas utama: `users`, `kendaraan`, `area_parkir`, `slot_parkir`, `reservasi`, ditambah tabel teknis `refresh_tokens`.

Aturan data:
- Area parkir motor dan mobil dipisah (`area_parkir.jenis_kendaraan`).
- Reservasi hanya valid jika jenis kendaraan sama dengan jenis area slot.
- Status slot mengikuti status reservasi: kosong, dipesan, terisi.

## Rencana Endpoint

| Kelompok | Fungsi |
|---|---|
| Autentikasi | register, login, refresh token, logout |
| Kendaraan | tambah, lihat, ubah, hapus, cari plat |
| Area parkir | tambah, lihat, ubah, hapus, cari (admin) |
| Slot parkir | tambah, lihat, ubah, hapus, cari kode (admin) |
| Reservasi | pesan, lihat, batal, check-in, check-out, cari |
| Pengguna | lihat, ubah, hapus, cari (admin) |

## Status

- [x] Rancangan skema database
- [ ] Koneksi database
- [ ] Register dan login (JWT)
- [ ] Refresh token
- [ ] Endpoint kendaraan
- [ ] Endpoint area dan slot parkir
- [ ] Endpoint reservasi (pesan, batal, check-in, check-out)
- [ ] Endpoint pengguna
- [ ] Pengamanan (prepared statement, pengecekan peran)

## Progress Mingguan

| Minggu | Progress |
|---|---|
| 1 | Merancang sistem dan skema database MySQL (5 entitas, tabel refresh token), memisahkan area parkir motor dan mobil, membuat repository API |
| 2 | _(diisi)_ |

## Cara Menjalankan

_(akan diisi setelah endpoint pertama tersedia)_
