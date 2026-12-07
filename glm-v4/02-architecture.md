# Arsitektur Program — GLM-AED v4

> **Folder proyek:** `glm-aed/`

Dokumen ini memetakan bagian-bagian kode sumber GLM-AED v4 agar Anda tahu modul mana yang bertanggung jawab untuk fisika danau, mana yang menjadi jembatan ke kualitas air, dan mana yang menghitung biokimia serta zona sedimen.

---

## 1. Gambaran Besar (3 Lapisan Utama)

Secara sederhana, program GLM-AED v4 bekerja dalam 3 lapisan:

```mermaid
flowchart TD
    A["Lapisan 1: Inti Fisika Danau (GLM/src/*.c)"] --> B["Lapisan 2: Jembatan Penghubung (glm_wqual.c & glm_api_aed.F90)"]
    B --> C["Lapisan 3: Mesin Kualitas Air & Sedimen (libaed-api, libaed-water, libaed-benthic)"]
    C --> B
    B --> A
```

1. **Inti Fisika Danau (C & sebagian Fortran di `GLM/src/`):** mengatur bentuk lapisan air 1D (suhu, salinitas, kepadatan, pencampuran angin/konveksi, aliran sungai masuk/keluar, termodinamika permukaan, panas dasar sedimen), serta fitur tambahan v4 seperti pelacakan partikel (PTM), bubbler, oksigenasi, dan heat pump.
2. **Jembatan Penghubung (`glm_wqual.c`, `glm_api_aed.F90`, `glm_api_zones.F90`, `aed_api.F90`):** menerjemahkan struktur data lapisan air dari C (GLM) ke format array Fortran (AED), termasuk pembagian zona sedimen (`n_zones`).
3. **Mesin Kualitas Air & Sedimen (`libaed-water/`, `libaed-benthic/`):** menghitung reaksi biokimia di kolom air dan interaksi sedimen/benthic pada dasar danau.

---

## 2. Peta File di Inti GLM (`GLM/src/`)

Berikut pengelompokan file di dalam `glm-source/GLM/src/` berdasarkan fungsinya:

### A. Kontrol Utama, Konfigurasi & Global
| Nama File | Fungsi |
| :--- | :--- |
| `glm_main.c` | Pintu masuk program (`main()`), membaca argumen terminal lalu memanggil `run_model()`. |
| `glm_model.c` | Mengatur siklus simulasi harian dan sub-harian (`init_model`, `do_model`, `end_model`). |
| `glm_init.c` | Membaca file konfigurasi `.nml` (urutan default: `glm4.nml` -> `glm3.nml` -> `glm2.nml`). |
| `glm_globals.c` & `glm_globals.h` | Menyimpan variabel global yang dipakai bersama antar modul C maupun Fortran. |
| `glm_types.h` | Definisi tipe data dan struct utama di GLM. |
| `glm_input.c` | Membaca data deret waktu (cuaca, inflow, outflow, dll.). |
| `glm_util.c` | Fungsi bantu matematika & fisika, termasuk `calculate_density()` (model densitas `0` UNESCO atau `1` TEOS). |
| `glm_lnum.c` | Perhitungan angka Lake Number / stabilitas danau. |

### B. Fisika Air, Panas & Pencampuran
| Nama File | Fungsi |
| :--- | :--- |
| `glm_surface.c` | Pertukaran panas permukaan air-udara serta perhitungan panas dasar sedimen (`sed_heat_sw`). |
| `glm_mixer.c` & `glm_mixu.c` | Algoritma pencampuran lapisan air permukaan (*mixed layer*). |
| `glm_deep.c` | Pencampuran lapisan dalam (*deep mixing* / difusi vertikal). |
| `glm_layers.c` | Penambahan, pemecahan, dan penggabungan ketebalan lapisan air. |
| `glm_mobl.c` | Perhitungan mobilitas atau pergerakan internal lapisan. |
| `glm_stress.c` | Perhitungan tegangan geser (*bottom stress*) di dasar tiap lapisan. |
| `glm_flow.c` | Perhitungan aliran masuk (*inflow*) dan aliran keluar (*outflow* / *overflow*). |

### C. Fitur Tambahan & Rekayasa Danau di v4
| Nama File | Fungsi |
| :--- | :--- |
| `glm_ptm.c` | *Particle Tracking Model* (PTM) — melacak pergerakan partikel di dalam danau. |
| `glm_bubbler.c` | Simulasi sistem aerasi gelembung (*bubbler*). |
| `glm_oxygenation.c` | Simulasi injeksi oksigen & resirkulasi air teroksigenasi. |
| `glm_heatexchange.c` | Simulasi penukar panas / *heat pump*. |
| `glm_bird.c` | Model iradiasi matahari **Bird & Hulstrom** (`config_bird`, `calc_bird`, `clouded_bird`), dipakai saat `rad_mode` = 3/4/5. |
| `glm_restart.c` | Menyimpan dan memuat ulang state simulasi (*restart file*). |

