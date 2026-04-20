CRUD JUAL BELI MOBIL - LARAVEL SEDERHANA 

Project ini adalah aplikasi sederhana untuk mengelola data mobil pada website jual beli mobil.
Fitur yang tersedia meliputi menambahkan data mobil, mengedit data, memperbarui data, dan menghapus data mobil.

Website ini dibuat sebagai bahan latihan dalam mempelajari framework Laravel.
Semua data mobil disimpan di dalam database menggunakan MySQL.

CARA MENJALANKANNYA

1. Download / clone project ini
2. Buka di folder project
3. Jalankan perintah ini:

```bash
composer install
```

4. Copy file `.env`:

```bash
cp .env.example .env
```

5. Jalankan ini:

```bash
php artisan key:generate
```

6. Atur database di file `.env`

7. Jalankan database:

```bash
php artisan migrate
```

8. Jalankan project:

```bash
php artisan serve
```

9. Buka di browser:

```bash
http://127.0.0.1:8000/mobil
```

Project ini dibuat untuk belajar:

* Laravel dasar
* CRUD (Tambah, Edit, Hapus, Lihat data)

PEMBUAT
Nama: Nova Khairina
Nim : 240180064