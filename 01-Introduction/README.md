# Bab 1: Pendahuluan — Komunikasi Data, Jaringan, dan Internet

## Gambaran Pembahasan

Bab 1 membahas fondasi dasar mata kuliah **Komunikasi Data dan Komputer**: bagaimana sebuah pesan dapat diubah menjadi sinyal, melintasi media transmisi, berpindah melewati berbagai jenis jaringan, hingga membentuk ekosistem Internet global.

**Target Pemahaman Bab 1:**

* Memahami tren pertumbuhan trafik, kebutuhan kapasitas jaringan, dan konsep *convergence*.
* Memahami komponen, syarat efektivitas, dan cara kerja dasar sistem komunikasi data.
* Membedakan jenis jaringan (*LAN, WAN, Wireless*) serta mekanisme perpindahan data (*switching*).
* Memahami sejarah, arsitektur, dan peta konfigurasi dasar Internet.

---

## Daftar Materi / Sub-Topik Bab 1

1. **[Glosarium & Kamus Mini](./00-glosarium.md)**
   * 6 istilah dasar sebelum mulai (*bit, sinyal, paket, bandwidth, latency, protokol*).
   * Daftar singkatan penting Bab 1 (*CPE, CO, POP, ISP, NSP, NAP, QoS, WDM, DWDM*).
2. **[Tren Trafik, Kapasitas Jaringan, & *Convergence*](./01-tren-dan-convergence.md)**
   * 3 pendorong evolusi jaringan dan 4 tren teknologi utama (*fiber/DWDM, QoS, Everything over IP, mobilitas & cloud*).
   * Kebutuhan kapasitas LAN (*server farms, power workgroups, local backbone*), WAN (pergeseran aturan trafik 80/20), dan dampak perangkat digital.
   * Konsep *Convergence* dalam 3 lapisan (*Applications, Enterprise Services, Infrastructure*).
3. **[Dasar Komunikasi Data, 5 Komponen, & *Data Flow*](./02-dasar-dan-komponen.md)**
   * Definisi telekomunikasi, data, dan komunikasi data (prinsip Claude Shannon).
   * 4 karakteristik efektivitas sistem (*Delivery, Accuracy, Timeliness, Jitter*).
   * 5 komponen utama (*Message, Sender, Receiver, Transmission Medium, Protocol*) dan 3 mode *Data Flow* (*Simplex, Half-duplex, Full-duplex*).
4. **[Model Komunikasi, Media Transmisi, & Efisiensi Jalur](./03-model-dan-transmisi.md)**
   * 5 blok model komunikasi (*Source, Transmitter, Transmission System, Receiver, Destination*).
   * Alur perubahan data menjadi sinyal hingga diterima kembali (`m → g(t) → s(t) → r(t) → g'(t) → m'`) serta perbandingan kasus email vs. telepon.
   * Jenis media transmisi (*twisted-pair, coaxial, fiber optik, wireless*), *encoding*, *data link control*, serta teknik efisiensi jalur (*Multiplexing* & *Compression*).
5. **[Pengenalan Jaringan, Tipe Koneksi, LAN vs. WAN, & *Wireless*](./04-jaringan-lan-wan.md)**
   * Pertumbuhan perangkat terhubung dan konsep *Integration*.
   * Peran *host* (*end system*) vs. *connecting devices* (*switch, router, modem*) serta tipe koneksi (*Point-to-point* vs. *Multipoint*).
   * Perbandingan **LAN** vs. **WAN**, pengenalan *Wireless Networks*, dan *Internetwork* (*private internet*).
6. **[Mekanisme *Switching*](./05-switching.md)**
   * Cara kerja dan perbandingan **Circuit Switching** vs. **Packet Switching**.
   * Evolusi teknologi WAN: *Frame Relay* dan *ATM* (*Cell Relay*).
7. **[Peta 13 Tugas Komunikasi (*Communications Tasks*)](./06-communications-tasks.md)**
   * Gambaran awal 13 tugas di balik layar sistem komunikasi yang dikelompokkan ke 4 bidang kerja (media & sinyal, kerja sama & keandalan, navigasi jaringan, serta format, keamanan, & manajemen).
8. **[Sejarah, Arsitektur Internet, & Konfigurasi Jaringan Utuh](./07-internet-dan-arsitektur.md)**
   * Perbedaan *internet* vs. *Internet* serta cara kerja dasar IP *packets*.
   * Linimasa sejarah: ARPANET (NCP) → TCP/IP → NSFNET → ANSNET.
   * Arsitektur koneksi (*CPE, Local Loop, CO, POP, ISP, NSP, Peering, NAP*) dan contoh konfigurasi jaringan nyata (*IP backbone, core/edge router, firewall, ATM WAN, LAN, Wi-Fi, seluler*).
9. **[Catatan Diskusi Kritis & Mini-Lab](./08-catatan-dan-mini-lab.md)**
   * Catatan tanya-jawab konseptual (posisi *security*, 5 vs. 7 komponen, TCP/IP vs. OSI, penyelipan paket, potensi AI/ML).
   * Eksperimen terminal ringan (`ping`, `tracert`, dan pengamatan *Wireshark*).

---

## Struktur Folder `Bab-1`

```text
Bab-1/
├── README.md                           # Halaman pengantar & daftar isi Bab 1 (file ini)
├── 00-glosarium.md                     # Kamus mini & daftar singkatan penting Bab 1
├── 01-tren-dan-convergence.md          # Tren trafik, kapasitas LAN/WAN, & convergence
├── 02-dasar-dan-komponen.md            # Efektivitas sistem, 5 komponen, & data flow
├── 03-model-dan-transmisi.md           # Model komunikasi, media transmisi, & efisiensi
├── 04-jaringan-lan-wan.md              # Tipe koneksi, LAN vs WAN, wireless, & internetwork
├── 05-switching.md                     # Circuit switching, packet switching, Frame Relay, ATM
├── 06-communications-tasks.md          # Peta 13 tugas komunikasi data
├── 07-internet-dan-arsitektur.md       # Sejarah, arsitektur Internet, & konfigurasi utuh
├── 08-catatan-dan-mini-lab.md          # Catatan diskusi kritis & mini-lab terminal
└── assets/                             # (Opsional) Gambar diagram/screenshot materi Bab 1
```
