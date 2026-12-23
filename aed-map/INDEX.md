# Peta rumus AED

Dokumen ini memetakan rumus AED beserta lokasi implementasi dan kondisi aktifnya. Setiap kartu mencatat commit sumber dan nomor baris yang dirujuk. Alur pemanggilan dan file penopang dijelaskan pada [arsitektur.md](arsitektur.md).

> Sumber: `libaed-water` commit `86b892e30c81b297ed40fb59f41d57badaf07b6f` (submodule `glm-aed` commit `a254531`). Nomor baris terikat ke commit itu.

## Status pemetaan

| Model | Prefix | Status |
|---|---|---|
| `aed_methane` | CH4 | ✅ 5 kartu |
| `aed_oxygen` | OXY | ✅ 3 kartu |
| `aed_carbon` | CAR | ⬜ belum |
| `aed_sedflux` | SDF | ⬜ belum |
| `aed_methane_bubbles` | BUB | ✅ 8 kartu |
| `aed_organic_matter` | OGM | ⬜ belum |
| `aed_phytoplankton` | PHY | ⬜ belum |
| `aed_zooplankton` | ZOO | ⬜ belum |
| `aed_nitrogen` | NIT | ⬜ belum |
| `aed_phosphorus` | PHS | ⬜ belum |
| `aed_silica` | SIL | ⬜ belum |
| `aed_noncohesive` | NCS | ⬜ belum |
| `aed_bio_particles` | PTM | ⬜ belum |
| `aed_phyto_abm` | PAM | ⬜ belum |
| `aed_geochemistry` | GEO | ⬜ belum |
| `aed_pathogens` | PAT | ⬜ belum |
| `aed_pesticides` | PST | ⬜ belum |
| `aed_habitat_water` | HAB | ⬜ belum |
| `aed_totals` | TOT | ⬜ belum |
| `aed_tracer` | TRC | ⬜ belum |
| `aed_dummy` | DUM | ⬜ belum |

Model bentik (10, `aed_benthic.F90:80-91`) dan demo (3, `aed_demo.F90:74-79`) dipetakan setelah model air selesai.

## Peta besar — dari nml sampai rumus

```mermaid
flowchart TD
    A["glm.nml — wq_setup: wq_lib dan wq_nml_file"] --> B["aed.nml — aed_models dan blok parameter"]
    B --> C["aed_methane — jalan jika 'aed_methane' ada di models"]
    C --> D["aed_define_methane (aed_methane.F90:114)"]
    D --> E["ch4_piston_model — tukar gas permukaan (:613)"]
    D --> F["mox_model — oksidasi di kolom air (:490)"]
    D --> G["ch4_oxic_prod — produksi dari GPP (:498)"]
    D --> H["fsed_ch4 — sumber dari sedimen (:817)"]
    D --> I["ebb_model — gelembung dan sedimen (:628)"]
    B --> O["aed_oxygen — jalan jika 'aed_oxygen' ada di models"]
    O --> P["aed_define_oxygen (aed_oxygen.F90:109)"]
    P --> Q["oxy_piston_model — tukar gas permukaan (:324)"]
    P --> R["aed_oxygen_sat — kelarutan O2 dan koreksi tekanan (:540)"]
    P --> S["fsed_oxy — flux O2 sedimen (:415)"]
    B --> T["aed_methane_bubbles — jalan jika 'aed_methane_bubbles' ada di models"]
    T --> U["aed_define_bubbles (aed_methane_bubbles.F90:189)"]
    U --> V["nradius — grid radius gelembung dan tdelta (:330)"]
    U --> W["CalcHenrySolubility — kelarutan gas (:825)"]
    U --> X["CalcGasDiffusivityInWater — difusivitas gas (:875)"]
    U --> Y["CalcSchmidtNumber — bilangan Schmidt gas (:902)"]
    U --> Z["CalcBuoyantVelocity — kecepatan naik gelembung (:797)"]
    U --> AA["m_btmbflux — sumber dan distribusi awal gelembung (:459)"]
    U --> AB["k_ndm — pertukaran gas gelembung (:603)"]
    U --> AC["m_gasExchange — redistribusi dan flux keluar (:691)"]
```

Kedua file nml memiliki peran berbeda:

| File | Isinya | Kode pembacanya |
|---|---|---|
| `glm.nml` | `&wq_setup`: pakai plugin apa (`wq_lib`) dan file config AED mana (`wq_nml_file`) | `glm_init.c:153-164` |
| `aed.nml` | `&aed_models`: daftar modul yang di-load. Sisanya blok parameter per modul (`&aed_methane`, dst.) | `glm_aed.F90:273-284` atau `aed_api.F90:561-574` |

