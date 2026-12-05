# 03 — Deep Audit & Riset Upgrade VRAM GDDR6 (NVIDIA GeForce RTX 3050 Laptop)

> **Status:** Deep Audit Fase 2 selesai (spesifikasi live GPU/VBIOS, tata letak fisik 1200 DPI, arsitektur bus, kompatibilitas IC 16Gb GDDR6, mekanisme strap & VBIOS/Falcon signature lock, sourcing Indonesia, dan parameter BGA-180). **Satu blocker tersisa:** koordinat resistor strap `VRAM_ID` (`Rxxxx`) dan isi tabel strap VBIOS spesifik board ini masih terenkripsi/terkompresi (`FZKey` untuk `.fz` & ekstraksi UEFI/GPU-Z untuk VBIOS).

---

## 1. Spesifikasi Live GPU & VBIOS pada Unit Target (`M3401QC`)

Berdasarkan pembacaan langsung dari unit (`nvidia-smi.exe -q` & `Win32_VideoController`):

| Parameter | Nilai Terverifikasi pada Unit |
| :--- | :--- |
| **Product Name** | `NVIDIA GeForce RTX 3050 Laptop GPU` |
| **Arsitektur / Kode Die** | Ampere (`GA107` / `GN20-P0-A1`) |
| **GPU Part Number** | `25A2-725-A1` |
| **PCI Device & Subsystem ID** | `PCI\VEN_10DE&DEV_25A2&SUBSYS_1B321043&REV_A1` (`0x25A210DE`, SubSys `0x1B321043` = ASUS) |
| **VBIOS Version** | `94.07.3b.40.5e` |
| **Driver Terpasang** | `566.07` (`32.0.15.6607`) |
| **Bus PCIe** | PCIe Gen 3 ×8 aktif (maksimum link GPU ×16, dibatasi host Ryzen 5000 PCIe 3.0 ×8) |
| **VRAM Total** | `4096 MiB` (**4 GB GDDR6**; `132 MiB` reserved firmware/sistem) |
| **Bus Lebar Memori** | **128-bit** (`4 × 32-bit` channel, 4× IC GDDR6 `×32`) |
| **Memory Clock** | `5000 MHz` aktif / `5501 MHz` maks (`12 Gbps` efektif, 192 GB/s bandwidth pada 128-bit) |
| **Power Limit (TGP)** | `35.00 W` default (maks `50.00 W` dengan Dynamic Boost; current `30.00 W`) |

### Catatan Lokasi VBIOS (`94.07.3b.40.5e`)
Berbeda dengan kartu grafis desktop yang memiliki chip SPI Flash VBIOS terpisah, pada laptop `M3401QC` modul VBIOS tertanam (terkompresi LZMA) di dalam **SPI Flash BIOS UEFI 16 MB** milik mainboard (`M3401QC.309`). Pemindaian string mentah (`PCIR`, `94.07.xx`, `K4Z`, `MT61`) pada dump [../firmware/bios/M3401QC_303.BIN](../firmware/bios/M3401QC_303.BIN) dan [../firmware/bios/M3401_AMD_Ryzen_5000_16MB.bin](../firmware/bios/M3401_AMD_Ryzen_5000_16MB.bin) menghasilkan `0` kecocokan tidak terkompresi — artinya inspeksi atau modifikasi VBIOS membutuhkan ekstraksi volume UEFI (mis. `UEFITool`) atau dump langsung dari Windows menggunakan `GPU-Z` / `nvflash`.

---

## 2. Tata Letak Fisik Pad GPU & VRAM (Scan 1200 DPI `M3500QA R2.1`)

![Zoom 1200 DPI Area GPU & VRAM M3500QA R2.1](../assets/images/m3500qa-r2.1-side-a-vram-zoom.png)

Dari scan 1200 DPI sisi `Side A` (`BOT` / sisi penutup bawah) pada [../assets/images/m3500qa-r2.1-side-a-vram-zoom.png](../assets/images/m3500qa-r2.1-side-a-vram-zoom.png), terlihat jelas konfigurasi **4× footprint `FBGA-180` (`12.0 mm × 14.0 mm`)** mengelilingi die GPU `GN20-P0 / GA107`:

