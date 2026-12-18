👑 THE PRESIDENT — Nation Management Simulator

**THE PRESIDENT** adalah game simulasi manajemen negara berbasis web. Pemain berperan sebagai presiden yang harus mengambil keputusan kebijakan, mengatur anggaran negara, meningkatkan kepuasan masyarakat, dan membangun fasilitas publik agar negara tetap berjalan dengan baik.

Game ini dibuat menggunakan **HTML, CSS, JavaScript, Node.js, Express, dan EJS**. Versi ini merupakan konversi dari game HTML menjadi aplikasi web berbasis Express dengan template EJS.

---

## 🎮 Fitur Utama

- **Dashboard Negara** — memantau anggaran, tingkat kepuasan masyarakat, pendapatan fasilitas, dan hari pemerintahan.
- **Pengambilan Kebijakan** — menerima atau menolak dokumen kebijakan dengan konsekuensi terhadap anggaran dan kepuasan masyarakat.
- **Kebijakan Prioritas** — kebijakan tertentu memiliki pengaruh kepuasan tambahan.
- **Pembangunan Fasilitas** — membangun rumah sakit, sekolah, perluasan jalan, dan pusat riset untuk memperoleh pendapatan harian.
- **Peristiwa Warga** — menanggapi permintaan masyarakat yang dapat memberikan dampak positif atau negatif.
- **Reports** — melihat riwayat keputusan, perubahan anggaran, dan perubahan kepuasan masyarakat.
- **CRUD Documents** — menambahkan dan menghapus dokumen kebijakan melalui antarmuka game.
- **Sound Effects** — efek suara yang dapat diaktifkan atau dinonaktifkan.
- **Penyimpanan Otomatis** — progres permainan disimpan pada browser menggunakan `localStorage`.
- **Game Over** — permainan berakhir jika anggaran negara habis atau kepuasan masyarakat mencapai nol.

---

## 🚀 Cara Menjalankan

### Persyaratan

- Node.js dan npm sudah terpasang.
- Browser modern seperti Google Chrome, Microsoft Edge, atau Firefox.

### Langkah instalasi

1. Unduh atau clone repository ini.
2. Buka folder project melalui Visual Studio Code.
3. Buka terminal pada folder project.
4. Install dependency:

   ```bash
   npm install
   ```

5. Jalankan aplikasi:

   ```bash
   npm start
   ```

6. Buka alamat berikut pada browser:

   ```text
   http://localhost:3000
   ```

---

## 🕹️ Cara Bermain

1. Mulai permainan dengan kondisi awal anggaran **$1.000** dan kepuasan masyarakat **50**.
2. Baca dokumen kebijakan yang muncul pada meja kerja presiden.
3. Pilih **Accept** untuk menerima kebijakan atau **Decline** untuk menolaknya. Perhatikan biaya dan dampaknya terhadap kepuasan masyarakat.
4. Selesaikan jumlah minimal kebijakan yang harus diterima sebelum melanjutkan ke hari berikutnya.
5. Buka halaman **Laptop** untuk membangun fasilitas yang menghasilkan pendapatan harian.
6. Perhatikan laporan dan peristiwa warga untuk menentukan keputusan selanjutnya.
7. Jaga anggaran dan kepuasan masyarakat agar pemerintahan tidak berakhir.

> Catatan: menolak beberapa kebijakan dapat menurunkan kepuasan masyarakat. Membangun fasilitas membutuhkan anggaran, tetapi fasilitas yang selesai dibangun akan memberikan pendapatan harian.

---

## 🏗️ Struktur Folder

```text
THE-PRESIDENT-EJS/
├── server.js              # Server Express dan konfigurasi EJS
├── package.json           # Informasi project dan daftar dependency
├── package-lock.json      # Versi dependency hasil instalasi npm (dibuat saat npm install)
├── README.md              # Dokumentasi project
├── .gitignore             # File dan folder yang tidak perlu diunggah
├── views/
│   └── index.ejs          # Template halaman utama game
└── public/
    ├── css/
    │   └── style.css      # Styling dan layout game
    └── js/
        └── game.js        # Logika dan mekanisme permainan
```

---

## ⚙️ Teknologi yang Digunakan

| Teknologi | Kegunaan |
|---|---|
| HTML5 | Menyusun struktur halaman game |
| CSS3 | Mengatur tampilan, layout, dan animasi antarmuka |
| JavaScript | Mengatur logika dan interaksi permainan |
| Node.js | Menjalankan aplikasi di sisi server |
| Express.js | Mengatur server, route, dan file statis |
| EJS | Menampilkan halaman menggunakan template dan data dari server |
| LocalStorage | Menyimpan progres permainan pada browser |

---

## 🧠 Konsep Pemrograman

- **Object-Oriented Programming (OOP):** menggunakan class `Nation` untuk mengelola kondisi negara serta `PolicyDoc` dan `PriorityPolicyDoc` untuk merepresentasikan dokumen kebijakan.
- **Inheritance:** `PriorityPolicyDoc` mewarisi class `PolicyDoc` dan menyesuaikan perhitungan pengaruh kepuasan.
- **Encapsulation of Game Logic:** fungsi-fungsi JavaScript mengelola keputusan kebijakan, pembangunan fasilitas, pergantian hari, dan peristiwa warga.
- **Asynchronous JavaScript:** proses penyimpanan dan pemuatan progres menggunakan fungsi `async`.
- **CRUD:** pemain dapat membuat dan menghapus dokumen kebijakan melalui halaman CRUD Docs.
- **Client-side Persistence:** data permainan disimpan dalam format JSON pada `localStorage` browser.
- **Server-side Rendering:** Express merender template `index.ejs` menggunakan EJS dan mengirimkan variabel `pageTitle` ke halaman.

---

## 💾 Sistem Penyimpanan Data

Progres permainan disimpan pada browser menggunakan `localStorage` dengan key:

```text
the_president_bright_v3
```

Data yang disimpan mencakup kondisi negara, hari permainan, dokumen kebijakan, fasilitas, jumlah kebijakan yang diterima, dan riwayat keputusan.

**Penting:** penyimpanan versi ini masih berbasis browser, bukan database server. Progres tersimpan pada browser yang digunakan dan tidak otomatis tersinkronisasi dengan perangkat lain.

---

## 📌 Kondisi Akhir Permainan

Permainan dapat berakhir ketika salah satu kondisi berikut terjadi:

- **Kepuasan masyarakat mencapai 0:** presiden dianggap kehilangan dukungan masyarakat.
- **Anggaran negara mencapai 0 atau kurang:** negara mengalami kebangkrutan dalam simulasi.

Pemain perlu menyeimbangkan pengeluaran kebijakan, pembangunan fasilitas, pendapatan harian, dan kepuasan masyarakat.

---

## 👩‍💻 Pengembangan

Project ini menggunakan struktur sederhana agar mudah dipelajari dan dikembangkan. Tampilan halaman dikelola melalui EJS, sedangkan file CSS dan JavaScript ditempatkan pada folder `public` agar terpisah dari server.

Untuk menjalankan ulang setelah perubahan kode, hentikan server dengan `Ctrl + C`, kemudian jalankan kembali:

```bash
npm start
```

---

**THE PRESIDENT — Nation Management Simulator**  
*A nation is shaped by every decision.*
