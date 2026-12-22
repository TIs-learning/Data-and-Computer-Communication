[← Kembali ke Indeks Bab 1](./README.md)

# 01. Tren Jaringan, Kebutuhan Kapasitas, & Convergence

> [!NOTE]
> **Bayangkan seperti ini:** Dulu jalanan cuma dilewati kurir bersepeda yang membawa surat kertas tipis. Sekarang jutaan orang lewat jalan yang sama sambil membawa album foto, film HD, dan panggilan video—otomatis jalannya harus terus dilebarkan, dibuat lebih pintar, dan digabung jadi satu sistem jalan tol.

---

## Gambaran Visual: Siklus "Ayam dan Telur" Jaringan

Mengapa jaringan internet tidak pernah berhenti berevolusi? Karena layanan baru dan kapasitas jaringan selalu saling mendorong dalam satu lingkaran yang tidak pernah putus:

```mermaid
flowchart LR
    A["Layanan baru muncul<br/>(Web, video, cloud, mobile)"] --> B["Pengguna & trafik<br/>meledak drastis"]
    B --> C["Jaringan dipaksa<br/>makin cepat & pintar"]
    C -->|"Memicu lahirnya<br/>aplikasi lebih berat"| A
```

---

## 1. Tiga Pendorong Utama Evolusi Jaringan

Arsitektur komunikasi data terus berubah karena digerakkan oleh tiga kekuatan besar:

1. **Pertumbuhan trafik (*Traffic Growth*):** Lalu lintas data—baik lokal di dalam gedung maupun jarak jauh—terus naik puluhan tahun terakhir. Isinya tidak lagi sekadar suara dan teks, melainkan dipenuhi gambar, video, layanan web, transaksi *online*, akses jarak jauh, dan media sosial.
2. **Lahirnya layanan baru (*Development of New Services*):** Pengguna bisnis maupun pribadi (terutama lewat *smartphone* dan tablet) menuntut layanan berkualitas tinggi: kamera resolusi tinggi, *streaming* video, dan audio jernih. Makin terjangkau jaringan berkecepatan tinggi, makin banyak aplikasi berat yang muncul.
3. **Kemajuan teknologi (*Advances in Technology*):** Perkembangan perangkat keras dan media transmisi memungkinkan jaringan menampung lonjakan trafik tersebut dengan biaya yang masuk akal.

<details>
<summary>Detail data di buku Stallings (Figure 1.1 — Perubahan isi trafik)</summary>

Data pelanggan internet kabel menunjukkan lonjakan besar hanya dalam setahun (Januari 2010 → Januari 2011): rata-rata konsumsi trafik per pelanggan melesat naik, dan penyumbang lompatan terbesarnya adalah **streaming media** (jauh melampaui *web browsing*, *peer-to-peer*, dan protokol lainnya).

</details>

---

## 2. Empat Tren Teknologi Utama

Untuk menjawab ledakan trafik di atas, ada empat tren teknologi yang mengubah wajah jaringan modern:

