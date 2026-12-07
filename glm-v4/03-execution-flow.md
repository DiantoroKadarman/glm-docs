# Alur Eksekusi Simulasi — GLM-AED v4

> **Folder proyek:** `glm-aed/`

Dokumen ini menjelaskan urutan kerja program `glm.exe` dari saat pertama kali dijalankan sampai simulasi selesai, ditulis berurutan dari atas ke bawah agar mudah diikuti.

---

## 1. Peta Besar Siklus Hidup Program

Saat Anda mengeksekusi `glm.exe`, `main()` di `glm_main.c` membaca argumen terminal (seperti `--nml`, `--debug`, `--dbgmix`, `--xdisp`, `--no-gui`, `--saveall`, `--save-all-in-one`, `--quiet`, `--version`, `--help`) lalu langsung memanggil `run_model()` di `glm_model.c`.

Secara garis besar, `run_model()` hanya terdiri dari 3 babak:

```mermaid
flowchart TD
    A["Start: glm_main.c baca argumen CLI"] --> B["Babak 1: init_model() — Persiapan awal & baca .nml"]
    B --> C["Babak 2: do_model() — Loop utama harian dan sub-harian"]
    C --> D["Babak 3: end_model() — Simpan restart, tutup file & bersih-bersih"]
```

Tiga varian loop yang tersedia di `glm_model.c` adalah `do_model()`, `do_model_non_avg()`, dan `do_model_coupled()`.

---

## 2. Babak 1 — Persiapan Awal (`init_model()` di `glm_model.c`)

Sebelum hari simulasi pertama dimulai, program melakukan langkah berikut secara berurutan:

1. **`init_glm()` (`glm_init.c`):** mencari dan membaca file konfigurasi (urutan default: `glm4.nml` -> `glm3.nml` -> `glm2.nml`), membaca seluruh blok `&...`, menyiapkan data danau awal, serta menghubungkan library kualitas air (`prime_wq()` -> `api_init_glm()` -> `api_set_glm_data()`).
2. **`init_bubbler()`:** jika fitur aerasi gelembung (`bubbler_on`) diaktifkan, modul bubbler disiapkan.
3. **`init_output()` (`glm_output.c`):** membuka dan menyiapkan file output NetCDF/CSV/plot.
4. **Cek lapisan awal:** jika simulasi bukan lanjutan dari file restart (`!Restart_loaded`), memanggil `resize_internals(1, botmLayer)` dan `check_layer_thickness()`.
5. **`init_mixer()`:** jika kedalaman lapisan tercampur awal masih nol (`DepMX == 0.0`), mixer diinisialisasi.

---

## 3. Babak 2 — Urutan Proses dalam 1 Hari Simulasi (`do_model()`)

Hal yang **sangat penting diperhatikan** di `glm_model.c` (berlaku pada `do_model()` maupun `do_model_non_avg()`) adalah urutan antara **langkah sub-harian** dan **aliran sungai (inflow/outflow)**:

```mermaid
flowchart TD
    A["Awal hari: baca inflow, outflow, evap, met, oxygenation, kw"] --> B["Update kualitas air inflow (wq_inflow_update) & heat pump"]
    B --> C["Jalankan SEMUA langkah sub-harian dalam 1 hari (do_subdaily_loop)"]
    C --> D{"Berhenti parsial untuk restart?"}
    D -- Tidak --> E["Eksekusi volume air: do_inflows, do_outflows, oxygenation, overflow"]
    E --> F["Rapikan ketebalan lapisan (check_layer_thickness)"]
    F --> G["Tulis output harian, diagnostik & neraca massa"]
    D -- Ya --> G
```

Urutannya dalam bahasa sederhana:
1. **Pagi / awal hari:** program membaca semua data input harian (aliran masuk, penguapan, aliran keluar, oksigenasi, suhu pengambilan air `withdraw_temp`, kejernihan cahaya `kw`, dan cuaca harian), lalu memperbarui properti kualitas air inflow (`wq_inflow_update`) dan memasukkan pengaruh *heat pump* (`heat_pump_insert_inflow()`).
2. **Sepanjang hari (`do_subdaily_loop()`):** proses fisika cepat, pencampuran, partikel, dan reaksi biokimia AED dijalankan berkali-kali sesuai jumlah sub-langkah dalam sehari.
3. **Setelah `do_subdaily_loop()` selesai:** barulah volume air dari sungai masuk (`do_inflows()`), air keluar (`do_outflows()`), resirkulasi & injeksi oksigen (`oxy_do_recirculation()`, `do_oxygenation()`), dan luapan (`do_overflow()`) diterapkan ke struktur lapisan danau *(kecuali jika simulasi berhenti sementara untuk restart)*. Setelah itu `check_layer_thickness()` merapikan ketebalan lapisan.
4. **Penutup hari:** menulis output harian, nilai diagnostik, dan neraca massa.

---

## 4. Apa yang Terjadi di Dalam `do_subdaily_loop()`?

Di awal hari sebelum masuk ke tiap `iclock`, program memanggil `read_bubbler`. Lalu pada **setiap langkah waktu (`iclock`)**, urutan di `glm_model.c` adalah:

1. **Baca cuaca sub-harian:** `read_sub_daily_met` membaca angin, radiasi, dan suhu udara pada jam tersebut.
2. **Panas permukaan & dasar:** `do_surface_thermodynamics` (`glm_surface.c`) menghitung pemanasan matahari, penguapan, pendinginan, serta panas sedimen (`sed_heat_sw`) bila aktif.
3. **Pencampuran air (*mixing*):**
   * `do_mixing` mencampur lapisan atas akibat angin dan konveksi.
   * `check_layer_thickness` dan `check_layer_stability` memastikan ukuran dan kestabilan tiap lapisan aman.
   * `do_dissipation` / `do_deep_mixing` menghitung difusi dan pencampuran di lapisan dalam, lalu merapikan ketebalan lagi (`check_layer_thickness`).
