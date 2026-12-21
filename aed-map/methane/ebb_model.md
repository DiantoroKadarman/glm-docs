# `ebb_model` — ebullition dan model sedimen metana

> Sumber: `libaed-water` commit `86b892e30c81b297ed40fb59f41d57badaf07b6f`. Nomor baris mengacu pada commit tersebut dan dapat berubah pada commit lain.

Modul `aed_methane` menyediakan dua versi ebullition (gelembung CH4) melalui parameter `ebb_model`. Model 1 mengambil sumber dari parameter atau variabel eksternal lalu melarutkannya ke air di rutin yang sama. Model 2 menghitung neraca sedimen (POC, produksi CH4, difusi, gelembung) dan menyerahkan flux gelembung ke model `aed_methane_bubbles` melalui diagnostik.

## Peta

```mermaid
flowchart TD
    A["aed.nml blok aed_methane: ebb_model, Fsed_ch4_ebb, Fsed_ebb_variable, poc_settling_variable, phy_settling_variable, poc_swi_rate, phy_swi_rate, k_ebb, Phi, sed_z, gamma_max, Kpocox_sed, oxy_sed_p, theta_CH4prod, ch4_s_diff_coef, z_dbl, Kch4ox_diff"] --> B["aed_define_methane — aed_methane.F90:114"]
    B -- sekali saat simulasi mulai --> C["simCH4ebb = ebb_model > 0 — :243-247; data%ebb_model — :270; state CH4_ch4_bub :315 atau CH4_ch4_sed, CH4_poc_sed, CH4_ch4_bub_s :319-324; data%use_sed_model_ebb — :338; data%use_poc_swi, data%use_phy_swi — :344-355"]
    C --> D["aed_calculate_benthic_methane — aed_methane.F90:628 tiap langkah flux, lapisan dasar"]
    D --> E{"simCH4ebb dan ebb_model == 2 ? — :697-698"}
    E -- ya --> F["blok sedimen :698-809 memperbarui state sheet: POC :719-730; CH4 sedimen :754, :773, :806-807"]
    E -- tidak --> G["tanpa update state sedimen"]
    F --> H{"use_oxy ? — :813"}
    G --> H
    H -- tidak --> I["ch4_flux = 0 dan ebb_flux = 0"]
    H -- ya --> J{"ebb_model ? — :816-826"}
    J -- 0 --> K["ch4_flux = fsed_ch4 :817; tanpa ebullition"]
    J -- 1 --> L["ch4_flux = fsed_ch4 :817; ebb_flux = Fsed_ch4_ebb x theta_sed_ch4^(temp-20) :823"]
    J -- 2 --> M["ch4_flux = ch4_diff :819; ebb_flux = ch4_ebb :825"]
    K --> N["_DIAG_VAR_(id_sed_ch4_ebb_3d) = ebb_flux :837 nama CH4_ch4_ebb_dsfv"]
    L --> N
    M --> N
    N --> O{"simCH4ebb dan ebb_model == 1 ? — :841-842"}
    O -- ya --> P["_FLUX_VAR_(id_ch4_bub) += ebb_flux :844; fraksi larut disf :846-847; _FLUX_VAR_(id_ch4) += ebb_flux x disf :848; diag :852-857"]
    O -- tidak --> Q["tidak ada redistribusi gelembung di rutin ini"]
    P --> R["_FLUX_VAR_(id_ch4) += ch4_flux :865; diag CH4_ch4_dsf :868"]
    Q --> R
    I --> R
    R --> S["driver integrasi: cc = cc + dt_eff*flux_pel — glm_aed.F90:1060"]
```

## Istilah yang digunakan

| Istilah | Arti | Kode |
|---|---|---|
| ebullition | CH4 yang keluar dari dasar sebagai gelembung | `ebb_flux`, `ch4_ebb` |
| fraksi larut | bagian gelembung yang larut ke air; sisanya dianggap lepas ke atmosfer | `ch4_bub_disf` |
| POC | bahan organik partikulat di sedimen; bahan baku produksi CH4 | `pocs` |
| air pori | air di antara butir sedimen tempat CH4 terlarut dihitung | `ch4_pw` |
| ambang kritis | konsentrasi CH4 air pori yang memicu gelembung | `ch4_cr` |
| difusi | CH4 terlarut yang pindah dari sedimen ke air | `ch4_diff` |

## Aktif jika

