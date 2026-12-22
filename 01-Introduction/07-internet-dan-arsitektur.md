[← Kembali ke Indeks Bab 1](./README.md)

# 07. Sejarah, Arsitektur, & Konfigurasi Nyata Internet

> [!NOTE]
> **Bayangkan seperti ini:** Dulunya ribuan jaringan komputer di seluruh dunia seperti pulau-pulau terpisah yang punya bahasa dan aturan surat berbeda-beda. **Internet** lahir saat semua pulau sepakat memakai satu "amplop dan bahasa standar" (**TCP/IP**), lalu saling tersambung mulai dari gang kecil rumahmu, kantor pos lokal (ISP), sampai terminal sortir kargo sedunia (*Backbone* & *NAP*).

---

## Gambaran Visual: Perjalanan Data dari Rumah ke Dunia

```mermaid
flowchart LR
    H["Perangkatmu<br/>(Host)"] --> CPE["Modem / Router<br/>(CPE)"]
    CPE -->|"Local Loop<br/>(Last Mile)"| CO["CO / POP<br/>(Gerbang ISP)"]
    CO --> ISP["ISP<br/>(Penyedia Akses)"]
    ISP -->|"Peering / NAP"| NSP["NSP / IP Backbone<br/>(Tulang Punggung Global)"]
    NSP --> DST["Jaringan / Server<br/>Tujuan"]
```

---

## 1. Perbedaan *internet* vs. *Internet* & Cara Kerja IP

