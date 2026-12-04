# 02 — Analisis RAM Onboard, Profil SPD BIOS & Konfigurasi Resistor `PCBID0–PCBID3`

## 1. Tata Letak Fisik IC RAM di Mainboard `M3401QC`

Pada mainboard `ASUS M3401QC` (`M3500QA Rev 2.1`), kedua channel memori (`Channel A` 64-bit dan `Channel B` 64-bit) **sudah terisi penuh**:
* **Total IC:** **8× keping IC DDR4 FBGA-96 (`x16`)**
  * **4× IC di sisi atas PCB** (`RAM-IC1`, `RAM-IC2`, `RAM-IC3`, `RAM-IC4` — berjejer horizontal tepat di atas CPU).
  * **4× IC di sisi balik PCB** (`RAM-IC5..IC8` — berada di belakang area CPU).
* **Tidak ada pad BGA kosong.** Untuk upgrade kapasitas (mis. 8 GB → 16 GB), **ke-8 IC lama wajib di-desolder seluruhnya** dan diganti 8× IC baru berdensitas 16 Gb (2 GB per chip), bukan sekadar menambah IC.

Lihat penandaan posisi fisik dan orientasi **titik Pin-1 (sudut kanan bawah setiap IC)** pada:
* [../assets/images/m3401qc-components-overview.png](../assets/images/m3401qc-components-overview.png)
* [../assets/images/m3401qc-ram-detail-annotated.png](../assets/images/m3401qc-ram-detail-annotated.png)
* [../assets/images/m3500qa-r2.1-side-a-ram-zoom.png](../assets/images/m3500qa-r2.1-side-a-ram-zoom.png) *(1200 DPI Side A: `RAM-IC1..4`, `SEC K4AAG165WA-BCWE`, `PJP8604`)*
* [../assets/images/m3500qa-r2.1-side-b-ram-zoom.png](../assets/images/m3500qa-r2.1-side-b-ram-zoom.png) *(1200 DPI Side B: `RAM-IC5..8`, `SEC K4AAG165WA-BCWE`)*

---

## 2. Profil SPD Resmi di Dalam Dump BIOS `M3401QC_303.BIN`

Dari ekstraksi string SPD langsung di [../firmware/bios/M3401QC_303.BIN](../firmware/bios/M3401QC_303.BIN), BIOS resmi `M3401QC` menyimpan **4 profil RAM onboard** berikut:

| Part Number SPD di BIOS | Vendor | Kapasitas Total | Organisasi | Keping IC (`×8`) |
| :--- | :--- | :---: | :---: | :--- |
| **`4ATF51264HZ-3G2J1`** *(unit saat ini)* | Micron | **8 GB** | `2× 4 GB` (1Rx16) | `MT40A512M16TB-062E:J` (marking `D9WWP`) ×8 |
| **`HMA851S6CJR6N-XN`** | SK Hynix | **8 GB** | `2× 4 GB` (1Rx16) | `H5AN8G6NCJ-RXNC` ×8 |
| **`4ATF1G64HZ-3G2E1`** | Micron | **16 GB** | `2× 8 GB` (1Rx16) | Micron 16Gb ×16 DDR4-3200 ×8 |
| **`M471A1G44AB0-CWE`** | Samsung | **16 GB** | `2× 8 GB` (1Rx16) | `K4AAG165WA-BCWE` ×8 |

---

## 3. Tabel Konfigurasi Strap `PCBID3–PCBID0`

BIOS / memory controller membaca 4 pin GPIO strap **`PCBID0`**, **`PCBID1`**, **`PCBID2`**, **`PCBID3`** untuk memilih profil SPD & timing yang sesuai saat boot:

| `PCBID3` | `PCBID2` | `PCBID1` | `PCBID0` | Konfigurasi RAM Onboard (`M3401Q` / `M3500QA`) |
| :---: | :---: | :---: | :---: | :--- |
| **1** *(High)* | **1** *(High)* | **0** *(Low)* | **0** *(Low)* | **Micron 8 GB:** `MT40A512M16TB-062E:J` (`D9WWP`) ×8 — *konfigurasi unit saat ini* |
| **0** *(Low)* | **1** *(High)* | **0** *(Low)* | **0** *(Low)* | **Hynix 8 GB:** `H5AN8G6NCJ-RXNC` ×8 |
| **1** *(High)* | **0** *(Low)* | **0** *(Low)* | **0** *(Low)* | **Samsung 16 GB:** `SEC K4AAG165WA-BCWE` ×8 |
| *(perlu verifikasi boardview/unit donor)* | — | — | — | **Micron 16 GB:** `4ATF1G64HZ-3G2E1` ×8 *(profil tersedia di `M3401QC_303.BIN`)* |

*(Sumber tabel strap: dokumentasi servis komunitas teknisi `VLab` untuk `M3401Q / M3500QA`, terkonfirmasi cocok dengan profil SPD di `M3401QC_303.BIN`.)*

---

## 4. Arsitektur Rangkaian Resistor Strap (Referensi Skematik `M3400QA R2.0`)

Karena **Schematic `.pdf` resmi `M3401QC` / `M3500QA R2.1` belum tersedia secara publik** (teknisi servis sendiri menggunakan BoardView `.fz`), kita menggunakan skematik saudara dekatnya [../schematics/reference/ASUS_M3400QA_R2.0_Schematic.pdf](../schematics/reference/ASUS_M3400QA_R2.0_Schematic.pdf) (platform sama: `AMD Cezanne FP6 + DDR4 Memory Down`) sebagai referensi cara kerja rangkaian resistor strap:

Pada **Halaman 7 (`Sheet 9 of 54` — `FP5 CLK/LPC/SD/EMMC/SPI`)**:
* Setiap sinyal **`PCBID0`**, **`PCBID1`**, **`PCBID2`**, **`PCBID3`** memiliki **pasangan resistor pull-up dan pull-down**:
  * **Pull-up ke `+1.8VSUS` (`1` / High):** di `M3400QA` memakai `R0914`, `R0915`, `R0916` (`10KΩ /RAM`), dan `R0920` (`10KΩ @`).
  * **Pull-down ke `GND` (`0` / Low):** di `M3400QA` memakai `R0917`, `R0918`, `R0919` (`2.2KΩ /RAM`), dan `R0922` (`2.2KΩ @`) / `R0921` (`10KΩ @`).
* Untuk mengubah bit dari `1` → `0` (atau sebaliknya), **resistor dipindahkan dari pad pull-up `+1.8VSUS` ke pad pull-down `GND`** (atau sebaliknya) — jangan memasang keduanya sekaligus.

### Catatan Penting untuk Menentukan Nomor `Rxxxx` Persis di `M3401QC`
* Nomor `R0914–R0922` di atas adalah milik PCB `M3400QA R2.0`.
* Untuk mendapatkan **nomor komponen `Rxxxx` dan koordinat pad persis di mainboard `M3401QC` (`M3500QA Rev 2.1`)**, buka file BoardView [../boardview/M3500QA_M3500QC_M7500QE_60NB0US0_MB1000.fz](../boardview/M3500QA_M3500QC_M7500QE_60NB0US0_MB1000.fz) di viewer BoardView (seperti **OpenBoardView** dengan `FZKey` pada `obv.conf`), lalu cari net `PCBID0`, `PCBID1`, `PCBID2`, `PCBID3`.
