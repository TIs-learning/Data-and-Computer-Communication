[← Kembali ke Indeks Bab 1](./README.md)

# 03. Model Komunikasi Data & Transmisi Informasi

> [!NOTE]
> **Bayangkan seperti ini:** Tulisan di kertas tidak bisa langsung terbang melewati kabel telepon ke kota lain. Harus ada "mesin penerjemah" di sisi pengirim yang mengubah tulisan jadi suara/listrik agar bisa jalan lewat kabel, lalu mesin penerjemah lagi di sisi penerima untuk mengubahnya balik jadi tulisan—dan biar ongkos sewa kabelnya murah, jalurnya dipakai bareng atau barangnya dilipat dulu.

---

## Gambaran Visual: 5 Blok Mesin Komunikasi

Di file 02, kita melihat pengirim sebagai satu kotak (*Sender*) dan penerima sebagai satu kotak (*Receiver*). Di sini kita **memperbesar (*zoom in*)** cara kerja mesinnya: sisi pengirim dibelah menjadi **Source + Transmitter**, dan sisi penerima dibelah menjadi **Receiver + Destination**.

```mermaid
flowchart LR
    subgraph SRC["Source System (Pengirim)"]
        A["1. Source<br/>(Misal: PC)"] --> B["2. Transmitter<br/>(Misal: Modem)"]
    end
    B --> C["3. Transmission System<br/>(Kabel / Jaringan Telepon)"]
    subgraph DST["Destination System (Penerima)"]
        D["4. Receiver<br/>(Misal: Modem)"] --> E["5. Destination<br/>(Misal: Server)"]
    end
    C --> D
```

