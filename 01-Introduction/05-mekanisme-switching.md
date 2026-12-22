[← Kembali ke Indeks Bab 1](./README.md)

# 04. Mengenal Jaringan: Perangkat, Koneksi, LAN, WAN, & Internetwork

> [!NOTE]
> **Bayangkan seperti ini:** Kalau hanya 2 rumah yang mau saling kirim surat, cukup tarik 1 tali langsung. Tapi kalau ada ribuan rumah di berbagai kota, tidak mungkin semuanya tarik tali ke semua orang—kita butuh **jalan komplek (LAN)**, **persimpangan (Switch & Router)**, dan **jalan tol antar-kota (WAN)**.

---

## Gambaran Visual: Bagaimana Semua Bagian Jaringan Menyatu (*Internetwork*)

Saat ini sangat jarang ada LAN atau WAN yang berdiri sendirian. Gambar di bawah menunjukkan bagaimana dua jaringan kantor di kota berbeda disatukan menjadi sebuah **[Internetwork](./00-glosarium.md#internetwork)** (*private internet*):

```mermaid
flowchart LR
    subgraph A["LAN Kantor Kota A"]
        direction TB
        H1["Host (PC 1)"] --- SW1["Switch"]
        H2["Host (PC 2)"] --- SW1
    end
    SW1 --- R1["Router R1"]
    R1 ===|"Point-to-Point WAN<br/>(Sewa dari Telko)"| R2["Router R2"]
    R2 --- SW2["Switch"]
    subgraph B["LAN Kantor Kota B"]
        direction TB
        SW2 --- H3["Host (PC 3)"]
        SW2 --- H4["Host (Server)"]
    end
```

---

## 1. Apa Itu Jaringan & Siapa Saja "Penghuninya"?

**Jaringan (*network*)** adalah interkoneksi dari sekumpulan perangkat yang mampu saling berkomunikasi. Di dalam sebuah jaringan, perangkatnya terbagi menjadi dua peran utama:

* **[Host](./00-glosarium.md#host) (*End System*):** Perangkat ujung yang menjadi sumber atau tujuan data—seperti komputer besar, *desktop*, laptop, *workstation*, ponsel, hingga sistem keamanan (kamera CCTV/DVR).
* **Perangkat Penghubung (*Connecting Devices*):** Perangkat yang membangun dan mengatur jalannya koneksi antar-perangkat:
  * **[Switch](./00-glosarium.md#switch):** Menghubungkan perangkat-perangkat secara bersamaan di dalam satu jaringan lokal yang sama.
  * **[Router](./00-glosarium.md#router):** Menghubungkan satu jaringan ke jaringan lain.
  * **[Modem](./00-glosarium.md#modem) (*Modulator-Demodulator*):** Mengubah bentuk data/sinyal agar cocok melewati media transmisi.

<details>
<summary>Fakta skala global & konsep Integration (Buku Stallings 1.4)</summary>

* **Jumlah perangkat melampaui jumlah manusia:** Diperkirakan pengguna Internet naik dari ~2 miliar (2011) ke 3 miliar (2016), tetapi jumlah perangkat terhubung (termasuk koneksi *machine-to-machine*) melonjak dari ~7 miliar menjadi **lebih dari 20 miliar perangkat**, karena satu orang memakai beberapa perangkat sekaligus.
* **Ledakan trafik IP global:** Total trafik tahunan melonjak dari **372 exabytes** (372 × 2<sup>60</sup> byte) menjadi **1,3 zettabytes** (1,3 × 2<sup>70</sup> byte)—memaksa protokol dan perangkat *switching* terus berevolusi.
* **Integration:** Kemajuan *LAN switch* melahirkan kemampuan menangani **suara, data, gambar, dan video secara bersamaan** di satu jaringan (misalnya sebuah laporan teks yang langsung disertai komentar suara, grafik presentasi, dan video pendek). Namun, mengirim layanan gambar/video lintas kota menuntut kapasitas WAN yang besar dan sistem *switching* yang sanggup mengimbangi kecepatan kabel fiber/nirkabel.

</details>

---

## 2. Tipe Koneksi (*Type of Connections*)

Agar komunikasi bisa terjadi, dua perangkat atau lebih harus terhubung pada jalur (*link*) yang sama di waktu yang sama. Ada dua cara menghubungkannya:

```mermaid
flowchart LR
    subgraph P2P["a. Point-to-Point (Eksklusif 1-ke-1)"]
        direction LR
        S1["Station A"] ===|"1 Link khusus"| S2["Station B"]
    end
    subgraph MP["b. Multipoint (1 Link dipakai bersama)"]
        direction LR
        MF["Mainframe / AP"] --- TAP((Link Bersama))
        TAP --- M1["Station 1"]
        TAP --- M2["Station 2"]
        TAP --- M3["Station 3"]
    end
```

| Tipe Koneksi | Cara Kerja & Analogi Pipa Air | Contoh Nyata |
| :--- | :--- | :--- |
| **Point-to-point** | 1 jalur khusus hanya untuk **2 perangkat**. Seperti 1 pipa langsung dari tangki ke 1 keran—kapasitas penuh tanpa rebutan. | Kabel Ethernet dari PC ke *port switch*, *remote* ke TV, kabel USB/HDMI, jalur sewaan WAN antar-kantor. |
| **Multipoint** | 1 jalur **dibagi bersama** oleh lebih dari 2 perangkat (baik dibagi kapasitasnya maupun dibagi giliran waktunya). Seperti 1 pipa utama yang bercabang ke banyak keran. | **Wi-Fi** di rumah/kampus (banyak HP berbagi 1 kanal udara), LAN kabel bersama zaman dulu, *mainframe* ke banyak terminal. |

---

## 3. Mengenal LAN, WAN, & Wireless Networks

### A. Local Area Network ([LAN](./00-glosarium.md#lan))
Jaringan berskala kecil yang menghubungkan beberapa *host* di dalam satu kantor, gedung, atau area kampus (bisa sesederhana 2 PC + 1 printer di rumah, sampai satu perusahaan penuh).

* **Evolusi bentuk fisik:**
  * *Masa lalu:* Memakai satu kabel utama bersama (*common cable*) dengan konsep *multipoint* (tiap komputer menempel lewat *cable tap*).
  * *Masa kini:* Dominan memakai **Switched LAN** (khususnya *Switched Ethernet* 100 Mbps – 100 Gbps, satu *switch* atau beberapa *switch* saling terhubung) dan **Wireless LAN (Wi-Fi)**.
* **Pengalamatan di LAN:** Setiap *host* punya identitas/alamat unik. Setiap [Paket](./00-glosarium.md#paket) yang dikirim di dalam LAN wajib membawa dua alamat sekaligus: **alamat pengirim** (*source*) dan **alamat tujuan** (*destination*).
* **2 Konsekuensi karena LAN dimiliki sendiri oleh organisasi:**
  1. Perlu **investasi modal (*capital investment*)** cukup besar di awal untuk pembelian dan perawatan perangkat (berbeda dengan WAN yang sifatnya menyewa).
  2. **Tanggung jawab manajemen jaringan** sepenuhnya berada di tangan pengguna/organisasi itu sendiri.

### B. Wide Area Network ([WAN](./00-glosarium.md#wan))
Jaringan berskala geografis sangat luas (kota, provinsi, negara, hingga seluruh dunia) yang biasanya melintasi area publik (*public right-of-ways*) dan memanfaatkan jalur sewaan dari perusahaan telekomunikasi (*common carriers*).

* **Point-to-point WAN:** Menghubungkan dua perangkat/jaringan secara langsung melalui media transmisi (kabel atau udara).
* **Switched WAN:** Memiliki lebih dari dua ujung dan tersusun dari sekumpulan *switching node* yang saling terhubung—inilah tulang punggung ([Backbone](./00-glosarium.md#backbone)) komunikasi global saat ini. *Node-node* perantara ini **tidak peduli dengan isi datanya**; tugas mereka murni memindahkan data dari satu *node* ke *node* berikutnya hingga tiba di tujuan.

*(Bagaimana cara *node-node* WAN memindahkan data—pakai *Circuit Switching*, *Packet Switching*, *Frame Relay*, atau *ATM*—dibahas khusus di file [05. Mekanisme Switching](./05-mekanisme-switching.md).)*

### C. Perbandingan Utama LAN vs. WAN

| Aspek | Local Area Network (LAN) | Wide Area Network (WAN) |
| :--- | :--- | :--- |
| **Cakupan Area** | Terbatas: satu kantor, gedung, atau kampus. | Sangat luas: kota, negara bagian, negara, hingga dunia. |
| **Yang Dihubungkan** | Menghubungkan ***host*** (PC, laptop, printer, *server*). | Menghubungkan **perangkat penghubung** (*switch, router, modem*). |
| **Kepemilikan** | Umumnya dimiliki dan dikelola pribadi oleh organisasi penggunanya. | Umumnya dibangun dan dioperasikan perusahaan telekomunikasi, lalu disewa organisasi pengguna. |
| **Kecepatan Internal** | Umumnya jauh lebih cepat. | Umumnya lebih rendah dibanding kecepatan internal LAN. |

### D. Wireless Networks (Jaringan Nirkabel)
Teknologi nirkabel digunakan baik di skala lokal (**Wi-Fi LAN**) maupun skala luas (jaringan suara dan data seluler). Dua keunggulan utamanya dibandingkan jaringan kabel adalah **mobilitas** (bebas berpindah tempat) serta **kemudahan instalasi dan konfigurasi**.

---

## 4. Internetwork (*Private Internet*)

Ketika dua jaringan atau lebih dihubungkan satu sama lain, gabungan tersebut membentuk **internetwork** (atau disebut **internet** dengan huruf `i` kecil).

* **Contoh kasus:** Sebuah perusahaan punya kantor di **Kota A** (memiliki LAN sendiri) dan **Kota B** (memiliki LAN sendiri). Agar karyawan kedua kantor bisa saling bertukar data, perusahaan menyewa satu jalur *point-to-point WAN* dari perusahaan telekomunikasi, lalu menyambungkan LAN Kota A dan LAN Kota B melalui **Router R1** dan **Router R2**.
* Gabungan `LAN Kota A + Router R1 + WAN + Router R2 + LAN Kota B` inilah yang disebut **internetwork** atau ***private internet*** (milik internal perusahaan, bukan Internet publik).

---

> [!WARNING]
> **Tiga hal yang paling sering tertukar di topik ini:**
> * **Switch vs. Router:** *Switch* menghubungkan perangkat di **dalam satu jaringan (LAN)**; *Router* menghubungkan **satu jaringan ke jaringan lain** (misalnya LAN ke WAN).
> * **Kabel LAN modern itu *Point-to-point*, sedangkan Wi-Fi itu *Multipoint*:** Pada LAN modern dengan *switch*, tiap PC punya 1 kabel pribadi ke *port switch* (*point-to-point*). Sebaliknya, pada Wi-Fi, semua HP dan laptop di ruangan berbagi 1 medium gelombang radio yang sama (*multipoint*), sehingga terasa melambat saat dipakai ramai-ramai.
> * **internet vs. Internet:** Huruf `i` kecil merujuk pada **gabungan 2 jaringan atau lebih** (seperti *private internet* antar-kantor di atas); huruf `I` besar merujuk pada jaringan publik global sedunia (dibahas di file 07).

<details>
<summary>Cek Pertanyaan</summary>

1. **Sebuah kampus ingin menghubungkan 40 komputer di satu laboratorium agar bisa saling berbagi file dengan cepat. Jaringan jenis apa yang dibangun, dan perangkat penghubung utamanya *Switch* atau *Router*?**
   * **Jawab:** **LAN** (*Local Area Network*), dan perangkat penghubung utamanya adalah **Switch** karena semua *host* berada dalam satu jaringan lokal yang sama.

2. **Kenapa kecepatan Wi-Fi di kafe sering terasa melambat drastis saat banyak pengunjung *streaming* video bersamaan?**
   * **Jawab:** Karena Wi-Fi menggunakan tipe koneksi **Multipoint**—semua perangkat berbagi kapasitas dari satu medium gelombang radio yang sama.

</details>

---

**3 Hal Wajib Ingat:**
1. Jaringan tersusun dari **Host** (perangkat ujung) dan **Connecting Devices** (*Switch* di dalam jaringan, *Router* antar-jaringan, *Modem* pengubah sinyal) yang terhubung secara **Point-to-point** atau **Multipoint**.
2. **LAN** berskala kecil, cepat, dan dimiliki/dikelola sendiri; **WAN** berskala luas, menghubungkan perangkat jaringan, dan umumnya disewa dari perusahaan telekomunikasi.
3. Menghubungkan dua atau lebih jaringan (misalnya dua LAN kantor lewat jalur WAN dan *router*) membentuk **Internetwork** (*private internet*).

[← Sebelumnya: 03. Model Komunikasi & Transmisi](./03-model-komunikasi-dan-transmisi.md) | [Selanjutnya: 05. Mekanisme Switching →](./05-mekanisme-switching.md)
