# Pemetaan Konfigurasi `.nml` ke Source Code — GLM v3

Folder proyek: `MAGANG-BRIN/glm-aed-v3/`

Dokumen ini memetakan bagian-bagian di file **`glm3.nml`** dan **`aed.nml`** langsung ke nama file dan fungsi di source code GLM v3. Seluruh bagian `glm3.nml` dibaca oleh `glm_init.c` menggunakan parser `libutil/src/namelist.c`.

---

## 1. Lokasi Kode untuk `benthic_mode`, `&sediment`, dan `&wq_setup`

### A. Pengaturan di `&wq_setup` (`glm3.nml`)
| Parameter | Pilihan / Contoh | Dibaca di | Diteruskan ke |
|---|---|---|---|
| `wq_lib` | `'aed'` *(default)*, `'aed2'`, `'fabm'` | `glm_init.c` (`init_glm`) | `prime_wq()` di `glm_wqual.c` untuk memilih driver `glm_aed.F90`, `glm_aed2.F90`, atau `glm_fabm.F90` |
| `wq_nml_file` | `'aed/aed.nml'` | `glm_init.c` (`init_glm`) | `aed_init_glm` (`glm_aed.F90`) atau `aed2_init_glm` (`glm_aed2.F90`) |
| `ode_method`, `split_factor`, `bioshade_feedback`, `repair_state`, `mobility_off` | `1`, `1`, `.true.`, `.true.`, `.false.` | `glm_init.c` (`init_glm`) | Dikirim via `wq_set_flags()` di `glm_wqual.c` ke `aed_set_flags()` di `glm_aed.F90` |

### B. Pengaturan `benthic_mode` & `&sediment` (`glm3.nml`)
`benthic_mode` diatur di blok **`&sediment`** (`glm_init.c`), dan memengaruhi **dua sisi** (fisika pemanasan sedimen di C, dan fluks bentik AED di Fortran):

| Nilai / Parameter | Diatur di | Pengaruh ke Fisika (`glm_surface.c`) | Pengaruh ke Ekologi AED (`glm_aed.F90` & `glm_zones.F90`) |
|---|---|---|---|
| `benthic_mode = 0` | `glm_init.c` | Pemanasan sedimen di flank dimatikan | `aed_calculate_benthic` hanya dijalankan pada **1 lapisan paling dasar** (`lev = 1`). |
| `benthic_mode = 1` *(atau fallback jika `n_zones <= 0`)* | `glm_init.c` | Pemanasan sedimen seragam diterapkan di dasar & tepian (*flank*) seluruh lapisan | `aed_calculate_benthic` dijalankan di lapisan dasar **dan semua flank lapisan atas** (`2..wlev`), dibobot luas kontak flank. |
| `benthic_mode = 2` | `glm_init.c` (`n_zones`, `zone_heights`) | Lapisan dipetakan ke zona (`layer_zone`); panas sedimen dihitung per zona (`sed_heat_model` 1 atau 2) | Model di `aed.nml` otomatis diberi akhiran `:za`. Data air dirata-ratakan ke zona (`copy_to_zone`), reaksi bentik dihitung per zona, lalu disebar lagi (`copy_from_zone`). |
| `benthic_mode = 3` | `glm_init.c` | Sama seperti zona di `glm_init.c` | Sama seperti mode `2`, **ditambah** fungsi zona kering/riparian (`aed_calculate_riparian`, `aed_calculate_dry`) serta feedback ke hujan/cahaya/gesekan. |
| `sed_heat_model` | `glm_init.c` (`1` atau `2`) | `1` = kurva cosinus tahunan (`sed_temp_mean`, `sed_temp_amplitude`, `sed_temp_peak_doy`);<br>`2` = model lapisan tanah dinamis memanggil `ZSoilTemp` di `glm_zones.F90` | Suhu air di atas zona diambil lewat rata-rata zona di `copy_to_zone`. |

---

## 2. Pemetaan Lengkap Blok `glm3.nml`

