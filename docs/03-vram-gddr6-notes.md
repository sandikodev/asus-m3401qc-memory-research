# 03 — Catatan Awal VRAM GDDR6 (NVIDIA GeForce RTX 3050 Laptop)

> **Status:** Tahap identifikasi fisik awal. Analisis mendalam VBIOS & resistor strap VRAM akan dilanjutkan pada fase riset berikutnya.

## 1. Spesifikasi & Tata Letak Fisik

* **GPU:** NVIDIA GeForce RTX 3050 Laptop (`GN20-P0-A1`)
* **Kapasitas VRAM Bawaan:** **4 GB GDDR6** (4× IC @ 1 GB / 8 Gb per keping)
* **Posisi di Mainboard (`M3401QC`):**
  * **2× IC di atas die GPU** (`VRAM-1`, `VRAM-2`)
  * **2× IC di sebelah kanan die GPU** (`VRAM-3`, `VRAM-4`)
  * Seluruhnya berada di sisi atas PCB mengelilingi GPU RTX 3050 — terpisah dari deretan 4× IC System RAM yang berada di atas CPU.

Lihat penandaan `VRAM-1` s/d `VRAM-4` berwarna **cyan** pada:
* [../assets/images/m3401qc-ram-detail-annotated.png](../assets/images/m3401qc-ram-detail-annotated.png)

## 2. Catatan Riset Lanjutan (To-Do)

1. Identifikasi part number fisik chip GDDR6 pada unit (Samsung / Micron / Hynix).
2. Ekstrak & inspeksi modul VBIOS yang tertanam di [../firmware/bios/M3401QC_303.BIN](../firmware/bios/M3401QC_303.BIN) untuk melihat tabel strap VRAM (`VRAM_ID` / `STRAP0..3`) yang didukung oleh VBIOS RTX 3050 Laptop (`GN20-P0-A1`).
3. Petakan resistor strap VRAM pada BoardView [../boardview/M3500QA_M3500QC_M7500QE_60NB0US0_MB1000.fz](../boardview/M3500QA_M3500QC_M7500QE_60NB0US0_MB1000.fz) setelah file `.fz` dibuka di BoardView viewer.
