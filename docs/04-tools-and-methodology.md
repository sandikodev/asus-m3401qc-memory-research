# 04 — Metodologi & Tools Riset di WSL2

Agar host Windows tetap bersih, seluruh proses inspeksi firmware, analisis PDF skematik, dan anotasi gambar PCB dilakukan di **WSL2 (Ubuntu)** dengan dukungan **WSLg** (`WAYLAND_DISPLAY=wayland-0`):

## 1. Tools yang Digunakan

* **Audit Hardware Windows dari WSL:**
  ```bash
  /mnt/c/WINDOWS/System32/WindowsPowerShell/v1.0/powershell.exe -NoProfile -NonInteractive -InputFormat None -Command \
    "Get-CimInstance Win32_BaseBoard; Get-CimInstance Win32_PhysicalMemory" < /dev/null
  ```
* **Inspeksi Profil SPD di Dump BIOS (`M3401QC_303.BIN`):**
  ```bash
  strings -n 6 firmware/bios/M3401QC_303.BIN | grep -E "^(4ATF|MTA|M471|HMA|H5A|K4A|MT40|NT5)" | sort -u
  ```
* **Anotasi Gambar PCB (`ffmpeg`):**
  * Digunakan untuk menandai posisi `RAM-IC1..4`, `CPU`, `GPU`, `VRAM-1..4`, `SSD`, dan `WLAN` pada `assets/images/m3401qc-components-overview.png` serta `assets/images/m3401qc-ram-detail-annotated.png`.
* **Menampilkan Gambar dari WSL:**
  * Buka di Windows viewer dari WSL:
    ```bash
    explorer.exe "$(wslpath -w assets/images/m3401qc-ram-detail-annotated.png)"
    ```
  * Atau tampilkan langsung di terminal (opsional install `chafa`):
    ```bash
    sudo apt install -y chafa
    chafa assets/images/m3401qc-ram-detail-annotated.png
    ```
* **Membuka BoardView `.fz` di WSLg:**
  * Gunakan **OpenBoardView** (native Linux via WSLg) dengan `FZKey` yang dikonfigurasi pada `~/.config/OpenBoardView/obv.conf`, lalu cari net `PCBID0`, `PCBID1`, `PCBID2`, `PCBID3`.
* **Analisis Schematic `.pdf`:**
  * Gunakan `poppler-utils` (`pdftotext`, `pdftoppm`) di WSL untuk pencarian teks atau konversi halaman ke gambar.
