[← Kembali ke Indeks Bab 1](./README.md)

# 06. Peta 13 Tugas Komunikasi (*Communications Tasks*)

> \[!NOTE\]
> **Bayangkan seperti ini:** Mengirim paket antar-kota terlihat sederhana dari luar—tinggal taruh di loket lalu sampai. Padahal di balik layar perusahaan ekspedisi, ada 13 divisi berbeda yang bekerja serempak: mulai dari pembungkus kardus, pengatur muatan truk, pemeriksa barang pecah, pencatat alamat, penentu rute, penjaga keamanan, hingga manajer operasional.

---

## Gambaran Visual: 4 Bidang Kerja di Balik Layar

Di buku William Stallings (Tabel 1.1), 13 tugas ini sebenarnya adalah **"daftar isi rahasia"** untuk seluruh bab kuliah selanjutnya. Kamu tidak perlu menghafal rumus teknisnya di Bab 1—cukup pahami peta pembagian tugasnya:

```mermaid
flowchart TB
    ROOT["13 Communications Tasks"]
    ROOT --> G1["1. Media & Sinyal Fisik<br/>Utilization · Interfacing<br/>Signal Generation · Synchronization"]
    ROOT --> G2["2. Kerja Sama & Keandalan<br/>Exchange Management · Error Control<br/>Flow Control · Recovery"]
    ROOT --> G3["3. Navigasi Jaringan<br/>Addressing · Routing"]
    ROOT --> G4["4. Format, Keamanan, & Operasional<br/>Message Formatting · Security<br/>Network Management"]
```

---

## 1. Mengelola Media & Sinyal Fisik