* **Source (Sumber):** Perangkat yang menghasilkan data mentah (misalnya PC atau telepon).
* **Transmitter (Pemancar):** Mengubah dan mengodekan (*encode*) data dari *source* menjadi [Sinyal](./00-glosarium.md#sinyal) elektromagnetik yang sanggup melintasi jalur transmisi (contoh: [Modem](./00-glosarium.md#modem) mengubah deretan bit PC menjadi sinyal analog untuk jalur telepon).
* **Transmission System (Sistem Transmisi):** Jalur fisik yang menghubungkan keduanya—bisa berupa satu kabel tunggal atau jaringan besar yang rumit.
* **Receiver (Penerima Sinyal):** Menangkap sinyal dari jalur transmisi dan menerjemahkannya kembali ke bentuk yang bisa dibaca perangkat tujuan.
* **Destination (Tujuan Akhir):** Menerima dan menggunakan data akhir dari *receiver*.

---

## 1. Perjalanan Data Menjadi Sinyal (6 Tahap)

Bagaimana tepatnya teks yang kamu ketik bisa berpindah lewat kabel dan muncul lagi di layar orang lain? Ikuti 6 langkah perubahannya:

```mermaid
flowchart LR
    A["1. Pesan asli<br/>m (Teks)"] --> B["2. Input data<br/>g(t) (Deretan Bit)"]
    B -->|"Transmitter"| C["3. Sinyal kirim<br/>s(t) (Sinyal Analog/EM)"]
    C -->|"Kena gangguan<br/>(Impairments)"| D["4. Sinyal tiba<br/>r(t)"]
    D -->|"Receiver<br/>(Estimasi)"| E["5. Output data<br/>g'(t) (Deretan Bit)"]
    E --> F["6. Pesan akhir<br/>m' (Teks)"]
```

1. **Input information (`m`):** Pesan asli yang kamu buat (misal teks email diketik lewat *keyboard*).
2. **Input data (`g(t)`):** Teks ditampung sementara di memori sebagai deretan [Bit](./00-glosarium.md#bit), lalu dikirim ke *transmitter* sebagai rangkaian perubahan tegangan listrik (*digital bit stream*).
3. **Transmitted signal (`s(t)`):** *Transmitter* mengubah `g(t)` menjadi sinyal elektromagnetik `s(t)` yang cocok dengan media transmisi.
4. **Received signal (`r(t)`):** Selama melintasi media, sinyal `s(t)` pasti terkena gangguan ([Impairments](./00-glosarium.md#impairments)) seperti distorsi atau *noise*. Akibatnya, sinyal yang tiba `r(t)` hampir selalu sedikit berbeda dari `s(t)`.
5. **Output data (`g'(t)`):** *Receiver* berusaha **menebak/mengestimasi** kembali bentuk asli `s(t)` berdasarkan sinyal `r(t)` dan pengetahuannya tentang sifat media, menghasilkan deretan bit `g'(t)`.
6. **Output information (`m'`):** Data ditampung sementara di memori tujuan, dicek jika ada kesalahan, lalu ditampilkan ke layar atau printer sebagai pesan `m'`.

### Perbandingan Nyata: Email vs. Telepon Biasa

| Aspek | Email (Teks / Digital) | Telepon Konvensional (Suara / Analog) |
| :--- | :--- | :--- |
| **Bentuk `m` & `g(t)`** | Teks diubah jadi deretan bit `g(t)`, lalu dimodifikasi *transmitter* jadi `s(t)`. | Gelombang suara diubah mikrofon jadi sinyal listrik langsung tanpa modifikasi (`g(t) = s(t)`). |
| **Saat Terkena Gangguan** | Tujuan mengecek error dan bekerja sama dengan sumber (minta kirim ulang) sampai data bebas error. | Sinyal `r(t)` langsung diubah balik jadi gelombang suara **tanpa koreksi error**. |
| **Hasil Akhir (`m'`)** | **Persis sama** dengan pesan asli (`m' = m`). | **Tidak persis sama** (`m' ≠ m`), tapi umumnya tetap jelas didengar telinga manusia (`m' ≈ m`). |

---

## 2. Memilih Media Transmisi (*Transmission Media*)

Bagi perusahaan, urusan utama jalur transmisi adalah: **kapasitas cukup, keandalan bisa diterima, dan biaya seminimal mungkin.** Jalur di dalam gedung ditentukan sendiri oleh perusahaan, sedangkan jalur jarak jauh umumnya ditentukan oleh perusahaan telekomunikasi (*carrier*).

Empat media transmisi yang paling umum digunakan:
1. **Twisted-pair** (kabel pasangan terpilin, contoh: kabel telepon & kabel LAN).
2. **Coaxial cable** (kabel koaksial, contoh: jalur TV kabel).
3. **Optical fiber** (kabel serat optik).
4. **Wireless** (gelombang mikro darat / *terrestrial microwave* & satelit).

Di antara keempatnya, **dua media yang paling mendorong evolusi komunikasi modern** adalah:

* **Serat Optik (*Fiber Optic*):**
  * Harganya anjlok drastis (lebih dari 10 kali lipat lebih murah dalam satu dekade) sementara kapasitasnya melonjak luar biasa hingga kapasitas kanal terasa nyaris gratis.
  * Mendominasi jalur jarak jauh dan tulang punggung Internet berkecepatan tertinggi.
  * **Sangat aman (sulit disadap)** sehingga makin sering dipakai juga di dalam gedung kantor dan [LAN](./00-glosarium.md#lan), sekaligus memicu kemajuan teknologi *switching* dan manajemen jaringan.
* **Nirkabel (*Wireless*):**
  * Didorong oleh kebutuhan **mobilitas** yang merangkum dua konsep besar:
    1. *Universal personal telecommunications:* Satu akun pribadi bisa mengakses sistem komunikasi apa pun, di mana saja dan kapan saja secara global.
    2. *Universal access to communications:* Satu perangkat favorit (laptop, *smartphone*, tablet) bisa terhubung lancar baik di kantor, di jalan, di pesawat, bus, maupun kereta.
  * *Wireless LAN* (Wi-Fi) dan perangkat seluler mendongkrak produktivitas di level individu, tim kerja, hingga seluruh perusahaan.

---

## 3. Teknik Komunikasi & Trik Hemat Biaya Jalur

Mengirim data tidak cukup hanya "memasukkan sinyal ke kabel". Ada dua kelompok teknik tambahan yang wajib bekerja agar transmisi andal sekaligus hemat biaya:

### A. Teknik Komunikasi (*Communication Techniques*)
* **Encoding:** Memilih cara paling tepat untuk mengubah data menjadi sinyal elektromagnetik (pilihan teknik ini langsung memengaruhi kecepatan dan ketahanan terhadap error).
* **Interface & Kerja Sama:** Kesepakatan antarmuka antara perangkat dengan media.
* **Data Link Control Protocol:** Protokol khusus yang mengatur laju aliran data (*flow control*) serta memulihkan data yang hilang atau rusak (*error control*).

### B. Efisiensi Transmisi (*Transmission Efficiency*)
Meski harga teknologi terus turun, **sewa layanan transmisi tetap menjadi pos biaya terbesar** dalam anggaran jaringan perusahaan. Karena itu, dipakai dua jurus utama untuk menghemat kapasitas (bisa dipakai terpisah atau digabung):

| Teknik Hemat | Bayangkan Seperti... | Cara Kerja & Varian di Buku |
| :--- | :--- | :--- |
| **[Multiplexing](./00-glosarium.md#multiplexing)** | Satu bus besar dipakai bersama oleh 40 penumpang supaya patungan ongkos jauh lebih murah. | Banyak perangkat berbagi satu jalur transmisi yang sama. Tiga teknik utamanya: **Frequency Division**, **Synchronous Time Division**, dan **Statistical Time Division**. |
| **[Compression](./00-glosarium.md#compression)** | Memvakum baju agar muat masuk ke koper ukuran kecil. | Memeras ukuran data agar kebutuhan trafik tetap bisa lewat di jalur berkapasitas lebih rendah dan lebih murah. |

<details>
<summary>Peta ke Bab Selanjutnya di Buku Stallings</summary>

Subbab 1.3 di buku sebenarnya adalah "trailer" untuk seluruh Bagian Dua (*Data Communications*):
* **Bab 3 & 4:** Sifat gelombang sinyal elektromagnetik & perbandingan lengkap media transmisi (biaya, performa, aplikasi).
* **Bab 5 – 7:** Teknik *encoding*, antarmuka perangkat-media, dan protokol *data link control*.
* **Bab 8:** Pembahasan mendalam tiga jenis *multiplexing* dan teknik kompresi data.

</details>

---

> [!WARNING]
> **Dua hal yang sering bikin salah paham di topik ini:**
> * **Arti tanda aksen pada `g'(t)` dan `m'`:** Hurufnya sendiri bebas, tapi tanda aksen (`'`) di sisi penerima punya makna penting—media transmisi tidak pernah 100% bebas gangguan, sehingga data di ujung penerima selalu berstatus **hasil estimasi/rekonstruksi** dari data aslinya.
> * **Istilah "Receiver" yang punya 2 makna:** Di diagram 5 komponen (file 02), *Receiver* berarti keseluruhan perangkat tujuan (PC/TV). Di diagram 5 blok (file 03), *Receiver* hanya merujuk ke alat penerjemah sinyalnya (misal modem), sedangkan perangkat ujungnya disebut **Destination**.

<details>
<summary>Cek Pertanyaan</summary>

1. **Kenapa sinyal yang diterima `r(t)` hampir tidak pernah 100% sama dengan sinyal yang dikirim `s(t)`?**
   * **Jawab:** Karena selama melewati media transmisi, sinyal selalu mengalami gangguan fisik (*impairments*) seperti distorsi atau *noise*.

2. **Sebuah perusahaan ingin menekan tagihan sewa jalur transmisi jarak jauh yang mahal tanpa mengurangi jumlah data yang dikirim antar-cabang. Dua teknik efisiensi apa yang bisa dipakai?**
   * **Jawab:** **Multiplexing** (membagi satu jalur untuk dipakai banyak perangkat bersama) dan **Compression** (memperkecil ukuran datanya sebelum dikirim).

</details>

---

**3 Hal Wajib Ingat:**
1. Model komunikasi memecah pengirim menjadi **Source + Transmitter** dan penerima menjadi **Receiver + Destination**, dengan **Transmission System** di tengahnya.
2. Sinyal selalu berubah akibat gangguan di media (`s(t) → r(t)`), sehingga sistem digital (email) melakukan koreksi agar `m' = m`, sedangkan telepon analog tidak.
3. **Fiber optik** (kapasitas raksasa, sulit disadap) dan **Wireless** (mobilitas) adalah pendorong utama media transmisi, sementara **Multiplexing** dan **Compression** adalah kunci menghemat biaya jalur.

[← Sebelumnya: 02. Dasar Komunikasi Data](./02-dasar-komunikasi-data.md) | [Selanjutnya: 04. Mengenal Jaringan →](./04-mengenal-jaringan.md)
