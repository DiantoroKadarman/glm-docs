# Arsitektur dan file penopang

> Sumber: `libaed-water` commit `86b892e30c81b297ed40fb59f41d57badaf07b6f`. Nomor baris mengacu pada commit tersebut dan dapat berubah pada commit lain.

Halaman ini menjelaskan file yang tidak berisi rumus model, tetapi menentukan alur: siapa memanggil, siapa menyimpan variabel, dan bagaimana hasil rumus dikembalikan. Daftar rumus ada pada [indeks](INDEX.md).

## Fase 1 — saat simulasi mulai

```mermaid
flowchart TD
    A["glm.nml blok wq_setup: wq_lib, wq_nml_file — glm_init.c:153-164"] --> B["aed_init_glm — glm_aed.F90:173 membuka aed.nml"]
    B --> C["baca aed_models satu per satu: models(i) — glm_aed.F90:278-284"]
    C --> D["aed_define_model — aed_common.F90:161"]
    D --> E["scan_name — aed_common.F90:124 memisahkan nama dari flag :nz dan :za"]
    E --> F["pabrik model: aed_new_wat_model — aed_water.F90:76; aed_new_ben_model — aed_benthic.F90:67; aed_new_dmo_model — aed_demo.F90:61"]
    F --> G["aed_build_model — aed_common.F90:96 memasang prefix model"]
    G --> H["model%define(namlst) — aed_common.F90:113"]
    H --> I["aed_define_ dan aed_locate_ — aed_core.F90:616-964 mendaftarkan atau mencari variabel"]
    I --> J["semua model terdaftar, array data bersama siap"]
```

Saat startup, setiap nama di `aed_models` dicocokkan ke pabrik model. Nama yang tidak cocok dengan pabrik mana pun dilewati tanpa pesan kesalahan (`aed_common.F90:176-181`, `aed_water.F90:111`).

## Fase 2 — tiap langkah waktu

```mermaid
flowchart TD
    A["wq_do_glm — glm_model.c:1040"] --> B["aed_do_glm — glm_aed.F90:835"]
    B --> C["calculate_fluxes — glm_aed.F90:1280"]
    C --> D["aed_calculate_surface — aed_common.F90:376 hanya jika tidak ada es"]
    C --> E["aed_calculate — aed_common.F90:357 untuk tiap lapisan air"]
    C --> F["aed_calculate_benthic — aed_common.F90:395 untuk dasar"]
    D --> G["loop model_list: model%calculate_surface"]
    E --> H["loop model_list: model%calculate"]
    F --> I["loop model_list: model%calculate_benthic"]
    G --> J["model menulis flux melalui makro — include/aed.h:91-93"]
    H --> J
    I --> J
    J --> K["driver mengintegrasikan: cc = cc + dt_eff*flux_pel — glm_aed.F90:1060"]
```

Jalur API memakai dispatcher yang sama melalui `aed_run_model` (`aed_api.F90:1346`), `aed_run_column` (`:1588`), dan `calculate_fluxes` (`:1995`).

## File penopang

| File | Tugas | Titik penting | Pemanggil |
|---|---|---|---|
| `aed_water.F90` | daftar nama model yang dapat dipilih beserta prefix | `aed_new_wat_model` `:76`, daftar `CASE` `:89-110` | `aed_common.F90:176` |
| `aed_common.F90` | pemilihan pabrik, pemasangan prefix, pemanggilan `define`, dan seluruh dispatcher | `aed_build_model` `:96`, `aed_define_model` `:161`, dispatcher `:357`, `:376`, `:395`, `:455` | `glm_aed.F90`, `aed_api.F90` |
| `aed_core.F90` | tipe dasar model, penyimpanan variabel bersama, fungsi `define` dan `locate` | pintu prosedur `:79-100`, tipe kolom `:137`, `aed_set_prefix` `:434`, `aed_create_variable` `:561`, `aed_define_*` `:616-760`, `aed_locate_*` `:845-964` | semua model |
| `aed_util.F90` | fungsi matematika dan fisika yang dipakai lintas model | piston velocity `:374`, saturasi oksigen `:540`, saturasi N2O `:572`, respons suhu `:658` dan `:801`, fungsi salinitas `:976` | model air |
| `aed_external.F90` | stub pabrik untuk library yang tidak dibangun | `aed_new_rip_model` `:102`, `aed_new_dmo_model` `:142`, `aed_new_dev_model` `:183`, `aed_new_lgt_model` `:222` | `aed_common.F90:177-181` |
| `include/aed.h` | makro akses array kolom | `_STATE_VAR_` `:85`, `_FLUX_VAR_` `:91-93`, `_DIAG_VAR_` `:88-89` | semua model |

