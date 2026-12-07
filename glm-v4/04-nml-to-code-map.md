# Pemetaan Parameter `.nml` ke Kode Sumber — GLM-AED v4

> **Folder proyek:** `glm-aed/`

Dokumen ini memetakan blok konfigurasi di `glm4.nml` ke file kode sumber yang membacanya dan menjalankannya.

---

## 1. Dari Mana File `.nml` Dibaca?

Di GLM v4, seluruh blok `&...` di file konfigurasi utama (`glm4.nml`) dibaca pada `glm_init.c`. Jika Anda tidak menentukan `--nml` lewat terminal, urutan pencarian default-nya adalah:

1. `glm4.nml`
2. `glm3.nml`
3. `glm2.nml`

> **Catatan:** `glm_init.c` membaca file konfigurasi utama melalui parser `libutil/src/namelist.c`. File kualitas air `aed.nml` tidak dibaca di sini — nama file-nya (`wq_nml_file`) diteruskan ke driver AED Fortran. Lihat [05-deep-dives.md](05-deep-dives.md) untuk detail alurnya.

---

## 2. Daftar Blok Konfigurasi `.nml` -> File Kode Sumber

| Blok di `.nml` | Parameter Penting / Khusus v4 | File Pembacaan & Eksekusi |
| :--- | :--- | :--- |
| `&glm_setup` | Pengaturan umum danau, ketebalan lapisan (`max_layers`, batas ketebalan), `density_model` (`0` = UNESCO, `1` = TEOS) | Dibaca: `glm_init.c` — Perhitungan densitas: `calculate_density()` di `glm_util.c` |
| `&mixing` | Parameter pencampuran permukaan & lapisan dalam | Dibaca: `glm_init.c` — Eksekusi: `glm_mixer.c`, `glm_mixu.c`, `glm_deep.c` |
| `&wq_setup` | `wq_lib`, `wq_nml_file`, `ode_method`, `split_factor`, `bioshade_feedback`, `repair_state`, `mobility_off`, `link_ext_par` | Dibaca: `glm_init.c` — Penghubung: `glm_wqual.c`; driver sesuai `wq_lib` (`glm_aed.F90` atau `glm_api_aed.F90` -> `aed_api.F90`) |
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

## 3. Rujukan Cepat: Pertanyaan dan File Terkait

| Pertanyaan | File Terkait |
| :--- | :--- |
| "Kenapa GLM pakai file `.nml` ini atau gagal baca setting `&...`?" | `glm_init.c` |
| "Kenapa urutan inflow/outflow dan kualitas air terjadi di jam segini?" | `do_model()` & `do_subdaily_loop()` di `glm_model.c` |
| "Bagaimana rumus densitas air (UNESCO vs TEOS) dihitung?" | `calculate_density()` di `glm_util.c` |
| "Di mana pengaturan mode sedimen (`benthic_mode`, `n_zones`, panas dasar)?" | `glm_init.c`, `glm_surface.c`, `glm_api_zones.F90`, `aed_api.F90` |
| "Di mana daftar modul AED yang tersedia (`CH4`, `BUB`, `PAM`, `HBR`, dll.)?" | `aed_water.F90` & `aed_benthic.F90` |
| "Bagaimana cara partikel (PTM) bergerak & berinteraksi dengan BGC?" | `glm_ptm.c` & `aed_calculate_particles` di `aed_api.F90` |
| "Bagaimana kerja `bubbler`, `oxygenation`, atau `heat_pump`?" | `glm_bubbler.c`, `glm_oxygenation.c`, `glm_heatexchange.c` |
| "Kenapa hasil `restart` tidak sesuai / kapan file restart ditulis?" | `glm_restart.c`, `glm_init.c`, dan `end_model()` di `glm_model.c` |
| "Kenapa `aed.nml` gagal dibaca / di mana blok `&aed_models` diproses?" | `aed_api.F90` (`aed_configure_models`, jalur `api`) atau `glm_aed.F90` (`aed_init_glm`, jalur `aed`) — lihat [05-deep-dives.md](05-deep-dives.md) |
| "Di mana parameter `&aed_oxygen` / `&aed_phytoplankton` / `&aed_nitrogen` dipakai?" | `libaed-water/src/aed_oxygen.F90`, `aed_phytoplankton.F90`, `aed_nitrogen.F90` |
| "Di mana parameter modul benthic (`&aed_macrophyte`, `&aed_bivalve`) dipakai?" | `libaed-benthic/src/aed_macrophyte.F90`, `aed_bivalve.F90` |