Modul yang namanya **tidak** ada di `&aed_models` tidak pernah dipanggil, walaupun blok parameternya ditulis lengkap.

## 1. Methane

### 1.1 Daftar rumus

| Kartu | Proses | Kode | Aktif jika | Status |
|---|---|---|---|---|
| [ch4_piston_model](methane/ch4_piston_model.md) | CH4 keluar/masuk lewat permukaan air | `aed_methane.F90:613` | `'aed_methane'` di `&aed_models`, tidak sedang es | ✅ ditulis |
| [mox_model](methane/mox_model.md) | Oksidasi CH4 di kolom air | `aed_methane.F90:490` | `'aed_methane'` di `&aed_models` | ✅ ditulis |
| [ch4_oxic_prod](methane/ch4_oxic_prod.md) | Produksi CH4 dari GPP fitoplankton | `aed_methane.F90:498` | `simoxicCH4` benar (`ch4_oxic_prod > 0`) dan `PHY_gpp` tersedia | ✅ ditulis |
| [fsed_ch4](methane/fsed_ch4.md) | Sumber CH4 dari sedimen | `aed_methane.F90:817` | `use_oxy` benar dan `ebb_model < 2` | ✅ ditulis |
| [ebb_model](methane/ebb_model.md) | Gelembung dan model sedimen | `aed_methane.F90:628` | `ebb_model > 0` (`simCH4ebb` benar) | ✅ ditulis |

Setiap rumus metana memiliki salinan pada `aed_carbon.F90` yang aktif melalui jalur konfigurasi berbeda. Perbedaan tersebut dicatat pada masing-masing kartu.

### 1.2 Kode terkait di luar `aed_methane`

| Modul | Peran | Lokasi | Syarat aktif |
|---|---|---|---|
| `aed_carbon.F90` | salinan tukar gas, oksidasi (satu rumus, O2 1:1), sumber sedimen, ebullition | `:454-466`, `:682-721`, `:774-792` | `simCH4 = .true.` |
| `aed_methane_bubbles.F90` | model gelembung terpisah; membaca `CH4_ch4` dan `CH4_ch4_ebb_dsfv` | `:293`, `:297` | `'aed_methane_bubbles'` di `&aed_models` |
| `aed_organic_matter.F90` | metanogenesis mengubah flux CH4 | `:537-539`, `:968-972` | `dom_miner_ch4_reactant_var` terisi dan `simMethanogenesis > 0` |
| `aed_sedflux.F90` | menyediakan flux sedimen CH4 sebagai input (`Fsed_ch4`, `Fsed_ch4_ebb`) | `:646-651` | parameter flux diisi pada `&aed_sedflux` |
| `aed_geochemistry.F90`, `aed_gcsolver.F90` | CH4 sebagai komponen kimia | `aed_gcsolver.F90:3248`, `:3497` | konfigurasi geokimia memuat CH4 |

## 2. Oxygen

### 2.1 Daftar rumus

| Kartu | Proses | Kode | Aktif jika | Status |
|---|---|---|---|---|
| [oxy_piston_model](oxygen/oxy_piston_model.md) | O2 keluar/masuk lewat permukaan air | `aed_oxygen.F90:324` | `'aed_oxygen'` di `&aed_models`, tidak sedang es | ✅ ditulis |
| [aed_oxygen_sat](oxygen/aed_oxygen_sat.md) | Kelarutan O2 dan koreksi tekanan | `aed_util.F90:540`, `aed_oxygen.F90:444` | dipakai rutin permukaan (`:321`) dan rutin kolom (`:366`) | ✅ ditulis |
| [fsed_oxy](oxygen/fsed_oxy.md) | Serapan O2 oleh sedimen | `aed_oxygen.F90:415` | dispatcher bentik, `'aed_oxygen'` di `&aed_models` | ✅ ditulis |

## 3. Methane bubbles

### 3.1 Daftar rumus