| Label Analisis | Silkscreen PCB | Posisi Terhadap Die GPU | Orientasi & Posisi Pin-1 (Notch Putih Tebal) |
| :--- | :--- | :--- | :--- |
| **VRAM-1** | `U6403` | Kiri atas GPU | Vertikal — **Pin-1 di pojok kiri atas** |
| **VRAM-2** | *(tanpa teks/tertutup QR)* | Kanan atas GPU (sebelah `U6403`) | Vertikal — **Pin-1 di pojok kiri atas** |
| **VRAM-3** | `U6401` | Kanan atas samping GPU | Horizontal — **Pin-1 di pojok kanan atas** |
| **VRAM-4** | `U6402` | Kanan bawah samping GPU | Horizontal — **Pin-1 di pojok kanan atas** |
| **Power Jumper** | `PJP8801` | Kiri bawah GPU | Jumper rail daya VRAM (`FBVDDQ` 1.35V / fase GPU) |

> **Perhatian Orientasi Pin-1:** Dua chip di **atas** GPU (`VRAM-1` / `VRAM-2`) memiliki notch Pin-1 di **kiri atas** (berdiri vertikal), sedangkan dua chip di **kanan** GPU (`VRAM-3` / `VRAM-4`) memiliki notch Pin-1 di **kanan atas** (rebah horizontal, terputar 90° searah jarum jam). Jangan menyamakan arah tulisan semua chip tanpa melihat dot/chamfer Pin-1!

---

## 3. Kelayakan Upgrade 4 GB → 8 GB & Pilihan IC GDDR6 (`16Gb ×32`)

### 3.1 Mengapa 8 GB (dan bukan 6 GB atau 16 GB)?
* Bus memori `GA107` (`DEV_25A2`) adalah **128-bit** (`4 × 32-bit` per chip).
* Konfigurasi bawaan: `4 × 8Gb (1 GB) = 4 GB`.
* Konfigurasi upgrade: **`4 × 16Gb (2 GB) = 8 GB`** (mengganti keempat IC `8Gb` dengan `16Gb` pada footprint `FBGA-180` yang sama).
* *Catatan varian 6 GB:* RTX 3050 6 GB Laptop keluaran 2023 menggunakan die/ID berbeda (`GN20-P0-R-K2`, Device ID `25AC`/`25EC`) dengan bus 96-bit (3× chip aktif). Unit kita (`25A2`) menggunakan 4× chip 128-bit sehingga target upgrade logisnya adalah **8 GB**.

### 3.2 Kandidat IC `16Gb (512M × 32) GDDR6 FBGA-180`
| Merek | Part Number | Kecepatan | Tegangan | Package & Ball Pitch | Catatan Kompatibilitas |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Samsung** *(Paling Umum untuk Mod)* | `K4ZAF325BM-HC14` / `K4ZAF325BM-HC16` | 14 Gbps / 16 Gbps | 1.35 V | `FBGA-180` (12×14 mm) | Paling banyak dipakai di mod RTX 3050/3060/3070 (`HC14` & `HC16` aman di-downclock ke 12 Gbps) |
| **Micron** | `MT61K512M32KPA-14:B` / `-16:B` *(Kode FBGA: `D9ZPM` / `D8BZC`)* | 14 Gbps / 16 Gbps | 1.35 V | `FBGA-180` (12×14 mm) | Ekuivalen FFFE Samsung `K4ZAF325BM`; butuh strap vendor Micron yang sesuai di VBIOS |
| **SK hynix** | `H56G42AS4D-X014` / `H56CBM24MIR-S2C` | 14 Gbps | 1.35 V | `FBGA-180` (12×14 mm) | Cek datasheet pinout/strap VBIOS sebelum membeli |

> **Aturan Emas untuk Modder:** Cek terlebih dahulu merek IC bawaan (`4× 8Gb`) di unit saat membongkar heatsink (atau via `GPU-Z` sebelum bongkar). Jika memungkinkan, beli **merek yang sama** (mis. Samsung `8Gb` → Samsung `K4ZAF325BM-HC14/HC16`) agar tabel timing & *memory vendor strap* memiliki peluang kompatibilitas tertinggi.

---

## 4. Deep Audit: Mengapa Mod VRAM Laptop Jauh Lebih Berisiko daripada System RAM?

Meskipun kasus mod **ASUS Vivobook Pro 15 (M3500QC — board saudara langsung `M3401QC`) RTX 3050 4G → 8G** pernah dilaporkan berhasil di komunitas modder Tiongkok (*SMZDM*, mengganti 4× IC + resistor identifikasi VRAM), **modder & teknisi wajib memahami 4 blocker/downside kritis berikut** sebelum eksekusi:

