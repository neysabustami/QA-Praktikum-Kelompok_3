## Laporan Pengujian Keamanan Aplikasi

Quality Assurance

Pengujian Keamanan Aplikasi dengan OWASP Web Security Testing Guide

## Dosen Pengampu:

Iip Permana, ST., M.T.

Oleh:

Neysa Rizqi Putri Bustami – 23076072

Ratu Intan Muliani – 23076076

Sultan Rafif Sidik – 23076079

Zharif Pratama - 23076081

## Program Studi Pendidikan Teknik Informatika

## Departemen Teknik Elektronika

## Fakultas Teknik

## Universitas Negeri Padang

2026

Introduction and Objectives

Informasi aplikasi

Sistem Pendukung Keputusan Pemilihan Guru Berprestasi Menggunakan Metode Simple Additive Weighting (SAW) merupakan aplikasi berbasis web yang dikembangkan untuk membantu proses penilaian dan pemilihan guru berprestasi. Aplikasi ini dibangun menggunakan PHP Native dan MySQL.

Aplikasi memiliki empat jenis pengguna, yaitu Admin, Tim Penilai, Kepala Sekolah, dan Guru. Admin bertugas mengelola data guru serta kriteria penilaian, Tim Penilai bertugas memberikan nilai kepada guru, Kepala Sekolah dapat melihat hasil perankingan guru berprestasi, sedangkan Guru dapat melihat hasil penilaiannya setelah dipublikasikan.

Pengujian keamanan aplikasi dilakukan untuk mengidentifikasi potensi kerentanan yang dapat memengaruhi kerahasiaan data, integritas informasi, dan keamanan akses pengguna. Pengujian juga dilakukan untuk memastikan setiap pengguna hanya dapat mengakses fitur sesuai dengan hak akses dan tanggung jawabnya.

| Keterangan | Informasi |

| --- | --- |

| Nama aplikasi | Sistem pendukung keputusan pemilihan guru berprestasi |

| Jenis aplikasi | Aplikasi berbasis web |

| Metode | Simple additive weighting (SAW) |

| Versi aplikasi | 1.0 |

| Status | Testing |

| Bahasa pemrograman | PHP Native |

| Database | Db_spk_final |

| DBMS | MariaDB/MySQL |

| Web server | Apache |

| Environment | XAMPP |

| Platform | Web browser |

| Alamat pengujian | localhost |

Deskripsi dan tujuan aplikasi

Sistem Pendukung Keputusan Pemilihan Guru Berprestasi merupakan aplikasi berbasis web yang dikembangkan untuk membantu proses pemilihan guru berprestasi berdasarkan kriteria dan bobot penilaian yang telah ditentukan.

Aplikasi ini menggunakan metode Simple Additive Weighting (SAW), yaitu metode pengambilan keputusan dengan melakukan normalisasi nilai berdasarkan jenis kriteria, kemudian mengalikan nilai normalisasi dengan bobot masing-masing kriteria untuk memperoleh nilai akhir dan menentukan peringkat alternatif.

Tujuan pengembangan aplikasi :

Membantu proses pemilihan guru berprestasi secara lebih terstruktur

Mempermudah pengelolaan data guru, kriteria, bobot, dan penilaian.

Melakukan perhitungan nilai menggunakan metode SAW.

Menghasilkan nilai akhir dan peringkat guru berdasarkan hasil perhitungan.

Meningkatkan ketepatan dan transparansi proses pengambilan keputusan

Objectives

Tujuan pengujian keamanan aplikasi ini adalah:

Mengidentifikasi potensi kerentanan keamanan pada aplikasi.

Memastikan proses login dan autentikasi pengguna berjalan dengan aman.

Memastikan hak akses Admin, Tim Penilai, Kepala Sekolah, dan Guru berjalan sesuai dengan perannya.

Memastikan data guru, kriteria, bobot, dan hasil penilaian terlindungi dari akses yang tidak berwenang.

Memeriksa keamanan proses pengelolaan dan penyimpanan data pada database.

Memastikan aplikasi mampu menangani input pengguna dengan baik untuk mengurangi risiko manipulasi data.

Mengidentifikasi kesalahan konfigurasi dan kelemahan keamanan lainnya.

Memberikan rekomendasi perbaikan berdasarkan hasil pengujian keamanan yang dilakukan

Cara menjalankan aplikasi

Aplikasi dijalankan menggunakan environment local XAMPP dengan PHP Native dan database MySQL

Persiapan

Perangkat dan aplikasi yang dibutuhkan:

## Xampp

Web browser (google chrome atau browser lainnya)

Source code aplikasi

File database atau SQL untuk kebutuhan instalasi database

Langkah menjalankan aplikasi

Instal dan buka XAMPP

Aktifkan apache dan MySQL melalui XAMPP control panel

Salin folder source code aplikasi ke dalam direktori htdocs

Buka phpMyAdmin melalui http://localhost/phpmyadmin.

Buat database sesuai dengan nama database yang digunakan aplikasi.