4. **Cahaya & tegangan dasar:** `fix_radiation`, `calc_benthic_light` (menghitung cahaya sampai dasar/zona sedimen), dan `calc_layer_stress`.
5. **Pelacakan partikel (jika `ptm_sw` aktif):** memanggil `do_ptm_update()` (`glm_ptm.c`).
6. **Kualitas air AED (jika `wq_calc` aktif):** memanggil `wq_do_glm(&NumLayers)` -> diteruskan ke AED untuk mengupdate seluruh konsentrasi kimia dan biologi.
7. **Output tengah hari & bubbler:** memanggil `write_output`, lalu menjalankan `do_bubbler` jika `bubbler_on` aktif.

---

## 5. Bagaimana Kualitas Air AED Dijalankan (`wq_do_glm` -> `aed_api.F90`)?

> **Catatan jalur:** penjelasan di bagian ini mengikuti `wq_lib = "api"` (`glm_api_aed.F90` -> `libaed-api/src/aed_api.F90`). Jika `wq_lib = "aed"`, `wq_do_glm` diikat ke `aed_do_glm` di `GLM/src/glm_aed.F90`, yang menjalankan orkestrasi serupa (`aed_do_glm` -> `calculate_fluxes`) tanpa melalui `libaed-api`. Modul fisika tetap dari libaed-water/libaed-benthic. Perbandingan lengkap ada di `04-nml-to-code-map.md` bagian 4.

Saat `wq_do_glm` dipanggil di langkah ke-6 di atas, jalannya seperti estafet antara C dan Fortran:

```mermaid
flowchart TD
    A["GLM (glm_wqual.c): panggil wq_do_glm"] --> B["Jembatan (glm_api_aed.F90): api_do_glm(wlev)"]
    B --> C["Update tebal lapisan, kedalaman, luas zona, tekanan"]
    C --> D["Mesin AED (aed_api.F90): aed_run_model"]
    D --> E["Pre-kinetics: gerak vertikal (mobility), kesetimbangan kimia & PTM BGC"]
    E --> F["Loop 1..split_factor: hitung cahaya, fluks air, benthic per zona & permukaan"]
    F --> G["Update konsentrasi air (cc) & sedimen (z_cc_hz)"]
    G --> H["Hitung efek bayangan biologi (BioExtinction) lalu kembali ke GLM"]
```

Penjelasan langkah demi langkahnya:

1. **`api_do_glm(wlev)` di `glm_api_aed.F90`:**
   * Memperbarui kondisi fisik terbaru dari GLM: ketebalan lapisan (`dz`), kedalaman (`depth`), luas tiap lapisan (`layer_area`), pembagian zona sedimen (`sed_zones`), dan tekanan (`pres`).
   * Merapikan riwayat variabel diagnostik (`cc_diag_old` untuk `zavg`).
   * Memanggil `aed_run_model(1, wlev, doSurface = .not. ice)` *(pertukaran permukaan otomatis dimatikan jika permukaan danau tertutup es)*.
   * Menyimpan snapshot `cc_diag_old` setelah selesai.
2. **`aed_run_model` di `libaed-api/src/aed_api.F90`:**
   * Memetakan kolom air (`map_column`, `re_initialize`).
   * **Tahap `pre_kinetics`:** menjalankan pergerakan vertikal seperti tenggelam/mengapungnya alga (`aed_mobility` -> `doMobilityF`), penyesuaian kesetimbangan kimia (`aed_equilibrate`), dan pemeriksaan batas nilai (`check_states`). Jika `do_particle_bgc` aktif, dipanggil juga `aed_calculate_particles`.
   * **Loop utama `aed_run_column` (diulang `1..split_factor` kali):**
     1. Jika memakai zona sedimen, menghitung luas zona & menyalin konsentrasi air ke masing-masing zona (`p_calc_zone_areas`, `p_copy_to_zone`).
     2. Menghitung penetrasi cahaya (`Light`).
     3. Menghitung laju reaksi (`calculate_fluxes`): kolom air (`aed_calculate_column`), sedimen/benthic (`glm_benthics` untuk kasus mode `0, 1, 2, 3`), dan permukaan (`aed_calculate_surface`), lalu menggabungkan perubahannya (`aed_calculate`).
     4. Memperbarui nilai konsentrasi air (`cc`) dan konsentrasi sedimen per zona (`aedZones%z_cc_hz`), menyalin balik perubahan dari zona (`p_copy_from_zone`), serta menjaga nilai tetap valid (`check_states`).
   * **Penutup di AED:** memanggil `BioExtinction` agar kekeruhan akibat fitoplankton/partikel bisa memengaruhi kejernihan cahaya di langkah GLM berikutnya (jika `bioshade_feedback` aktif).

---

## 6. Babak 3 — Penutupan (`end_model()` di `glm_model.c`)

Saat hari simulasi terakhir selesai, `end_model()` menjalankan urutan penutupan berikut:

1. Mencetak ringkasan modul bubbler (`print_bubbler()`).
2. Menutup seluruh file input.
3. **Jika restart diaktifkan (`restart_fname != NULL`), memanggil `write_glm_restart(restart_fname)` SEBELUM `wq_clean_glm()`** — penting agar kondisi variabel kualitas air masih tersimpan lengkap sebelum memorinya dibersihkan.
4. Membersihkan memori kualitas air (`wq_clean_glm()`).
5. Menutup modul bubbler (`done_bubbler()`) dan menutup seluruh file output (`close_output()`).
