# ASUS Vivobook Pro 14 OLED (`M3401QC` / `M3500QA Rev 2.1`) — RAM & VRAM Upgrade Research

Dokumentasi riset teknis, audit antarmuka hardware, pemetaan komponen mainboard, analisis firmware BIOS (`M3401QC_303.BIN`), dan konfigurasi resistor strap `PCBID0–PCBID3` untuk **ASUS Vivobook Pro 14 OLED (`M3401QC`)**.

> **Status Riset Saat Ini:**  
> - **Fokus Aktif:** **System RAM (DDR4 Memory Down)** — selesai diaudit dari sistem langsung, dump BIOS resmi, dokumentasi servis, dan skematik referensi `M3400QA R2.0`.  
> - **Tahap Berikutnya:** **VRAM (GDDR6 RTX 3050)** — pemetaan awal posisi IC sudah selesai (`VRAM-1..4`); analisis mendalam VBIOS/strap VRAM menunggu pembukaan `.fz` BoardView.

---

## Ringkasan Cepat

| Komponen | Spesifikasi Terverifikasi (`M3401QC`) | Status Upgrade |
| :--- | :--- | :--- |
| **Mainboard** | `ASUSTeK COMPUTER INC. M3401QC` (PCB `M3500QA Rev 2.1` / `60NB0US0-MB1000`) | — |
| **CPU / APU** | AMD Ryzen 5 5600H (Zen 3 Cezanne, Socket FP6, PCIe 3.0) | Soldered BGA |
| **System RAM** | **8 GB DDR4-3200 Dual Channel** (`2× 4 GB` Micron `4ATF51264HZ-3G2J1`, 8× IC `MT40A512M16TB-062E:J` / `D9WWP`) | **Soldered onboard (0 slot SO-DIMM kosong).** Upgrade butuh reball 8× IC + ubah strap `PCBID0..3` |
| **dGPU** | NVIDIA GeForce RTX 3050 Laptop (`GN20-P0-A1`) | Soldered BGA |
| **VRAM** | **4 GB GDDR6** (4× IC di sekitar GPU) | Soldered BGA (belum dianalisis mendalam) |
| **Ekspansi NVMe/USB** | 1× M.2 2280 NVMe PCIe 3.0 x4, 1× M.2 WLAN, USB 3.2 Gen 1 (5 Gbps) | **Tidak bisa** dipakai untuk ekspansi RAM fisik (tidak ada CXL / USB4 / adapter DDR-to-NVMe) |

---

## Peta Komponen Mainboard (`M3401QC` / `M3500QC`)

### 1. Tampak Keseluruhan Mainboard
![Overview Komponen Mainboard M3401QC](assets/images/m3401qc-components-overview.png)

### 2. Detail Area CPU, System RAM, GPU & VRAM
![Detail RAM dan VRAM M3401QC](assets/images/m3401qc-ram-detail-annotated.png)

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
│   ├── 03-vram-gddr6-notes.md                 # Catatan awal VRAM GDDR6 RTX 3050 (rencana riset lanjut)
│   └── 04-tools-and-methodology.md            # Panduan tools riset di WSL (OpenBoardView, BIOS, PDF)
├── assets/
│   └── images/
│       ├── m3401qc-motherboard-clean.jpg      # Foto bersih mainboard M3401QC/M3500QC
│       ├── m3401qc-components-overview.png    # Anotasi keseluruhan komponen mainboard
│       └── m3401qc-ram-detail-annotated.png   # Anotasi zoom area RAM-IC1..4, CPU, GPU, VRAM-1..4
├── boardview/
│   └── M3500QA_M3500QC_M7500QE_60NB0US0_MB1000.fz   # BoardView resmi (.fz terenkripsi, butuh FZKey)
├── schematics/
│   └── reference/
│       └── ASUS_M3400QA_R2.0_Schematic.pdf    # Skematik PDF board saudara M3400QA R2.0 (referensi arsitektur)
└── firmware/
    └── bios/
        ├── M3401QC_303.BIN                    # Dump BIOS SPI 16 MB M3401QC v303
        └── M3401QCAS_EC_ITE.bin               # Dump firmware EC ITE 128 KB
```

---

## Daftar Dokumentasi Lengkap

1. [01 — Audit Hardware, Antarmuka & Kelayakan Adapter NVMe-to-RAM](docs/01-hardware-and-interfaces.md)
2. [02 — Analisis RAM Onboard, Profil SPD BIOS & Konfigurasi Resistor `PCBID0–PCBID3`](docs/02-ram-onboard-and-pcbid.md)
3. [03 — Catatan Awal VRAM GDDR6 (NVIDIA RTX 3050)](docs/03-vram-gddr6-notes.md)
4. [04 — Metodologi & Tools Riset di WSL2](docs/04-tools-and-methodology.md)