### 4.1 Blocker #1 — Falcon / Hulk Signature Enforcement di Ampere (`GA107`)
* Sejak arsitektur Maxwell hingga Ampere (`RTX 30-series`), prosesor keamanan **Falcon** di dalam die GPU memverifikasi **tanda tangan kriptografi (HMAC/RSA)** VBIOS saat boot.
* Tools seperti `nvflashk` / `OMGVflash` hanya bisa mem-bypass pengecekan *signature* hingga generasi **RTX 20-series (Turing)**. Pada **RTX 30-series (Ampere)**, cross-flash antar VBIOS resmi masih dimungkinkan jika signature NVIDIA-nya utuh, **tetapi VBIOS yang diedit manual (mis. mengedit tabel VRAM atau menambah ID chip `16Gb`) akan ditolak oleh GPU (Error 43 / No Display)**.
* **Implikasi langsung pada `M3401QC`:** ASUS tidak pernah menjual `M3401QC` dengan varian RTX 3050 8 GB. Artinya, agar mod 8 GB berhasil tanpa mengedit VBIOS:
  1. VBIOS bawaan `94.07.3b.40.5e` **harus sudah memiliki entri strap untuk IC `16Gb`** (Samsung/Micron/Hynix) dari template referensi NVIDIA `PG190/GN20-P0`, **ATAU**
  2. Modder harus melakukan *cross-flash* VBIOS resmi RTX 3050 Mobile lain yang mendukung `16Gb` (sangat berisiko pada laptop karena VBIOS laptop terintegrasi di UEFI BIOS mainboard dan mengontrol EC/power limit/display MUX!).

### 4.2 Blocker #2 — Lokasi Resistor Strap VRAM (`STRAP0..2`) Belum Terpetakan
* Seperti `PCBID0..3` pada System RAM, GPU NVIDIA membaca kapasitas & vendor GDDR6 melalui resistor strap 3-level (`High` / `Mid` / `Low`, atau pull-up/pull-down) di sekitar GPU (`STRAP0`, `STRAP1`, `STRAP2`).
* File [../boardview/M3500QA_M3500QC_M7500QE_60NB0US0_MB1000.fz](../boardview/M3500QA_M3500QC_M7500QE_60NB0US0_MB1000.fz) terenkripsi RC6 (`FZKey`), sehingga nomor komponen pasti (`Rxxxx`) dan nilai resistor (`kΩ`) untuk strap VRAM belum bisa dipetakan dari repositori ini tanpa membukanya di BoardViewer dengan `FZKey` yang sah.

### 4.3 Blocker #3 — Risiko Thermal & Fisik BGA-180 Dekat Die GPU Telanjang
* Jarak antara tepi pad `VRAM-1..4` dengan die GPU `GN20-P0` hanya **~1.5–2 mm**.
* Tanpa pelindung panas die (mis. pelat tembaga / koin + Kapton tape) dan *preheater* merata, memanaskan area GDDR6 berisiko melelehkan timah di bawah die GPU (`popcorn`/bridge) atau membuat PCB tipis laptop melengkung (*warping*).
* Seluruh area GPU + VRAM biasanya diberi **underfill / lem sudut (edge-bonding)** oleh pabrik ASUS yang harus dilunakkan dulu dengan hati-hati (150–180°C) sebelum mengangkat IC agar pad tidak terangkat (*pad rip*).

### 4.4 Blocker #4 — Rasio Biaya vs Performa & TGP 35W–50W
* **Estimasi Biaya Komponen + Jasa:** 4× IC `K4ZAF325BM-HC16` (~Rp 700k–1.5M) + Stencil BGA-180 (~Rp 110k–275k) + Jasa teknisi BGA mikro (~Rp 500k–1.2M jika tidak dikerjakan sendiri) = **± Rp 1.3 Juta – 3 Juta** dengan risiko mati total pada GPU/mainboard.
* **Batasan TGP 35W–50W:** Dengan power limit default `35W` (maks `50W`), performa rasterisasi `GA107` tidak akan melampaui kelas RTX 3050 Mobile 35W–50W; manfaat utama 8 GB hanya terasa di game/aplikasi yang sebelumnya mengalami *stutter* atau *crash* akibat kehabisan VRAM 4 GB (tekstur High, AI/Stable Diffusion lokal, editing video 4K).

---

## 5. Sourcing Komponen & Estimasi Harga (Indonesia)