1. `aed.nml` → `&aed_models` memuat `'aed_methane'`.
2. `ebb_model > 0` (`1` atau `2`), yang membuat `simCH4ebb` benar (`:243-247`). Nilai `0` mematikan seluruh bagian ini.
3. Rutin bentik dipanggil untuk lapisan dasar (`glm_aed.F90:1453`; jalur zona `:1396`; `aed_api.F90:2049-2051`).
4. `use_oxy` benar untuk flux keluar (`:813`). Tanpa oksigen, `ch4_flux` dan `ebb_flux` tetap nol, walaupun blok state sedimen `ebb_model = 2` (`:698-809`) tetap berjalan.
5. Model 2 memerlukan `aed_methane_bubbles` untuk menyalurkan flux gelembung ke kolom air (lewat diagnostik `CH4_ch4_ebb_dsfv`, lihat "Catatan implementasi").

## Contoh konfigurasi

`ebb_model = 1` dengan sumber gelembung dari parameter `Fsed_ch4_ebb`:

```text
&aed_models
    models = 'aed_oxygen',
             'aed_carbon',
             'aed_methane',
/

&aed_methane
    ch4_initial = 4.5
    methane_reactant_variable = 'OXY_oxy'
    ch4_oxid_target_variable = 'CAR_dic'
    ebb_model = 1
    Fsed_ch4_ebb = 2.0
    !Fsed_ebb_variable = 'SDF_Fsed_ch4_ebb'
    Fsed_ch4 = 0.5
    Ksed_ch4 = 30.0
    theta_sed_ch4 = 1.0
    diag_level = 10
/
```

`ebb_model = 2` dengan model sedimen dan modul gelembung:

```text
&aed_models
    models = 'aed_oxygen',
             'aed_carbon',
             'aed_methane',
             'aed_methane_bubbles',
/

&aed_methane
    ch4_initial = 4.5
    methane_reactant_variable = 'OXY_oxy'
    ch4_oxid_target_variable = 'CAR_dic'
    ebb_model = 2
    ch4_s_initial = 100.0
    poc_s_initial = 600000.0
    poc_s_unr = 500000.0
    diag_level = 10
/

&aed_methane_bubbles
    nradius = 1
    minR = 1.0
    maxR = 5.0
    diag_level = 10
/
```

Syarat variabel yang dirujuk:

- `OXY_oxy` berasal dari `aed_oxygen` dan diisikan ke `methane_reactant_variable`; tanpa ini `use_oxy` salah dan `ch4_flux` serta `ebb_flux` tetap nol (`:813-826`).
- `CAR_dic` berasal dari `aed_carbon`; DIC aktif secara default (`dic_initial = 1000.0`).
- `Fsed_ebb_variable = 'SDF_Fsed_ch4_ebb'` memerlukan `'aed_sedflux'` di `&aed_models`; nilainya dibagi `86400` saat dibaca (`:691`).
- Model 2 memerlukan `aed_methane_bubbles` untuk membaca `CH4_ch4_ebb_dsfv` (`aed_methane.F90:837`, `aed_methane_bubbles.F90:297`). Modul itu juga mencari `OXY_oxy`, `CH4_ch4`, `CAR_pCO2`, dan `CAR_pH` (`aed_methane_bubbles.F90:292-295`).

## Rumus

### `ebb_model = 1` — gelembung sederhana

```text
ebb_flux = Fsed_ch4_ebb * theta_sed_ch4^(temp-20)
disf = ch4_bub_disf1            bila depth <= ch4_bub_disdp
       ch4_bub_disf2            bila depth >  ch4_bub_disdp

flux CH4_ch4_bub += ebb_flux
flux CH4_ch4     += ebb_flux * disf
sisa (1 - disf)  -> diagnostik CH4_ch4_ebb_atm
```

Sumber `Fsed_ch4_ebb`: variabel sheet `Fsed_ebb_variable` dibagi `86400` (`:690-691`) atau parameter `data%Fsed_ch4_ebb` (`:693`).

### `ebb_model = 2` — model sedimen

Blok `:698-809`:

