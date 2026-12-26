# Mantip — Jastip Mahasiswa UIN Jakarta

> **Grup F** · Mata Kuliah **Literasi Digital**\
> Program Studi **Matematika** · Fakultas **Sains dan Teknologi (FST)**\
> **UIN Syarif Hidayatullah Jakarta**

Prototipe aplikasi web *mobile-first* (tampilan 440px) untuk layanan jasa titip (jastip) makanan antar mahasiswa di lingkungan **UIN Syarif Hidayatullah Jakarta**. Dirancang dengan konsep **single-file HTML** agar mudah dijalankan, dibagikan, dan direkam untuk kebutuhan demo alur PPT.

---

## Fitur Utama

1. **Autentikasi & Privasi Berlapis (Prinsip Amanah & Tabayyun / UU PDP)**

   * **Landing Page Minimalis** dengan akses cepat ke Pendaftaran dan Login.
   * **Registrasi 3 Langkah:** Memisahkan **Data Privat** (NIM lengkap, WA, kata sandi — hanya untuk verifikasi admin) dan **Profil Publik** (nama panggilan, fakultas, prodi, opsi tampilkan angkatan).
   * **Live Preview Profil Publik** saat mengisi form registrasi.
   * **Simulasi Verifikasi KTM Admin:** Mendukung unggah foto KTM dari perangkat atau menggunakan contoh KTM simulasi SVG.
   * **Batas Transaksi Akun Baru:** Maksimal `Rp50.000` per transaksi untuk menjaga keamanan kedua pihak.

2. **Beranda dengan 3 Papan & Filter Lokasi Kampus**

   * **Filter Lokasi:** Pindor, Food Court, Triguna, Kantin, atau Semua.
   * **Papan Jastip Aktif (Open Jastip):** Lihat jastiper yang sedang di kantin, sisa slot, rute kembali, daftar menu, dan tombol *Ikut Titip*.
   * **Papan Titipan (Request):** Daftar permintaan titipan mahasiswa lain yang bisa langsung diambil oleh Jastiper.
   * **Papan Oper Pesanan (Flash Takeover):** Fitur darurat untuk mengalihkan makanan yang sudah terlanjur dibeli agar tidak mubazir.

3. **Alur Transaksi Lengkap & Sudut Pandang Simulasi**

   * **Role Switcher & Sudut Pandang Demo:** Berpindah peran antara **Penitip** dan **Jastiper** dengan mudah dari header maupun di dalam halaman detail pesanan.
   * **4 Tahap Pesanan:** Menunggu $\rightarrow$ Sepakat $\rightarrow$ Sedang Dibeli $\rightarrow$ Serah Terima $\rightarrow$ Selesai.
   * **Masa Tenggang Batal (2 Menit):** Timer hitung mundur otomatis beserta tombol percepat waktu untuk demo.
   * **Sub-status Stok Habis:** Opsi *Ganti Menu Serupa* atau *Batalkan Gratis*.
   * **Unggah Bukti Nota & Selisih Harga:** Dilengkapi generator Nota Warung SVG simulasi dan peringatan otomatis jika harga riil melebihi estimasi + toleransi.
   * **Pembayaran QRIS Simulasi:** Kode QRIS dinamis sesuai nominal akhir transaksi.
   * **Verifikasi PIN 4 Digit & Timer No-Show (10 Menit):** Pengamanan serah terima serta fitur *Safe Drop* jika Penitip tidak merespons.
   * **Rating Dua Arah:** Penitip dan Jastiper saling memberi bintang dan ulasan.
   * **Chat Internal:** Komunikasi aman tanpa menampilkan nomor WhatsApp secara publik.

4. **Panduan Demo Alur PPT (Checklist 7/7)**

   * Tombol **Demo X/7** di header untuk memantau progres alur presentasi dari registrasi hingga rating dua arah.
   * Fitur **Reset Data Demo** untuk mengembalikan seluruh data `localStorage` ke kondisi awal.

---

## 🛠️ Teknologi yang Digunakan

* **HTML5 & Vanilla JavaScript** (Single-file architecture)
* **Tailwind CSS** (via CDN)
* **Google Fonts:** Inter
* **Inline SVG Generators** (Logo, Badge Verifikasi, KTM Simulasi, Nota Warung, Bukti Sampai, dan QRIS)
* **LocalStorage** (`mantip_state_v1`) untuk menyimpan state transaksi selama demo.

---

## Cara Menjalankan

Karena seluruh kode berada dalam satu file HTML, Anda tidak memerlukan server lokal atau instalasi *package*:

1. Pastikan file kode Anda (misalkan `index.html`) tersimpan di komputer.
2. Klik dua kali file tersebut untuk membukanya langsung di browser (Chrome, Edge, Safari, atau Firefox).
3. Di layar desktop, aplikasi otomatis tampil dalam bingkai *mobile-first* 440px agar rapi saat direkam untuk video demo.

---

## Akun Demo Bawaan

Anda dapat langsung masuk menggunakan menu **Masuk Akun Demo** dengan kredensial berikut:

| Peran | Nama | Email Kampus | Kata Sandi |
| :--- | :--- | :--- | :--- |
| **Penitip** | Raka | `raka@mhs.uinjkt.ac.id` | `1234` |
| **Jastiper** | Nadia | `nadia@mhs.uinjkt.ac.id` | `1234` |

*(Anda juga tetap dapat membuat akun mahasiswa baru dari halaman Landing untuk mendemokan alur Registrasi & Verifikasi KTM Admin.)*

---

## Alur Demo Cepat (Sesuai Checklist 7/7)

1. **Daftar Mahasiswa:** Isi langkah 1–3 dan gunakan *Contoh Foto KTM Simulasi*.
2. **Verifikasi Admin:** Klik *Simulasikan Admin: Setujui Verifikasi KTM*.
3. **Buat Pesanan:** Masuk ke Beranda, tekan tombol `+` untuk membuat *Request Titipan* atau ikut *Open Jastip*.
4. **Sepakati Pesanan:** Di halaman detail transaksi, ubah sudut pandang ke **Jastiper** lalu klik *Terima & Sepakati Pesanan*.
5. **Sedang Dibeli + Nota:** Klik *Mulai Beli & Unggah Bukti Nota* (coba isi harga melebihi toleransi untuk melihat peringatan selisih harga).
6. **QRIS & PIN 4 Digit:** Kembali ke sudut pandang **Penitip** untuk membayar via QRIS dan melihat PIN 4 digit, lalu masukkan PIN tersebut di sudut pandang **Jastiper**.
7. **Rating Dua Arah:** Berikan rating bintang dan komentar untuk menyelesaikan checklist **7/7**.

---

**Mantip** — **Grup F**, Mata Kuliah Literasi Digital\
Program Studi Matematika, Fakultas Sains dan Teknologi · UIN Syarif Hidayatullah Jakarta
