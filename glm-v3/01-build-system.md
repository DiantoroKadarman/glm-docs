# Build System & Dependencies — GLM v3

Folder proyek: `glm-aed-v3/`

Dokumen ini menjelaskan alat yang dipakai untuk mengompilasi **GLM Version 3.3.0** di Windows, perbedaan antara *toolchain* dan *library eksternal*, serta alasan kenapa build v3 harus dilakukan dalam 2 langkah.

File acuan utama: `.github/workflows/compile.yml`, `glm-source/build_glm.sh`, `glm-source/GLM/GLM_CONFIG`, `glm-source/GLM/Makefile`, dan `glm-source/ancillary/windows/Sources/build_all.sh`.

---

## 1. Istilah Penting: Toolchain vs Library Eksternal

| Kategori | Alat / Paket | Fungsi |
|---|---|---|
| **Toolchain / Build Tools** *(diinstal manual di Windows)* | `mingw` (`gcc`, `gfortran`), `make`, `cmake`, `git` / Bash | Alat untuk menerjemahkan kode C & Fortran menjadi `.exe` dan menjalankan skrip build. **Ini bukan third-party library**, melainkan alat kompilasi. |
| **Third-Party Libraries** *(di repo GLM disebut `ancillary`)* | **NetCDF:** `zlib`, `szip`, `curl`, `hdf5`, `netcdf-c`<br>**Grafik:** `jpeg`, `libpng`, `freetype`, `libgd` | Pustaka kode eksternal yang dibutuhkan GLM untuk membaca/menulis file `.nc` (NetCDF) dan menggambar grafik plot. |
| **Internal Submodules** *(kode inti GLM-AED)* | `GLM`, `libutil`, `libplot`, `libaed2`, `libaed-water`, `libaed-benthic`, `libaed-demo` | Kode sumber utama model danau dan kualitas air yang langsung dikompilasi oleh `build_glm.sh`. |

---

## 2. Alur Build Windows (Wajib 2 Tahap)

Pada GLM v3, `build_glm.sh` **tidak punya** opsi otomatis untuk membangun library eksternal di Windows. File `GLM/Makefile` langsung mengarahkan path ke `ancillary/windows/msys/`, sehingga library eksternal harus dibangun duluan.

```mermaid
flowchart TD
    A["1. Siapkan Toolchain: make, mingw, git, cmake"] --> B["2. Masuk ke glm-source/ancillary/windows/Sources"]
    B --> C["Jalankan ./build_all.sh"]
    C --> D["Download & Compile library eksternal (zlib, libgd, hdf5, netcdf-c, dll.)"]
    D --> E["Hasil tersimpan di ancillary/windows/msys/"]
    E --> F["3. Masuk ke glm-source/ dan jalankan ./build_glm.sh"]
    F --> G["Baca pengaturan di GLM/GLM_CONFIG"]
    G --> H["Compile libaed2, libaed-water, libaed-benthic, libaed-demo, libplot, libutil"]
    H --> I["Compile & gabungkan menjadi glm.exe"]
    I --> J["Salin glm.exe + libnetcdf.dll + 4 DLL MinGW ke binaries/windows/glm_latest/"]
```

### Penjelasan Singkat Tiap Tahap
1. **Tahap 1 (`ancillary/windows/Sources/build_all.sh`):**
   - Mengunduh kode sumber library eksternal versi v3 (`netcdf-c-4.8.1`, `hdf5-1.12.0`, `curl-7.83.1`, `zlib-1.2.12`, `szip-2.1.1`, `libgd-2.3.3`, `libpng-1.6.37`, `freetype-2.12.1`, `jpeg-9e`).
   - Mengompilasi dan menyimpannya ke `ancillary/windows/msys/`.
   - Library grafik `libgd` di v3 dibuild secara **statis** (`libgd.a`), jadi nanti menyatu ke dalam program dan tidak butuh `libgd.dll` terpisah.
2. **Tahap 2 (`glm-source/build_glm.sh`):**
   - Membaca `GLM/GLM_CONFIG` (`AED2=true`, `AED=true`, `WITH_PLOTS=true`).
   - Mengompilasi semua modul Fortran & C lalu menghasilkan `glm.exe`.
   - Opsi flag yang tersedia: `--debug`, `--fence`, `--fabm`, `--gfort`, `--ifort`, `--flang`.

---

## 3. File DLL yang Dibutuhkan Saat Menjalankan `glm.exe` (v3)

Di folder `glm-source/binaries/windows/glm_latest/`, `glm.exe` harus didampingi 5 file DLL berikut agar bisa berjalan:
- `libnetcdf.dll` *(library NetCDF v3; ukuran ~19.6 MB karena library HDF5/zlib/szip ikut digabung di dalamnya)*
- `libgfortran-5.dll`, `libgcc_s_seh-1.dll`, `libquadmath-0.dll`, `libwinpthread-1.dll` *(file runtime bawaan MinGW)*

---

## 4. Cara Rebuild Ulang & Menjalankan

- **Jika mengubah kode sumber C/Fortran GLM atau AED:**
  Karena folder `ancillary/windows/msys/` sudah jadi, cukup jalankan ulang tahap 2 saja:
  ```bash
  cd <lokasi-proyek>/glm-aed-v3/glm-source
  ./build_glm.sh
  ```
- **Menjalankan dari terminal mana saja:**
  Agar `glm.exe` versi v3 selalu memakai DLL yang benar (tidak tertukar dengan DLL milik v4), Anda dapat membuat perintah pembungkus sendiri (misalnya skrip `glmv3.cmd` di Windows) yang mengarahkan ke folder DLL v3, lalu menambahkan lokasi skrip tersebut ke `PATH`:
  ```powershell
  glmv3 --version
  glmv3 --nml glm3.nml
  ```
