# Arsitektur Sistem — GLM v3

Folder proyek: `MAGANG-BRIN/glm-aed-v3/`

Dokumen ini menjelaskan bagian-bagian utama kode sumber **GLM Version 3.3.0**, bagaimana bagian fisika (bahasa **C**) bekerja sama dengan bagian kualitas air/ekologi (bahasa **Fortran**), serta peran masing-masing file penting.

---

## 1. Struktur Folder Kode Sumber (`glm-source/`)

| Folder | Bahasa | Peran Utama |
|---|---|---|
| `GLM/src/` | C + Fortran | Mesin inti hidrodinamika 1D dan penghubung ke modul kualitas air (`glm_aed.F90`, `glm_aed2.F90`, `glm_fabm.F90`). |
| `libaed2/src/` | Fortran | Library ekologi generasi AED2 (`aed2_core.F90`, `aed2_oxygen.F90`, dll.). |
| `libaed-water/src/` | Fortran | Modul kualitas air kolom perairan (O2, N, P, Si, C, OGM, fitoplankton, zooplankton, `aed_sedflux.F90`, dll.). |
| `libaed-benthic/src/` | Fortran | Modul proses dasar danau/bentik (`aed_bivalve.F90`, `aed_macroalgae.F90`, `aed_macrophyte.F90`, `aed_habitat_benthic.F90`). |
| `libaed-demo/src/` | Fortran | Modul contoh/pengujian (`aed_demo.F90`, `aed_test.F90`, `aed_testptm.F90`). |
| `libutil/src/` | C | Alat bantu dasar: pembaca file `.nml` (`namelist.c`), tanggal Julian (`aed_time.c`), pembaca CSV (`aed_csv.c`). |
| `libplot/src/` | C | Penggambar grafik jendela & PNG (`plotter.c`, `winbasic.c`, `xbasic.c`). |

---

## 2. Diagram Arsitektur Komponen

Secara garis besar, GLM v3 terbagi menjadi **3 lapisan**:
1. **Input & Kontrol Utama (C)** — membaca `.nml` dan `.csv`, lalu mengatur jalannya simulasi.
2. **Mesin Fisika 1D (C)** — menghitung suhu, densitas, pencampuran (*mixing*), es, dan aliran masuk/keluar per lapisan kedalaman.
3. **Mesin Ekologi / Kualitas Air (Fortran)** — menghitung reaksi kimia & biologi air serta dasar danau (*benthic*).

```mermaid
flowchart LR
    NML["Config (.nml): glm3.nml & aed.nml"] --> INIT["Pembaca Config: glm_init.c"]
    CSV["Data Harian/Jam (.csv)"] --> INP["Pembaca Data: glm_input.c"]

    INIT --> MAIN["Pengendali Simulasi: glm_model.c"]
    INP --> MAIN

    subgraph PHYS["Mesin Fisika Danau (C)"]
        SURF["glm_surface.c (Panas, Es, Sed Heat)"]
        MIX["glm_mixer.c & glm_deep.c (Mixing)"]
        FLOW["glm_flow.c (Inflow, Outflow, Overflow)"]
        LAY["glm_layers.c (Atur Lapisan Air)"]
    end

    MAIN --> PHYS
    MAIN --> BRIDGE["Penghubung WQ: glm_wqual.c"]

    subgraph WQ["Driver Kualitas Air (Fortran)"]
        GAED["glm_aed.F90 (wq_lib = 'aed')"]
        GAED2["glm_aed2.F90 (wq_lib = 'aed2')"]
        GFABM["glm_fabm.F90 (wq_lib = 'fabm')"]
        GZON["glm_zones.F90 (Zona Sedimen)"]
    end

    BRIDGE --> GAED
    BRIDGE --> GAED2
    BRIDGE --> GFABM
    GAED --> GZON
    GAED2 --> GZON

    GAED --> LIBS["libaed-water & libaed-benthic"]
    GAED2 --> LIB2["libaed2"]

    MAIN --> OUT["Output: glm_output.c -> NetCDF (.nc), CSV, PNG"]
```

---

## 3. Daftar File Inti di `GLM/src/` dan Tugasnya

- **Startup & Konfigurasi:**
  - `glm_main.c` — Membaca perintah terminal (`--nml`, `--debug`, `--saveall`, `--xdisp`) lalu memulai model.
  - `glm_init.c` — Membaca seluruh isi `glm3.nml`, membentuk profil kedalaman/luas danau, dan memanggil inisialisasi kualitas air.
  - `glm_globals.c` & `glm_types.h` — Menyimpan variabel global dan struktur data setiap lapisan danau (`LakeDataType`).
- **Fisika Danau:**
  - `glm_surface.c` — Menghitung pertukaran panas matahari/angin/penguapan, pembentukan es/salju, dan pemanasan dari dasar sedimen (*sediment heating*).
  - `glm_mixer.c` & `glm_mixu.c` — Pencampuran lapisan permukaan oleh angin dan konveksi.
  - `glm_deep.c` — Pencampuran air bagian dalam (*deep mixing* & difusivitas vertikal).
  - `glm_flow.c` — Memasukkan air sungai (*inflow*), menarik air keluar (*outflow*), dan air limpasan (*overflow*).
  - `glm_layers.c` — Menggabungkan atau memecah lapisan air supaya ketebalannya tetap sesuai batas `min_layer_thick` dan `max_layer_thick`.
  - `glm_mobl.c` — Mengatur gerakan naik/turun partikel kualitas air (*settling/rising*).
  - `glm_bird.c`, `glm_stress.c`, `glm_lnum.c`, `glm_util.c` — Model radiasi langit cerah Bird, tegangan geser lapisan, Lake Number, dan rumus densitas air.
- **Penghubung Kualitas Air:**
  - `glm_wqual.c` — Memilih mesin kualitas air sesuai `wq_lib` (`'aed'`, `'aed2'`, atau `'fabm'`) lewat `prime_wq()`, lalu mengirim pengaturan ke Fortran lewat `wq_set_flags(...)`.
  - `glm_aed.F90` / `glm_aed2.F90` — Menjembatani data lapisan air C ke model Fortran AED/AED2.
  - `glm_zones.F90` — Menghitung rata-rata kolom air per zona kedalaman saat `benthic_mode > 1`.
- **Output:**
  - `glm_output.c`, `glm_ncdf.c`, `glm_csv.c`, `glm_balance.c`, `glm_plot.c` — Menulis file hasil simulasi (`.nc`, `.csv`, dan gambar `.png`).

---

## 4. Susunan Memori Data Kualitas Air (`cc`)

Di GLM v3, seluruh nilai konsentrasi zat kimia/biologi disimpan di array 2 dimensi bernama `cc` (di `glm_aed.F90` dan `glm_aed2.F90`):

- **Urutan indeks v3:** `cc(layer, variabel)`
  - Indeks ke-1 = nomor lapisan air (`1` = dasar danau, `wlev` = permukaan danau).
  - Indeks ke-2 = nomor variabel (`1..n_vars` untuk air, sisanya `n_vars+1..` untuk variabel dasar/bentik).
- Untuk mode zona sedimen (`benthic_mode > 1`), array `z_cc` di `glm_zones.F90` juga memakai urutan `(zona, variabel)`.

*(Catatan: di GLM v4, urutan ini dibalik menjadi `(variabel, layer)`.)*
