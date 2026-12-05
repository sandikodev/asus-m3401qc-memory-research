# ASUS Vivobook Pro 14 OLED (`M3401QC` / `M3500QA Rev 2.1`) — RAM & VRAM Upgrade Research

<p align="center">
  <img src="assets/images/m3401qc-laptop.png" alt="ASUS Vivobook Pro 14 OLED M3401QC" width="380" />
</p>

Dokumentasi riset teknis, audit antarmuka hardware, pemetaan komponen mainboard, analisis firmware BIOS (`M3401QC_303.BIN`), konfigurasi resistor strap `PCBID0–PCBID3`, serta panduan *sourcing* IC & parameter *BGA rework* untuk **ASUS Vivobook Pro 14 OLED (`M3401QC`)**.

> **Status Riset Saat Ini:**  
> - **Fokus Aktif:** **System RAM (DDR4 Memory Down)** — selesai diaudit dari sistem langsung, dump BIOS resmi, dokumentasi servis, skematik referensi `M3400QA R2.0`, scan HD 1200 DPI `M3500QA R2.1`, *sourcing* marketplace Indonesia, parameter rework BGA, serta **deep audit & downside modder** ([lihat dokumen 06](docs/06-audit-downsides-and-checklist.md)).  
> - **Tahap Berikutnya:** **VRAM (GDDR6 RTX 3050)** — pemetaan awal posisi IC sudah selesai (`VRAM-1..4`); analisis mendalam VBIOS/strap VRAM menunggu pembukaan `.fz` BoardView.
>
> **Peringatan Penting untuk Modder:**
> - **Maksimal realistis = 16 GB** (32 GB tidak didukung oleh tabel SPD BIOS `M3401QC` maupun konfigurasi `8× FBGA-96 x16` standar).
> - **Jangan langsung flash dump BIOS di repo** (`M3401QC.304`/`305`) ke laptop Anda — unit produksi sudah di `M3401QC.309`, dan wajib backup BIOS asli unit sendiri.
> - **Blocker sebelum menyolder:** Nomor fisik resistor `Rxxxx` untuk `PCBID0..3` di `M3500QA R2.1` belum terbuka karena file `.fz` masih terenkripsi (`R0914–R0922` di PDF adalah referensi `M3400QA R2.0`). Baca [06 — Deep Audit & Downsides](docs/06-audit-downsides-and-checklist.md) sebelum eksekusi.

---

## Spesifikasi Lengkap Unit Riset (`M3401QC`)

| Komponen | Spesifikasi Terverifikasi | Catatan Upgrade / Ekspansi |
| :--- | :--- | :--- |
| **Model Laptop** | `ASUSTeK COMPUTER INC. Vivobook_ASUSLaptop M3401QC` | — |
| **Mainboard** | `ASUSTeK COMPUTER INC. M3401QC` Rev `1.0` (PCB `M3500QA Rev 2.1` / `60NB0US0-MB1000`) | — |
| **BIOS** | `M3401QC.309` (AMI, 06/02/2023) | Simpan 4 profil SPD RAM onboard |
| **OS** | Microsoft Windows 11 Pro (`10.0.26300`, 64-bit) + WSL2 Ubuntu | — |
| **CPU / APU** | AMD Ryzen 5 5600H (6C/12T, Zen 3 Cezanne, FP6, PCIe 3.0) | Soldered BGA; tanpa CXL & USB4 |
| **Layar** | 14.0" OLED `2880 × 1800` (2.8K, 16:10, 90Hz, 0.2ms, 100% DCI-P3, `DISPLAY\SDC4154`) | — |
| **System RAM** | **8 GB DDR4-3200 Dual Channel** (`2× 4 GB` Micron `4ATF51264HZ-3G2J1`, 8× IC `MT40A512M16TB-062E:J` / `D9WWP`) | **Soldered onboard (0 slot SO-DIMM).** Upgrade butuh reball 8× IC + ubah strap `PCBID0..3` |
| **dGPU & VRAM** | NVIDIA GeForce RTX 3050 Laptop (`GN20-P0-A1`) + **4 GB GDDR6** (4× IC) | Soldered BGA (belum dianalisis mendalam) |
| **iGPU** | AMD Radeon Graphics (512 MB shared system RAM) | — |
| **Storage** | `SanDisk SD7SN6S-512G-1006` (512 GB) di 1× M.2 2280 NVMe PCIe 3.0 x4 | Hanya muat SSD *single-sided* |
| **Wi-Fi / BT** | `Intel(R) Wi-Fi 6 AX200 160MHz` (M.2 Key-E `WLAN`) | — |
| **Port I/O** | 1× USB 3.2 Gen 1 Type-C (5Gbps), 1× USB 3.2 Gen 1 Type-A, 2× USB 2.0 Type-A, 1× HDMI 1.4, MicroSD, Audio Jack | **Tidak bisa** untuk ekspansi RAM fisik |

---

## Peta Komponen Mainboard (`M3401QC` / `M3500QC`)

### 1. Tampak Keseluruhan Mainboard
![Overview Komponen Mainboard M3401QC](assets/images/m3401qc-components-overview.png)

### 2. Detail Area CPU, System RAM, GPU & VRAM
![Detail RAM dan VRAM M3401QC](assets/images/m3401qc-ram-detail-annotated.png)

### 3. Scan HD 1200 DPI `M3500QA Rev 2.1` (Kedua Sisi PCB — 8× `K4AAG165WA-BCWE` 16 GB)
* **Side A (Sisi Bawah / Bottom Cover — `RAM-IC1..4` + `PJP8604`):**
  ![Side A 1200 DPI RAM Zoom](assets/images/m3500qa-r2.1-side-a-ram-zoom.png)