| Kartu | Proses | Kode | Aktif jika | Status |
|---|---|---|---|---|
| [nradius](methane_bubbles/nradius.md) | Grid radius gelembung dan langkah waktu internal | `aed_methane_bubbles.F90:330` | `'aed_methane_bubbles'` di `&aed_models` | ✅ ditulis |
| [CalcHenrySolubility](methane_bubbles/calc_henry_solubility.md) | Kelarutan gas N2, O2, CO2, CH4 | `aed_methane_bubbles.F90:825` | `'aed_methane_bubbles'` di `&aed_models`, hook `calculate_column` | ✅ ditulis |
| [CalcGasDiffusivityInWater](methane_bubbles/calc_gas_diffusivity_in_water.md) | Difusivitas gas N2, O2, CO2, CH4 di air | `aed_methane_bubbles.F90:875` | `'aed_methane_bubbles'` di `&aed_models`, hook `calculate_column` | ✅ ditulis |
| [CalcSchmidtNumber](methane_bubbles/calc_schmidt_number.md) | Bilangan Schmidt gas N2, O2, CO2, CH4 | `aed_methane_bubbles.F90:902` | `'aed_methane_bubbles'` di `&aed_models`, hook `calculate_column` | ✅ ditulis |
| [CalcBuoyantVelocity](methane_bubbles/calc_buoyant_velocity.md) | Kecepatan naik gelembung dan properti air | `aed_methane_bubbles.F90:797` | `'aed_methane_bubbles'` di `&aed_models`, hook `calculate_column` | ✅ ditulis |
| [m_btmbflux](methane_bubbles/m_btmbflux.md) | Sumber dan distribusi awal gelembung | `aed_methane_bubbles.F90:459` | `'aed_methane_bubbles'` di `&aed_models`, hook `calculate_column` | ✅ ditulis |
| [k_ndm](methane_bubbles/k_ndm.md) | Pertukaran gas gelembung saat naik | `aed_methane_bubbles.F90:603` | `'aed_methane_bubbles'` di `&aed_models`, hook `calculate_column` | ✅ ditulis |
| [m_gasExchange](methane_bubbles/m_gasExchange.md) | Redistribusi gelembung dan flux CH4 keluar | `aed_methane_bubbles.F90:691` | `'aed_methane_bubbles'` di `&aed_models`, hook `calculate_column` dan `calculate` | ✅ ditulis |

## Lampiran

### A. Variabel lintas model

| Variabel | Disediakan oleh | Dibaca oleh |
|---|---|---|
| `OXY_oxy` | `aed_oxygen.F90:228` | `aed_methane` (`methane_reactant_variable`), `aed_methane_bubbles.F90:292` |
| `CAR_dic` | `aed_carbon.F90:298-299` | target oksidasi CH4 (`ch4_oxid_target_variable`) |
| `CAR_pCO2`, `CAR_pH` | `aed_carbon.F90:371`, `:300-301` | `aed_methane_bubbles.F90:294-295` |
| `CH4_ch4` | `aed_methane.F90:311-312` | `aed_methane_bubbles.F90:293`, `aed_organic_matter.F90:537-539` |
| `CH4_ch4_ebb_dsfv` | `aed_methane.F90:384-385` | `aed_methane_bubbles.F90:297` |
| `SDF_Fsed_ch4`, `SDF_Fsed_ch4_ebb` | `aed_sedflux.F90:646-651` | `Fsed_ch4_variable` dan `Fsed_ebb_variable` di `aed_methane` |
| `SDF_Fsed_oxy` | `aed_sedflux.F90:606-607` | `Fsed_oxy_variable` di `aed_oxygen` (`aed_oxygen.F90:238`) |
| `PHY_gpp` | `aed_phytoplankton.F90:744` | `aed_methane.F90:365` (produksi oksik) |

### B. Peta balik — file → kartu

| File | Kartu yang menyentuhnya |
|---|---|
| `aed_methane.F90` | `ch4_piston_model`, `mox_model`, `ch4_oxic_prod`, `fsed_ch4`, `ebb_model` |
| `aed_carbon.F90` | `ch4_piston_model` (salinan), `mox_model` (versi tunggal, tanpa sakelar), `fsed_ch4` (salinan), `ebb_model` (salinan) |
| `aed_methane_bubbles.F90` | `nradius`, `calc_henry_solubility`, `calc_gas_diffusivity_in_water`, `calc_schmidt_number`, `calc_buoyant_velocity`, `m_btmbflux`, `k_ndm`, `m_gasExchange` |
| `aed_organic_matter.F90` | belum ada kartu; metanogenesis |
| `aed_sedflux.F90` | belum ada kartu; penyedia flux sedimen CH4 dan O2 (`SDF_Fsed_ch4`, `SDF_Fsed_oxy`) |
| `aed_geochemistry.F90` / `aed_gcsolver.F90` | belum ada kartu; CH4 sebagai komponen kimia |
| `aed_util.F90` | `ch4_piston_model`, `oxy_piston_model` (fungsi `aed_gas_piston_velocity`); `aed_oxygen_sat` |
| `aed_oxygen.F90` | `oxy_piston_model`, `aed_oxygen_sat`, `fsed_oxy` |
| `glm_aed.F90` / `aed_api.F90` | pemanggil dispatcher (lihat bagian "Aktif jika" pada tiap kartu) |
| `aed_common.F90`, `aed_core.F90`, `aed_water.F90` | lihat [arsitektur.md](arsitektur.md); tidak berisi rumus model |
