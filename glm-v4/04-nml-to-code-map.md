# Pemetaan Parameter `.nml` ke Kode Sumber — GLM-AED v4

> **Folder proyek:** `glm-aed/`

Dokumen ini adalah kamus cepat: saat mentor menanyakan atau meminta perubahan pada salah satu bagian di `glm4.nml` (misalnya `benthic_mode`, `&particles`, `&sediment`, `&outflow`, dll.), gunakan daftar ini untuk langsung menuju file kode sumber yang menanganinya.

---

## 1. Dari Mana File `.nml` Dibaca?

Di GLM v4, seluruh blok `&...` di file konfigurasi utama (`glm4.nml`) dibaca pada `glm_init.c`. Jika Anda tidak menentukan `--nml` lewat terminal, urutan pencarian default-nya adalah:

1. `glm4.nml`
2. `glm3.nml`
3. `glm2.nml`

> **Catatan:** `glm_init.c` **hanya** membaca file konfigurasi utama GLM. File kualitas air `aed.nml` **tidak** dibaca di sini — `glm_init.c` cuma menyimpan nama file-nya (parameter `wq_nml_file` pada `&wq_setup`) lalu menyerahkannya ke library AED Fortran. Alur lengkap `aed.nml` ada di **bagian 4**.

---

## 2. Daftar Blok Konfigurasi `.nml` -> File Kode Sumber