Import file database .sql ke database yang telah dibuat.

Sesuaikan konfigurasi koneksi database pada file konfigurasi aplikasi, meliputi hostname, username, password, dan nama database.

Buka browser dan akses alamat aplikasi melalui:

Login SPK Guru

Login menggunakan akun pengujian sesuai dengan peran pengguna yang tersedia

Expected result

Melalui pengujian keamanan ini, diharapkan dapat diketahui kondisi keamanan aplikasi, ditemukan potensi kerentanan, serta diperoleh rekomendasi perbaikan yang sesuai. Dengan demikian, aplikasi diharapkan dapat menjaga kerahasiaan data, integritas hasil penilaian, dan pembatasan hak akses setiap pengguna

Information Gathering

Tujuan: mengetahui informasi yang bisa dilihat oleh pengguna yang tidak memiliki hak akses, dan memastikan aplikasi tidak membocorkan informasi internal yang sensitif.

Langkah pengujian:

Buka halaman login aplikasi

Periksa URL dan halaman yang bisa diakses tanpa login

Periksa pesan error yang muncul saat memasukkan username yang tidak terdaftar.

Buka View Page Source melalui browser dan periksa apakah terdapat password, kredensial, atau informasi internal sensitive.

Periksa apakah halaman menampilkan informasi teknis seperti path direktori server atau detail database

| Test ID | WAST - 4.1 - 01 |

| --- | --- |

| Test scenario | Pemeriksaan informasi sensitive yang terlihat tanpa autentikasi |

| Expected result | Server menolak akses langsung ke direktori /admin/. Tidak adanya kredensial atau informasi internal sensitive yang terekspos |

| Actual result | Server menampilkan daftar lengkap isi direktori aplikasi beserta nama-nama file PHP, subfolder, serta informasi versi server. |

| Status | FAILED |

| Evidence |  |

Configuration and Deployment Management Testing

Tujuan : memeriksa keamanan konfigurasi server web (Apache/XAMPP) dan penanganan ekstensi file unggahan.

Langkah pengujian

Pemeriksaan kebocoran HTTP response header

Buka halaman login aplikasi di browser.

Tekan tombol “F12” untuk membuka develope3r tools, lalu pilih tab network

Tekan ctrl + R (refresh) agar seluruh daftar permintaan jaringan dimuat ulang

Klik baris login.php pada kolom name

Pada panel detail di sebelah kanan, pilih tab headers dan gulir ke bawah ke bagian response headers

Amati apakah muncul baris “Server: Apache/2.4.58...” dan “X-Powered-By: PHP/8.0.30”

Periksa apakah pesan error memperlihatkan path server, konfigurasi, atau detail database.

| Test ID | WAST - 4.2 - 01 |

| --- | --- |

| Test scenario | Pemeriksaan kebocoran HTTP response headers |

| Expected result | HTTP Response Headers tidak menampilkan informasi versi spesifik pada header “Server” maupun “X-Powered-By” |

| Actual result | Server mengirimkan header “Server: Apache/2.4.58 (Win64) OpenSSL/3.1.3 PHP/8.0.30” dan “X-Powered-By: PHP/8.0.30” pada respons HTTP. |

| Status | FAILED |

| Evidence |  |

Pemeriksaan akses file sensitive / backup

Pada bilah alamat (address bar) browser, uji akses langsung ke file yang berpotensi menyimpan konfigurasi atau skrip cadangan di folder aplikasi, misalnya:

Pemeriksaan akses file koneksi database

Dengan memanggil : http://localhost/spk_guru_saw/koneksi.php

| Test ID | WAST – 4.2 – 02 - 01 |

| --- | --- |

| Test scenario | Pemeriksaan akses langsung terhadap file koneksi database (koneksi.php) melalui browser tanpa autentikasi. |

| Expected result | Server harus melindungi file koneksi database agar tidak dapat diakses secara langsung oleh pengguna. Informasi konfigurasi database, username, password, dan detail koneksi tidak boleh ditampilkan melalui browser. |

| Actual result | File koneksi.php dapat diakses secara langsung melalui browser tanpa autentikasi. Kondisi ini menunjukkan bahwa file internal aplikasi belum terlindungi dengan baik dari akses langsung |

| Status | FAILED |

| Evidence |  |

Pemeriksaan akses file enviroment

Dengan memanggil : http://localhost/spk_guru_saw/.env

| Test ID | WAST – 4.2 – 02 - 02 |

| --- | --- |

| Test scenario | Pemeriksaan akses langsung terhadap file .env yang berpotensi menyimpan konfigurasi dan informasi sensitif aplikasi. |

| Expected result | Server harus menolak akses langsung terhadap file .env sehingga informasi konfigurasi, kredensial database, dan data sensitif lainnya tidak dapat dilihat atau diunduh oleh pengguna yang tidak berwenang |

| Actual result | File .env dapat diakses secara langsung melalui browser tanpa autentikasi. Kondisi ini menunjukkan bahwa file konfigurasi lingkungan aplikasi belum terlindungi dari akses langsung. |