1. **Makin cepat & makin murah (*Faster and Cheaper*):**
   * *Di sisi komputer:* Komputer dan *cluster* server makin bertenaga untuk menjalankan aplikasi multimedia berat.
   * *Di sisi transmisi:* Kabel **fiber optik** dan *wireless* cepat menurunkan biaya sekaligus melipatgandakan kapasitas. Dengan teknik **DWDM** (*Dense Wavelength Division Multiplexing*), satu kabel fiber jarak jauh sanggup membawa trafik hingga **multi-Tbps**, sementara jaringan tulang punggung kantor sudah melaju di Ethernet **40–100 Gbps**.
   * *Kecepatan pertumbuhan permintaan:* Permintaan kapasitas di jaringan inti ([Backbone](./00-glosarium.md#backbone)/[WAN](./00-glosarium.md#wan)) berlipat ganda tiap **≈ 18 bulan**, sedangkan di jaringan kantor ([LAN](./00-glosarium.md#lan)) berlipat ganda tiap **≈ 24 bulan**.
2. **Jaringan makin "pintar" (*More Intelligent*):**
   * Mendukung **[QoS](./00-glosarium.md#qos)** (*Quality of Service*) untuk menjamin batas maksimum [Latency](./00-glosarium.md#latency) dan minimum kecepatan (*throughput*) bagi aplikasi penting.
   * Menyediakan fitur manajemen jaringan dan keamanan yang bisa dikustomisasi sesuai kebutuhan.
3. **Semua bermigrasi ke IP (*Everything over IP*):**
   * Internet dan Web mendominasi kebutuhan pribadi maupun bisnis.
   * Agar data rahasia tetap aman, perusahaan membangun **[Intranet](./00-glosarium.md#intranet)** (jaringan internal tertutup) dan **[Extranet](./00-glosarium.md#extranet)** (akses terbatas bagi pelanggan, pemasok, dan pegawai *mobile*).
4. **Mobilitas & *Cloud Computing*:**
   * Perangkat *mobile* (*smartphone* dan tablet) membebaskan pekerja dari meja kantor.
   * Aplikasi bisnis (seperti SAP, Oracle, Microsoft) pindah ke *cloud*, mewujudkan akses informasi **di mana saja dan kapan saja (*anywhere-anytime*)**.

---

## 3. Kenapa Kapasitas LAN, WAN, & Perangkat Digital Harus Naik?

Pola kerja perusahaan dan kebiasaan manusia berubah total dibanding beberapa dekade lalu:

| Area | Kondisi Lama | Pemicu Perubahan | Dampaknya ke Jaringan |
| :--- | :--- | :--- | :--- |
| **[LAN](./00-glosarium.md#lan) Kantor** | Trafik ringan (kirim file kecil & email) ke *mainframe*; cukup pakai Ethernet 10 Mbps / Token Ring 16 Mbps. | 1) PC makin kuat & grafis berat.<br/>2) Arsitektur *client/server* & intranet butuh transfer data besar secara interaktif. | Butuh LAN super cepat & *delay* rendah untuk menopang **Server Farms**, **Power Workgroups**, dan **Local Backbone**. |
| **[WAN](./00-glosarium.md#wan) Perusahaan** | Komputasi terpusat di beberapa kantor regional; berlaku aturan lama **80% trafik lokal, 20% keluar ke WAN**. | Kantor tersebar ke banyak cabang, marak kerja jarak jauh (*telecommuting*), aplikasi multimedia, dan akses Internet. | Aturan **80/20 tidak berlaku lagi**—porsi trafik yang keluar ke WAN melonjak tajam dan makin sulit diprediksi. |
| **Elektronik Digital** | Media masih analog (kaset video VHS, kamera film). | Peralihan ke perangkat digital (**DVD**, kamera digital, *camcorder* digital) yang mudah diunggah ke web. | Ledakan volume file foto dan video yang melintasi Internet maupun intranet kantor. |

<details>
<summary>Contoh nyata pemicu LAN berkecepatan tinggi di buku Stallings</summary>

* **Centralized server farms:** Contohnya perusahaan percetakan warna (*color publishing*) di mana banyak *workstation* harus mengunduh puluhan GB data gambar dari server pusat. Karena server makin ngebut, titik macet (*bottleneck*) pindah ke jaringannya.
* **Power workgroups:** Tim kecil yang saling bekerja sama dan terus-menerus menarik, memproses, lalu memperbarui file raksasa berulang kali—misalnya tim pengembang *software* saat pengujian versi baru, atau tim desain teknik (**CAD**) yang menjalankan simulasi.
* **High-speed local backbone:** Saat satu gedung memiliki makin banyak LAN terpisah, jalur penghubung antar-LAN di dalam gedung tersebut wajib berkecepatan sangat tinggi.

</details>

> [!TIP]
> **Konteks masa kini:** Buku Stallings ini ditulis sekitar awal 2010-an (sehingga mencontohkan DVD dan *camcorder* digital). Di era sekarang, prinsipnya tetap 100% sama—bahkan jauh lebih ekstrem karena digantikan oleh kamera HP 4K, *streaming* YouTube/Netflix, rapat *online*, dan layanan AI berbasis *cloud*.

---

## 4. Convergence: Menyatukan Suara, Data, dan Video ke Satu Jalur

**Kenapa [Convergence](./00-glosarium.md#convergence) muncul?** Dulu perusahaan harus memasang dan membayar dua jaringan terpisah: satu kabel untuk telepon (suara) dan satu jaringan lagi untuk komputer (data). **Convergence** melebur keduanya ke dalam **satu infrastruktur jaringan berbasis [Paket](./00-glosarium.md#paket) IP** lalu memperluasnya ke jaringan *wireless*.

Arsitektur *Convergence* di perusahaan dibagi menjadi **3 lapisan**:

```mermaid
flowchart TB
    L1["1. Applications (Dilihat Pengguna Akhir)<br/>Telepon, voicemail, email, chat, video, CRM menyatu di 1 antarmuka"]
    L2["2. Enterprise Services (Dikelola Manajer Jaringan)<br/>Desain, perawatan, autentikasi, manajemen kapasitas, & QoS"]
    L3["3. Infrastructure (Jalur Fisik & Jaringan)<br/>LAN, WAN, Internet, Cloud, & Seluler mengangkut suara + data + video"]
    L1 --- L2 --- L3
```

* **Lapisan *Applications*:** Menggabungkan alat komunikasi (telepon, *voicemail*, email, *instant messaging*) dengan aplikasi kerja (kolaborasi tim, CRM). Contohnya *multimedia messaging*: satu layar untuk membuka *voicemail*, email, hingga faks.
* **Lapisan *Enterprise Services*:** Menyediakan layanan pengelolaan agar jaringan terpadu berjalan tertib—mulai dari autentikasi pengguna, pembagian kapasitas antar-divisi, hingga jaminan [QoS](./00-glosarium.md#qos).
* **Lapisan *Infrastructure*:** Jaringan yang awalnya dirancang khusus untuk data (LAN/WAN/Internet/Cloud) kini sanggup membawa suara dan video; sebaliknya, jaringan seluler yang awalnya dibuat untuk telepon suara kini rutin mengangkut teks, foto, dan video ke *smartphone*.

---

> [!WARNING]
> **Dua hal yang sering bikin bingung di bagian ini:**
> * **Intranet vs. Extranet:** Keduanya sama-sama memakai teknologi Internet/Web. Bedanya, **Intranet** murni tertutup untuk orang dalam perusahaan, sedangkan **Extranet** membuka "pintu khusus" agar mitra, pemasok, atau pegawai di luar kantor bisa ikut mengakses data tertentu.
> * **Aturan 80/20:** Jangan sampai salah kira aturan "80% trafik lokal, 20% keluar ke WAN" masih berlaku. Justru poin penting di Bab 1.1 adalah aturan lama itu **sudah runtuh** akibat *remote work*, kantor cabang tersebar, dan ketergantungan pada Internet.

<details>
<summary>Cek Pertanyaan</summary>

1. **Kenapa kecepatan perkembangan trafik di jaringan inti (*Core/WAN*) lebih cepat berlipat ganda (≈ 18 bulan) dibanding di dalam satu gedung kantor (*LAN*, ≈ 24 bulan)?**
   * **Jawab:** Karena jaringan inti menampung gabungan lonjakan trafik dari jutaan pengguna *mobile*, layanan *streaming* video, *cloud*, dan pergeseran trafik perusahaan yang kini makin banyak keluar menuju WAN.

2. **Saat kamu memakai aplikasi seperti Microsoft Teams atau WhatsApp di HP untuk mengirim pesan teks sekaligus menelepon suara dan video lewat satu koneksi internet, konsep apa yang sedang terjadi?**
   * **Jawab:** **Convergence**—suara, data, dan video menyatu di atas satu infrastruktur berbasis paket IP dan satu antarmuka aplikasi.

</details>

---

**3 Hal Wajib Ingat:**
1. Layanan baru dan kecepatan jaringan membentuk siklus saling dorong; trafik makin berat karena video, *mobile*, dan *cloud*.
2. Kebutuhan kapasitas melonjak di **LAN** (*server farms, power workgroups*) maupun **WAN** (runtuhnya aturan 80/20).
3. **Convergence** menyatukan jaringan suara dan data ke satu fondasi **paket IP** dalam 3 lapis: *Applications*, *Enterprise Services*, dan *Infrastructure*.

[← Sebelumnya: 00. Glosarium](./00-glosarium.md) | [Selanjutnya: 02. Dasar Komunikasi Data →](./02-dasar-komunikasi-data.md)