| Blok di `.nml` | Parameter Penting / Khusus v4 | File Pembacaan & Eksekusi |
| :--- | :--- | :--- |
| `&glm_setup` | Pengaturan umum danau, ketebalan lapisan (`max_layers`, batas ketebalan), `density_model` (`0` = UNESCO, `1` = TEOS) | Dibaca: `glm_init.c` — Perhitungan densitas: `calculate_density()` di `glm_util.c` |
| `&mixing` | Parameter pencampuran permukaan & lapisan dalam | Dibaca: `glm_init.c` — Eksekusi: `glm_mixer.c`, `glm_mixu.c`, `glm_deep.c` |
| `&wq_setup` | `wq_lib`, `wq_nml_file`, `ode_method`, `split_factor`, `bioshade_feedback`, `repair_state`, `mobility_off`, `link_ext_par` | Dibaca: `glm_init.c` — Penghubung: `glm_wqual.c`, `glm_api_aed.F90` -> `aed_api.F90` |
| `&particles` | `ptm_sw`, `sed_deactivation`, `num_particle_grp`, `max_particle_num`, `init_particle_num`, `inflow_conc`, `init_depth_min`, `init_depth_max`, `ptm_time_step`, `ptm_diffusivity`, `particle_density`, `particle_diameter`, `settling_velocity`, `settling_efficiency`, `do_particle_bgc` | Dibaca: `glm_init.c` — Eksekusi PTM: `do_ptm_update()` di `glm_ptm.c` — BGC partikel: `aed_calculate_particles` di `aed_api.F90` |
| `&time` | Waktu mulai, durasi/waktu selesai, besar langkah waktu | Dibaca: `glm_init.c` — Loop waktu: `glm_model.c` |
| `&morphometry` | Profil luasan & elevasi danau (`create_lake`) | Dibaca: `glm_init.c` — Struktur lapisan: `glm_layers.c` |
| `&output` | Pengaturan NetCDF/CSV, plus `restart_fname`, `restart_nsave`, `csv_point_depth_avg`, `csv_point_zone_upper`, `csv_point_zone_lower` | Dibaca: `glm_init.c` — Eksekusi: `glm_output.c`, `glm_ncdf.c`, `glm_csv.c`, `glm_restart.c`, `glm_plot.c` |
| `&meteorology` | Input angin, radiasi, suhu udara, kelembapan, awan, hujan | Dibaca: `glm_init.c` & `glm_input.c` — Dipakai di `glm_surface.c` |
| `&light` | Penetrasi cahaya & koefisien pemadaman (`Kw`) | Dibaca: `glm_init.c` — Penetrasi & efek bio: `glm_surface.c`, `glm_model.c`, `aed_api.F90` |
| `&evaporation` | Metode & faktor penguapan permukaan | Dibaca: `glm_init.c` — Eksekusi: `glm_surface.c` |
| `&snowice` | Pembentukan & pencairan lapisan es/salju | Dibaca: `glm_init.c` — Eksekusi: `glm_surface.c` |
| `&fetch` | Panjang fetch angin untuk pengaruh gelombang/pencampuran | Dibaca: `glm_init.c` |
| `&sediment` | `benthic_mode`, `n_zones`, `zone_heights`, `sed_reflectivity`, `sed_roughness`, `sed_heat_model` (`1/2/3`), `sed_zone_heat`, parameter statik (`sed_temp_mean`, `amplitude`, `peak_doy`, `Ksoil`, `temp_depth`), serta parameter tanah dinamis (`n_sed_layers`, `sed_layer_depth`, `sed_vwc`, `sed_spinup_days`, `sed_k_*`, `sed_c_*`, `sed_bulk_density`, `sed_mineral_density`, `sed_porosity`, `sed_deep_temp`) | Dibaca: `glm_init.c` — Panas dasar: `sed_heat_sw` di `glm_surface.c` — Zona AED: `glm_api_zones.F90`, `glm_api_aed.F90`, `aed_api.F90` |
| `&bird_model` | Model iradiasi matahari **Bird & Hulstrom** (`AP`, `Oz`, `WatVap`, `AOD500`, `AOD380`, `Albedo`), dipakai saat `rad_mode` = 3/4/5 | Dibaca: `config_bird()` di `glm_bird.c` (dipanggil dari `glm_init.c` baris 1302) — Eksekusi: `calc_bird()` di `glm_bird.c`, dipanggil dari `glm_input.c` baris 335 |
| `&inflow` | Aliran air masuk (`subm_height`, dan `subm_elev` yang berstatus deprecated) | Dibaca: `glm_init.c` — Fisika: `glm_flow.c` — Update kimia: `wq_inflow_update` di `glm_wqual.c` |
| `&groundwater` | Interaksi air tanah | Dibaca: `glm_init.c` — Diproses di `glm_model.c` & aliran terkait |
| `&outflow` | Tipe outflow `1`–`6`, kriteria (`crit_val`, `crit_dep`, `crit_days`, `crit_above`, `crit_varname`), `outflow_vars`, `outflow_varnum`, `subm_elev_outflow`, `elev_idx_outflow` | Dibaca: `glm_init.c` — Eksekusi: `glm_flow.c` |
| `&init_profiles` | Profil awal air (`initialise_lake`), serta muat restart (`init_restart_fname`, `init_restart_from_file`) | Dibaca: `glm_init.c` — Restart: `glm_restart.c` |
| `&mass_balance` | Pelaporan neraca massa | Dibaca: `glm_init.c` — Eksekusi: `glm_balance.c` |
| `&heat_pump` | Pengaturan pompa panas danau | Dibaca: `glm_init.c` — Eksekusi: `heat_pump_insert_inflow()` di `glm_heatexchange.c` & `glm_model.c` |
| `&oxygenation` | Pengaturan injeksi oksigen & resirkulasi | Dibaca: `glm_init.c` — Eksekusi: `oxy_do_recirculation()`, `do_oxygenation()` di `glm_oxygenation.c` & `glm_model.c` |
| `&bubbler` | Pengaturan aerasi gelembung | Dibaca: `glm_init.c` — Eksekusi: `glm_bubbler.c` & `glm_model.c` |
| `&debugging` | Pengaktifan log debug tambahan | Dibaca: `glm_init.c` |

---

## 3. Pendalaman Khusus: `benthic_mode` & Zona Sedimen di v4

Karena sering ditanyakan untuk pemodelan dasar danau/sedimen, berikut jalur lengkap bagaimana parameter sedimen di `.nml` diproses di v4:

1. **Validasi awal (`glm_init.c`):** jika Anda mengisi `benthic_mode > 1` tetapi `n_zones <= 0`, GLM otomatis menurunkannya kembali ke `benthic_mode = 1`.
2. **Perhitungan suhu & panas sedimen (`sed_heat_sw` di `glm_surface.c`):**
   * Mendukung `benthic_mode == 1` maupun `benthic_mode == 2`.
   * Ketika `benthic_mode == 2`, pilihan `sed_heat_model` menentukan metodenya:
     * `1` = model sinusoidal musiman.
     * `2` = model lapisan tanah dinamis (memanggil `ZSoilTemp` dan mengakumulasi `sed_zone_energy`).
     * `3` = nilai fluks panas per zona yang ditentukan langsung (`sed_zone_heat[z]` dalam Watt).