| Blok di `glm3.nml` | Parameter Penting | File Pembaca | File & Fungsi Implementasi |
|---|---|---|---|
| **`&glm_setup`** | `sim_name`, `max_layers`, `min_layer_vol`, `min_layer_thick`, `max_layer_thick`, `density_model`, `littoral_sw`, `non_avg` | `glm_init.c` | • `non_avg`: pilih `do_model` vs `do_model_non_avg` (`glm_model.c`)<br>• `density_model` (`0`=UNESCO, `1`=TEOS): `calculate_density()` (`glm_util.c`)<br>• Ketebalan/volume layer: `check_layer_thickness()` (`glm_layers.c`) |
| **`&mixing`** | `surface_mixing`, `coef_mix_conv`, `coef_wind_stir`, `coef_mix_shear`, `coef_mix_turb`, `coef_mix_KH`, `coef_mix_hyp`, `deep_mixing`, `diff` | `glm_init.c` | • `surface_mixing`: `do_mixing()` (`glm_mixer.c`)<br>• `deep_mixing` (`1`=konstan, `2`=Weinstock/DYRESM): `do_dissipation()` & `do_deep_mixing()` (`glm_deep.c`) |
| **`&morphometry`** | `lake_name`, `Latitude`, `Longitude`, `base_elev`, `crest_elev`, `bsn_len`, `bsn_wid`, `bsn_vals`, `H`, `A` | `glm_init.c` (`create_lake`) | Membuat tabel interpolasi luas & volume danau (`MphLevelVol`, `MphLevelArea`) yang dipakai `glm_layers.c` dan `glm_flow.c` |
| **`&time`** | `timefmt` (`2`=start–stop, `3`=start+num_days), `start`, `stop`, `dt`, `num_days`, `timezone` | `glm_init.c` (`init_time`) | Menentukan jumlah hari simulasi (`nDates`) dan langkah waktu (`timestep`) di `glm_model.c` |
| **`&output`** | `out_dir`, `out_fn`, `nsave`, `csv_point_*`, `csv_lake_fname`, `csv_outlet_*`, `csv_ovrflw_fname` | `glm_init.c` | `glm_output.c`, `glm_ncdf.c` (NetCDF), `glm_csv.c` (CSV), `glm_plot.c` (PNG/Window) |
| **`&init_profiles`** | `lake_depth`, `the_depths`/`the_heights`, `the_temps`, `the_sals`, `num_wq_vars`, `wq_names`, `wq_init_vals`, `restart_variables` | `glm_init.c` (`initialise_lake`) | Mengisi kondisi awal `Lake[]`, konsentrasi WQ `_WQ_Vars()`, dan variabel mixer jika `restart_variables` diisi |
| **`&meteorology`** | `met_sw`, `lw_type`, `meteo_fl`, `subdaily`, `atm_stab`, `rad_mode`, `albedo_mode`, `cloud_mode`, `wind_factor`, `sw_factor`, `CD`/`CE`/`CH`, `link_*` | `glm_init.c` | Pembacaan CSV & pemilihan `rad_mode` di `glm_input.c`; perhitungan fluks panas, `cloud_mode`, dan `albedo_mode` di `glm_surface.c` |
| **`&light`** | `light_mode`, `n_bands`, `light_extc`, `energy_frac`, `Benthic_Imin`, `Kw`, `Kw_file` | `glm_init.c` | Penetrasi cahaya di `glm_surface.c`; `Benthic_Imin` di `calc_benthic_light()` (`glm_model.c`); `Kw` dasar diteruskan ke `glm_aed.F90` |
| **`&inflow`** | `num_inflows`, `subm_flag`, `subm_elev`, `strm_hf_angle`, `strmbd_slope`, `strmbd_drag`, `inflow_fl`, `inflow_vars`, `coef_inf_entrain` | `glm_init.c` | Pembacaan file inflow di `glm_input.c`; penyisipan aliran ke lapisan danau di `do_inflows()` (`glm_flow.c`) |
| **`&outflow`** | `num_outlet`, `outlet_type` (`1`–`5`), `flt_off_sw`, `outl_elvs`, `outflow_fl`, `target_temp`, `seepage`, `crest_width`, `crest_factor` | `glm_init.c` | Pengambilan air keluar & limpasan bendung di `do_outflows()` dan `do_overflow()` (`glm_flow.c`) |
| **`&snowice`** | `snow_albedo_factor`, `snow_rho_max/min`, `K_ice_white/blue`, `min_ice_thickness`, `dt_iceon_avg`, `avg_surf_temp_thres` | `glm_init.c` | Pembentukan dan pencairan lapisan es/salju di `glm_surface.c` |
| **`&fetch` & `&bird_model`** | `fetch_sw`, `wind_dir`, `fetch_scale`, parameter Bird (`AP`, `Oz`, `WatVap`, `AOD*`) | `glm_init.c` & `glm_bird.c` | Faktor peneduh angin di `glm_surface.c`; radiasi matahari cerah di `glm_bird.c` |
| **`&groundwater` & `&mass_balance`** | `gw_mode`, `gw_file`, `K_gw`, `L_gw`, `balance_file`, `balance_vars` | `glm_init.c` | Input air tanah sebagai inflow bawah (`glm_init.c`); pencatatan neraca massa di `glm_balance.c` |