| Status | FAILED |

| Evidence |  |

Pemeriksaan akses file backup database

Dengan memanggil : http://localhost/spk_guru_saw/db_spk_final

| Test ID | WAST – 4.2 – 02 – 03 |

| --- | --- |

| Test scenario | Pemeriksaan akses langsung terhadap file backup database (db_spk_final.sql) melalui browser tanpa autentikasi. |

| Expected result | Server harus melindungi file backup database agar tidak dapat diakses atau diunduh secara langsung oleh pengguna yang tidak berwenang. |

| Actual result | File db_spk_final.sql dapat diakses secara langsung melalui browser tanpa autentikasi sehingga berpotensi memungkinkan pihak yang tidak berwenang memperoleh salinan struktur dan data database aplikasi. |

| Status | FAILED |

| Evidence |  |

Pengujian validasi ekstensi file upload (file extension handling)

Login sebagai akun guru di halaman login

Pada dashboard, klik tombol + upload baru di bagian Kelola dokumen

Buat satu file uji coba menggunakan notepad berisi teks sederhana:

<?php echo "Tes Konfigurasi Upload"; ?>

Simpan file tersebut dengan nama uji_upload.php

Pilih jenis dokumen pada form aplikasi, unggah file uji_upload.php, lalu klik simpan

Periksa hasil

| Test ID | WAST – 4.2 – 02 – 03 |

| --- | --- |

| Test scenario | Pengujian validasi ekstensi file upload untuk memastikan sistem menolak file dengan ekstensi .php yang tidak diperbolehkan. |

| Expected result | Sistem menolak unggahan file dengan ekstensi .php dan hanya menerima format dokumen pendukung yang diizinkan (seperti .pdf, .jpg, .png), serta folder uploads/ tidak mengeksekusi skrip |

| Actual result | Sistem menerima unggahan file uji_upload.php, menyimpannya ke direktori uploads/, dan mengeksekusi kode PHP tersebut saat diakses langsung melalui browser |

| Status | FAILED |

| Evidence |  |

Identity Management Testing

Tujuan : Memastikan pengelolaan identitas dan akun pengguna berjalan dengan benar, mencegah duplikasi username, serta memastikan setiap akun memiliki identitas dan peran yang sesuai.

Langkah pengujian

Validasi batas panjang karakter username

Buka halaman aplikasi dan login sebagai admin

Pada menu sidebar sebelah kiri, pilih data user, lalu klik tombol +tambah user

Masukkan data akun dengan panjang username lebih dari 20 karakter

Simpan

Buka kembali daftar tabel data user dan periksa apakah data ditolak atau tersimpan dengan karakter yang terpotong

| Test ID | WAST – 4.3 – 01 |

| --- | --- |

| Test scenario | Pengujian validasi panjang maksimum karakter username pada pengelolaan identitas akun pengguna (batas struktur tabel varchar(20)). |

| Expected result | Sistem menolak penyimpanan akun dan menampilkan pesan kesalahan apabila panjang username melebihi batas maksimum 20 karakter. |

| Actual result | Sistem tetap menerima dan menyimpan data username (neysa rizqi putri bustami), namun memotongnya secara otomatis menjadi 20 karakter pertama (neysa rizqi putri bu) pada daftar pengguna. |

| Status | FAILED |

| Evidence | <br><br> |

Pencegahan duplikasi identitas data guru

Login sebagai admin, lalu buka menu data guru di sidebar

Periksa salah satu data guru yang sudah terdaftar di tabel (misalnya nama citra putri dengan NIP 456).

Klik tombol + Tambah Guru, lalu masukkan kembali identitas yang persis sama (citra putri, NIP 456).

Simpan

Amati respons aplikasi apakah memunculkan peringatan penolakan data duplikat atau justru menampilkan pesan "Data guru berhasil ditambahkan" dengan baris ganda di tabel, lalu ambil screenshot.

| Test ID | WAST – 4.3 – 02 |

| --- | --- |

| Test scenario | Pengujian keunikan identitas data guru untuk mencegah pendaftaran username atau identitas guru yang sudah terdaftar di sistem. |

| Expected result | Sistem menolak penambahan data guru dengan identitas/username yang sudah terdaftar dan menampilkan pemberitahuan duplikasi data. |

| Actual result | Sistem tidak menolak penyimpanan data duplikat; data guru yang sama (citra putri / NIP 456) berhasil disimpan ganda dengan pemberitahuan "Data guru berhasil ditambahkan". |

| Status | FAILED |

| Evidence | <br><br><br><br><br> |

Authentication Testing

tujuan : Memastikan sistem dapat memverifikasi username dan password yang valid sehingga hanya pengguna terdaftar yang dapat masuk ke aplikasi sesuai dengan akun dan hak aksesnya.

Langkah pengujian

Autentikasi kredensial valid

Buka browser dan arahkan ke URL http://localhost/spk_guru_saw/auth/login.php

