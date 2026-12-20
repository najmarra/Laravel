# Belajar Dasar Framework Laravel

Repositori ini berisi catatan dan hasil praktik pembelajaran dasar **Framework PHP Laravel** (versi 13) berdasarkan materi presentasi *Framework Laravel*. Proyek ini mencakup persiapan lingkungan pengembangan, pemahaman struktur direktori, implementasi konsep MVC (*Model-View-Controller*), koneksi database MySQL, hingga pembuatan form registrasi dengan validasi.

---

## Prasyarat & Lingkungan Pengembangan

Alat dan perangkat lunak yang digunakan dalam proyek pembelajaran ini:
* **Web Server & Database:** XAMPP (Apache & MySQL)
* **Dependency Manager:** Composer
* **Code Editor:** Visual Studio Code (VS Code)
* **Framework:** Laravel 13

---

## Langkah Instalasi & Konfigurasi Awal

1. **Instalasi Proyek Baru**
   Membuat proyek Laravel melalui terminal di dalam direktori `htdocs`:
   ```bash
   composer create-project laravel/laravel belajar-laravel
   ```
   *(Catatan: Pastikan ekstensi `extension=zip` pada file `php.ini` di XAMPP sudah diaktifkan sebelum menjalankan perintah di atas).*

2. **Konfigurasi Database (`.env`)**
   Membuat database bernama `belajar_laravel` melalui phpMyAdmin, lalu menyesuaikan konfigurasi pada file `.env`:
   ```env
   DB_CONNECTION=mysql
   DB_HOST=127.0.0.1
   DB_PORT=3306
   DB_DATABASE=belajar_laravel
   DB_USERNAME=root
   DB_PASSWORD=
   ```

3. **Migrasi Tabel Database**
   Menjalankan migrasi bawaan Laravel untuk membuat struktur tabel otomatis (seperti tabel `users`):
   ```bash
   php artisan migrate
   ```

4. **Menjalankan Server Lokal**
   ```bash
   php artisan serve
   ```
   Aplikasi dapat diakses melalui browser di alamat `http://127.0.0.1:8000` atau `http://localhost:8000`.

---

## Struktur Direktori Utama

Fokus direktori yang dipelajari dalam proyek ini:
* `app/Http/Controllers/` — Menyimpan logika pengendali alur aplikasi (`HaloController.php`, `RegisterController.php`).
* `app/Models/` — Menyimpan representasi tabel database (`User.php`).
* `resources/views/` — Menyimpan file tampilan antarmuka menggunakan Blade Template (`halo.blade.php`, `register.blade.php`).
* `routes/web.php` — Mendefinisikan rute/URL yang menghubungkan permintaan pengguna ke Controller.
* `.env` — Menyimpan konfigurasi lingkungan aplikasi dan koneksi database.

---

## Fitur & Materi yang Dipraktikkan

### 1. Routing & Arsitektur MVC (`/halo`)
Memisahkan tanggung jawab kode ke dalam alur **Route $\rightarrow$ Controller $\rightarrow$ View**:
* **Route:** `GET /halo` diarahkan ke `HaloController@index`.
* **Controller:** `HaloController.php` mengembalikan tampilan `view('halo')`.
* **View:** `halo.blade.php` menampilkan halaman HTML sederhana.

### 2. Form Registrasi, Validasi & Penyimpanan Data (`/register`)
Menerapkan interaksi penuh antara formulir pengguna dengan database MySQL:
* **Tampilan (`register.blade.php`):** Formulir input untuk `name`, `email`, dan `password` yang dilengkapi token keamanan `@csrf`, penampil pesan error validasi (`$errors`), serta notifikasi sukses (`session('sukses')`).
* **Controller (`RegisterController.php`):**
  * **Validasi Input:** Memastikan nama minimal 3 karakter, format email valid dan belum terdaftar (`unique:users,email`), serta password minimal 6 karakter.
  * **Enkripsi & Simpan:** Menggunakan `Hash::make()` untuk mengenkripsi password sebelum menyimpannya ke database melalui model `User::create()`.

---

## Daftar Rute (Endpoint) Tersedia

| Method | URL / Endpoint | Controller & Method | Keterangan |
| :--- | :--- | :--- | :--- |
| `GET` | `/` | Closure (`welcome`) | Halaman bawaan instalasi Laravel |
| `GET` | `/halo` | `HaloController@index` | Halaman uji coba konsep dasar MVC |
| `GET` | `/register` | `RegisterController@showForm` | Menampilkan form registrasi pengguna |
| `POST` | `/register` | `RegisterController@prosesRegister` | Memvalidasi dan menyimpan data ke database |

---

## Dokumentasi / Screenshot

* **Halaman Awal Laravel:** `http://localhost:8000`
  <img width="1917" height="970" alt="image" src="https://github.com/user-attachments/assets/b9a4b380-ea29-4ea4-9aa2-240c60f26cf4" />

* **Halaman MVC Sederhana:** `http://localhost:8000/halo`
  <img width="1916" height="970" alt="image" src="https://github.com/user-attachments/assets/22ba73ab-980b-4b8f-b455-5714a33101cd" />

* **Halaman Form Registrasi:** `http://localhost:8000/register`
  <img width="1917" height="970" alt="image" src="https://github.com/user-attachments/assets/0a5a05df-fb0e-4229-8dee-e160c4578287" />