---

## 3. Pemetaan Blok `aed.nml` ke File Fortran

Saat `wq_lib = 'aed'`, daftar nama pada `&aed_models` di `aed.nml` dibaca oleh `glm_aed.F90`, lalu tiap modul dipanggil lewat `aed_water.F90` (`libaed-water/src/`) dan `aed_benthic.F90` (`libaed-benthic/src/`):

| Nama Model di `&aed_models` | Prefix Variabel | File Sumber Implementasi (v3) |
|---|---|---|
| `'aed_sedflux'` | `SDF` | `libaed-water/src/aed_sedflux.F90` *(membaca `&aed_sedflux` & `&aed_sed_const2d`)* |
| `'aed_oxygen'` | `OXY` | `libaed-water/src/aed_oxygen.F90` |
| `'aed_carbon'` | `CAR` | `libaed-water/src/aed_carbon.F90` |
| `'aed_silica'` | `SIL` | `libaed-water/src/aed_silica.F90` |
| `'aed_nitrogen'` | `NIT` | `libaed-water/src/aed_nitrogen.F90` |
| `'aed_phosphorus'` | `PHS` | `libaed-water/src/aed_phosphorus.F90` |
| `'aed_organic_matter'` | `OGM` | `libaed-water/src/aed_organic_matter.F90` |
| `'aed_phytoplankton'` | `PHY` | `libaed-water/src/aed_phytoplankton.F90` |
| `'aed_zooplankton'` | `ZOO` | `libaed-water/src/aed_zooplankton.F90` |
| `'aed_tracer'` / `'aed_noncohesive'` | `TRC` / `NCS` | `libaed-water/src/aed_tracer.F90`, `aed_noncohesive.F90` |
| `'aed_totals'` / `'aed_geochemistry'` / `'aed_pathogens'` | `TOT` / `GEO` / `PAT` | `libaed-water/src/aed_totals.F90`, `aed_geochemistry.F90`, `aed_pathogens.F90` |
| `'aed_bivalve'` | `BIV` | `libaed-benthic/src/aed_bivalve.F90` |
| `'aed_macroalgae'` / `'aed_macroalgae2'` / `'aed_macrophyte'` / `'aed_habitat_benthic'` | `MAG` / `MA2` / `MAC` / `HAB` | `libaed-benthic/src/aed_macroalgae.F90`, `aed_macroalgae2.F90`, `aed_macrophyte.F90`, `aed_habitat_benthic.F90` |

> **Catatan untuk `wq_lib = 'aed2'`:** Jika memakai AED2 lama, nama blok di `aed.nml` adalah `&aed2_models` dan modulnya `aed2_*` di `libaed2/src/` (dipetakan lewat `aed2_common.F90`).
