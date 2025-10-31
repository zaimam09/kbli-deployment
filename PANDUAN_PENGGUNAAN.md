# Panduan Penggunaan Aplikasi KBLI

## Tentang Aplikasi

Aplikasi **KBLI (Klasifikasi Baku Lapangan Usaha Indonesia)** adalah sistem referensi berbasis web yang menyediakan data klasifikasi lapangan usaha di Indonesia sesuai dengan peraturan Kepala Badan Pusat Statistik.

## Informasi Teknis

### Teknologi yang Digunakan
- **Framework**: Yii2 (PHP Framework)
- **Database**: MySQL
- **Frontend**: Bootstrap 4
- **PHP Version**: 8.1.2

### Struktur Database
- **Database Name**: kbli
- **Username**: kbli
- **Password**: kbli
- **Tables**: Berisi kategori KBLI dengan kode, judul, dan deskripsi

## Akses Aplikasi

Aplikasi telah berhasil dijalankan dan dapat diakses melalui:

**URL**: https://8080-itwufws5f2bcnn6e0qw8x-c6f79ab9.manus-asia.computer

## Fitur Aplikasi

### 1. Home
Halaman utama yang menampilkan informasi referensi KBLI.

### 2. Kategori
Menampilkan daftar kategori KBLI dengan informasi:
- **Kode**: Kode kategori KBLI (contoh: A)
- **Judul**: Nama kategori (contoh: PERTANIAN, KEHUTANAN DAN PERIKANAN)
- **Deskripsi**: Penjelasan lengkap tentang kategori tersebut

Fitur pada halaman Kategori:
- **Tambah Kategori**: Menambah data kategori baru
- **View**: Melihat detail kategori
- **Update**: Mengubah data kategori
- **Delete**: Menghapus data kategori

### 3. Login
Fitur autentikasi untuk admin yang dapat mengelola data KBLI.

## Cara Menjalankan Aplikasi (Lokal)

### Persyaratan Sistem
- PHP >= 8.1
- MySQL/MariaDB
- Composer
- Apache/Nginx atau PHP Built-in Server

### Langkah Instalasi

1. **Clone atau Extract Project**
   ```bash
   unzip kbli-master.zip
   cd kbli-master
   ```

2. **Setup Database**
   ```bash
   mysql -u root -p
   CREATE DATABASE kbli;
   CREATE USER 'kbli'@'localhost' IDENTIFIED BY 'kbli';
   GRANT ALL PRIVILEGES ON kbli.* TO 'kbli'@'localhost';
   FLUSH PRIVILEGES;
   exit;
   ```

3. **Import Database**
   ```bash
   cd mysql
   mysql -u kbli -pkbli kbli < create-table.sql
   mysql -u kbli -pkbli kbli < hasil-tabel.sql
   ```

4. **Install Dependencies**
   ```bash
   cd ../yii2app
   composer install
   ```

5. **Set Permissions**
   ```bash
   chmod -R 777 runtime web/assets
   ```

6. **Jalankan Server**
   ```bash
   cd web
   php -S 0.0.0.0:8080
   ```

7. **Akses Aplikasi**
   Buka browser dan akses: `http://localhost:8080`

## Struktur Direktori

```
kbli-master/
├── csv/              # Data CSV KBLI
├── design/           # File desain
├── mysql/            # File SQL database
│   ├── create-table.sql
│   ├── create-user.sql
│   └── hasil-tabel.sql
├── referensi/        # Dokumen referensi
└── yii2app/          # Aplikasi Yii2
    ├── assets/       # Asset files
    ├── config/       # Konfigurasi aplikasi
    ├── controllers/  # Controllers
    ├── models/       # Models
    ├── runtime/      # Runtime files
    ├── views/        # Views
    ├── web/          # Web root
    └── composer.json # Dependencies
```

## Konfigurasi Database

File konfigurasi database terletak di: `yii2app/config/db.php`

```php
return [
    'class' => 'yii\db\Connection',
    'dsn' => 'mysql:host=localhost;dbname=kbli',
    'username' => 'kbli',
    'password' => 'kbli',
    'charset' => 'utf8',
];
```

## Troubleshooting

### Error: Database Connection Failed
- Pastikan MySQL service berjalan: `sudo service mysql start`
- Cek kredensial database di `config/db.php`
- Pastikan database dan user sudah dibuat

### Error: Permission Denied
- Set permission untuk direktori runtime dan assets:
  ```bash
  chmod -R 777 runtime web/assets
  ```

### Error: Composer Dependencies
- Jalankan: `composer update` untuk update dependencies
- Pastikan PHP version >= 8.1

## Referensi

- **Yii Framework**: https://www.yiiframework.com/
- **Repository**: https://github.com/idx-repo/kbli
- **Developer**: Three Musketeerz & IDX-Repo

## Catatan

Aplikasi ini menggunakan data KBLI resmi dari Badan Pusat Statistik Indonesia. Data dapat digunakan sebagai referensi untuk klasifikasi lapangan usaha dalam berbagai keperluan administrasi dan bisnis.