### D. Output, Grafik & Neraca Massa
| Nama File | Fungsi |
| :--- | :--- |
| `glm_output.c` | Pengatur penulisan output harian dan tengah hari. |
| `glm_ncdf.c` | Penulisan dan pembacaan output format NetCDF (`.nc`). |
| `glm_csv.c` | Penulisan output profil, danau, dan zona dalam format CSV. |
| `glm_balance.c` | Perhitungan neraca massa dan energi (*mass balance*). |
| `glm_plot.c` & `glm_lib.c` | Tampilan grafik real-time (menggunakan `libplot` / `libgd`) dan fungsi bantu library. |

---

## 3. Cara GLM Berkomunikasi dengan AED di v4

Berbeda dengan v3 yang memakai banyak `wq_set_flags`, di GLM v4 komunikasi dibuat lebih langsung:

1. **Di sisi C (`glm_wqual.c`):**
   * Fungsi `prime_wq()` memilih library kualitas air yang diminta pada `&wq_setup`: mendukung `"fabm"`, `"aed2"`, `"aed"`, dan `"api"`.
   * Selain fungsi utama (`wq_init_glm`, `wq_set_glm_data`, `wq_do_glm`, `wq_clean_glm`), tersedia pula `wq_inflow_update` dan `wq_get_var_names`.
   * Variabel pengaturan seperti `benthic_mode` dan `split_factor` dibaca oleh modul Fortran langsung melalui header/simbol global dari `glm_globals.h`.
2. **Di sisi jembatan Fortran (`glm_api_aed.F90` & `glm_api_zones.F90`):**
   * `api_init_glm` mengisi struktur konfigurasi `conf` (`TYPE(aed_coupling_t)`) berisi `glm_style_zones = .TRUE.`, `benthic_mode`, `split_factor`, `mobility_off`, `bioshade_feedback`, `repair_state`, `link_rain_loss`, `link_solar_shade`, `link_bottom_drag`, `link_ext_par`, dan `do_particle_bgc`, lalu memanggil `aed_set_coupling(conf)`, `api_set_glm_env()`, dan `aed_configure_models()`.
   * `api_set_glm_data` memanggil `api_set_glm_zones()` bila `n_zones > 0`, menyiapkan array konsentrasi air `cc` berdimensi `(n_vars + n_vars_ben, MaxLayers)` *(perhatikan: indeks pertama adalah variabel, indeks kedua adalah lapisan)*, beserta array `cc_hz`, `cc_diag`, `cc_diag_old`, dan `cc_diag_hz`, lalu memanggil `aed_set_model_data()` dan `aed_check_model_setup`.
   * Khusus untuk zona sedimen aktif, `glm_api_zones.F90` menyiapkan array zona `z_cc`, `z_cc_hz`, `z_diag`, dan `z_diag_hz` berukuran `n_zones`, serta menyediakan `api_calc_zone_areas`, `api_copy_to_zone`, dan `api_copy_from_zone`.
3. **Di sisi API AED (`libaed-api/src/aed_api.F90`):**
   * Saat `aed_configure_models` berjalan dan `benthic_mode > 1`, sistem otomatis menambahkan akhiran `:za` agar modul AED memakai mode zona aktif.
   * Daftar modul resmi dan parser akhiran `:za` / `:nz` (fungsi `scan_name`) berada di:
     * `libaed-water/src/aed_water.F90` & `aed_common.F90`
     * `libaed-benthic/src/aed_benthic.F90` & `aed_sedflux.F90`
   * Contoh modul baru/khusus yang terdaftar di `aed_water.F90` antara lain `aed_methane` (`CH4`), `aed_methane_bubbles` (`BUB`), `aed_phyto_abm` (`PAM`), serta modul habitat `aed_habitat_*` (`HBR`, `HBC`, `HBG`, `HBS`, `HBM`).

### 3.1 Dua Jalur Eksekusi WQ: `wq_lib = "api"` vs `"aed"`

Parameter `wq_lib` pada `&wq_setup` menentukan file driver dan orkestrator mana yang dipakai. Keduanya pada akhirnya memakai modul fisika yang sama (libaed-water + libaed-benthic), tetapi titik masuknya berbeda:

| Aspek | `wq_lib = "api"` | `wq_lib = "aed"` |
| :--- | :--- | :--- |
| Binding di `prime_wq()` | `api_init_glm`, `api_do_glm` | `aed_init_glm`, `aed_do_glm` |
| File jembatan GLM | `GLM/src/glm_api_aed.F90` | `GLM/src/glm_aed.F90` |
| Pembaca `aed.nml` | `aed_configure_models()` di `libaed-api/src/aed_api.F90` | `aed_init_glm()` di `GLM/src/glm_aed.F90` |
| Orkestrator tiap langkah | `aed_run_model` -> `aed_run_column` di `libaed-api/src/aed_api.F90` | `aed_do_glm` -> `calculate_fluxes` di `GLM/src/glm_aed.F90` |
| Library modul | libaed-water + libaed-benthic | libaed-water + libaed-benthic |
| Hasil build (USE_DL) | `libglm_wq_api.dll` | `libglm_wq_aed.dll` |

Catatan: `aed.nml` selalu dibaca oleh sisi Fortran (bukan `glm_init.c`), karena `glm_init.c` hanya meneruskan nama file lewat `wq_init_glm(wq_nml_file, ...)`. Detail alur dan tabel blok modul ada di `04-nml-to-code-map.md` bagian 4.
