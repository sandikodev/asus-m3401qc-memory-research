# 05 — Panduan Sourcing IC RAM, Harga Marketplace & Parameter BGA Rework

Dokumen ini merangkum hasil riset pengadaan komponen (*sourcing*) untuk pasar Indonesia serta parameter teknis peralatan solder uap (*hot air rework station*) untuk mengganti 8× IC DDR4 FBGA-96 onboard pada `ASUS M3401QC`.

---

## 1. Kebutuhan Komponen untuk Upgrade 8 GB → 16 GB

Berdasarkan profil SPD di `M3401QC_303.BIN` dan tabel strap `PCBID3..0`:
* **Target IC (butuh 8× keping DDR4-3200 16Gb ×16, package FBGA-96):**
  * **Samsung `K4AAG165WA-BCWE`** (2 GB per chip × 8 = 16 GB; pasangan strap `PCBID3..0 = 1 0 0 0`)
  * **Micron `4ATF1G64HZ-3G2E1` class** (16Gb ×16 DDR4-3200, mis. `MT40A1G16KD-062E:E` / `MT40A1G16TB-062E:F`)
* **Perlengkapan Reballing:**
  * **Stencil BGA-96 DDR4 (`0.45 mm`)** (90×90 mm *direct heat* atau *magnetic jig*)
  * **Solder balls `0.45 mm`** (disarankan **Sn63/Pb37 leaded** untuk suhu reflow lebih aman saat pemasangan ulang)
  * **Tacky Flux *No-Clean*** (mis. Amtech NC-559-V2-TF / Kingbo RMA-218 / Chipquik SMD4300TF10)
  * **Solder wick (*desoldering braid*) + IPA 99% + Kapton tape**

---

## 2. Riset Harga & Jalur Pembelian (Indonesia)

> **Catatan Impor AliExpress → Indonesia:** Sejak kebijakan pembatasan impor ritel lintas negara (Permendag 31/2023), **AliExpress tidak lagi melayani pengiriman ritel langsung ke alamat Indonesia**. Pembelian dari AliExpress membutuhkan *forwarder* / jasa impor, sehingga untuk pengguna di Indonesia jalur **Tokopedia / Shopee lokal** jauh lebih praktis.

| Item | Sumber / Marketplace | Estimasi Harga | Catatan Penting |
| :--- | :--- | :--- | :--- |
| **IC `K4AAG165WA-BCWE` (eceran)** | AliExpress (butuh forwarder) | **$7.86 – $12.79 / pcs** (~Rp 125 rb – Rp 205 rb/pcs) | Untuk 8 pcs: **~Rp 1,0 – 1,64 jt** (belum ongkir/forwarder/bea masuk). |
| **IC `K4AAG165WA-BCWE` (eceran)** | Shopee regional SEA (benchmark) | **~Rp 330 rb – Rp 400 rb / pcs** | Relatif mahal & berisiko mendapat chip rekondisi (*remarked*). |
| **Opsi Donor SO-DIMM 8GB 1Rx16 (Rekomendasi)** | **Tokopedia / Shopee Indonesia** | **~Rp 250 rb – Rp 350 rb / keping** | 1 keping SO-DIMM **8 GB `1Rx16`** (mis. `M471A1G44AB0-CWE` atau `MTA4ATF1G64HZ-3G2E1`) berisi **4× IC original**. Beli **2 keping** = dapat **8× IC original teruji** dengan total **~Rp 500 rb – Rp 700 rb**. |
| **Stencil BGA-96 DDR4 `0.45mm`** | Tokopedia / Shopee Indonesia | **Rp 31.000 – Rp 36.000** (plat 90×90) | Set *jig* lengkap + berbagai ukuran DDR4/DDR5: ~Rp 177.000 – Rp 398.000. |

---

## 3. Spesifikasi Hot Air Rework Station (Blower) yang Direkomendasikan

Mainboard laptop (`M3401QC`) memiliki PCB multi-layer dengan bidang tembaga (*ground plane*) luas yang cepat menyerap panas. Blower murah tipe kipas di gagang atau daya kecil (`< 600W`) berisiko membuat proses pemanasan terlalu lama sehingga merusak PCB (*delamination / popping*).

