# KBLI - Klasifikasi Baku Lapangan Usaha Indonesia

Aplikasi web referensi KBLI (Klasifikasi Baku Lapangan Usaha Indonesia) berbasis Yii2 Framework.

## 🚀 Demo

**Live Demo**: Coming soon after deployment

## 📋 Fitur

- **Referensi KBLI**: Database lengkap klasifikasi lapangan usaha Indonesia
- **Kategori Management**: CRUD operations untuk kategori KBLI
- **Search & Filter**: Pencarian data KBLI berdasarkan kode dan judul
- **Responsive Design**: Bootstrap 4 responsive layout
- **Admin Panel**: Login system untuk manajemen data

## 🛠️ Teknologi

- **Framework**: Yii2 (PHP)
- **Database**: MySQL
- **Frontend**: Bootstrap 4, jQuery
- **Icons**: Font Awesome, Flag Icons

## 📦 Instalasi

### Persyaratan
- PHP >= 7.4
- MySQL/MariaDB
- Composer
- Apache/Nginx

### Langkah Instalasi

1. Clone repository
```bash
git clone https://github.com/zaimam09/kbli-deployment.git
cd kbli-deployment
```

2. Install dependencies
```bash
cd yii2app
composer install
```

3. Setup database
```bash
mysql -u root -p
CREATE DATABASE kbli;
CREATE USER 'kbli'@'localhost' IDENTIFIED BY 'your_password';
GRANT ALL PRIVILEGES ON kbli.* TO 'kbli'@'localhost';
FLUSH PRIVILEGES;
exit;
```

4. Import database
```bash
cd ../mysql
mysql -u kbli -p kbli < create-table.sql
mysql -u kbli -p kbli < hasil-tabel.sql
```

5. Konfigurasi database
Edit file `yii2app/config/db.php` sesuai kredensial database Anda.

6. Set permissions
```bash
cd ../yii2app
chmod -R 777 runtime web/assets
```

7. Jalankan aplikasi
```bash
cd web
php -S localhost:8080
```

Akses aplikasi di: `http://localhost:8080`

## 📁 Struktur Direktori

```
kbli-master/
├── csv/              # Data CSV KBLI
├── design/           # File desain
├── mysql/            # File SQL database
├── referensi/        # Dokumen referensi
└── yii2app/          # Aplikasi Yii2
    ├── config/       # Konfigurasi
    ├── controllers/  # Controllers
    ├── models/       # Models
    ├── views/        # Views
    └── web/          # Public web root
```

## 🔧 Konfigurasi

### Database Configuration
File: `yii2app/config/db.php`

```php
return [
    'class' => 'yii\db\Connection',
    'dsn' => 'mysql:host=localhost;dbname=kbli',
    'username' => 'kbli',
    'password' => 'your_password',
    'charset' => 'utf8',
];
```

### Web Configuration
File: `yii2app/config/web.php`

Konfigurasi cookieValidationKey dan komponen lainnya.

## 📚 Data Source

Data KBLI bersumber dari Badan Pusat Statistik Indonesia sesuai peraturan resmi.

## 👥 Credits

- **Original Repository**: [idx-repo/kbli](https://github.com/idx-repo/kbli)
- **Developer**: Three Musketeerz & IDX-Repo
- **Framework**: Yii Framework

## 📄 License

BSD-3-Clause License

## 🤝 Contributing

Contributions, issues, and feature requests are welcome!

## 📞 Support

Untuk pertanyaan dan dukungan, silakan buka issue di repository ini.
