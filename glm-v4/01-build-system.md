# Sistem Build & Kompilasi — GLM-AED v4

> **Folder proyek:** `MAGANG-BRIN/glm-aed/`

Dokumen ini menjelaskan cara kode sumber GLM-AED v4 diubah menjadi program siap pakai (`glm.exe`) di Windows, termasuk apa saja yang otomatis diurus oleh skrip build dan apa yang tetap harus terpasang secara manual.

---

## 1. Gambaran Besar: Apa Bedanya dengan v3?

Di **GLM-AED v4**, proses kompilasi jauh lebih otomatis karena sudah memiliki skrip pembangun library pendukung (`ancillary/build.sh`).

* **Yang wajib sudah ada di laptop (tools dasar):** compiler Fortran/C (`mingw` / `gfortran`), `make`, `cmake`, dan `git`.
* **Yang otomatis diunduh & di-build oleh v4:** library pendukung seperti NetCDF-C, HDF5, Zlib, cURL, libGD, JPEG, libPNG, Freetype, serta seluruh library internal AED dan utilitas (`libaed-*`, `libutil`, `libplot`).

Alur resminya di GitHub Actions Windows dapat dilihat pada `.github/workflows/compile.yml` (sekitar baris 197–244), yang hanya memasang `make`, `mingw`, `git`, `cmake`, lalu langsung menjalankan:

```bash
cd glm-source
./build_glm.sh --auto-prereq --with-aed
```

---

## 2. Alur Kompilasi Step-by-Step

```mermaid
flowchart TD
    A["Mulai: jalankan build_glm.sh"] --> B["Baca setting di build_env.inc"]
    B --> C{"ancillary library sudah ada?"}
    C -- "Belum / pakai flag auto-prereq" --> D["Jalankan ancillary/build.sh"]
    D --> E["Unduh dan build zlib, hdf5, netcdf-c, libgd, dll."]
    C -- Sudah ada --> F["Jalankan build_aedlibs.inc"]
    E --> F
    F --> G["Build library AED air, benthic, demo, dan api"]
    G --> H["Build libutil dan libplot"]
    H --> I["Compile inti C/Fortran menjadi GLM/glm.exe"]
    I --> J["Kemas ke binaries/windows/glm_latest/ bersama DLL"]
```

---

## 3. Penjelasan Tiap File Skrip Build

| File / Folder (di dalam `glm-source/`) | Peran Singkat |
| :--- | :--- |
| `.github/workflows/compile.yml` | Resep build otomatis resmi untuk Windows (CI/CD GitHub). |
| `build_glm.sh` | Skrip utama untuk menjalankan keseluruhan proses build dan packaging. |
| `build_env.inc` | Menyiapkan environment compiler serta mengecek keberadaan `nc-config` dan `ancillary/include/gd.h`. |
| `ancillary/build.sh` | Pintu masuk untuk membangun library eksternal secara otomatis. |
| `ancillary/sources/fetch_all.sh` | Mengunduh kode sumber library eksternal. |
| `ancillary/sources/build_all.sh` | Mengatur urutan build library berdasarkan versi di `versions.inc`. |
| `ancillary/sources/scripts/` | Skrip detail masing-masing library: `build_extras.inc`, `build_netcdf_c.inc`, `build_gd.inc`. |
| `build_aedlibs.inc` | Mengompilasi modul kualitas air: `libaed-water`, `libaed-benthic`, `libaed-demo`, opsional AED+, dan `libaed-api`. |

---

## 4. Flag Penting pada `build_glm.sh`

Saat menjalankan `./build_glm.sh`, beberapa opsi yang umum dipakai antara lain:

* **Opsi prasyarat & packaging:**
  * `--auto-prereq` — otomatis menjalankan `ancillary/build.sh` jika NetCDF atau libGD belum ditemukan. (Pada MSYS/Windows, jika folder `ancillary/lib` belum ada, `build_glm.sh` juga otomatis membangunnya).
  * `--dont-package` — melewati tahap penyalinan hasil ke folder `binaries/windows/`.
  * `--no-gui` — membangun tanpa tampilan GUI.
* **Opsi modul kualitas air:**
  * `--with-aed` *(default aktif)* / `--without-aed` — mengaktifkan atau menonaktifkan library AED standar (`libaed-water`, `libaed-benthic`, `libaed-demo`, `libaed-api`).
  * `--with-aed-plus` / `--without-aed-plus` — menyertakan atau mengecualikan library tambahan AED+ (`libaed-riparian`, `libaed-light`, `libaed-dev`, `phreeqcrm`, `modflow6`).
* **Opsi compiler & debug:**
  * Compiler: `--gfort`, `--ifx`, `--ifort`, `--clang`, `--flang`.
  * Debug & pemeriksaan: `--debug`, `--checks`, `--mdebug`, `--fence`.
  * Library internal: `--with-lib`, `--without-lib`.

---

## 5. Library Pendukung yang Dibangun di `glm-source/ancillary/`

Dari `versions.inc` dan skrip di `ancillary/sources/`, daftar library eksternal yang dibangun ke `ancillary/bin/`, `ancillary/include/`, dan `ancillary/lib/` meliputi:

* **Kompresi & jaringan dasar:** `zlib-1.3.2`, `libaec-1.1.4`, `szip-2.1.1`, `curl-8.8.0`
* **Format data ilmiah (NetCDF):** `hdf5-1.14.6`, `netcdf-c-4.9.2` (dibangun sebagai shared `.dll` dengan DAP/NCZarr dimatikan: `-DCURL_LIBRARIES=OFF -DENABLE_DAP=OFF -DENABLE_NCZARR=OFF`)
* **Grafik & gambar (`libgd`):** `jpeg-10`, `libpng-1.6.56`, `freetype-2.14.3`, `libgd-2.3.3` (dibangun sebagai shared `libgd.dll` via CMake)

Di dalam folder `ancillary/lib/` dan `ancillary/bin/` hasil build terdapat arsip statis (`.a`, `.dll.a`) seperti `libnetcdf.dll.a`, `libgd.dll.a`, `libhdf5.a`, `libhdf5_hl.a`, `libhdf5_tools.a`, `libcurl.a`, `libpng.a`, `libpng16.a`, `libjpeg.a`, `libfreetype.a`, `libaec.a`, `libsz.a`, `libzs.a`, serta dua DLL dinamis utama: `libnetcdf.dll` (~6.2 MB) dan `libgd.dll` (~2.0 MB).

---

## 6. Hasil Akhir di Folder `binaries/windows/glm_latest/`

Setelah `GLM/glm.exe` selesai di-compile, `build_glm.sh` mengemas `glm.exe` bersama file `.dll` runtime berikut agar `glm.exe` bisa langsung dijalankan dari mana saja:

* `libnetcdf.dll` (dari `ancillary/bin/`)
* `libgd.dll` (dari `ancillary/bin/`)
* Runtime compiler MinGW: `libgfortran`, `libgcc_s_seh`, `libquadmath`, dan `libwinpthread`.
