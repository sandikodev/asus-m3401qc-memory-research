# 06 — Deep Audit, Downside Modding & Checklist Sebelum Eksekusi

Dokumen ini merangkum hasil audit jujur (*deep audit*) dari seluruh temuan riset agar modder atau teknisi memahami **risiko nyata, batasan teknis, jebakan komponen, serta kelayakan biaya** sebelum menyentuh solder uap pada mainboard `ASUS Vivobook Pro 14 OLED (M3401QC / M3500QA Rev 2.1)`.

---

## 1. Status Dump Firmware di Repo (Jangan Asal Flash!)

Di folder `firmware/bios/` terdapat dua dump BIOS 16 MB dan satu dump EC 128 KB:
* `M3401QC_303.BIN` → setelah diperiksa string internalnya ternyata berisi **`M3401QC.304`** (bukan 303).
* `M3401_AMD_Ryzen_5000_16MB.bin` → berisi **`M3401QC.305`**.
* `M3401QCAS_EC_ITE.bin` → firmware EC ITE `128 KB`.

**Mengapa TIDAK BOLEH langsung di-flash ke laptop Anda:**
1. **Versi lebih lama dari unit Anda:** BIOS resmi terbaru di situs ASUS (`https://www.asus.com/wa/supportonly/m3401qc/helpdesk_bios/`) adalah **`Version 309`** (`2023/07/19`), sama dengan yang sudah terpasang di laptop Anda (`M3401QC.309`). Mem-flash file `304`/`305` berarti melakukan *downgrade* dari dump pihak ketiga.
2. **Risiko menimpa DMI & lisensi Windows:** Dump BIOS penuh 16 MB dari mesin lain mengandung area DMI (Serial Number, UUID, MAC address, dan Windows OEM product key).
3. **Tidak diperlukan untuk upgrade RAM 8 GB → 16 GB:** Baik versi `304`, `305`, maupun `309` sudah menyimpan 4 profil SPD onboard (`8 GB` & `16 GB`). Langkah yang benar adalah **mem-backup dump BIOS asli dari chip SPI laptop Anda sendiri** (via CH341A/RT809F) sebelum bekerja—bukan menimpanya dengan dump orang lain.
4. **Firmware EC (`M3401QCAS_EC_ITE.bin`):** Tidak mengatur kapasitas RAM dan tidak perlu di-flash saat upgrade RAM.

---

## 2. Mengapa Upgrade ke 32 GB Tidak Realistis pada `M3401QC`

Meskipun `Win32_PhysicalMemoryArray` melaporkan `MaxCapacity: 33554432` (32 GB — batas teoretis memory controller `Ryzen 5 5600H`), secara praktis **maksimal realistis pada board `M3401QC` adalah 16 GB**:
1. **Tidak ada profil SPD 32 GB di BIOS:** Pembacaan langsung `M3401QC_303.BIN` (`304`) dan `M3401_AMD_Ryzen_5000_16MB.bin` (`305`) hanya menemukan 4 profil onboard:
   * `4ATF51264HZ-3G2J1` (Micron 8 GB)
   * `HMA851S6CJR6N-XN` (SK Hynix 8 GB)
   * `4ATF1G64HZ-3G2E1` (Micron 16 GB)
   * `M471A1G44AB0-CWE` (Samsung 16 GB)
2. **Tidak ada entri `PCBID` resmi untuk 32 GB:** ASUS hanya merilis SKU pabrikan **8 GB** dan **16 GB** untuk `M3401QC`.
3. **Keterbatasan fisik 8× pad `FBGA-96 (x16)`:** Untuk mencapai 32 GB hanya dengan 8× chip, dibutuhkan chip `32Gb ×16` (4 GB per chip) berarsitektur *dual-die package* (DDP / 2-rank) yang langka di pasar consumer DDR4, membutuhkan jalur rank kedua (`CS1#`, `CKE1`, `ODT1`) terhubung di PCB, serta *custom BIOS/SPD modding*.

---

## 3. Celah Kritis yang Masih Harus Diverifikasi Sebelum Menyolder

1. **Nomor & posisi fisik resistor `PCBID0–PCBID3` (`Rxxxx`) pada `M3401QC` (`M3500QA R2.1`) belum terkonfirmasi:**
   * Nomor `R0914–R0922` pada `schematics/reference/ASUS_M3400QA_R2.0_Schematic.pdf` adalah milik board saudara **`M3400QA R2.0`** (UMA, tanpa GPU RTX 3050), **bukan** nomor komponen persis di `M3500QA R2.1` (`M3401QC`).
   * File `boardview/M3500QA_M3500QC_M7500QE_60NB0US0_MB1000.fz` masih terenkripsi (`FZKey` belum tersedia).
   * Belum terverifikasi pula apakah `M3401QC` (varian dGPU RTX 3050) memakai kombinasi bit `PCBID3..0` yang 100% identik dengan `M3401QA` (UMA). **Salah memindahkan 1 bit resistor strap dapat menyebabkan laptop *black screen / no POST*.**