* **Side B (Sisi Keyboard — `RAM-IC5..8`):**
  ![Side B 1200 DPI RAM Zoom](assets/images/m3500qa-r2.1-side-b-ram-zoom.png)
* **Side B Overview (`M3500QA MAIN BOARD R2.1`):**
  ![Side B Overview](assets/images/m3500qa-r2.1-side-b-overview.png)

* **Merah (`RAM-IC1` s/d `RAM-IC4`):** 4× IC System RAM DDR4 FBGA-96 di sisi atas PCB (+ **4× IC di sisi balik PCB** tepat di belakang area CPU = total **8× IC**).
* **Kuning (`CPU`):** AMD Ryzen 5 5600H (FP6).
* **Hijau (`GPU`):** NVIDIA GeForce RTX 3050 Laptop (`GN20-P0-A1`).
* **Cyan (`VRAM-1` s/d `VRAM-4`):** 4× IC GDDR6 milik RTX 3050 (**bukan** RAM sistem).
* **Oranye (`SSD`):** Slot M.2 2280 NVMe PCIe 3.0 x4 (hanya mendukung SSD *single-sided*).
* **Magenta (`WLAN`):** Slot M.2 Wi-Fi/Bluetooth.

---

## Struktur Repositori

```text
.
├── README.md                                  # Ringkasan riset, peta visual & navigasi
├── docs/
│   ├── 01-hardware-and-interfaces.md          # Audit hardware, interface I/O & analisis adapter NVMe/CXL
│   ├── 02-ram-onboard-and-pcbid.md            # Detail IC RAM, profil SPD BIOS & konfigurasi strap PCBID0..3
│   ├── 03-vram-gddr6-notes.md                 # Deep audit & riset upgrade VRAM GDDR6 RTX 3050 (4GB -> 8GB)
│   ├── 04-tools-and-methodology.md            # Panduan tools riset di WSL (OpenBoardView, BIOS, PDF)
│   ├── 05-ic-sourcing-and-bga-rework.md       # Harga IC di Shopee/Tokopedia/AliExpress & parameter blower BGA
│   └── 06-audit-downsides-and-checklist.md    # Deep audit, batasan 32GB, risiko hardware/BIOS & checklist modder
├── assets/
│   ├── images/
│   │   ├── m3401qc-laptop.png                 # Foto resmi ASUS Vivobook Pro 14 OLED (M3401)
│   │   ├── m3401qc-motherboard-clean.jpg      # Foto bersih mainboard M3401QC/M3500QC
│   │   ├── m3401qc-components-overview.png    # Anotasi keseluruhan komponen mainboard
│   │   ├── m3401qc-ram-detail-annotated.png   # Anotasi zoom area RAM-IC1..4, CPU, GPU, VRAM-1..4
│   │   ├── m3500qa-r2.1-side-a-ram-zoom.png   # Zoom 1200 DPI 1:1 Side A (RAM-IC1..4 + PJP8604)
│   │   ├── m3500qa-r2.1-side-a-vram-zoom.png  # Anotasi zoom 1200 DPI Side A (GPU + VRAM-1..4 / U6401..U6403)
│   │   ├── m3500qa-r2.1-side-b-ram-zoom.png   # Zoom 1200 DPI 1:1 Side B (RAM-IC5..8)
│   │   └── m3500qa-r2.1-side-b-overview.png   # Overview Side B (Back of CPU + PCB ID R2.1)
│   └── scans/
│       ├── m3500qa-r2.1-side-a-top.jpg        # Scan 1200 DPI Side A (14028x6432)
│       └── m3500qa-r2.1-side-b-bottom.jpg     # Scan 1200 DPI Side B (14016x6418)
├── boardview/
│   └── M3500QA_M3500QC_M7500QE_60NB0US0_MB1000.fz   # BoardView resmi (.fz terenkripsi, butuh FZKey)
├── schematics/
│   └── reference/
│       └── ASUS_M3400QA_R2.0_Schematic.pdf    # Skematik PDF board saudara M3400QA R2.0 (referensi arsitektur)
└── firmware/
    └── bios/
        ├── M3401QC_303.BIN                    # Dump BIOS SPI 16 MB (internal M3401QC.304, referensi SPD)
        ├── M3401_AMD_Ryzen_5000_16MB.bin      # Dump BIOS SPI 16 MB (internal M3401QC.305, referensi SPD)
        └── M3401QCAS_EC_ITE.bin               # Dump firmware EC ITE 128 KB
```

---

## Daftar Dokumentasi Lengkap

1. [01 — Audit Hardware, Antarmuka & Kelayakan Adapter NVMe-to-RAM](docs/01-hardware-and-interfaces.md)
2. [02 — Analisis RAM Onboard, Profil SPD BIOS & Konfigurasi Resistor `PCBID0–PCBID3`](docs/02-ram-onboard-and-pcbid.md)
3. [03 — Deep Audit & Riset Upgrade VRAM GDDR6 (NVIDIA RTX 3050)](docs/03-vram-gddr6-notes.md)
4. [04 — Metodologi & Tools Riset di WSL2](docs/04-tools-and-methodology.md)
5. [05 — Panduan Sourcing IC, Harga Marketplace & Parameter BGA Rework](docs/05-ic-sourcing-and-bga-rework.md)
6. [06 — Deep Audit, Downside Modding & Checklist Sebelum Eksekusi](docs/06-audit-downsides-and-checklist.md)