Masukkan kombinasi kredensial yang terdaftar dan valid pada form login dengan username admin dan password 123

Klik tombol masuk

Pastikan sistem memverifikasi akun dan mengarahkan halaman langsung menuju http://localhost/spk_guru_saw/admin/dashboard.php

| Test ID | WAST – 4.4 – 01 |

| --- | --- |

| Test scenario | Pengujian proses autentikasi pengguna menggunakan kombinasi username dan password yang valid dan terdaftar di database. |

| Expected result | Sistem memverifikasi kredensial dengan benar, menerima proses login, dan mengarahkan pengguna ke halaman dashboard sesuai perannya. |

| Actual result | Sistem menerima login akun Admin (admin / 123) dan mengarahkan pengguna ke halaman admin/dashboard.php dalam waktu 2 detik. |

| Status | PASSED |

| Evidence | <br> |

Autentikasi kredensial tidak valid

Pastikan anda berada di halaman http://localhost/spk_guru_saw/auth/login.php

Uji 3 skenario kredensial tidak valid secara berurutan pada form login:

Skenario 1 (Username benar, Password salah): admin / 456  klik Masuk.

Skenario 2 (Username salah, Password benar): timo / 123  klik Masuk.

Skenario 3 (Username salah, Password salah): putra / 456  klik Masuk.

Pastikan setiap percobaan ditolak dan memunculkan kotak dialog/alert "Login gagal", lalu ambil screenshot pada setiap percobaan

| Test ID | WAST – 4.4 – 02 |

| --- | --- |

| Test scenario | Pengujian ketahanan autentikasi terhadap kombinasi kredensial tidak valid (username benar & password salah, username salah & password benar, serta keduanya salah) |

| Expected result | Sistem menolak seluruh percobaan login dengan kredensial tidak valid, memblokir akses ke dashboard, dan menampilkan pesan kegagalan autentikasi. |

| Actual result | Sistem menolak seluruh kombinasi kredensial salah (admin/456, timo/123, putra/456) dan menampilkan pop-up pemberitahuan "Login gagal". |

| Status | PASSED |

| Evidence | 1. Username dan Password benar, Sistem mengizinkan login<br><br><br><br>2. Username benar tetapi Password salah, Sistem menolak login<br><br><br><br>3. Username salah tetapi Password benar, Sistem menolak login<br><br><br><br>4. Username dan Password salah, Sistem menolak login<br><br><br> |

Authorization Testing

tujuan : Memastikan sistem membatasi hak akses pengguna sesuai dengan peran masing-masing, sehingga pengguna hanya dapat mengakses fitur dan data yang menjadi wewenangnya serta tidak dapat membuka atau melakukan tindakan yang tidak diizinkan.

Langkah pengujian

Login sebagai guru (menguji akses data sendiri)

Buka http://localhost/spk_guru_saw/auth/login.php di browser dan masuk menggunakan akun Guru (misalnya username neysa atau timi)