3. **Pemetaan zona ke kualitas air AED:**
   * `glm_api_aed.F90` mengirim `benthic_mode` melalui struct `conf` ke `aed_api.F90`.
   * Di `aed_configure_models` (`aed_api.F90`), bila `benthic_mode > 1`, sistem otomatis menempelkan akhiran `:za` agar modul memakai zona aktif.
   * Pengenal akhiran `:za` dan `:nz` (`scan_name`) didefinisikan di `aed_common.F90`.
   * Saat simulasi berjalan, `glm_api_zones.F90` (`api_calc_zone_areas`, `api_copy_to_zone`, `api_copy_from_zone`) membagi konsentrasi air ke array zona `z_cc` / `z_cc_hz` dan mengirimkannya ke `glm_benthics` (mendukung kasus `0, 1, 2, 3`) di `aed_api.F90`.

---

## 4. Pendalaman: Alur `aed.nml` (File Kualitas Air Terpisah)

Berbeda dengan `glm4.nml`, file `aed.nml` **tidak dibaca di `glm_init.c`**. `glm_init.c` hanya menyimpan nama file-nya (parameter `wq_nml_file` pada `&wq_setup`) lalu menyerahkannya ke library AED. Titik masuk pembacaan `aed.nml` bergantung pada nilai `wq_lib`:

| `wq_lib` | File driver (pertama dicek) | Orkestrator loop WQ | Library fisika |
| :--- | :--- | :--- | :--- |
| `"aed"` | `GLM/src/glm_aed.F90` (`aed_init_glm`, `aed_do_glm`) | `aed_do_glm` -> `calculate_fluxes` (di `glm_aed.F90`) | libaed-water + libaed-benthic |
| `"api"` | `GLM/src/glm_api_aed.F90` (`api_init_glm`) | `aed_run_model` -> `aed_run_column` (`libaed-api/src/aed_api.F90`) | libaed-water + libaed-benthic |
| `"aed2"` | `GLM/src/glm_aed2.F90` (`aed2_init_glm`, `aed2_do_glm`) | `aed2_do_glm` | libaed2 |
| `"fabm"` | `GLM/src/glm_fabm.F90` | `fabm_do_glm` | FABM |

Kunci tracing `aed.nml`: **cari driver sesuai `wq_lib`, lalu ikuti `aed_define_model`**. Jalur `aed` dan `api` sama-sama berakhir di library modul yang sama (libaed-water / libaed-benthic); bedanya hanya siapa yang mengatur urutan pemanggilan.

### 4.1 Alur saat `wq_lib = "api"`

```mermaid
flowchart TD
    A["glm_init.c: baca &wq_setup (wq_lib='api', wq_nml_file='aed.nml')"] --> B["wq_init_glm() -> api_init_glm() (glm_api_aed.F90)"]
    B --> C["aed_configure_models(fname) (libaed-api/src/aed_api.F90)"]
    C --> D["OPEN aed.nml + READ &aed_models"]
    D --> E["aed_define_model() (libaed-water/src/aed_common.F90)"]
    E --> F["aed_new_wat_model() / aed_new_ben_model()"]
    F --> G["aed_build_model() -> model%define(namlst)"]
    G --> H["Modul baca bloknya sendiri, mis. READ &aed_oxygen"]
```

### 4.2 Alur saat `wq_lib = "aed"`

