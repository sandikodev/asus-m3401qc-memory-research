# 01 — Audit Hardware, Antarmuka & Kelayakan Ekspansi RAM Eksternal

## 1. Identitas Sistem (Terverifikasi Langsung dari OS/SMBIOS)

* **Laptop Model:** `ASUSTeK COMPUTER INC. Vivobook_ASUSLaptop M3401QC`
* **Mainboard (`Win32_BaseBoard`):** `M3401QC` Rev `1.0` (kode PCB fisik seri `M3500QA Rev 2.1` / `60NB0US0-MB1000`)
* **BIOS (`Win32_BIOS`):** `M3401QC.309` (American Megatrends International, LLC., 06/02/2023)
* **CPU:** `AMD Ryzen 5 5600H with Radeon Graphics` (6 Core / 12 Thread, Zen 3 Cezanne, FP6)
* **GPU:** `NVIDIA GeForce RTX 3050 Laptop GPU` (4 GB GDDR6) + `AMD Radeon Graphics` (512 MB shared system RAM)
* **RAM Terpasang:** **8 GB DDR4-3200 Dual Channel**
  * `P0 CHANNEL A` (`DIMM 0`): 4 GB (`4294967296` bytes), Micron `4ATF51264HZ-3G2J1`, 3200 MT/s
  * `P0 CHANNEL B` (`DIMM 0`): 4 GB (`4294967296` bytes), Micron `4ATF51264HZ-3G2J1`, 3200 MT/s
  * **Slot SO-DIMM Kosong:** **0** (seluruh RAM disolder langsung ke mainboard)
* **Storage Terpasang:** `SanDisk SD7SN6S-512G-1006` (512 GB)

---

## 2. Seluruh Antarmuka (Interfaces) yang Dimiliki Laptop

### Antarmuka Internal
* **1× M.2 2280 NVMe (PCIe 3.0 x4)** — terisi SSD utama; menurut spesifikasi resmi ASUS, ruang PCB di sekitar slot hanya muat SSD *single-sided*.
* **1× M.2 Key-E (PCIe x1 + USB)** — terisi modul Wi-Fi/Bluetooth (`WLAN`).
* **0× Slot SO-DIMM** — seluruh 8× IC DDR4 disolder *onboard*.

### Antarmuka Eksternal (I/O)
* **1× USB 3.2 Gen 1 Type-C** (maks. 5 Gbps — **bukan** USB4 dan **bukan** Thunderbolt).
* **1× USB 3.2 Gen 1 Type-A** (maks. 5 Gbps).
* **2× USB 2.0 Type-A** (maks. 480 Mbps).
* **1× HDMI 1.4**, **1× MicroSD Card Reader**, **1× 3.5mm Combo Audio Jack**, **1× DC-in**.

---

## 3. Mengapa Ekstender / Adapter "DDR4/DDR5 to M.2 NVMe" Tidak Bisa Dipakai?

Hasil penelusuran di **AliExpress, Amazon, eBay, dan Alibaba** memastikan **tidak ada adapter fisik yang dapat mengubah slot M.2 NVMe laptop menjadi slot RAM (SO-DIMM / Long-DIMM)**:

1. **Perbedaan Bus & Protokol:**
   * Slot **M.2 NVMe** hanya membawa jalur **PCIe 3.0** (untuk perangkat blok/periferal), sedangkan RAM DDR4 terhubung langsung ke **memory controller** CPU dengan sinyal listrik, timing, dan bus alamat/data JEDEC DDR4 tersendiri.
   * Tidak ada jembatan pasif yang bisa menghubungkan modul SO-DIMM/UDIMM ke slot M.2 PCIe.
2. **Produk Bernama Mirip yang Beredar di Marketplace (Bukan Penambah RAM):**
   * *M.2 NVMe Extender / Transfer Card (2230/2242 → 2280)* → hanya pemanjang fisik SSD NVMe.
   * *PCIe x16 to M.2 NVMe Adapter* → memasang SSD M.2 ke slot PCIe desktop.
   * *SO-DIMM to UDIMM (Long-DIMM) Adapter* → adaptor fisik dari RAM laptop ke slot RAM desktop.
   * *M.2 NVMe to PCIe x4/x16 Riser* → untuk eGPU/kartu PCIe, tidak mendukung modul RAM DDR4/5.
3. **Bagaimana dengan Teknologi CXL (RAM lewat PCIe)?**
   * Kartu ekspansi RAM berbasis PCIe yang nyata memang ada, yaitu **CXL 1.1/2.0 Type 3 Memory Expander** (mis. *Gigabyte AI Top CXL R5X4*, *Samsung CMM-D*, *Marvell Structera X*, *Nebulux AIC-CXL-D44*).
   * Namun kartu CXL menggunakan **PCIe 5.0 x16** berukuran besar (butuh daya 8-pin + server/workstation RDIMM) dan **wajib didukung oleh CPU, chipset, serta BIOS berprotokol CXL**.
   * `AMD Ryzen 5 5600H` hanya mendukung **PCIe 3.0** dan **tidak memiliki dukungan CXL**.

---

## 4. Mitigasi Tanpa Bongkar Hardware (Software)

Selama tetap di RAM 8 GB onboard, langkah paling efektif untuk mencegah *Out-Of-Memory (OOM)* saat menjalankan WSL2 + beban berat:
* Mengatur **swap WSL2** (mis. `swap=8GB` & `autoMemoryReclaim=gradual` di `.wslconfig`) serta **Pagefile Windows** pada SSD NVMe.
* Mengaktifkan **zram** di kernel Linux jika diperlukan untuk kompresi halaman memori di RAM.
