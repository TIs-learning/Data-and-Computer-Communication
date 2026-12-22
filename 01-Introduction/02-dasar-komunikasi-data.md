[← Kembali ke Indeks Bab 1](./README.md)

# 02. Dasar Komunikasi Data, Komponen, & Arah Aliran Data

> [!NOTE]
> **Bayangkan seperti ini:** Dua orang ingin mengobrol dari kamar berbeda. Supaya obrolannya berhasil, harus ada yang bicara, ada yang mendengar, ada pesan yang disampaikan, ada perantara (udara/kabel), ada bahasa yang sama, dan jelas apakah mereka bicara bergantian atau boleh bersamaan.

---

## Gambaran Visual: 5 Komponen yang Bekerja Sama

```mermaid
flowchart LR
    P1["Protokol<br/>Rule 1, Rule 2, ..., Rule n"] -.- S["Sender<br/>(Pengirim)"]
    S -->|"Message (Pesan)<br/>lewat Transmission Medium"| R["Receiver<br/>(Penerima)"]
    R -.- P2["Protokol<br/>Rule 1, Rule 2, ..., Rule n"]
```

---

## 1. Apa Itu Komunikasi Data?

Sebelum masuk ke teknisnya, pahami dulu tiga istilah pondasi ini:

* **[Telekomunikasi](./00-glosarium.md#telekomunikasi):** Komunikasi jarak jauh (*tele* = jauh dalam bahasa Yunani), meliputi telepon, telegraf, televisi, hingga jaringan komputer.
* **Data:** Informasi yang disajikan dalam bentuk apa pun yang disepakati bersama oleh pihak pembuat dan penggunanya.
* **Komunikasi Data:** Pertukaran data antara dua perangkat melalui suatu media transmisi.

Inti dari seluruh mata kuliah ini dirangkum dalam satu kalimat terkenal dari **Claude Shannon** (*The Mathematical Theory of Communication*):

> *"The fundamental problem of communication is that of reproducing at one point either **exactly** or **approximately** a message selected at another point."*

Kenapa ada dua pilihan—**persis sama (*exactly*)** atau **mendekati (*approximately*)**?
* **Harus persis sama (*exactly*):** Saat mengirim file kode program, dokumen, atau teks email. Salah satu bit saja bisa membuat file rusak atau maknanya berubah.
* **Cukup mendekati (*approximately*):** Saat menelepon suara (*voice*). Gelombang suara yang sampai tidak perlu 100% identik secara fisik; selama telinga manusia masih bisa memahami ucapan lawan bicara, komunikasi dianggap berhasil.

---

## 2. Empat Syarat Sistem Komunikasi Data yang Efektif

Sebuah sistem komunikasi data baru dianggap bekerja efektif jika memenuhi 4 karakteristik utama berikut:

| Karakteristik | Bayangkan Seperti... | Penjelasan Teknis |
| :--- | :--- | :--- |
| **1. Delivery** *(Pengiriman)* | Surat sampai ke rumah yang benar, tidak nyasar ke tetangga. | Sistem harus mengirim data ke tujuan yang tepat—hanya diterima oleh perangkat atau pengguna yang dituju. |
| **2. Accuracy** *(Akurasi)* | Isi surat tidak luntur, robek, atau berubah hurufnya di jalan. | Data harus sampai secara akurat. Data yang berubah selama transmisi dan tidak dikoreksi menjadi tidak berguna. |
| **3. Timeliness** *(Ketepatan Waktu)* | Berita darurat sampai sebelum kejadiannya selesai. | Data harus tiba tepat waktu (berkaitan dengan [Latency](./00-glosarium.md#latency)). Untuk audio/video, butuh ***real-time* transmission**—dikirim seiring diproduksi, dalam urutan yang sama, tanpa jeda signifikan. |
| **4. [Jitter](./00-glosarium.md#jitter)** *(Konsistensi Jeda)* | Bus datang teratur tiap 10 menit, bukan kadang 10 menit lalu tiba-tiba 25 menit. | Variasi waktu kedatangan antar-[Paket](./00-glosarium.md#paket) (*uneven delay*). Contoh: paket video dikirim tiap **30 ms**, tapi sebagian tiba dengan *delay* **30 ms** dan sebagian **40 ms** → kualitas video jadi patah-patah. |

<details>
<summary>Kenapa 4 syarat ini penting (dan di mana posisi Security)?</summary>

1. **Menentukan kompromi (*trade-off*) aplikasi:**
   * Email & transfer file memprioritaskan **Delivery** dan **Accuracy** secara mutlak (telat beberapa detik tidak masalah).
   * Panggilan suara & *video call* memprioritaskan **Timeliness** dan **Jitter** agar tetap lancar *real-time* (lebih baik satu paket rusak dilewati daripada percakapan berhenti total).
2. **Kenapa *Security* tidak masuk daftar ini?**
   * Keempat syarat ini murni mengukur **efektivitas mekanis** dalam memindahkan pesan (gangguan alami/teknis yang tidak disengaja).
   * *Security* berurusan dengan **ancaman manusia yang disengaja** (penyadapan/pemalsuan) dan diposisikan sebagai salah satu *Communications Tasks* (dibahas di file [06. Tugas Komunikasi](./06-tugas-komunikasi.md) & [08. Catatan Kritis](./08-catatan-kritis-dan-minilab.md)).

</details>

---

## 3. Lima Komponen Utama Komunikasi Data

Agar komunikasi data benar-benar bisa terjadi, lima komponen ini wajib hadir bersamaan:

1. **Message (Pesan):** Informasi/data yang ingin dikomunikasikan. Bentuk populernya meliputi teks, angka, gambar, audio, dan video.
2. **Sender (Pengirim):** Perangkat yang mengirimkan pesan (komputer, *workstation*, telepon, kamera video, dll.).
3. **Receiver (Penerima):** Perangkat yang menerima pesan (komputer, *workstation*, telepon, televisi, dll.).
4. **Transmission Medium (Media Transmisi):** Jalur fisik yang dilalui pesan dari pengirim ke penerima (kabel *twisted-pair*, kabel serat optik, atau gelombang radio).
5. **[Protocol](./00-glosarium.md#protokol) (Protokol):** Sekumpulan aturan (`Rule 1, Rule 2, ..., Rule n`) yang mengatur jalannya komunikasi dan menjadi kesepakatan bersama antara perangkat yang berkomunikasi.

> [!TIP]
> **Tanpa protokol, koneksi fisik tidak ada gunanya.** Dua komputer yang tersambung kabel tanpa protokol sama seperti dua orang yang tersambung telepon, tetapi satu bicara bahasa Indonesia dan satu lagi bicara bahasa Jepang tanpa aturan kapan giliran berbicara.

---

## 4. Arah Aliran Data (*Data Flow*)

Saat dua perangkat terhubung pada satu jalur (*link*), ada tiga cara menentukan arah aliran datanya:

```mermaid
flowchart LR
    subgraph S["a. Simplex (1 Arah)"]
        direction LR
        M1["Mainframe"] -->|"Arah data"| M2["Monitor"]
    end
    subgraph H["b. Half-duplex (2 Arah Bergantian)"]
        direction LR
        H1["Station A"] -->|"Waktu 1"| H2["Station B"]
        H2 -->|"Waktu 2"| H1
    end
    subgraph F["c. Full-duplex (2 Arah Bersamaan)"]
        direction LR
        F1["Station A"] <-->|"Arah data sepanjang waktu"| F2["Station B"]
    end
```

| Mode | Cara Kerja | Contoh di Slide & Sehari-hari |
| :--- | :--- | :--- |
| **Simplex** | Satu arah saja (*unidirectional*), seperti jalan satu arah. Hanya satu perangkat yang bisa mengirim; perangkat lainnya hanya bisa menerima. | *Mainframe* → Monitor, *keyboard* → layar, siaran TV/radio. |
| **Half-duplex** | Dua arah secara **bergantian**. Kedua perangkat bisa mengirim dan menerima, tetapi **tidak pada waktu yang bersamaan** (*time 1* satu arah, *time 2* arah sebaliknya). | *Walkie-talkie* (harus bergantian bicara agar tidak bertabrakan). |
| **Full-duplex** *(duplex)* | Dua arah secara **bersamaan**. Kedua perangkat dapat mengirim dan menerima data pada saat yang sama sepanjang waktu. | Panggilan telepon (kedua orang bisa bicara dan mendengar bersamaan). |

---

> [!WARNING]
> **Dua jebakan yang paling sering bikin bingung:**
> * **Timeliness vs. Jitter:** *Timeliness* menanyakan **"seberapa cepat paket sampai?"**, sedangkan *Jitter* menanyakan **"apakah jarak kedatangan antar-paketnya stabil?"**. Koneksi dengan *delay* 20 ms yang meloncat-loncat ke 90 ms punya *jitter* buruk.
> * **Hati-hati saat lanjut ke file 03:** Di sini pengirim disebut 1 kotak (*Sender*) dan penerima 1 kotak (*Receiver*). Nanti di model teknis (file 03), *Sender* akan dibelah jadi `Source + Transmitter`, dan *Receiver* dibelah jadi `Receiver + Destination`.

<details>
<summary>Cek Pertanyaan</summary>

1. **Kamu mengirim file `.zip` tugas kuliah ke temanmu. Menurut prinsip Claude Shannon, reproduksi pesan di laptop temanmu harus bersifat *exactly* atau *approximately*?**
   * **Jawab:** ***Exactly*** (harus persis sama bit demi bit, kalau tidak filenya akan korup dan gagal diekstrak).

2. **Dalam percakapan lewat *walkie-talkie*, kamu harus menekan tombol bicara lalu melepasnya agar temanmu bisa membalas. Mode *Data Flow* apa yang sedang dipakai?**
   * **Jawab:** **Half-duplex**, karena kedua pihak bisa mengirim dan menerima, tetapi harus bergantian (tidak bisa di waktu yang sama).

</details>

---

**3 Hal Wajib Ingat:**
1. Tujuan komunikasi data adalah mereproduksi pesan di titik lain secara **persis** (file/teks) atau **mendekati** (suara), diukur lewat 4 syarat: **Delivery, Accuracy, Timeliness, dan Jitter**.
2. Komunikasi data wajib punya **5 komponen**: *Message, Sender, Receiver, Transmission Medium*, dan **Protocol** (aturan main bersama).
3. Arah aliran data terbagi menjadi **Simplex** (1 arah), **Half-duplex** (2 arah bergantian), dan **Full-duplex** (2 arah bersamaan).

[← Sebelumnya: 01. Tren & Convergence](./01-tren-dan-convergence.md) | [Selanjutnya: 03. Model Komunikasi & Transmisi →](./03-model-komunikasi-dan-transmisi.md)