```text
poc_resp   = Rpoc_resp * pocs * theta_poc_resp^(temp-20)              :724
poc_burial = pocs / tau_poc_burial                                    :729
ch4_pw     = ch4_s / (Phi * sed_z)                                    :736
Hch4       = 1.4e-5 * exp(1600*(1/Tabs - 1/298)) * 8.3144621 * Tabs   :741
air_pres   = air_pres_state * 100                                     :739
ptotal     = air_pres + dens*9.81*(depth_c - depth + layer_ht/2)      :743
pN2        = 0.79 * air_pres                                          :744
ch4_cr     = Hch4 * (ptotal - pN2)/(8.3144621 * Tabs)                 :745
oxy_sed    = oxy_sed_p * O2                                           :750
gamma      = min(Kpocox_sed/(Kpocox_sed + oxy_sed), gamma_max)       :751
ch4_prod   = min(gamma * theta_CH4prod^(temp-20), 0.9) * poc_resp     :752
ch4_ebb    = max(0, k_ebb * (ch4_pw - 1000*ch4_cr) * sed_z)           :771
ch4_eff        = min(ch4_pw, 1000*ch4_cr)                             :791
ch4_diff_gross = max(0, (ch4_s_diff_coef/z_dbl) * (ch4_eff - ch4))    :792
f_ox       = oxy_sed/(oxy_sed + Kch4ox_diff)                          :793
ch4_ox_sed = ch4_diff_gross * f_ox                                    :794
ch4_diff   = ch4_diff_gross - ch4_ox_sed                              :804
```

Perubahan state sheet (`_FLUX_VAR_B_`): `pocs` dikurangi `poc_swi`, `phy_swi`, `poc_resp`, `poc_burial` (`:719-730`); `ch4_s` ditambah `ch4_prod` (`:754`), dikurangi `ch4_ebb` (`:773`), `ch4_diff` (`:806`), dan `ch4_ox_sed` (`:807`).

Keluaran ke air:

```text
ch4_flux = ch4_diff      :819
ebb_flux = ch4_ebb       :825
```

Parameter utama (`aed_methane.F90`):

| Parameter | Default | Dipakai |
|---|---:|---|
| `ebb_model` | 0 (`:146`) | pemilih (`:698`, `:822-825`) |
| `Fsed_ch4_ebb` | 0.0 (`:152`) | sumber model 1 (`:823`) |
| `Fsed_ebb_variable` | `''` (`:153`) | variabel sheet pengganti sumber model 1 (`:338-340`, `:691`) |
| `k_ebb` | `log(2)/1800` (`:191`) | laju pelepasan gelembung model 2 (`:771`) |
| `Phi`, `sed_z` | 0.7, 0.5 (`:177-178`) | konversi `ch4_s` ke `ch4_pw` (`:736`) |
| `ch4_s_diff_coef`, `z_dbl` | 1e-6, 0.1 (`:175-176`) | difusi (`:792`) |
| `Kch4ox_diff` | 30 (`:183`) | fraksi oksidasi difusi (`:793`) |
| `Rpoc_resp` | 0.00011 (`:167`) | respirasi POC; dibagi `86400` (`:282`) |
| `theta_poc_resp` | 1.07 (`:172`) | faktor suhu respirasi (`:724`) |
| `tau_poc_burial` | 1000 (`:168`) | waktu penguburan; dikali `86400` (`:283`) |
| `gamma_max`, `Kpocox_sed`, `oxy_sed_p`, `theta_CH4prod` | 0.7, 30, 0.03, 1.065 (`:171-174`) | produksi CH4 (`:750-752`) |
| `poc_swi_rate`, `phy_swi_rate` | 0.0, 0.0 (`:186-187`) | input POC; dibagi `86400` (`:306-307`) |
| `poc_settling_variable`, `phy_settling_variable` | `''`, `''` (`:188-189`) | input POC dari modul lain (`:344-355`) |
| `ch4_bub_disf1`, `ch4_bub_disf2`, `ch4_bub_disdp` | 0.07, 0.33, 20.0 (`:157-159`) | fraksi larut model 1 (`:846-847`) |
| `ch4_s_initial`, `poc_s_initial`, `poc_s_unr`, `ch4_bub_s_initial` | 100, 600000, 500000, 0 (`:160-163`) | nilai awal state (`:320-324`) |

## Salinan kedua: `aed_carbon`

`aed_carbon` juga memiliki `ebb_model` dan `simCH4ebb` (`aed_carbon.F90:245`). Perbedaan utama:

| Aspek | `aed_methane` | `aed_carbon` |
|---|---|---|
| Blok sedimen model 2 (POC, difusi) | `aed_methane.F90:698-809` | tidak ada |
| Ebullition dengan sumber `Fsed_ch4_ebb` | `:823`, `:825` | `:786`, `:792` |
| Penyaluran gelembung ke air | model 1 di `:841-861`; model 2 lewat diagnostik | `:820-840` |
| Syarat awal | tidak ada | `IF (.NOT. simDIC) RETURN` (`:755`) |

## Opsi yang tersedia

