[← Kembali ke Indeks Bab 1](./README.md)

# 05. Mekanisme Switching: Circuit, Packet, Frame Relay, & ATM

> [!NOTE]
> **Bayangkan seperti ini:** Kamu mau mengirim barang dari Jakarta ke Surabaya. Ada dua cara: **sewa 1 lajur jalan tol khusus yang ditutup untuk orang lain** (lancar tanpa macet, tapi rugi saat kamu berhenti) atau **pecah barang jadi banyak kardus kecil** yang ikut truk ekspedisi bareng kiriman orang lain (jauh lebih hemat dan jalanan tidak pernah kosong percuma).

---

## Gambaran Visual: Circuit Switching vs. Packet Switching

Di jaringan [WAN](./00-glosarium.md#wan), data melintasi banyak titik perantara (*switching nodes*). Perbedaan mendasar kedua cara memindahkan data terlihat jelas di alur berikut:

```mermaid
flowchart LR
    subgraph CS["a. Circuit Switching (1 Jalur Khusus Dipesan Penuh)"]
        direction LR
        A1["Pengirim"] === N1["Node 1"] === N2["Node 2"] === B1["Penerima"]
    end
    subgraph PS["b. Packet Switching (Pecah Jadi Paket & Beda Rute)"]
        direction LR
        A2["Pengirim"] -->|"Paket 1, 2"| P1["Router Atas"] --> B2["Penerima"]
        A2 -->|"Paket 3, 4"| P2["Router Bawah"] --> B2
    end
```

---

## 1. Circuit Switching (Jalur Khusus)

Pada **[Circuit Switching](./00-glosarium.md#circuit-switching)**, jaringan membangun satu **jalur komunikasi khusus (*dedicated path / circuit*)** antara pengirim dan penerima melalui *node-node* jaringan selama percakapan berlangsung.

* **Cara kerja:** Jalur tersebut berupa rangkaian sambungan fisik yang saling terhubung, dengan satu kanal logis yang dipesan khusus pada setiap sambungannya. Tugas *switch* hanya mengaktifkan jalur saat koneksi dimulai dan menonaktifkannya saat selesai.
* **Kelebihan:** Begitu jalur aktif, data langsung mengalir kontinu secepat mungkin dan diteruskan di tiap *node* tanpa penundaan (*without delay*).
* **Kekurangan:** Terjadi **pemborosan [Bandwidth](./00-glosarium.md#bandwidth)** (*bandwidth wastage*). Meski kedua pihak sedang diam dan tidak mengirim data apa pun, kapasitas jalur yang sudah dipesan tetap menganggur dan tidak bisa dipakai orang lain.
* **Contoh klasik:** Jaringan telepon konvensional (termasuk telepon koin zaman dulu—mau bicara atau diam, jalur dan koin tetap terpakai penuh).

---

## 2. Packet Switching (Pecah Jadi Paket)

Pada **[Packet Switching](./00-glosarium.md#packet-switching)**, sistem **tidak perlu memesan** kapasitas jalur secara khusus di awal. Sebagai gantinya, data dipecah menjadi potongan-potongan kecil yang mandiri, disebut **[Paket](./00-glosarium.md#paket)** (*packets*).

* **Bergerak mandiri:** Alih-alih aliran data yang menyambung terus-menerus, komunikasi terjadi lewat pertukaran paket-paket individual (misal paket 1, 2, 3, 4). Tiap paket berjalan secara independen dan bahkan bisa melewati rute yang berbeda-beda menuju tujuan.
* **Mekanisme [Store-and-Forward](./00-glosarium.md#store-and-forward):** Setiap [Router](./00-glosarium.md#router) di tengah jaringan memiliki antrean (*queue*). Saat satu paket tiba, *router* menerima seluruh isi paketnya dulu, menyimpannya sebentar (*store*), lalu meneruskannya (*forward*) ke *node* berikutnya.
* **Kenapa cocok untuk komputer?** Trafik komputer bersifat *bursty* (meledak sebentar saat memuat halaman atau mengirim file, lalu diam lama saat pengguna membaca). Celah kosong di antara paketmu bisa langsung dimanfaatkan oleh paket milik pengguna lain sehingga tidak ada kapasitas yang terbuang.
* **Contoh utama:** Komunikasi antar-komputer dan jaringan Internet.

---

## 3. Perbandingan Circuit Switching vs. Packet Switching

| Aspek | Circuit Switching | Packet Switching |
| :--- | :--- | :--- |
| **Jalur Fisik** | Ada jalur fisik khusus antara sumber dan tujuan. | Tidak ada jalur fisik khusus yang didedikasikan. |
| **Rute Data** | Semua data/paket melewati jalur yang sama persis. | Tiap paket bergerak secara independen (bisa lewat rute berbeda). |
| **Reservasi Bandwidth** | Memesan (*reserve*) seluruh *bandwidth* di awal. | Tidak memesan *bandwidth* di awal. |
| **Efisiensi Bandwidth** | Terjadi pemborosan (*bandwidth wastage*). | Tidak ada pemborosan *bandwidth*. |
| **Store-and-Forward** | Tidak mendukung *store-and-forward*. | Mendukung transmisi *store-and-forward*. |

---

## 4. Evolusi Teknologi WAN: Frame Relay & ATM *(Buku Stallings 1.4)*

**Kenapa *Packet Switching* generasi awal perlu berevolusi?**
*Packet switching* awal dibuat saat jalur transmisi jarak jauh masih sering mengalami error. Akibatnya, sistem menumpuk banyak **[Overhead](./00-glosarium.md#overhead)**—berupa bit tambahan dan pemrosesan berulang di tiap *node* tengah—untuk mendeteksi dan memperbaiki error. Ketika kualitas kabel modern makin andal (tingkat error sangat rendah), pengecekan berulang di tengah jalan justru tidak perlu dan membuang banyak kapasitas.

Dari masalah *overhead* itulah lahir dua evolusi WAN penting:

```mermaid
flowchart LR
    A["Packet Switching Awal<br/>(~64 kbps, overhead besar)"] -->|"Pangkas cek error di tengah<br/>(pakai frames ukuran bebas)"| B["Frame Relay<br/>(hingga ~2 Mbps)"]
    B -->|"Pakai cells ukuran kecil & tetap<br/>+ kanal virtual stabil"| C["ATM / Cell Relay<br/>(puluhan Mbps – Gbps)"]
    C -->|"Digantikan standar<br/>era modern"| D["Gigabit Ethernet & IP"]
```

### A. [Frame Relay](./00-glosarium.md#frame-relay)
* **Ide utamanya:** Memangkas hampir seluruh *overhead* kontrol error di *node-node* perantara dan menyerahkan pengecekan error ke perangkat ujung (*end systems*).
* **Ukuran paket:** Menggunakan paket berukuran **variabel** (tidak tetap) yang disebut ***frames***.
* **Dampak:** Jika *packet switching* awal dirancang di kisaran **64 kbps**, *Frame Relay* sanggup beroperasi efisien hingga **2 Mbps**.

### B. [ATM](./00-glosarium.md#atm) (*Asynchronous Transfer Mode* / *Cell Relay*)
* **Puncak evolusi dua dunia:** ATM bisa dipandang sebagai penerus *Frame Relay* sekaligus evolusi dari *Circuit Switching*.
* **Ukuran paket tetap:** Jika *Frame Relay* memakai *frames* berukuran bebas, ATM memakai paket kecil berukuran **tetap** yang disebut ***cells***. Ukuran yang seragam ini memangkas *overhead* pemrosesan lebih jauh lagi sehingga mampu melaju di kecepatan **puluhan/ratusan Mbps hingga Gbps**.
* **Rasa *Circuit Switching* di atas *Packet Switching*:** Jika *circuit switching* hanya menyediakan sirkuit dengan laju data kaku, ATM mampu mendefinisikan banyak **kanal virtual (*virtual channels*)** yang laju datanya ditentukan secara dinamis sesuai permintaan—cukup efisien untuk menghadirkan laju data konstan meski memakai teknik *packet switching*.

> [!TIP]
> **Status di era sekarang:** Meskipun ATM dan sebagian *Frame Relay* masih dipakai di beberapa infrastruktur lama, keduanya secara bertahap telah digantikan oleh layanan berbasis **Gigabit Ethernet** dan **Internet Protocol (IP)**.

---

> [!WARNING]
> **Dua hal yang sering bikin salah kaprah di topik ini:**
> * **Telepon koin vs. kabel *hotline* permanen:** Telepon koin termasuk *circuit switching* karena jalurnya dibangun sementara selama panggilan lalu dilepas lagi oleh *switch*. Jika dua ruangan disambung satu kabel permanen tanpa pernah diputus-sambung ke pihak lain, itu jalur khusus permanen (*dedicated point-to-point*), bukan *switching*.
> * **"Paket terselip" di *Packet Switching* bukan otomatis penyadapan:** Di jalur bersama, paketmu memang berjalan berselang-seling dengan paket pengguna lain secara normal (dan tidak akan tertukar karena tiap paket punya label alamat). Yang berbahaya adalah serangan siber seperti ***Packet Sniffing*** (mengintip pasif) dan ***Packet Injection / Spoofing*** (menyisipkan paket palsu secara aktif).

<details>
<summary>Cek Pertanyaan</summary>

1. **Kenapa *Frame Relay* bisa jauh lebih cepat dibanding *packet switching* generasi awal padahal sama-sama memecah data jadi potongan?**
   * **Jawab:** Karena *Frame Relay* memangkas sebagian besar *overhead* pengecekan error di *node* perantara (memanfaatkan kualitas kabel modern yang jarang error) dan menyerahkan pemeriksaan error ke perangkat ujung.

2. **Apa perbedaan fisik paling mencolok antara potongan data pada *Frame Relay* dan pada *ATM*?**
   * **Jawab:** *Frame Relay* memakai potongan data berukuran **variabel** (*frames*), sedangkan *ATM* memakai potongan data kecil berukuran **tetap** (*cells*).

</details>

---

**3 Hal Wajib Ingat:**
1. **Circuit Switching** memesan 1 jalur khusus penuh (tanpa *delay*, tapi boros *bandwidth*); **Packet Switching** memecah data jadi paket mandiri dengan mekanisme **store-and-forward** (hemat *bandwidth*, standar Internet).
2. **Frame Relay** (pakai *frames* ukuran bebas) dan **ATM** (pakai *cells* ukuran tetap + kanal virtual) lahir untuk memangkas *overhead* kontrol error agar kecepatan WAN melonjak.
3. Di jaringan modern, peran *Frame Relay* dan *ATM* kini berangsur digantikan oleh **Gigabit Ethernet** dan **IP**.

[← Sebelumnya: 04. Mengenal Jaringan](./04-mengenal-jaringan.md) | [Selanjutnya: 06. Tugas Komunikasi →](./06-communications-tasks.md)