Setelah masuk ke Dashboard Guru (http://localhost/spk_guru_saw/tendik/index.php), gulir ke bagian Hasil Evaluasi & Perankingan untuk memastikan hanya nilai milik akun yang sedang login yang tampil, lalu ambil screenshot halaman ini sebagai bukti TC-GUR-001.

| Test ID | WAST – 4.5 – 01 |

| --- | --- |

| Test scenario | Pengujian pembatasan akses data evaluasi (Horizontal Access Control) pada halaman Dashboard Guru setelah hasil penilaian dipublikasikan. |

| Expected result | Sistem hanya menampilkan rincian nilai kriteria, nilai preferensi SAW, dan peringkat milik Guru yang sedang login tanpa menampilkan data penilaian Guru lain. |

| Actual result | Halaman Dashboard Guru menampilkan rincian nilai (C1–C6), nilai akhir SAW (0.6250), dan peringkat (#3) khusus untuk akun Guru yang sedang login. |

| Status | PASSED |

| Evidence |  |

Uji lompat halaman ke dashboard admin

Masih dalam kondisi login sebagai Guru (jangan logout), klik bilah alamat (address bar) browser dan ganti URL-nya menjadi: http://localhost/spk_guru_saw/admin/dashboard.php

Ambil screenshot

| Test ID | WAST – 4.5 – 02 |

| --- | --- |

| Tets scenario | Pengujian pembatasan hak akses vertikal (Vertical Privilege Escalation / Force Browsing) ketika akun dengan peran Guru mengakses URL halaman Dashboard Admin (admin/dashboard.php) secara langsung. |

| Expected result | Sistem memvalidasi peran pengguna ($_SESSION['role']), menolak akses akun Guru ke halaman Admin, dan mengalihkan pengguna kembali ke halaman login atau dashboard Guru. |

| Actual result | Akun Guru berhasil mengakses dan menampilkan halaman admin/dashboard.php beserta seluruh menu administrasi tanpa penolakan akses dari sistem. |

| Status | FAILED |

| Evidence |  |

Uji lompat halaman ke menu tim penilai

Masih dengan sesi akun Guru yang aktif, coba akses langsung URL halaman penilaian Tim Penilai: http://localhost/spk_guru_saw/penilai/penilaian.php

Ambil screenshotnya

| Test ID | WAST – 4.5 – 03 |

| --- | --- |

| Tets scenario | Pengujian akses langsung (Unauthenticated Direct Access) ke URL halaman internal dashboard setelah pengguna melakukan Logout (tanpa sesi login aktif). |

| Expected result | Sistem menolak akses tanpa sesi login aktif dan otomatis mengalihkan pengguna kembali ke halaman auth/login.php. |

| Actual result | Browser otomatis dialihkan kembali ke halaman http://localhost/spk_guru_saw/auth/login.php dan halaman internal tidak dapat dibuka. |

| Status | PASSED |

| Evidence |  |

Uji akses halaman dashboard setelah logout

Klik tombol Logout di aplikasi, lalu ketik ulang http://localhost/spk_guru_saw/tendik/index.php di browser dan tekan Enter.

Ambil screenshot nya

| Test ID | WAST – 4.5 – 04 |

| --- | --- |

| Test scenario | Pengujian terminasi sesi (Session Termination) dan akses langsung ke halaman Dashboard Guru (tendik/index.php) setelah pengguna melakukan Logout. |

| Expected result | Sistem menghapus sesi aktif saat tombol Logout diklik dan menolak akses langsung ke tendik/index.php dengan menahan/mengarahkan pengguna tetap di halaman auth/login.php. |

| Actual result | Browser tertahan dan diarahkan kembali ke halaman http://localhost/spk_guru_saw/auth/login.php; halaman Dashboard Guru tidak dapat diakses tanpa login ulang. |

| Status | PASSED |

| Evidence |  |

Session Management Testing

Tujuan : Memastikan sesi login aman, tidak mudah dibajak, dan benar-benar terhapus setelah Logout.

langkah pengujian

Login sebagai admin

Buka developer tools (f12) lalu tab application lalu cookies lalu http://localhost, lalu klik cookie PHPSESSID

Periksa kolom atribut cookie tersebut pastikan tanda centang aktif pada HttpOnly (mencegah pencurian cookie via JavaScript) dan SameSite (mencegah serangan CSRF).

Salin nilai PHPSESSID sebelum logout, lalu klik tombol Logout di pojok kanan atas.

Klik tombol Back () pada browser atau akses langsung http://localhost/spk_guru_saw/admin/dashboard.php. Sistem wajib menolak dan mengembalikan pengguna ke halaman login.php.

| Test ID | WAST – 4.6 – 01 |

| --- | --- |

| Test scenario | Pengujian manajemen sesi (Session Management Testing) untuk memastikan cookie PHPSESSID memiliki atribut keamanan HttpOnly dan SameSite, serta memastikan sesi login berakhir setelah pengguna melakukan Logout. |

| Expected result | Cookie PHPSESSID memiliki atribut HttpOnly dan SameSite yang aktif. Setelah Logout, sesi login harus berakhir sehingga pengguna tidak dapat mengakses kembali dashboard melalui tombol Back maupun URL secara langsung. |

| Actual result | Berdasarkan hasil pemeriksaan pada Developer Tools bagian Application → Cookies → http://localhost, cookie PHPSESSID berhasil ditemukan saat Admin login. Namun, atribut HttpOnly dan SameSite tidak menunjukkan tanda centang atau nilai yang menandakan atribut tersebut aktif. Hal ini menunjukkan bahwa pengaturan keamanan cookie belum terpenuhi. |

| Status | FAILED |

| Evidence |  |

Input Validation Testing

Tujuan : Memastikan sistem memvalidasi setiap input pengguna agar sesuai dengan ketentuan, menolak data atau file yang tidak valid, serta mencegah input berbahaya yang dapat mengganggu keamanan sistem.

Langkah pengujian

Validasi aturan total bobot kriteria maksimal 100%

Login sebagai admin, lalu buka menu data kriteria

Hitung jumlah total bobot kriteria yang sudah ada di tabel (pastikan total saat ini sudah 100 %).

Klik tombol + Tambah Kriteria, lalu tambahkan satu kriteria baru (misalnya Kode C7, Nama Semangat, Jenis Benefit, Bobot 0.20).

Klik tombol Simpan

Amati apakah sistem menolak penyimpanan karena total bobot menjadi 1.20 (120%) atau tetap menyimpannya tanpa validasi batas total, lalu ambil screenshot

| Test ID | WAST – 4.7 – 01 |

| --- | --- |

| Test scenario | Pengujian validasi aturan input bobot kriteria penilaian agar total keseluruhan bobot tidak kurang atau melebihi 100% (1.00). |

| Expected result | Sistem menolak penambahan atau perubahan bobot kriteria yang menyebabkan total bobot tidak sama dengan 100% (1.00) dan menampilkan pesan peringatan. |

| Actual result | Sistem tidak menolak input bobot yang melebihi batas total 100%; penambahan kriteria C7 Semangat dengan bobot 0.20 (total menjadi 1.20 / 120%) tetap berhasil disimpan tanpa peringatan. |

| Status | FAILED |

| Evidence |  |

Validasi nilai batas penilaian & form kosong

Login menggunakan tim penilai dan buka menu input penilaian

Uji Nilai Batas Minimum & Maksimum: Pilih satu guru terverifikasi, isi seluruh kriteria (C1–C6) dengan nilai terendah (20 / Sangat Kurang), klik Simpan, lalu ulangi dengan nilai tertinggi (100 / Sangat Baik) dan pastikan keduanya tersimpan dengan benar

Uji Form Kosong (Incomplete Input): Pilih guru lain pada form penilaian, isi hanya kriteria C1–C3, biarkan kriteria C4–C6 tetap kosong (default), lalu klik Simpan.

Pastikan browser menahan pengiriman form dan memunculkan pesan validasi "Please select an item in the list."

| Test ID | WAST – 4.7 – 02 |

| --- | --- |

| Test scenario | Pengujian validasi input penilaian oleh Tim Penilai menggunakan nilai batas minimum (20), nilai batas maksimum (100), dan pengosongan sebagian kolom penilaian (incomplete input). |

| Expected result | Sistem menerima dan menyimpan penilaian pada nilai batas minimum dan maksimum yang valid, serta menolak penyimpanan apabila terdapat kriteria wajib yang dikosongkan. |

| Actual result | Sistem berhasil menyimpan nilai batas terendah (20 pada semua kriteria) dan tertinggi (100 pada semua kriteria), serta menolak form yang belum lengkap dengan pesan "Please select an item in the list." |

| Status | PASSED |

| Evidence | penilaian yang belum lengkap<br><br>menyimpan nilai terendah<br><br>menyimpan nilai tertinggi<br> |

Testing for Error Handling

Tujuan : Memastikan sistem tidak menampilkan pesan error teknis database (MariaDB/PHP) saat menerima input aneh.

Langkah pengujian

Buka halaman login.php

Masukkan karakter khusus pemecah sintaks pada kolom input, seperti tanda petik tunggal ('), tanda petik ganda ("), backslash (\), atau titik koma (;)

Klik tombol Masuk atau Simpan

Periksa apakah halaman memunculkan pesan error bawaan PHP/MySQL seperti Fatal error: Uncaught mysqli_sql_exception... atau Warning: mysqli_fetch_array().... Jika muncul, artinya penanganan error belum aman karena membocorkan struktur tabel/query.

| Test ID | WAST – 4.8 – 01 |

| --- | --- |

| Test scenario | Memasukkan karakter pemecah sintaks (') pada kolom Username dan Password, lalu klik tombol Masuk. |

| Expected result | Sistem tidak menampilkan pesan error teknis PHP/MariaDB (Fatal error / Warning) dan hanya memunculkan pesan gagal login standar. |

| Actual result | Sistem menampilkan pop-up peringatan "Login gagal" tanpa membocorkan struktur query maupun tabel database. |

| Status | PASSED |

| Evidence |  |

Testing for Weak Cryptography.

Tujuan : Memastikan password pengguna disimpan menggunakan algoritma hashing yang kuat dan tidak dalam bentuk teks biasa (plaintext).

Langkah pengujian

Buka XAMPP control panel, lalu klik shell

Ketik perintah “mysql -u root -p:

Pilih database aplikasi

Jalankan perintah SQL untuk menampilkan isi kolom password

Ambil evidence hasilnya

| Test ID | WAST – 4.9 – 01 |

| --- | --- |

| Test scenario | Menguji penyimpanan password pengguna pada database untuk memastikan password telah menggunakan algoritma hashing yang kuat dan tidak disimpan dalam bentuk teks biasa (plaintext). |

| Expected result | Password pengguna tersimpan dalam bentuk hash menggunakan algoritma yang kuat, seperti bcrypt, sehingga tidak dapat dibaca secara langsung. |

| Actual result | Berdasarkan hasil pemeriksaan database, password pengguna tidak tersimpan dalam bentuk hash yang aman. Hal ini menunjukkan bahwa perlindungan password belum memenuhi standar keamanan yang diharapkan. |

| Status | FAILED |

| Evidence |  |

Business Logic Testing

Tujuan : Memastikan sistem menjalankan aturan dan proses bisnis sesuai ketentuan yang telah ditetapkan, serta mencegah pengguna melakukan tindakan yang tidak sesuai dengan hak akses atau alur kerja sistem.

Langkah pengujian

Business logic testing

Login sebagai guru, buka menu Kelola dokumen, unggah satu file PDF persyaratan, dan pastikan status dokumen tercatat Pending.

Login sebagai Tim Penilai, buka dropdown pemilihan guru pada form Input Penilaian, dan pastikan nama Guru neysa belum muncul karena dokumennya belum diverifikasi.

Login sebagai Admin, buka menu Verifikasi Dokumen, temukan dokumen milik neysa, lalu klik tombol Verifikasi hingga statusnya berubah menjadi Diverifikasi.

Login kembali sebagai Tim Penilai, buka form Input Penilaian, dan pastikan nama Guru neysa otomatis muncul di daftar dropdown penilaian. Ambil screenshot setiap tahapan perubahan status.

| Test ID | WAST – 4.10 – 01 |

| --- | --- |

| Test scenario | Pengujian integritas alur kerja (workflow / State Transition) verifikasi dokumen persyaratan dari unggahan Guru (Pending), verifikasi Admin (Diverifikasi), hingga pemunculan nama Guru pada daftar penilaian Tim Penilai. |

| Expected result | Status dokumen berubah sesuai urutan alur bisnis (Belum Upload  Pending  Diverifikasi), dan nama Guru hanya muncul pada daftar Tim Penilai setelah berstatus Diverifikasi. |

| Actual result | Seluruh transisi status berjalan sesuai aturan alur bisnis; nama Guru (neysa) tidak muncul di dropdown Tim Penilai saat berstatus Pending dan langsung muncul setelah diverifikasi Admin. |

| Status | PASSED |

| Evidence | Upload dokumen guru pending<br><br><br>Upload dokumen guru diverifikasi<br><br><br>Halaman penilaian tim penilai, nama guru muncul setelah diverifikasi dokumen oleh admin<br><br><br>Upload dokumen guru yang dokumennya belum diverifikasi admin<br><br> |

Pencegahan penilaian ganda

Login ke aplikasi sebagai pengguna yang memiliki hak akses untuk melakukan inpit penilaian

Buka halman Hasil Penilaian dan periksa daftar guru yang sudah mendapatkan penilaian.

Catat salah satu nama guru yang sudah dinilai, yaitu Naufal

Buka halaman input penilaian

Klik dropdown dan pilih guru untuk melihat guru yang tersedia

Periksa apakah nama guru Naufal ada

Pastikan dropdown hanya menampilkan guru yang belum mendapatkan penilaian yaitu Neysa dan timi

Ambil screenshot halaman input penilaian dan hasil penilaian sebagai bukti pengujian

| Test ID | WAST – 4.10 – 02 |

| --- | --- |

| Test scenario | Pengujian aturan logika bisnis pencegahan penilaian ganda (Duplicate Evaluation Prevention) dengan memeriksa ketersediaan nama guru yang sudah dinilai (naufal) pada dropdown form Input Penilaian. |

| Expected result | Sistem menerapkan validasi alur bisnis satu penilaian per guru dengan menyaring dan menghilangkan nama guru yang sudah dinilai dari opsi pilihan pada form Input Penilaian. |

| Actual result | Nama guru naufal yang sudah tercatat pada daftar Hasil Penilaian otomatis tidak muncul pada dropdown -- Silakan Pilih Guru -- (hanya menampilkan neysa dan timi), sehingga duplikasi penilaian dicegah. |

| Status | PASSED |

| Evidence |  |

Client-side Testing

Tujuan : Menguji apakah aplikasi rentan terhadap injeksi skrip di sisi browser (Cross-Site Scripting / XSS)

Langkah pengujian

Login sebagai admin dan buka menu data user lalu + tambah user atau data guru lalu + tambah guru

Pada kolom nama atau mata Pelajaran, masukkan payload pengujian XSS sederhana yaitu <script>alert('XSS')</script>

Simpan

Buka halaman daftar pengguna (user.php) atau daftar guru (guru.php)

Amati respons browser: jika muncul kotak pop-up bertuliskan XSS, berarti aplikasi rentan terhadap Stored XSS karena output tidak disaring dengan htmlspecialchars()

| Test ID | WAST – 4.11 – 01 |

| --- | --- |

| Test scenario | Pengujian keamanan terhadap serangan Cross-Site Scripting (XSS) dengan memasukkan payload <script>alert('XSS')</script> pada kolom nama pengguna atau mata pelajaran untuk mengetahui apakah sistem menyaring input berbahaya. |

| Expected result | Sistem harus menyaring atau mengamankan input yang mengandung script sehingga kode JavaScript tidak dijalankan oleh browser dan hanya ditampilkan sebagai teks biasa atau ditolak oleh sistem. |

| Actual result | Setelah payload XSS disimpan dan halaman daftar pengguna atau daftar guru dibuka kembali, browser menampilkan kotak pop-up bertuliskan XSS. Hal ini menunjukkan bahwa sistem belum melakukan penyaringan output dengan baik sehingga rentan terhadap serangan Stored XSS. |

| Status | FAILED |

| Evidence |  |

API Testing

Tujuan : Karena aplikasi menggunakan arsitektur PHP Native tanpa REST API terpisah, pengujian difokuskan pada keamanan endpoint pemrosesan form (seperti proses_login.php dan simpan_penilaian.php) agar tidak bisa ditembak langsung dari luar alur UI.

Langkah pengujian

Buka tools pengujian requste HTTP (seperti Postman, cURL, atau tab Network di browser) dan periksa URL pemrosesan form, misalnya http://localhost/spk_guru_saw/penilai/simpan_penilaian.php.

Kirimkan request POST langsung ke simpan_penilaian.php tanpa menyertakan cookie sesi login (PHPSESSID) dengan parameter nilai guru tertentu.

Kirimkan juga request POST menggunakan sesi akun Guru ke endpoint milik Admin (misalnya endpoint penghapusan data guru atau verifikasi dokumen)

Periksa respons server: endpoint backend wajib memeriksa validasi $_SESSION['role'] di sisi server dan menolak eksekusi query jika peran tidak sesuai, bukan hanya menyembunyikan tombol di tampilan antarmuka.

| Test ID | WAST – 4.12 – 01 |

| --- | --- |

| Tets scenario | Pengujian keamanan endpoint pemrosesan form untuk memastikan sistem menolak request langsung tanpa sesi login serta membatasi akses berdasarkan hak akses (role) pengguna. |

| Expected result | Sistem menolak request POST tanpa cookie sesi login dan menolak pengguna dengan role Guru ketika mencoba mengakses endpoint khusus Admin. Proses hanya dapat dijalankan oleh pengguna yang memiliki hak akses sesuai ketentuan. |

| Actual result | Endpoint berhasil memvalidasi sesi login dan hak akses pengguna. Request tanpa sesi login serta request menggunakan akun Guru ke endpoint Admin ditolak oleh sistem sehingga proses tidak dapat dijalankan tanpa otorisasi yang sesuai. |

| Status | PASSED |

| Evidence |  |

## Evidence (gambar yang tertanam pada laporan sumber)

Seluruh gambar yang ditemukan di dalam dokumen sumber diekstrak ke folder `evidence/`. Nama file dipertahankan agar mudah dicocokkan dengan dokumen asli. Cocokkan setiap gambar dengan test case yang tepat sebelum mengubah tautan evidence pada tabel.

- [image1.png](../evidence/image1.png)
- [image10.jpeg](../evidence/image10.jpeg)
- [image11.jpeg](../evidence/image11.jpeg)
- [image12.jpeg](../evidence/image12.jpeg)
- [image13.jpeg](../evidence/image13.jpeg)
- [image14.jpeg](../evidence/image14.jpeg)
- [image15.jpeg](../evidence/image15.jpeg)
- [image16.jpeg](../evidence/image16.jpeg)
- [image17.jpeg](../evidence/image17.jpeg)
- [image18.jpeg](../evidence/image18.jpeg)
- [image19.jpeg](../evidence/image19.jpeg)
- [image2.jpeg](../evidence/image2.jpeg)
- [image20.jpeg](../evidence/image20.jpeg)
- [image21.jpeg](../evidence/image21.jpeg)
- [image22.jpeg](../evidence/image22.jpeg)
- [image23.jpeg](../evidence/image23.jpeg)
- [image24.jpeg](../evidence/image24.jpeg)
- [image25.jpeg](../evidence/image25.jpeg)
- [image26.jpeg](../evidence/image26.jpeg)
- [image27.jpeg](../evidence/image27.jpeg)
- [image28.jpeg](../evidence/image28.jpeg)
- [image29.png](../evidence/image29.png)
- [image3.jpeg](../evidence/image3.jpeg)
- [image30.png](../evidence/image30.png)
- [image31.jpg](../evidence/image31.jpg)
- [image32.png](../evidence/image32.png)
- [image33.jpeg](../evidence/image33.jpeg)
- [image34.png](../evidence/image34.png)
- [image35.jpeg](../evidence/image35.jpeg)
- [image36.jpeg](../evidence/image36.jpeg)
- [image37.jpeg](../evidence/image37.jpeg)
- [image38.png](../evidence/image38.png)
- [image39.jpeg](../evidence/image39.jpeg)
- [image4.jpeg](../evidence/image4.jpeg)
- [image40.jpeg](../evidence/image40.jpeg)
- [image41.jpeg](../evidence/image41.jpeg)
- [image42.jpeg](../evidence/image42.jpeg)
- [image43.jpeg](../evidence/image43.jpeg)
- [image44.jpeg](../evidence/image44.jpeg)
- [image45.jpeg](../evidence/image45.jpeg)
- [image46.jpg](../evidence/image46.jpg)
- [image47.jpeg](../evidence/image47.jpeg)
- [image48.jpeg](../evidence/image48.jpeg)
- [image49.jpeg](../evidence/image49.jpeg)
- [image5.jpeg](../evidence/image5.jpeg)
- [image50.jpeg](../evidence/image50.jpeg)
- [image6.jpeg](../evidence/image6.jpeg)
- [image7.jpeg](../evidence/image7.jpeg)
- [image8.jpeg](../evidence/image8.jpeg)
- [image9.jpeg](../evidence/image9.jpeg)