| Nilai | Arti | State tambahan | Sumber `ebb_flux` |
|---:|---|---|---|
| 0 | mati | — | — |
| 1 | gelembung dilarutkan di rutin ini | `CH4_ch4_bub` per lapisan (`:315`) | `Fsed_ch4_ebb * theta^(T-20)` (`:823`) |
| 2 | model sedimen POC dan CH4 | `CH4_ch4_sed`, `CH4_poc_sed`, `CH4_ch4_bub_s` sheet (`:319-324`) | `ch4_ebb` (`:771`, `:825`) |

## Menambahkan opsi

Contoh: menambahkan `ebb_model = 3`.

1. Tambahkan state dan diagnostik baru pada blok `IF (data%simCH4ebb)` di `aed_define_methane` (`:313-325`, `:399-420`).
2. Tambahkan parameter baru bila diperlukan: deklarasi (`:130-191`), `NAMELIST /aed_methane/` (`:202-223`), salin ke `data%` (`:256-308`).
3. Tambahkan cabang `IF (data%ebb_model == 3)` di blok bentik: perhitungan state sedimen (`:697-810`) dan penentuan `ch4_flux`/`ebb_flux` (`:816-826`).
4. Tambahkan redistribusi ke `_FLUX_VAR_` atau ke diagnostik yang dibaca modul lain (`:837-861`).
5. Tetapkan `ebb_model = 3` di `&aed_methane`, jalankan simulasi, dan periksa `CH4_ch4_ebb_dsfv` serta `CH4_ch4_dsf`.
6. Perbarui tabel "Opsi yang tersedia" pada kartu ini.

## Catatan implementasi

- **Model 2 bergantung pada `aed_methane_bubbles`.** Untuk `ebb_model = 2`, rutin ini tidak menambahkan `ebb_flux` ke flux CH4 air; nilainya ditulis ke diagnostik `CH4_ch4_ebb_dsfv` (`:837`) yang dicari `aed_methane_bubbles.F90:297`. Redistribusi gelembung di rutin ini hanya untuk `ebb_model == 1` (`:841-861`).
- **`ch4_bub_s` tidak diperbarui.** State `CH4_ch4_bub_s` dibaca pada `:734`, tetapi kode pembentukan dan pelepasan gelembung yang mengubahnya dikomentari (`:776-787`).
- **Tanpa oksigen.** Blok state sedimen (`:698-809`) berjalan tanpa gerbang `use_oxy`; `oxy` di dalamnya dibaca dari `id_oxy` (`:749`). Penentuan `ch4_flux` dan `ebb_flux` (`:816-826`) berada di dalam `IF (data%use_oxy)` (`:813`), sehingga tanpa oksigen keduanya nol.
- **Nilai parameter `Fsed_ch4_ebb`.** Nilai parameter disimpan tanpa pembagi `86400` (`:272`), sedangkan nilai dari variabel eksternal dibagi `86400` saat dibaca (`:691`). Keduanya dipakai pada rumus yang sama (`:823`).
- **Rumus oksidasi sedimen tidak aktif.** `ch4_ox_sed` versi lama dikomentari (`:756-759`); diagnostik `CH4_ch4s_oxid` didefinisikan (`:410`) tanpa pernah ditulis.
- **Batas oksidasi fisik (`z_ox`, `tau_oxic`).** Parameter disimpan (`:302-303`), tetapi blok yang memakainya dikomentari (`:798-802`).
- **Parameter level danau (`ch4_bub_aLL`, `ch4_bub_cLL`, `ch4_bub_kLL`).** Disimpan (`:273-275`), penerapannya dikomentari (`:829-832`).

## Lokasi kode

| Bagian | Lokasi |
|---|---|
| Namelist `&aed_methane` | `aed_methane.F90:202-223` |
| Penentuan `simCH4ebb` | `:243-247` |
| State `ebb_model = 1` dan `2` | `:313-325` |
| Pencarian variabel eksternal | `:338-340`, `:344-355` |
| Diagnostik | `:384-420` |
| Rutin bentik | `:628-872` |
| Blok sedimen model 2 | `:698-809` |
| Pemilihan `ch4_flux` dan `ebb_flux` | `:813-826` |
| Diagnostik `CH4_ch4_ebb_dsfv` | `:837` |
| Redistribusi model 1 | `:841-861` |
| Penulisan flux dan diagnostik | `:865`, `:868` |
| Pembaca diagnostik gelembung | `aed_methane_bubbles.F90:293`, `:297` |
| Dispatcher | `glm_aed.F90:1453`, `:1396`; `aed_api.F90:2049-2051` |