| Item | Pencarian / Part Number | Estimasi Harga (Tokopedia / Shopee) | Catatan |
| :--- | :--- | :--- | :--- |
| **IC GDDR6 16Gb (2 GB/chip) — Butuh 4 pcs** | `K4ZAF325BM-HC16` atau `K4ZAF325BM-HC14` (Samsung `FBGA-180`) | **Rp 175.000 – Rp 528.000 / pcs** *(Total 4 pcs: ± Rp 700k – 2.1M)* | Waspada IC *remark* / *refurbished* murah; cari penjual dengan garansi tes & foto fisik jelas |
| **Stencil Reballing GDDR6** | `Direct heating 90x90 K4ZAF325BM FBGA180` (`0.12 mm`) | **Rp 110.000 – Rp 275.000** (plat 90×90 standar) / **Rp 560k+** (Amaoe) | Pastikan stencil tertulis jelas mendukung `FBGA-180` (`K4ZAF325BM` / `D9WCR` / `D8BZC`) |
| **Bola Timah (Solder Ball)** | **`0.45 mm` Leaded (`Sn63/Pb37`)** *(atau `0.40 mm` khusus stencil lubang sempit)* | **Rp 35.000 – Rp 70.000 / botol** | Datasheet Micron `MT61K512M32KPA` menggunakan pad SMD `Ø0.42 mm` dengan bola standar pabrik `Ø0.47 mm` (ball pitch `0.75 mm` / `0.65×0.80 mm`); untuk reball manual `Sn63/Pb37`, **0.45 mm** adalah ukuran standar terbaik |

---

## 6. Parameter Teknis BGA-180 Rework (Untuk Teknisi)

1. **Persiapan & Proteksi:**
   * Lepas baterai, heatsink, dan bersihkan pasta/gel termal lama.
   * Tutup die GPU `GN20-P0` dan komponen SMD kecil di sekitarnya dengan **Kapton tape + pelat tembaga/koin** sebagai *heat sink* pelindung die.
2. **Preheater Bawah (Wajib untuk PCB multi-layer laptop):**
   * Set preheater di **130°C – 150°C** hingga PCB hangat merata (mencegah *PCB warping* dan menurunkan kebutuhan suhu blower atas).
3. **Blower / Hot Air Station (Kelas `Quick 861DW` / `Atten ST-862D`):**
   * **Angkat IC lama (Timah Lead-Free pabrik + Edge-bonding):** Suhu **360°C – 380°C**, angin **40–50%** (nozzle ~8–10 mm, gerakan memutar di atas IC). Jangan mencongkel paksa sebelum timah dan lem sudut benar-benar cair!
   * **Bersihkan pad PCB:** Gunakan *solder wick* + timah `Sn63/Pb37` (low-melt opsional dengan suhu lebih rendah, pastikan bersih total sebelum pemasangan).
   * **Reball IC `16Gb` baru (`Sn63/Pb37` `0.45 mm`):** Pasang di stencil `FBGA-180`, blower **290°C – 310°C**, angin rendah **25–30%** agar bola tidak beterbangan.
   * **Pasang IC baru ke PCB:** Oleskan flux BGA (*no-clean tacky flux* seperti `Amtech NC-559` asli) tipis dan merata, sejajarkan **Pin-1** sesuai tabel Bagian 2, blower **330°C – 350°C** (timah `Sn63/Pb37` leleh di 183°C) dengan angin **35–45%** hingga IC "menari" (*self-alignment*) saat disentuh pinset sangat ringan.
4. **Modifikasi Resistor Strap & Uji:**
   * Sesuaikan resistor `STRAP0..2` setelah memverifikasi jalur pada BoardView `.fz` dan mengecek dukungan entri memori di dump VBIOS.
   * Uji dengan `GPU-Z` / `MATS/MODS` (NVIDIA diagnostic) untuk memastikan seluruh 4 channel (`A0, A1, B0, B1` / 128-bit) terbaca **8192 MB** tanpa error bit.

---

## 7. Checklist Riset Lanjutan Sebelum Eksekusi

- [ ] **Dump VBIOS live dari Windows** menggunakan `GPU-Z` (tombol Save BIOS) atau `nvflash64 --save m3401qc_3050.rom` untuk memeriksa apakah tabel strap VBIOS `94.07.3b.40.5e` sudah memuat profil IC `16Gb` (`K4ZAF325BM` / `MT61K512M32`).
- [ ] **Catat part number fisik IC VRAM 4 GB bawaan** saat servis/ganti pasta berikutnya (Samsung `K4Z80325BC`, Micron `D9WCW`, atau Hynix `H56C8H24AIR`).
- [ ] **Buka [../boardview/M3500QA_M3500QC_M7500QE_60NB0US0_MB1000.fz](../boardview/M3500QA_M3500QC_M7500QE_60NB0US0_MB1000.fz)** di BoardViewer dengan `FZKey` resmi untuk memetakan nomor komponen `Rxxxx` jalur `STRAP0`, `STRAP1`, `STRAP2` di sekitar `U6401–U6403` dan GPU.