2. **Belum ada foto makro dari unit fisik Anda sendiri:**
   * Unit Anda memakai chip **Micron** (`4ATF51264HZ-3G2J1`), sedangkan scan 1200 DPI di repo adalah unit varian **Samsung 16 GB** (`K4AAG165WA-BCWE`) versi UMA. Sebelum eksekusi, area CPU/APU unit Anda (sisi atas & sisi balik) perlu difoto makro untuk mencocokkan posisi resistor bawaan (`Micron 8 GB = 1 1 0 0`).

---

## 4. Downside Hardware, Risiko Rework & Jebakan Komponen

1. **0 Pad BGA Kosong (Wajib Copot Semua 8 IC):**
   * Kedua channel memori (`4×` di Side A + `4×` di Side B) sudah terisi penuh. Anda harus men-desolder seluruh 8× IC lama, membersihkan pad, lalu memasang 8× IC baru.
2. **Jebakan Membeli Modul Donor SO-DIMM (`FBGA-78` vs `FBGA-96`):**
   * Banyak SO-DIMM 8 GB DDR4-3200 di pasaran memakai **8 chip `8Gb ×8` (`FBGA-78`)**, yang **secara fisik tidak akan muat** di pad `FBGA-96 (x16)` mainboard `M3401QC`.
   * Wajib dipastikan donor yang dibeli adalah **`1Rx16` (hanya 4 keping IC per keping SO-DIMM)** dengan kode chip persis `K4AAG165WA-BCWE` (Samsung) atau `MT40A1G16...` (Micron 16Gb ×16).
   * IC eceran murah di marketplace berisiko chip rekondisi (*remarked*) atau mati sebelah.
3. **Risiko Kerusakan Fisik PCB & Komponen Bersebelahan:**
   * Posisi `RAM-IC1..4` sangat dekat dengan die **CPU Ryzen 5 5600H** dan `RAM-IC5..8` berada di sisi sebaliknya dekat kapasitor decoupling CPU.
   * Pemanasan berulang pada 8× IC tanpa *preheater* dan kontrol profil suhu berisiko menyebabkan:
     * **Torn pads / jalur putus** akibat menarik IC sebelum timah lead-free pabrik (`217–221°C`) mencair merata.
     * **PCB warping / delamination (*popcorn effect*)** jika papan lembap dipanaskan mendadak tanpa *baking* (`100–110°C`).
     * **Cold solder joint / bridging** di bawah BGA yang sulit didiagnosis tanpa mesin X-ray atau pengalaman mikroskopi.
     * **Stres termal pada CPU / VRM** di sebelah area RAM.
4. **Pertimbangan Biaya vs Nilai Laptop:**
   * Jika harus membeli sendiri blower kelas BGA (`Atten ST-862D` ~Rp 3,35 jt / `Quick 861DW` ~Rp 4,15–4,85 jt) + preheater + stencil + flux + 8× IC (~Rp 500–700 rb via donor SO-DIMM atau Rp 1–1,6 jt eceran), total modalnya mencapai **~Rp 4,5 – 6 juta** untuk menaikkan 1 laptop dari 8 GB → 16 GB.
   * Untuk penggunaan praktis (bukan tujuan belajar/hobi rework), opsi yang jauh lebih rasional secara ekonomi dan risiko adalah **menyerahkan ke teknisi spesialis reballing laptop** yang sudah memiliki mesin BGA + akses BoardView `.fz`, atau **menjual unit 8 GB dan mengganti ke laptop dengan RAM 16 GB/32 GB bawaan/SO-DIMM**.

---

## 5. Checklist Wajib Sebelum Eksekusi Modifikasi