Kelompok ini berurusan langsung dengan bagaimana perangkat menempel ke kabel/udara dan mengirimkan [Sinyal](./00-glosarium.md#sinyal) secara efisien:

1. **Transmission system utilization (Pemanfaatan sistem transmisi):** Memastikan jalur transmisi yang dipakai bersama banyak perangkat digunakan secara efisien. Dilakukan lewat **[Multiplexing](./00-glosarium.md#multiplexing)** (membagi kapasitas satu jalur ke banyak pengguna) dan ***congestion control*** (mencegah jaringan kewalahan oleh lonjakan permintaan).
2. **Interfacing (Antarmuka):** Menghubungkan perangkat secara fisik/elektrik ke sistem transmisi agar komunikasi bisa dimulai.
3. **Signal generation (Pembangkitan sinyal):** Menghasilkan sinyal elektromagnetik dengan bentuk dan intensitas yang tepat agar mampu merambat melewati media sekaligus tetap bisa diterjemahkan kembali sebagai data oleh penerima.
4. **Synchronization (Sinkronisasi):** Menyamakan tempo antara pengirim dan penerima agar penerima tahu persis kapan sebuah sinyal mulai tiba, kapan berakhir, serta berapa durasi setiap elemen sinyalnya.

---

## 2. Mengatur Kerja Sama & Keandalan Pertukaran

Kelompok ini memastikan kedua pihak bisa berkomunikasi dua arah dengan tertib dan datanya tidak rusak:

5. **Exchange management (Manajemen pertukaran):** Mengatur kerja sama komunikasi dua arah—mulai dari membangun koneksi (seperti menekan nomor telepon dan mengangkat gagang), menyepakati apakah kedua pihak boleh mengirim bersamaan atau bergantian, menentukan ukuran data per kiriman, hingga prosedur saat terjadi kendala.
6. **Error detection and correction (Deteksi & koreksi kesalahan):** Mendeteksi dan memperbaiki kesalahan akibat sinyal terdistorsi di perjalanan—wajib ada pada kasus yang tidak menoleransi error, seperti transfer file antar-komputer.
7. **Flow control (Kontrol aliran):** Menjaga ritme agar pengirim tidak membanjiri penerima dengan data yang datang lebih cepat dari kemampuan penerima untuk memproses dan menampungnya.
8. **Recovery (Pemulihan):** Menangani pertukaran data (seperti transaksi *database* atau transfer file) yang terputus total di tengah jalan akibat gangguan sistem—tujuannya melanjutkan dari titik terputus atau mengembalikan status sistem ke kondisi awal sebelum pertukaran dimulai.

---

## 3. Navigasi di Jaringan Multi-Perangkat

Ketika lebih dari dua perangkat berbagi jaringan, sistem butuh peta dan alamat yang jelas:

 9. **Addressing (Pengalamatan):** Mencantumkan identitas tujuan yang unik agar sistem transmisi memastikan data sampai ke perangkat tujuan dan *hanya* ke perangkat tersebut.
10. **Routing (Perutean):** Memilih rute spesifik yang paling tepat untuk dilalui data ketika sistem transmisi berupa jaringan dengan banyak kemungkinan jalur.

---

## 4. Format, Keamanan, & Operasional

Kelompok ini memastikan isi pesan dipahami bersama, terlindungi dari ancaman, dan jaringannya tetap terawat:

11. **Message formatting (Pemformatan pesan):** Kesepakatan antara dua pihak mengenai format representasi data yang dikirim, misalnya kode biner untuk karakter teks.
12. **Security (Keamanan):** Memastikan tiga hal penting: (1) hanya penerima yang sah yang menerima/membaca data, (2) data tidak diubah selama di perjalanan, dan (3) data benar-benar berasal dari pengirim yang diklaim.
13. **Network management (Manajemen jaringan):** Mengonfigurasi sistem, memantau status jaringan, merespons kegagalan atau beban berlebih (*overload*), serta merencanakan ekspansi kapasitas di masa depan.

---

> \[!WARNING\]
> **Dua pasangan istilah yang paling sering tertukar di ujian:**
>
> * **Error Correction vs. Recovery:** *Error correction* memperbaiki **bit data yang cacat/rusak** di tengah jalan. *Recovery* memulihkan **sesi atau status transaksi yang putus total** akibat gangguan sistem.
> * **Flow Control vs. Congestion Control:** *Flow control* melindungi **perangkat penerima** agar tidak kewalahan oleh pengirim yang terlalu cepat. *Congestion control* melindungi **jaringan/jalur transmisi** secara keseluruhan agar tidak macet oleh terlalu banyak lalu lintas data.

<details> <summary>Wawasan Tambahan: Tugas mana yang cocok dikerjakan AI / Machine Learning?</summary>

Prinsip dasarnya: AI unggul di tugas yang penuh **ketidakpastian dan butuh prediksi dinamis**, tetapi tidak cocok menggantikan aturan yang wajib **100% pasti (*deterministic*)**:

* **Sangat cocok untuk AI/ML:** *Network management* (AIOps / prediksi kerusakan), *Security* (deteksi pola serangan baru), *Congestion control* (prediksi kemacetan sebelum terjadi), dan *Routing* dinamis.
* **Wilayah riset aktif (5G/6G):** *Signal generation* dan *Error correction* di gelombang nirkabel yang penuh pantulan acak (*Neural Receiver*).
* **Tetap wajib aturan kaku (bukan AI):** *Addressing* (alamat tidak boleh ditebak-tebak), *Interfacing*, *Synchronization* (butuh kecepatan level nanodetik), *Exchange management*, dan *Message formatting*.

</details>

<details> <summary>Cek Pertanyaan</summary>

1. **Saat kamu mengunduh file besar lalu koneksi internet terputus di 80%, aplikasi *download manager* menyimpan progresnya agar nanti bisa langsung lanjut dari 80% tanpa mengulang dari 0%. Tugas komunikasi apa yang sedang bekerja: *Error Correction* atau *Recovery*?**

   * **Jawab:** **Recovery**, karena sistem memulihkan sesi pertukaran yang terputus di tengah jalan akibat gangguan.

2. **Sebuah server super cepat mengirim data ke HP lama yang prosesornya lambat. Mekanisme apa yang menahan laju server agar HP tidak kewalahan?**

   * **Jawab:** **Flow control**.

</details>

---

**3 Hal Wajib Ingat:**

1. Di balik model komunikasi yang sederhana, terdapat **13 tugas komunikasi** yang terbagi dalam 4 bidang: **Media & Sinyal**, **Kerja Sama & Keandalan**, **Navigasi Jaringan**, serta **Format, Keamanan, & Manajemen**.
2. Bedakan dengan jelas antara **Error correction** (perbaiki bit rusak) vs. **Recovery** (pulihkan sesi putus), serta **Flow control** (lindungi penerima) vs. **Congestion control** (lindungi jaringan).
3. **Security** di buku Stallings diposisikan di sini sebagai tugas operasional untuk menjamin kerahasiaan, keutuhan data, dan keaslian pengirim.

[← Sebelumnya: 05. Mekanisme Switching](./05-mekanisme-switching.md) | [Selanjutnya: 07. Internet & Arsitekturnya →](./07-internet-dan-arsitektur.md)