```text
glm_init.c  (&wq_setup -> wq_lib = "aed", wq_nml_file)
   └─ wq_init_glm()  ->  aed_init_glm()                 [GLM/src/glm_aed.F90 : 173]
        ├─ OPEN(aed.nml) + READ &aed_models              (baris 278)
        └─ aed_define_model(models(i), namlst)           [libaed-water/src/aed_common.F90 : 161]
              ├─ scan_name()  -> buang flag ":za" / ":nz"
              ├─ aed_new_wat_model()   [libaed-water/src/aed_water.F90]    <- modul air
              │  atau aed_new_ben_model() [libaed-benthic/src/aed_benthic.F90] <- modul benthic
              └─ aed_build_model() -> model%define(namlst)
                    └─ modul baca bloknya sendiri, mis. READ &aed_oxygen [aed_oxygen.F90 : 214]

Saat simulasi:
glm_model.c do_subdaily_loop() -> wq_do_glm() -> aed_do_glm()   [glm_aed.F90 : 835]
   └─ calculate_fluxes()                                        [glm_aed.F90 : 1280]
        ├─ aed_calculate_column()   -> libaed-water   (kolom air)
        ├─ aed_calculate_benthic()  -> libaed-benthic (sedimen)
        └─ aed_calculate_surface()  -> libaed-water   (permukaan)
```

> **Penting:** jangan langsung lompat ke `libaed-water` / `libaed-benthic`. `glm_aed.F90` (atau `aed_api.F90` pada jalur `api`) adalah tempat yang mengatur **urutan** pemanggilan (`aed_mobility` -> `aed_equilibrate` -> `calculate_fluxes` -> dst.). Library modul hanya berisi rumus fisika/biokimianya.

### 4.3 Dua jenis blok di `aed.nml`

| Jenis blok | Contoh | Dibaca oleh |
| :--- | :--- | :--- |
| Daftar modul aktif | `&aed_models` | `aed_configure_models` (`aed_api.F90`) atau `aed_init_glm` (`glm_aed.F90`) |
| Parameter per-modul | `&aed_oxygen`, `&aed_phytoplankton`, `&aed_macrophyte`, ... | Modul masing-masing lewat `model%define(namlst)` |

### 4.4 Tabel blok modul -> file sumber (sebagian)

**Library air (`libaed-water/src/`):**

| Blok `aed.nml` | File |
| :--- | :--- |
| `&aed_oxygen` | `aed_oxygen.F90` |
| `&aed_phytoplankton` | `aed_phytoplankton.F90` |
| `&aed_phyto_abm` | `aed_phyto_abm.F90` |
| `&aed_zooplankton` | `aed_zooplankton.F90` |
| `&aed_nitrogen` | `aed_nitrogen.F90` |
| `&aed_phosphorus` | `aed_phosphorus.F90` |
| `&aed_carbon` | `aed_carbon.F90` |
| `&aed_silica` | `aed_silica.F90` |
| `&aed_organic_matter` | `aed_organic_matter.F90` |
| `&aed_sedflux` | `aed_sedflux.F90` |
| `&aed_tracer` | `aed_tracer.F90` |
| `&aed_methane` | `aed_methane.F90` |
| `&aed_methane_bubbles` | `aed_methane_bubbles.F90` |
| `&aed_geochemistry` | `aed_geochemistry.F90` |
| `&aed_pathogens` | `aed_pathogens.F90` |
| `&aed_pesticides` | `aed_pesticides.F90` |
| `&aed_noncohesive` | `aed_noncohesive.F90` |
| `&aed_dummy` | `aed_dummy.F90` |
| `&aed_totals` | `aed_totals.F90` |
| `&aed_habitat_water` | `aed_habitat_water.F90` |

**Library benthic (`libaed-benthic/src/`):**

| Blok `aed.nml` | File |
| :--- | :--- |
| `&aed_macrophyte` | `aed_macrophyte.F90` |
| `&aed_macroalgae` | `aed_macroalgae.F90` / `aed_macroalgae2.F90` |
| `&aed_bivalve` | `aed_bivalve.F90` |
| `&aed_habitat_benthic` | `aed_habitat_benthic.F90` |
| `&aed_habitat_ruppia` | `aed_habitat_ruppia.F90` |
| `&aed_habitat_seagrass` | `aed_habitat_seagrass.F90` |
| `&aed_habitat_chara` | `aed_habitat_chara.F90` |
| `&aed_habitat_galaxiid` | `aed_habitat_galaxiid.F90` |
| `&aed_habitat_rmegacarpa` | `aed_habitat_rmegacarpa.F90` |

### 4.5 Perbandingan cara tracing `glm4.nml` vs `aed.nml`