- [ ] Buka `boardview/M3500QA_M3500QC_M7500QE_60NB0US0_MB1000.fz` di viewer BoardView → catat nomor `Rxxxx`, nilai ohm, dan sisi PCB untuk `PCBID0`, `PCBID1`, `PCBID2`, `PCBID3` (serta konfirmasi strap untuk SKU `M3401QC` dGPU).
- [ ] Bongkar laptop unit target → foto makro sisi A & sisi B di sekitar CPU/RAM untuk memverifikasi posisi resistor strap `Micron 8 GB` bawaan (`1 1 0 0`).
- [ ] Backup dump BIOS SPI asli (`M3401QC.309`) dari chip motherboard unit target menggunakan programmer eksternal (CH341A/RT809F).
- [ ] Siapkan 8× IC **16Gb ×16 DDR4-3200 FBGA-96** yang terverifikasi (mis. dari 2× keping donor `M471A1G44AB0-CWE` / `K4AAG165WA-BCWE`) dan reball dengan bola `0.45 mm` `Sn63/Pb37`.
- [ ] Lakukan *baking* PCB bila perlu, proteksi area CPU/konektor dengan Kapton tape, gunakan *preheater* (`120–150°C`) + blower 1000W sesuai profil suhu pada [05-ic-sourcing-and-bga-rework.md](05-ic-sourcing-and-bga-rework.md), dan perhatikan orientasi titik **Pin-1 (sudut kanan bawah)** pada semua 8× IC.

---

## 6. Batasan & Catatan Akurasi (Hal yang Belum Terverifikasi 100%)

Agar tidak ada asumsi keliru saat membaca repositori ini, berikut poin-poin yang masih bersifat *referensi/inferensi* dan wajib diverifikasi langsung sebelum eksekusi:

1. **Penamaan silkscreen `TOP` vs `BOT` pada PCB ASUS:**
   * Pada scan 1200 DPI `M3500QA R2.1`, sisi yang menghadap tutup bawah laptop (CPU, `RAM-IC1..4`, SSD, WLAN) bertuliskan silkscreen **`BOT`**, sedangkan sisi yang menghadap keyboard (`RAM-IC5..8` dan tulisan `M3500QA MAIN BOARD R2.1`) bertuliskan **`TOP`**. Jangan sampai tertukar saat membaca layer `Top`/`Bottom` di BoardView `.fz`.
2. **Kode part board (`60NB0US0-MB1000` vs `60NB0VF0-MB1002`) & UMA vs dGPU:**
   * BoardView `.fz` di repo memakai kode `60NB0US0-MB1000` (`M3500QA/QC` 15"), sedangkan unit 14" `M3401QC` tercatat memakai kode `60NB0VF0-MB1002` (meski sama-sama memakai PCB `M3500QA R2.1`).
   * Tabel strap `PCBID3..0` dari `vlab.su` berasal dari kasus `M3401QA` (UMA). Belum terkonfirmasi 100% apakah varian `M3401QC` (dGPU RTX 3050) memakai bit `PCBID3..0` yang identik.
3. **Kombinasi `PCBID` untuk `Micron 16 GB` (`4ATF1G64HZ-3G2E1`) belum diketahui:**
   * Profil SPD-nya ada di BIOS, tetapi kombinasi bit `PCBID3..0` yang terdokumentasi di `vlab.su` baru `Hynix 8 GB (0 1 0 0)`, `Samsung 16 GB (1 0 0 0)`, dan `Micron 8 GB (1 1 0 0)`.
4. **Marking fisik IC Micron 8 GB unit target masih inferensi:**
   * Dari SMBIOS terbaca `4ATF51264HZ-3G2J1`; pada `vlab.su` tercatat `MT40A512M16TB-062E:J` (`D9WWP`), sedangkan di BIOS `M3401QC.305` juga muncul string `MT40A512M16TB-062E:R`. Pastikan kode marking langsung di atas chip unit Anda.
5. **Parameter BGA & harga marketplace bersifat referensi umum:**
   * Angka suhu/angin di [05-ic-sourcing-and-bga-rework.md](05-ic-sourcing-and-bga-rework.md) adalah rentang praktik teknisi pada `Quick 861DW` / `Atten ST-862D` (bukan kalibrasi tetap — tetap sesuaikan dengan jarak/ukuran nozzle dan preheater).
   * Harga IC eceran sebagian merujuk benchmark Shopee regional SEA/AliExpress (yang tidak mengirim langsung ke Indonesia) dan dapat berubah sewaktu-waktu.
6. **Data baterai & VRAM GDDR6 belum diaudit penuh:**
   * `Win32_Battery` tidak mengembalikan `DesignCapacity`/`FullChargeCapacity` dari WMI (angka `63WHrs` / `120W` berasal dari spesifikasi resmi ASUS).
   * Pada RTX 3050 VRAM (`VRAM-1..4`), vendor/part number fisik GDDR6, modul VBIOS di dalam `M3401QC.309`, dan kelayakan upgrade 4 GB → 8 GB belum diinvestigasi.

