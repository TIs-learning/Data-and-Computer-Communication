[← Kembali ke Indeks Bab 1](./README.md)

# 00. Glosarium Bab 1 — Kamus Mini Istilah Jaringan

> [!NOTE]
> **Cara memakai halaman ini:** Kamu tidak perlu menghafal semuanya sekaligus. Cukup baca bagian **1. Fondasi Utama** sebelum mulai belajar, lalu jadikan sisanya sebagai kamus cepat kapan pun ketemu istilah asing di materi lain.

**Lompat cepat ke kategori:**
[1. Fondasi Utama](#1-fondasi-utama-wajib-tahu-dulu) · [2. Transmisi & Tren](#2-transmisi--tren-jaringan) · [3. Perangkat & Jenis Jaringan](#3-perangkat--jenis-jaringan) · [4. Mekanisme Switching](#4-mekanisme-switching--wan) · [5. Arsitektur Internet](#5-arsitektur-internet)

---

## 1. Fondasi Utama (Wajib Tahu Dulu)

### Bit
* **Bayangkan seperti:** Sakelar lampu yang cuma punya dua posisi: menyala (`1`) atau mati (`0`).
* **Arti teknis:** Satuan informasi terkecil di komputer. Semua teks, foto, suara, dan video pada akhirnya dipecah menjadi deretan panjang angka `0` dan `1` (*bit stream*).

### Sinyal
* **Bayangkan seperti:** Suara saat berteriak atau kilatan senter di malam hari.
* **Arti teknis:** Wujud fisik (*signal*) berupa gelombang elektromagnetik (listrik, cahaya, atau gelombang radio) yang dipakai untuk membawa data melintasi kabel atau udara.

### Paket
* **Bayangkan seperti:** Buku tebal yang dirobek per halaman, lalu tiap lembar dimasukkan ke amplop kecil berlabel alamat pengirim dan tujuan.
* **Arti teknis:** Potongan kecil data (*packet*) yang dikirim secara mandiri melintasi jaringan, lalu disusun kembali menjadi utuh di perangkat tujuan.

### Bandwidth
* **Bayangkan seperti:** Lebar jalan tol—makin banyak lajurnya, makin banyak mobil yang bisa lewat bersamaan.
* **Arti teknis:** Kapasitas maksimum jalur transmisi untuk mengalirkan data dalam satu detik (umumnya diukur dalam *bps*, *Mbps*, *Gbps*, hingga *Tbps*).

### Latency
* **Bayangkan seperti:** Lama waktu tempuh kurir dari rumahmu sampai ke rumah temanmu.
* **Arti teknis:** Jeda waktu (*delay*) yang dibutuhkan data sejak dikirim hingga tiba di perangkat penerima. Ini berkaitan langsung dengan syarat ketepatan waktu (*Timeliness*).

### Jitter
* **Bayangkan seperti:** Bus yang jadwalnya datang tiap 10 menit, tapi kenyataannya kadang datang 10 menit, kadang 25 menit, lalu 12 menit—bikin tidak nyaman.
* **Arti teknis:** Variasi waktu kedatangan antar-paket (*uneven delay*). Jika *jitter* tinggi, panggilan suara atau video akan terasa patah-patah.

### Protokol
* **Bayangkan seperti:** Peraturan lalu lintas plus bahasa yang disepakati bersama saat dua orang mengobrol.
* **Arti teknis:** Sekumpulan aturan baku (*protocol*) yang mengatur bagaimana perangkat saling menyapa, mengemas data, dan menangani kesalahan agar komunikasi bisa saling dimengerti.

---

## 2. Transmisi & Tren Jaringan

### Telekomunikasi
* **Bayangkan seperti:** Mengobrol dengan orang yang ada di luar jangkauan telingamu menggunakan alat bantu.
* **Arti teknis:** Komunikasi jarak jauh (*tele* = jauh dalam bahasa Yunani), mencakup telepon, telegraf, televisi, hingga jaringan komputer.

### Modem
* **Bayangkan seperti:** Penerjemah yang mengubah tulisan di kertas menjadi kode suara agar bisa lewat jalur telepon, lalu menerjemahkannya kembali di ujung sana.
* **Arti teknis:** Singkatan dari *Modulator-Demodulator*; perangkat yang mengubah data digital komputer menjadi sinyal yang cocok dengan media transmisi (dan sebaliknya).

### Impairments
* **Bayangkan seperti:** Suara bising kendaraan atau dinding tebal yang membuat suara temanmu terdengar samar saat berteriak.
* **Arti teknis:** Segala bentuk gangguan dan distorsi di media transmisi yang membuat sinyal diterima `r(t)` tidak lagi 100% sama dengan sinyal yang dikirim `s(t)`.

### Multiplexing
* **Bayangkan seperti:** Satu jalan tol yang dibagi menjadi beberapa lajur agar banyak mobil bisa melintas secara bersamaan di jalur fisik yang sama.
* **Arti teknis:** Teknik menggabungkan banyak aliran data dari berbagai perangkat agar bisa berbagi satu jalur transmisi yang sama demi menghemat biaya.

### Compression
* **Bayangkan seperti:** Melipat baju rapat-rapat atau memvakumnya agar muat di koper yang lebih kecil.
* **Arti teknis:** Teknik memperkecil ukuran data (*kompresi*) agar bisa dikirim lewat jalur berkapasitas lebih rendah dan lebih murah.

### Overhead
* **Bayangkan seperti:** Berat kardus, lakban, dan *bubble wrap*—bukan barang utamanya, tapi tetap memakan ruang di truk ekspedisi.
* **Arti teknis:** Bit tambahan atau proses ekstra (seperti alamat, kode cek error, dan aturan kontrol) yang bukan isi data utama, tetapi dibutuhkan agar pengiriman berhasil.

### QoS
* **Bayangkan seperti:** Jalur prioritas untuk ambulans agar tidak ikut terjebak macet bersama truk barang.
* **Arti teknis:** Singkatan dari *Quality of Service*; kemampuan jaringan modern untuk menjamin kualitas layanan tertentu, seperti batas maksimum *delay* dan minimum kecepatan (*throughput*) bagi aplikasi penting.

### Convergence
* **Bayangkan seperti:** Dulu butuh 3 alat terpisah (telepon, TV, dan komputer); sekarang semuanya menyatu di satu jalur dan satu perangkat.
* **Arti teknis:** Peleburan jaringan telepon (suara) dan jaringan data (teks, gambar, video) ke dalam satu infrastruktur terpadu berbasis *Internet Protocol* (IP).

---

## 3. Perangkat & Jenis Jaringan

### Host
* **Bayangkan seperti:** Rumah asal pengirim surat atau rumah tujuan penerima surat.
* **Arti teknis:** Perangkat ujung (*end system*) yang terhubung ke jaringan untuk mengirim atau menerima data, seperti PC, laptop, HP, *server*, atau sistem CCTV.

### Switch
* **Bayangkan seperti:** Persimpangan di dalam satu komplek perumahan yang menghubungkan semua rumah di komplek itu.
* **Arti teknis:** Perangkat penghubung yang menyambungkan banyak *host* di dalam satu jaringan lokal (LAN) yang sama.

### Router
* **Bayangkan seperti:** Gerbang tol antar-kota yang membaca alamat tujuan mobil lalu mengarahkannya ke jalan tol yang benar.
* **Arti teknis:** Perangkat penghubung yang menyambungkan dua jaringan atau lebih, membaca alamat tujuan tiap paket, dan memilih rute terbaik menuju jaringan tujuan.

### LAN
* **Bayangkan seperti:** Jalanan di dalam satu sekolah, kantor, atau komplek rumah.
* **Arti teknis:** *Local Area Network*; jaringan berkecepatan tinggi dengan cakupan area kecil (satu gedung/kampus) yang biasanya dimiliki dan dikelola sendiri oleh organisasinya.

### WAN
* **Bayangkan seperti:** Jaringan jalan tol antar-provinsi atau jalur penerbangan antar-negara.
* **Arti teknis:** *Wide Area Network*; jaringan yang mencakup wilayah geografis luas (kota, negara, hingga global) dan umumnya disewa dari perusahaan telekomunikasi (*common carriers*).

### Intranet
* **Bayangkan seperti:** Papan pengumuman internal di dalam kantor yang cuma boleh dilihat oleh pegawai.
* **Arti teknis:** Jaringan internal perusahaan yang memakai teknologi Internet dan Web, tetapi terisolasi dari publik agar data rahasia tetap aman.

### Extranet
* **Bayangkan seperti:** Ruang rapat khusus di kantor yang boleh dimasuki tamu undangan atau pemasok barang tertentu saja.
* **Arti teknis:** Perluasan dari *intranet* perusahaan ke Internet agar pelanggan, mitra bisnis, atau pegawai jarak jauh yang terpilih bisa mengakses data/aplikasi tertentu secara terbatas.

### Internetwork
* **Bayangkan seperti:** Dua komplek perumahan di kota berbeda yang dihubungkan oleh satu jalan penghubung khusus.
* **Arti teknis:** Gabungan dua jaringan atau lebih yang saling terhubung (disebut juga *internet* dengan huruf `i` kecil).

---

## 4. Mekanisme Switching & WAN

### Circuit Switching
* **Bayangkan seperti:** Menyewa satu jalur jalan tol khusus yang ditutup untuk mobil lain selama kamu lewat—lancar terus, tapi boros kalau kamu berhenti di tengah jalan.
* **Arti teknis:** Metode komunikasi yang membangun satu jalur khusus (*dedicated path*) dan memesan penuh *bandwidth*-nya selama sesi berlangsung (contoh: telepon konvensional).

### Packet Switching
* **Bayangkan seperti:** Mengirim barang lewat ekspedisi: barang dipecah jadi kardus kecil dan ikut truk bareng kiriman orang lain.
* **Arti teknis:** Metode komunikasi yang memecah data menjadi paket-paket kecil tanpa memesan jalur khusus, sehingga tiap paket bisa mengambil rute secara mandiri dan tidak memboroskan *bandwidth*.

### Store-and-Forward
* **Bayangkan seperti:** Gudang sortir ekspedisi: satu paket harus diterima utuh dulu, dicek alamatnya di antrean, baru dikirim ke kota berikutnya.
* **Arti teknis:** Mekanisme pada *packet switching* di mana *router* menerima satu paket secara utuh, menyimpannya sementara di antrean (*queue*), lalu meneruskannya ke titik berikutnya.

### Frame Relay
* **Bayangkan seperti:** Kurir ekspres yang tidak lagi memeriksa isi kardus di setiap kota transit karena jalannya sudah mulus dan aman.
* **Arti teknis:** Teknologi WAN penerus *packet switching* awal yang memangkas *overhead* pengecekan error di titik tengah (menggunakan paket ukuran bebas bernama *frames*) agar kecepatan melonjak hingga ~2 Mbps.

### ATM
* **Bayangkan seperti:** Kereta kargo yang semua kontainernya dibuat satu ukuran kecil seragam agar bongkar-muatnya super cepat dan jadwalnya stabil.
* **Arti teknis:** *Asynchronous Transfer Mode* (*cell relay*); evolusi dari *Frame Relay* yang memakai paket berukuran kecil dan tetap (*cells*), mampu melaju di kecepatan Mbps hingga Gbps dengan kanal virtual yang stabil.

---

## 5. Arsitektur Internet

### TCP/IP
* **Bayangkan seperti:** Standar ukuran kontainer kargo sedunia plus aturan pengirimannya, sehingga kapal, kereta, dan truk dari negara mana pun bisa saling oper barang.
* **Arti teknis:** Satu arsitektur/paket protokol utama pembentuk Internet yang dibangun di atas dua protokol kunci: **IP** (mengurus alamat & rute antar-jaringan) dan **TCP** (menjamin data sampai utuh & berurutan).

### IP Address
* **Bayangkan seperti:** Alamat rumah lengkap beserta nomor rumah yang unik agar kurir tidak salah antar.
* **Arti teknis:** Alamat numerik unik yang dimiliki setiap *host* di jaringan dan dicantumkan pada setiap paket IP (*datagram*).

### CPE
* **Bayangkan seperti:** Kotak modem atau *router* Wi-Fi yang terpasang di ruang tamu rumahmu.
* **Arti teknis:** *Customer Premises Equipment*; perangkat telekomunikasi yang berada di lokasi fisik pelanggan (bukan di gedung penyedia layanan).

### Local Loop
* **Bayangkan seperti:** Gang kecil atau kabel terakhir yang menghubungkan rumahmu langsung ke jalan utama.
* **Arti teknis:** Jalur transmisi fisik (*last mile*) yang menghubungkan CPE di rumah/kantor ke fasilitas milik penyedia layanan (kabel tembaga telepon, koaksial, fiber, atau nirkabel).

### CO
* **Bayangkan seperti:** Kantor pos kecamatan tempat semua surat dari rumah-rumah sekitar dikumpulkan pertama kali.
* **Arti teknis:** *Central Office*; fasilitas milik perusahaan telepon tempat kabel-kabel pelanggan berakhir dan perangkat *switching* ditempatkan.

### POP
* **Bayangkan seperti:** Gerbang masuk resmi milik penyedia internet tempat tiket pelanggan diperiksa sebelum boleh masuk ke jaringan mereka.
* **Arti teknis:** *Point of Presence*; titik tepi jaringan ISP (berisi perangkat akses/autentikasi) tempat koneksi dari pelanggan diterima.

### ISP
* **Bayangkan seperti:** Perusahaan layanan antar-jemput internet yang kamu bayar tiap bulan agar rumahmu tersambung ke dunia.
* **Arti teknis:** *Internet Service Provider*; perusahaan penyedia akses Internet yang memberikan *IP address*, penerjemahan nama domain (*name resolution*), dan akses menuju jaringan ISP lain.

### NSP
* **Bayangkan seperti:** Pengelola jalan tol raksasa antar-pulau/antar-negara yang dipakai bersama oleh perusahaan-perusahaan kurir lokal.
* **Arti teknis:** *Network Service Provider*; perusahaan penyedia infrastruktur tulang punggung (*backbone*) berkecepatan tinggi bagi para ISP.

### Peering
* **Bayangkan seperti:** Kesepakatan kerja sama antara dua perusahaan ekspedisi besar agar boleh langsung saling oper paket tanpa memutar jauh.
* **Arti teknis:** Perjanjian formal antar-ISP atau antar-NSP untuk saling menghubungkan jaringan dan bertukar trafik data (bisa langsung via *Private Peering* atau lewat titik kumpul bersama).

### NAP
* **Bayangkan seperti:** Terminal pertukaran kargo raksasa tempat semua perusahaan ekspedisi menaruh truknya untuk saling bertukar paket.
* **Arti teknis:** *Network Access Point*; fasilitas fisik berskala besar tempat jaringan berbagai ISP/NSP bertemu dan saling bertukar trafik melalui *router* masing-masing.

### Backbone
* **Bayangkan seperti:** Jalur tol utama terlebar yang menjadi urat nadi penghubung semua kota besar.
* **Arti teknis:** Jaringan inti berkapasitas sangat tinggi (biasanya memakai kabel optik dan *core router* berkecepatan ratusan Gbps hingga Tbps) yang menghubungkan jaringan-jaringan besar di Internet.

---

> [!WARNING]
> **4 Pasangan Istilah yang Paling Sering Tertukar:**
> * **Latency vs. Jitter:** *Latency* itu **seberapa lama** paket sampai; *Jitter* itu **seberapa tidak stabil** jeda kedatangan antar-paket.
> * **Switch vs. Router:** *Switch* menghubungkan perangkat di **satu jaringan yang sama**; *Router* menghubungkan **satu jaringan ke jaringan lain**.
> * **internet vs. Internet:** Huruf `i` kecil berarti gabungan 2+ jaringan apa saja (*private internet*); huruf `I` besar berarti jaringan global sedunia.
> * **POP vs. NAP:** *POP* adalah pintu masuk **pelanggan ke ISP**; *NAP* adalah tempat pertemuan **antar-ISP/NSP**.

<details>
<summary>Cek Pertanyaan</summary>

1. **Kamu sedang *video call*, lalu gambarnya kadang lancar lalu tiba-tiba membeku dan loncat-loncat. Masalah utamanya lebih dekat ke *Bandwidth* atau *Jitter*?**
   * **Jawab:** **Jitter**, karena waktu kedatangan paket videonya tidak konsisten (*uneven delay*).

2. **Kalau di kantor kamu punya 10 PC yang mau saling berbagi printer di satu ruangan, perangkat penghubung apa yang dipakai: *Switch* atau *Router*?**
   * **Jawab:** **Switch**, karena semuanya masih berada di dalam satu jaringan lokal (LAN) yang sama.

</details>

---

[← Kembali ke Indeks Bab 1](./README.md) | [Selanjutnya: 01. Tren & Kebutuhan Jaringan →](./01-tren-dan-convergence.md)