| Model Station | Daya & Airflow | Akurasi & Karakteristik | Harga Pasar Indonesia (Tokopedia) | Kelayakan |
| :--- | :--- | :--- | :--- | :--- |
| **Atten ST-862D** | **1000 W**, maks **120–130 L/min** | Kalibrasi suhu sangat dekat dengan aktual (diuji di 200°C/360°C/480°C), memiliki ground sasis & relay pemutus heater terpisah. | **~Rp 3.350.000** | **Sangat direkomendasikan** (best value kelas profesional). |
| **Quick 861DW** | **1000 W**, maks **120 L/min** | Standar industri teknisi BGA laptop/HP, akurasi `±2°C`, *closed-loop sensor*, 3 preset memori (`CH1–CH3`). | **~Rp 4.150.000 – Rp 4.850.000** | **Standar industri** (sangat banyak referensi profil dari teknisi global). |
| **Quick 857DW+** | 580 W, maks 50–100 L/min | Suhu nozzle dapat meleset hingga **±45°C** tergantung level angin; daya & aliran udara lebih terbatas untuk papan laptop tebal. | ~Rp 1.000.000 – Rp 1.300.000 | Kurang ideal untuk BGA DDR4 ×8 (rawan *cold joint* atau *over-soak* jika tanpa preheater). |

**Sangat Disarankan Tambahan:** **Preheater / Bottom Heater** (plat pemanas bawah PCB) disetel di **120°C – 150°C** untuk mencegah papan melengkung (*PCB warping*) dan mempercepat pelelehan timah tanpa suhu atas yang ekstrem.

---

## 4. Parameter Suhu, Angin, Nozzle & Flux (Berdasarkan Praktik Teknis BGA)

### A. Tahap Persiapan (Wajib Sebelum Dipanaskan)
1. **Baking (Pengeringan PCB):** Panggang/panaskan mainboard di **100°C – 110°C** (jika lembap) untuk mencegah *popcorn effect* (uap air meledakkan lapisan internal PCB saat mencapai >220°C).
2. **Proteksi Komponen Sekitar:** Tutup CPU, GPU, konektor plastik, dan kapasitor SMD di sekitar area RAM dengan **Kapton tape** (dan pelindung aluminium jika perlu).

### B. Mengangkat IC Lama (Timah Pabrik Lead-Free `SAC305`, Titik Leleh `217°C – 221°C`)
* **Nozzle:** Bulat **8 mm – 10 mm** (atau nozzle kotak khusus BGA RAM).
* **Suhu Blower:**
  * *Tanpa preheater:* **390°C – 420°C** (sesuai praktik teknisi pada Quick 861DW / Atten ST-862D).
  * *Dengan preheater bawah 130°C–150°C:* **360°C – 385°C**.
* **Angin (*Airflow*):** **40% – 60%** (sekitar **50 – 70 L/min** pada skala 1–120). Cukup untuk transfer panas cepat, tetapi jangan terlalu kencang agar resistor/kapasitor 0201 di samping IC tidak bergeser.
* **Banyaknya Flux:** Oleskan *tacky flux* **secukupnya di sekeliling 4 sisi tepi IC** (*"half a puddle"* — cukup untuk meresap masuk ke bawah IC saat hangat). **Jangan membanjiri IC dengan flux**, karena energi panas blower akan habis terpakai menguapkan flux sebelum timah sempat meleleh.
* **Teknik Pengangkatan:** Gerakkan nozzle memutar perlahan di atas badan IC. Tes sentuh sangat ringan di tepi IC dengan pinset; **angkat lurus ke atas hanya jika IC sudah bergerak bebas/mengambang**. Jangan pernah mencongkel paksa karena akan merobek pad PCB (*torn pads*).

### C. Reballing IC Pengganti (Timah Bertimbal `Sn63/Pb37`, Titik Leleh `183°C`)
* **Bola Timah:** Diameter **0.45 mm** (`Sn63/Pb37`).
* **Banyaknya Flux:** Oles **lapisan sangat tipis** (*ultra-thin film*) pada pad bawah IC. Jika terlalu tebal, flux akan naik ke lubang stencil dan membuat bola timah lengket ke stencil.
* **Suhu & Angin:** **280°C – 310°C** dengan **angin sangat pelan (15% – 25% / 15–30 L/min)** agar bola timah 0.45 mm tidak beterbangan sebelum meleleh membentuk bulatan.

### D. Pemasangan IC ke Mainboard (`Sn63/Pb37`)
* Bersihkan seluruh sisa timah pabrik di pad PCB memakai *solder wick* + solder suhu ~350°C lalu bilas bersih dengan IPA 99%.
* **Banyaknya Flux:** Oles **lapisan tipis merata** pada seluruh pad PCB (jika terlalu tebal/menggenang, IC akan "mengapung" dan bergeser saat timah cair).
* **Suhu & Angin:**
  * *Tanpa preheater:* **330°C – 360°C**, angin **35% – 50%** (40–60 L/min).
  * *Dengan preheater 130°C:* **310°C – 335°C**, angin **35% – 50%**.
* **Indikator Matang:** Saat timah mencair, IC akan sedikit turun (*settling*) dan memusat otomatis (*self-centering*). Sentuh tepi IC sangat pelan dengan ujung pinset; jika memantul kembali ke posisi semula, semua bola sudah tersolder. Biarkan dingin alami sebelum dibersihkan dengan IPA.