## Makro akses data

| Makro | Array tujuan | Arti |
|---|---|---|
| `_STATE_VAR_(id)` | `column(id)%cell(layer_idx)` | nilai state pada lapisan yang sedang dihitung |
| `_STATE_VAR_S_(id)` | `column(id)%cell_sheet` | nilai state pada lokasi sheet |
| `_FLUX_VAR_(id)` | `column(id)%flux_pel(layer_idx)` | flux kolom air per lapisan |
| `_FLUX_VAR_T_(id)` | `column(id)%flux_atm` | flux pada permukaan air |
| `_FLUX_VAR_B_(id)` | `column(id)%flux_ben` | flux pada dasar |
| `_DIAG_VAR_(id)` | `column(id)%cell(layer_idx)` | nilai diagnostik per lapisan |
| `_DIAG_VAR_S_(id)` | `column(id)%cell_sheet` | nilai diagnostik sheet |

Integrasi flux menjadi state dilakukan driver, bukan model. Di jalur GLM: `cc = cc + dt_eff*flux_pel` (`glm_aed.F90:1060`), lalu `z_cc` diperbarui untuk variabel bentik (`:1065-1072`).

## Nama file bukan isi model

Nama file tidak menunjukkan model yang dihitung. Beberapa contoh:

| File | Isi yang sering disalahpahami |
|---|---|
| `aed_water.F90` | hanya katalog nama model dan prefix; tidak ada perhitungan |
| `aed_carbon.F90` | perhitungan DIC/pH **dan** empat rumus CH4: tukar gas `:682-721`, oksidasi `:454-466`, sumber sedimen `:774-792`, ebullition `:245`, `:790-792` |
| `aed_methane.F90` | seluruh rumus metana: tukar gas `:613`, oksidasi `:490`, produksi oksik `:498-505`, sumber sedimen `:817`, ebullition `:697-860` |
| `aed_methane_bubbles.F90` | model gelembung terpisah; membaca `CH4_ch4` `:293` dan `CH4_ch4_ebb_dsfv` `:297` |
| `aed_organic_matter.F90` | metanogenesis ikut mengubah flux CH4 `:968-972`, aktif bila `dom_miner_ch4_reactant_var` terisi dan `simMethanogenesis > 0` |
| `aed_sedflux.F90` | menyediakan flux sedimen CH4 sebagai masukan (`Fsed_ch4`, `Fsed_ch4_ebb`) `:646-651` |
| `aed_common.F90` | alur pemanggilan; tidak ada rumus |
| `aed_core.F90` | penyimpanan variabel; tidak ada rumus |
| `aed_util.F90` | fungsi bersama yang dipakai banyak model; tidak ada model utuh |

Konsekuensinya:

1. Jangan menyimpulkan isi file dari namanya. Cari rumus melalui kartu pada [indeks](INDEX.md).
2. Jika satu rumus punya salinan di file lain, kartu wajib mencatat keduanya dan modul mana yang aktif.
3. Jika mengubah perilaku model, periksa pabrik modelnya terlebih dahulu (`aed_water.F90:89-110`, `aed_benthic.F90:80-91`, `aed_demo.F90:74-79`), lalu modul yang benar-benar dipakai konfigurasi.