* **internet (huruf `i` kecil):** Gabungan dua jaringan atau lebih yang saling terhubung (misalnya dua LAN kantor di kota berbeda yang disambung lewat WAN menjadi *private internet*).
* **Internet (huruf `I` besar):** Jaringan global raksasa yang menghubungkan ribuan jaringan di seluruh dunia secara hierarkis:
  1. **Customer Networks:** Jaringan milik pengguna (rumah, sekolah, kantor).
  2. **Provider Networks:** Jaringan milik [ISP](./00-glosarium.md#isp) lokal, regional, maupun nasional.
  3. **[Backbones](./00-glosarium.md#backbone):** Jaringan inti berkecepatan super tinggi milik ISP internasional / [NSP](./00-glosarium.md#nsp).

**Bagaimana datamu bisa menemukan tujuan di tengah jutaan jaringan?**
1. Setiap [Host](./00-glosarium.md#host) memecah data menjadi potongan kecil bernama **IP packets (*datagrams*)** dan menempelkan **[IP Address](./00-glosarium.md#ip-address)** tujuan di setiap paketnya.
2. Setiap **[Router](./00-glosarium.md#router)** di sepanjang jalan membaca alamat IP tersebut lalu meneruskan paketnya selangkah demi selangkah ke *router* berikutnya hingga tiba di tujuan.
3. Seluruh aturan alamat, rute, dan keandalan pengiriman ini diatur dalam satu paket arsitektur protokol standar bernama **[TCP/IP](./00-glosarium.md#tcpip)**.

---

## 2. Sejarah Singkat Internet (Masalah Lama → Solusi Baru)

```mermaid
timeline
    title Evolusi Singkat Internet (1961 - 1991)
    1961 : Teori Packet Switching lahir (Kleinrock, Baran, Davies)
    1969 : ARPANET aktif di 4 titik (IMP dan protokol NCP)
    1973-1974 : Cerf dan Kahn merancang konsep Internetworking (cikal bakal TCP/IP)
    1981 : TCP/IP masuk UNIX Berkeley dan CSNET dibangun NSF
    1983 : NCP dipensiunkan, TCP/IP resmi wajib untuk Internet
    1986-1990 : Backbone NSFNET aktif (jalur T-1) dan ARPANET pensiun
    1991 : ANS membangun backbone kecepatan tinggi ANSNET
```

Alih-alih sekadar menghafal tahun, lihat **masalah apa yang mendorong setiap perubahan**:

1. **1961 — Lahirnya teori *Packet Switching*:** Trafik antar-komputer bersifat *bursty* (meledak sebentar lalu diam lama), sehingga boros jika memakai jalur telepon (*circuit switching*). Tiga peneliti secara terpisah merumuskan teori *packet switching*: **Leonard Kleinrock** (MIT), **Paul Baran** (Rand), dan **Donald Davies** (NPL Inggris).
2. **1967–1969 — ARPANET:** Badan riset ARPA membangun jaringan *packet-switching* pertama yang menghubungkan 4 lokasi (**UCLA, UCSB, SRI, dan University of Utah**). Komputer utama terhubung ke jaringan lewat perangkat perantara bernama **IMP** (*Interface Message Processor*) dan berkomunikasi memakai protokol **NCP** (*Network Control Protocol*).
3. **1973–1974 — Masalah Jaringan Berbeda → Lahirnya TCP/IP:** ARPA ingin menggabungkan ARPANET dengan jaringan radio (*packet radio*) dan jaringan satelit (**SATNET**). Masalahnya, tiap jaringan punya aturan dan batas ukuran paket berbeda. **Vint Cerf & Bob Kahn** memecahkannya lewat konsep *internetworking* (enkapsulasi paket, *datagram*, dan *gateway*) yang menjadi fondasi **TCP/IP**.
4. **1981 — Penyebaran ke Kampus:** UC Berkeley memasukkan TCP/IP ke sistem operasi UNIX (membuatnya cepat menyebar ke banyak komputer), sementara NSF membangun **CSNET** agar universitas non-militer ikut terhubung.
5. **1983 — Hari Lahir Internet Modern:** Protokol lama ARPANET (**NCP**) resmi dihapus. Sejak titik ini, **TCP/IP** menjadi syarat wajib untuk bergabung ke Internet.
6. **1986–1990 — NSFNET & Pensiunnya ARPANET:** NSF membangun tulang punggung **NSFNET** yang menghubungkan 5 pusat superkomputer memakai jalur **T-1 (1,544 Mbps)**. Pada tahun 1990, ARPANET resmi dipensiunkan.
7. **1991 — ANSNET:** Karena trafik melonjak terlalu padat untuk ditampung NSFNET, perusahaan **IBM, Merit, dan Verizon** membentuk organisasi **ANS** (*Advanced Network & Services*) dan membangun tulang punggung berkecepatan lebih tinggi bernama **ANSNET**.

---

## 3. Arsitektur Koneksi Internet & Terminologi Penting

Agar paham bagaimana rumah atau kantormu bisa tersambung sampai ke server di negara lain, kenali tujuh istilah utama berikut:

| Istilah | Kepanjangan | Peran Sederhananya |
| :--- | :--- | :--- |
| **[CPE](./00-glosarium.md#cpe)** | *Customer Premises Equipment* | Perangkat telekomunikasi yang terpasang di lokasi pelanggan (modem DSL/kabel, *router* Wi-Fi, *set-top box*). |
| **[Local Loop](./00-glosarium.md#local-loop)** | *Last Mile* | Jalur fisik terakhir yang menghubungkan CPE di rumah/kantor ke fasilitas penyedia layanan (kabel tembaga telepon, koaksial, serat optik, atau nirkabel). |
| **[CO](./00-glosarium.md#co)** | *Central Office* | Sentral milik perusahaan telepon tempat kabel-kabel *local loop* dari rumah pelanggan berkumpul dan disambungkan ke jaringan lain. |
| **[POP](./00-glosarium.md#pop)** | *Point of Presence* | Gerbang tepi jaringan ISP yang menerima, mengautentikasi, dan menyalurkan koneksi dari pelanggan. |
| **[ISP](./00-glosarium.md#isp)** | *Internet Service Provider* | Perusahaan penyedia akses Internet bagi pelanggan rumahan maupun bisnis. |
| **[NSP](./00-glosarium.md#nsp)** | *Network Service Provider* | Perusahaan penyedia infrastruktur tulang punggung (*backbone*) super cepat yang menghubungkan para ISP. |
| **[Peering](./00-glosarium.md#peering) & [NAP](./00-glosarium.md#nap)** | *Network Access Point* | Kerja sama pertukaran trafik antar-ISP/NSP—baik sambungan langsung (**Private Peering**) maupun melalui fasilitas pertukaran fisik bersama (**NAP**). |

### Tiga Tugas Utama Sebuah ISP
Saat kamu berlangganan Internet ke sebuah ISP, ada tiga layanan inti yang mereka sediakan:
1. Memberikan **[IP Address](./00-glosarium.md#ip-address)** agar perangkatmu punya identitas di jaringan.
2. Menyediakan **Name Resolution** (menerjemahkan nama yang mudah dibaca manusia seperti `google.com` menjadi alamat IP numerik).
3. **Yang paling penting:** Menyediakan **akses menuju jaringan ISP lain** di seluruh dunia melalui mekanisme *peering* dan *NAP*.

<details>
<summary>Detail teknis dari buku Stallings (Jalur T-1/T-3 & Cara Kerja Peering)</summary>

* **Koneksi perusahaan besar:** Berbeda dengan pengguna rumahan yang memakai modem DSL/kabel, perusahaan besar biasanya menyewa jalur berkapasitas khusus dari CPE ke POP seperti **T-1 (1,544 Mbps)** atau **T-3 (44,736 Mbps)**.
* **Dua cara antar-ISP/NSP bertukar trafik:**
  1. **Private Peering:** Dua ISP/NSP menyambungkan *router* mereka secara langsung—bisa memakai kabel lokal pendek jika *router* keduanya berada di gedung yang sama (*collocated*), atau lewat jalur sewa khusus (*leased line*).
  2. **NAP (*Network Access Point*):** Fasilitas fisik besar tempat puluhan ISP/NSP meletakkan *router* mereka dan saling terhubung melalui jaringan pertukaran bersama.

</details>

---

## 4. Contoh Konfigurasi Jaringan Utuh *(Buku Stallings 1.6)*

Di dunia nyata, seluruh materi Bab 1—mulai dari LAN, WAN, Wi-Fi, ATM, *router*, hingga serat optik—bekerja bersamaan dalam satu ekosistem raksasa seperti ini:

```mermaid
flowchart TB
    subgraph BB["IP Backbone (Jantung Internet)"]
        CR1["Core Router<br/>400 Gbps - 1 Tbps"] ===|"Kabel Optik WDM"| CR2["Core Router<br/>400 Gbps - 1 Tbps"]
        CR1 --- ER1["Edge / Aggregate Router<br/>200 - 400 Gbps"]
        CR2 --- ER2["Edge / Aggregate Router<br/>200 - 400 Gbps"]
    end

    ER1 --- FW["Router with Firewall"]
    FW --- ATM["ATM WAN Privat<br/>(Kantor Pusat & Cabang)"]
    ER1 --- SMB["Ethernet LAN<br/>(Bisnis Kecil / Menengah)"]
    ER2 --- HOME["Modem DSL/Kabel + Wi-Fi<br/>(Pengguna Rumahan)"]
    ER2 --- CELL["Jaringan Seluler Publik<br/>(Jalur Optik ke Internet)"]
```

* **Jantung Internet (*IP Backbone*):** Sekumpulan **Core Router** berkapasitas sangat tinggi (**400 Gbps – 1 Tbps**) yang saling dihubungkan oleh jalur serat optik **WDM** (*Wavelength Division Multiplexing*). Di sekelilingnya terdapat **Edge / Aggregate Router** (**200 – 400 Gbps**) yang mengumpulkan trafik dari jaringan luar.
* **Perusahaan Besar (*Enterprise*):** Menghubungkan kantor pusat dan berbagai cabang lewat jaringan **ATM WAN** privat, serta memasang **Router with Firewall** di pintu keluar agar jaringan internal terlindungi dari ancaman Internet publik.
* **Bisnis Kecil & Menengah:** Memakai **Ethernet LAN** yang dihubungkan melalui *router* langsung menuju jaringan ISP/Internet.
* **Rumahan (*Residential*):** Komputer dan perangkat di rumah terhubung lewat **Wi-Fi** ke modem DSL/kabel (*CPE*), lalu melintasi *local loop* menuju ISP.
* **Pengguna *Mobile*:** Ponsel dan tablet terhubung melalui **jaringan seluler publik** yang tersambung ke *IP backbone* lewat jalur serat optik berkecepatan tinggi.

---

> [!TIP]
> **Buktikan sendiri di laptopmu:** Jalankan perintah `tracert google.com` (Windows) atau `traceroute google.com` (Linux/WSL) di terminal. Daftar lompatan (*hop*) yang muncul secara berurutan itu adalah wujud nyata dari diagram arsitektur di atas—mulai dari *router* lokal (CPE), masuk ke gerbang ISP (POP), melompat antar-*router* di *backbone*, hingga tiba di server tujuan.

> [!WARNING]
> **Tiga hal yang paling sering tertukar di topik ini:**
> * **internet vs. Internet:** Huruf `i` kecil berarti gabungan 2 jaringan atau lebih secara umum (*private internet*); huruf `I` besar berarti jaringan publik global sedunia.
> * **POP vs. NAP:** **POP** adalah pintu masuk antara **pelanggan dengan ISP**, sedangkan **NAP** adalah titik pertemuan untuk bertukar trafik **antar-ISP/NSP**.
> * **TCP/IP (5 Lapisan) vs. OSI (7 Lapisan):** TCP dan IP adalah **dua protokol berbeda** yang bekerja di dalam **satu arsitektur** (Model TCP/IP, 5 lapisan: IP di lapisan 3, TCP di lapisan 4). Yang memiliki 7 lapisan adalah **Model OSI** (model referensi pembanding yang akan dibahas tuntas di Bab 2).

<details>
<summary>Cek Pertanyaan</summary>

1. **Apa masalah teknis utama di tahun 1973–1974 yang membuat protokol lama ARPANET (NCP) tidak lagi cukup dan mendorong lahirnya TCP/IP?**
   * **Jawab:** ARPA perlu menghubungkan beberapa jaringan berbeda (ARPANET, *packet radio*, dan satelit SATNET) yang memiliki aturan dan batas ukuran paket berbeda, sehingga dibutuhkan standar *internetworking* bersama (TCP/IP).

2. **Di sebuah kota, pelanggan rumahan terhubung lewat modem ke gerbang ISP, lalu ISP tersebut terhubung dengan ISP lain di sebuah fasilitas pertukaran trafik bersama. Apa nama masing-masing titik tersebut?**
   * **Jawab:** Modem di rumah adalah **CPE**, gerbang masuk milik ISP adalah **POP**, dan fasilitas pertukaran trafik antar-ISP adalah **NAP**.

</details>

---

**3 Hal Wajib Ingat:**
1. **Internet** adalah jaringan global hierarkis yang menyatukan berbagai jaringan berbeda menggunakan standar protokol **TCP/IP** (berkembang dari ARPANET → TCP/IP → NSFNET → ANSNET).
2. Koneksi pengguna melintasi rantai **CPE → Local Loop → CO/POP → ISP → NSP/Backbone**, dengan pertukaran trafik antar-penyedia lewat **Private Peering** atau **NAP**.
3. Konfigurasi jaringan nyata menyatukan **Core/Edge Router** di *IP backbone* dengan **ATM WAN + Firewall** (perusahaan besar), **Ethernet LAN** (bisnis kecil), **Wi-Fi/DSL** (rumahan), dan **jaringan seluler**.

[← Sebelumnya: 06. Tugas Komunikasi](./06-tugas-komunikasi.md) | [Selanjutnya: 08. Catatan Kritis & Mini-Lab →](./08-catatan-kritis-dan-minilab.md)
