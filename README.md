# Dokumentasi Teknis GLM-AED (v3 & v4)

Dokumentasi ini merangkum cara *build*, struktur kode, alur kerja simulasi, dan hubungan file konfigurasi `.nml` ke kode sumber **General Lake Model (GLM-AED)**. Proyek terbagi menjadi dua folder terpisah:

- **GLM v4 (`glm-aed`)**: GLM `4.0.0` (pre-release) + `libaed-api` (`API 3.0.0`) + `AED 3.0.0`
- **GLM v3 (`glm-aed-v3`)**: GLM `3.3.0` + `libaed` / `libaed2`

---

## Daftar Isi

### 1. Dokumentasi GLM v3 (`glm-v3/`)
- `01-build-system.md` — Penjelasan compiler vs library eksternal, alur build 2 tahap, dan file DLL Windows.
- `02-architecture.md` — Pembagian modul C & Fortran serta susunan memori data kualitas air.
- `03-execution-flow.md` — Alur simulasi dari awal program jalan sampai selesai (bahasa sederhana + diagram alir).
- `04-nml-to-code-map.md` — Peta cepat parameter `glm3.nml` & `aed.nml` beserta file kodenya.
- `05-deep-dives.md` — Penjelasan alur konfigurasi dan proses simulasi.

### 2. Dokumentasi GLM v4 (`glm-v4/`)
- `01-build-system.md` — Penjelasan otomatisasi `--auto-prereq`, opsi `build_glm.sh`, dan file DLL Windows.
- `02-architecture.md` — Arsitektur baru `libaed-api`, modul tambahan v4, dan perubahan susunan memori.
- `03-execution-flow.md` — Alur simulasi v4 (urutan inflow/outflow baru, PTM, restart, dan `libaed-api`).
- `04-nml-to-code-map.md` — Peta cepat parameter `glm4.nml` / `glm4-api.nml` & `aed.nml` beserta file kodenya.
- `05-deep-dives.md` — Penjelasan alur konfigurasi dan proses simulasi.

### 3. Peta kode internal AED (`aed-water-map/`)
- `00-INDEX.md` — Katalog file Fortran `libaed-water` dan status petanya.
- `01-CORE-CONTRACT.md` — Cara model AED mendaftarkan data dan dipanggil penggerak.
- `files/aed_methane.md` — Peta fungsi, konfigurasi, data, dan algoritma model metana.
- Sumber Fortran dipelihara sebagai submodule di `glm-aed/glm-source/libaed-water`; tiap peta mencatat commit sumber yang dirujuk.

---

## Ringkasan Perbedaan Utama: GLM v3 vs GLM v4

| Aspek | GLM v3 (`3.3.0`) | GLM v4 (`4.0.0`) |
|---|---|---|
| **Cara Build Library Eksternal (Windows)** | **Manual 2 tahap:** jalankan `build_all.sh` dulu, baru `build_glm.sh` | **Otomatis 1 perintah:** `./build_glm.sh --auto-prereq --with-aed` |
| **Hasil Library Eksternal** | Di `ancillary/windows/msys/` (`libgd.a` statis) | Di `ancillary/` (`libgd.dll` dinamis) |
| **Penghubung Kualitas Air (`wq_lib`)** | `aed` (`glm_aed.F90`), `aed2` (`glm_aed2.F90`), `fabm` (`glm_fabm.F90`) | `api` (`glm_api_aed.F90` + `libaed-api`) dan `aed` (`glm_aed.F90`) |
| **Kirim Pengaturan C ke Fortran** | Lewat fungsi `wq_set_flags(...)` | Langsung berbagi variabel global + struct `aed_coupling_t` |
| **Susunan Tabel Data WQ (`cc`)** | `(layer, variabel)` | `(variabel, layer)` — urutan indeks dibalik |
| **Nama File `.nml` Default** | `glm3.nml` (cadangan `glm2.nml`) | `glm4.nml` (cadangan `glm3.nml` → `glm2.nml`) |
| **Urutan Aliran Sungai (Inflow/Outflow)** | Dijalankan **sebelum** loop sub-harian | Dijalankan **sesudah** loop sub-harian |
| **Fitur Baru di v4** | — | Particle Tracking (`&particles`), Restart NetCDF, `&heat_pump`, `&oxygenation`, `&bubbler`, `sed_heat_model = 3`, Outflow Type 6 |