| | `glm4.nml` | `aed.nml` |
| :--- | :--- | :--- |
| Bahasa | C | Fortran |
| File pembaca utama | `glm_init.c` (`init_glm`) | `aed_api.F90` (`aed_configure_models`, jalur `api`) atau `glm_aed.F90` (`aed_init_glm`, jalur `aed`) |
| Pola pencarian | `NAMELIST xxx[] = {...}` + `get_namelist(...)` | `NAMELIST /aed_xxx/ ...` + `READ(namlst, nml=aed_xxx)` |
| Cara tracing | grep nama parameter -> cari `get_namelist` | grep nama blok `&aed_xxx` -> cari `READ(... nml=aed_xxx)` |
| Lanjutan eksekusi | `glm_model.c` (`do_subdaily_loop`) | `aed_api.F90` (`aed_run_model`) atau `glm_aed.F90` (`aed_do_glm` -> `calculate_fluxes`) |

### 4.6 Resep tracing `aed.nml`

1. Buka `aed.nml`, lihat blok yang mau diubah, misal `&aed_oxygen`.
2. Grep nama blok itu di source:
   ```
   grep "aed_oxygen" libaed-water/src
   ```
   -> ketemu `NAMELIST /aed_oxygen/` di `aed_oxygen.F90`.
3. Baca `READ(namlst, nml=aed_oxygen)` -> lihat variabel lokal yang diisi (mis. `Fsed_oxy`, `Ksed_oxy`).
4. Lihat variabel itu disimpan ke derived type apa (`data%Fsed_oxy = ...`) lalu dipakai di subroutine hitungnya.
5. Kalau mau tahu **kapan** modul itu dipanggil saat simulasi -> balik ke `aed_api.F90: calculate_fluxes` (jalur `api`) atau `glm_aed.F90: calculate_fluxes` (jalur `aed`).

---

## 5. Cheat Sheet Cepat: "Kalau Mentor Tanya X, Cek File Apa?"

| Pertanyaan Mentor / Kasus | File Pertama yang Harus Dicek |
| :--- | :--- |
| "Kenapa GLM pakai file `.nml` ini atau gagal baca setting `&...`?" | `glm_init.c` |
| "Kenapa urutan inflow/outflow dan kualitas air terjadi di jam segini?" | `do_model()` & `do_subdaily_loop()` di `glm_model.c` |
| "Bagaimana rumus densitas air (UNESCO vs TEOS) dihitung?" | `calculate_density()` di `glm_util.c` |
| "Di mana pengaturan mode sedimen (`benthic_mode`, `n_zones`, panas dasar)?" | `glm_init.c`, `glm_surface.c`, `glm_api_zones.F90`, `aed_api.F90` |
| "Di mana daftar modul AED yang tersedia (`CH4`, `BUB`, `PAM`, `HBR`, dll.)?" | `aed_water.F90` & `aed_benthic.F90` |
| "Bagaimana cara partikel (PTM) bergerak & berinteraksi dengan BGC?" | `glm_ptm.c` & `aed_calculate_particles` di `aed_api.F90` |
| "Bagaimana kerja `bubbler`, `oxygenation`, atau `heat_pump`?" | `glm_bubbler.c`, `glm_oxygenation.c`, `glm_heatexchange.c` |
| "Kenapa hasil `restart` tidak sesuai / kapan file restart ditulis?" | `glm_restart.c`, `glm_init.c`, dan `end_model()` di `glm_model.c` |
| "Kenapa `aed.nml` gagal dibaca / di mana blok `&aed_models` diproses?" | `aed_api.F90` (`aed_configure_models`, jalur `api`) atau `glm_aed.F90` (`aed_init_glm`, jalur `aed`) — lihat bagian 4 |
| "Di mana parameter `&aed_oxygen` / `&aed_phytoplankton` / `&aed_nitrogen` dipakai?" | `libaed-water/src/aed_oxygen.F90`, `aed_phytoplankton.F90`, `aed_nitrogen.F90` |
| "Di mana parameter modul benthic (`&aed_macrophyte`, `&aed_bivalve`) dipakai?" | `libaed-benthic/src/aed_macrophyte.F90`, `aed_bivalve.F90` |
