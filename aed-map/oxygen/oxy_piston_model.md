# `oxy_piston_model` — tukar gas oksigen air ↔ udara

> Sumber: `libaed-water` commit `86b892e30c81b297ed40fb59f41d57badaf07b6f`. Nomor baris mengacu pada commit tersebut dan dapat berubah pada commit lain.

Modul `aed_oxygen` menghitung pertukaran O2 pada batas air–udara pada lapisan permukaan. Hasilnya ditambahkan sebagai flux permukaan lalu diintegrasikan driver. Kecepatan transfer gas dipilih melalui `oxy_piston_model`; nilainya dihitung fungsi bersama `aed_gas_piston_velocity` di `aed_util.F90`.

## Peta

```mermaid
flowchart TD
    A["aed.nml blok aed_oxygen: oxy_initial, oxy_piston_model, altitude, diag_level"] --> B["aed_define_oxygen — aed_oxygen.F90:109"]
    B -- sekali saat simulasi mulai --> C["data%oxy_piston_model — :224; data%altitude — :225; state OXY_oxy — :228-229; data%id_temp — :260; id_salt — :261; id_wind — :263; id_lht — :265; data%id_cell_vel jika oxy_piston_model > 3 — :267"]
    C --> D["aed_calculate_surface_oxygen — aed_oxygen.F90:273 dipanggil tiap langkah flux untuk lapisan permukaan"]
    D --> E["baca temp :300; salt :301; wind :302; depth = max(layer_ht,1) :304; vel :305; oxy :308"]
    E --> F["koxy_trans = aed_gas_piston_velocity(windHt, wind, temp, salt, vel, depth, schmidt_model=2, piston_model=data%oxy_piston_model) — :311-315"]
    F --> G["masuk fungsi aed_gas_piston_velocity — aed_util.F90:374"]
    G --> H["SELECT CASE (schmidt_model_l) dengan nilai 2 tetap — aed_util.F90:442-444"]
    H --> I["SELECT CASE (piston_model_l) = oxy_piston_model — aed_util.F90:464-520"]
    I --> J["k_wind = k_wind / 3.6e5 — aed_util.F90:525; return k_flow + k_wind — :533"]
    J --> K["koxy_trans — aed_oxygen.F90:311"]
    K --> L["f_pres = 1; jika altitude > 1 pakai aed_oxygen_fp(altitude, air_temp=10) — :319-320, fungsi :444-469"]
    L --> M["Coxy_air = f_pres x aed_oxygen_sat(salt, temp) — :321, fungsi aed_util.F90:540"]
    M --> N["oxy_atm_flux = koxy_trans x (Coxy_air - oxy) — :324"]
    N --> O["_FLUX_VAR_T_(id_oxy) = oxy_atm_flux — :327"]
    O --> P["diag OXY_oxy_atm = oxy_atm_flux x 86400 — :330; diag OXY_sat = Coxy_air — :331"]
    O --> Q["driver: flux_atm(:)/dz(wlev) ditambahkan ke lapisan permukaan — glm_aed.F90:1489"]
```

## Istilah yang digunakan

| Istilah | Arti | Di kode |
|---|---|---|
| piston velocity (`k`) | kecepatan O2 menyeberang permukaan air | `koxy_trans`, satuan m/s |
| `oxy_piston_model` | sakelar pemilih rumus `k` | `aed_oxygen.F90:224` |
| Schmidt number (`Sc`) | angka masukan rumus `k`, dihitung dari suhu dan garam | `schmidt`, model tetap 2 |
| `Coxy_air` | konsentrasi O2 di permukaan saat setimbang dengan udara | `:321` |
| `oxy_atm_flux` | flux O2 permukaan; positif berarti masuk ke air | `:324` |
| `altitude` | ketinggian lokasi; mengoreksi tekanan udara di permukaan | `:225`, `:320` |

## Aktif jika

1. `aed.nml` → `&aed_models` memuat `'aed_oxygen'`.
2. Dispatcher memanggil rutin permukaan saat tidak ada es (`glm_aed.F90:1485`; jalur API `glm_api_aed.F90:730` → `aed_api.F90:2060`).
3. Data angin tersedia. `wind_speed` disediakan GLM (`aed_oxygen.F90:263`).

Tidak ada sakelar on/off. Selama modul dimuat, state `OXY_oxy` selalu didaftarkan (`:228-229`) dan rutin permukaan tidak memiliki early return.

## Contoh konfigurasi

```text
&aed_models
    models = 'aed_oxygen',
/

&aed_oxygen
    oxy_initial = 300.0
    oxy_piston_model = 1
    altitude = 0.0
    diag_level = 10
/
```

Syarat variabel yang dirujuk:

- `temperature`, `salinity`, `wind_speed`, `layer_ht` disediakan GLM.
- `cell_vel` dicari hanya bila `oxy_piston_model > 3` (`aed_oxygen.F90:266-267`); tanpa itu `vel` bernilai `0.0001` (`:285`).
- Modul lain dapat membaca `OXY_oxy`, misalnya `methane_reactant_variable = 'OXY_oxy'` pada `aed_methane`.

## Rumus

```text
oxy_atm_flux = koxy_trans * (Coxy_air - oxy)
Coxy_air     = f_pres * aed_oxygen_sat(salt, temp)
f_pres       = 1                             bila altitude <= 1
             = aed_oxygen_fp(altitude, 10)   bila altitude > 1
```

| Simbol | Arti | Satuan di kode |
|---|---|---|
| `koxy_trans` | kecepatan transfer gas dari `aed_gas_piston_velocity` | `m/s` |
| `Coxy_air` | O2 setimbang di permukaan | `mmol O2/m3` |
| `oxy` | O2 lapisan permukaan (`OXY_oxy`) | `mmol O2/m3` |
| `oxy_atm_flux` | flux permukaan; positif = masuk air | `mmol O2/m2/s` |
| `f_pres` | koreksi tekanan karena ketinggian | tanpa satuan |

Penulisan flux: `_FLUX_VAR_T_(data%id_oxy) = oxy_atm_flux` (`:327`). Tanda positif menambah O2 air; kebalikan konvensi `ch4_piston_model` yang menulis `-FCH4` (`aed_methane.F90:617`).

Diagnostik: `OXY_oxy_atm` (`mmol O2/m2/d`, `:330`), `OXY_sat` (`:331`), `OXY_oxy_atmv` (`mmol O2/m3/d`, `:334-335`, hanya bila `diag_level > 9`).

Parameter (`aed_oxygen.F90`):

| Parameter | Default | Dipakai |
|---|---:|---|
| `oxy_piston_model` | 1 (`:179`) | pemilih rumus `k` (`:311-315`) |
| `altitude` | 0.0 (`:187`) | mengaktifkan koreksi tekanan (`:320`) |
| `oxy_initial` | 300.0 (`:126`) | nilai awal state `oxy` (`:228-229`) |
| `oxy_min`, `oxy_max` | 0.0, `nan_` (`:133`, `:140`) | batas nilai state saat didaftarkan (`:228-229`) |

## Pemakai lain fungsi yang sama

`aed_gas_piston_velocity` dipanggil beberapa modul dengan pilihan Schmidt/piston masing-masing:

| Modul | Lokasi panggilan | Schmidt | Piston |
|---|---|---|---|
| `aed_oxygen` | `aed_oxygen.F90:311-315` | tetap 2 | `oxy_piston_model` |
| `aed_methane` | `aed_methane.F90:586-588` | `ch4_schmidt_model` | `ch4_piston_model`, ditambah `LA` |
| `aed_carbon` (CO2) | `aed_carbon.F90:661-662` | tetap 5 | `co2_piston_model` |
| `aed_carbon` (CH4) | `aed_carbon.F90:691-692` | tetap 5 | `ch4_piston_model` |
| `aed_nitrogen` (N2O) | `aed_nitrogen.F90:620-621` | tetap 2 | `n2o_piston_model` |
| `aed_pesticides` | `aed_pesticides.F90:585-586` | tetap 2 | `pst_piston_model` |

## Opsi yang tersedia

`oxy_piston_model` memakai `SELECT CASE (piston_model_l)` di `aed_util.F90:464-520`:

| Nilai | Rumus | Catatan |
|---:|---|---|
| 1 | Wanninkhof 1992 | default (`aed_oxygen.F90:179`) |
| 2 | Wanninkhof 2014 | |
| 3 | Ho 2011 | |
| 4 | Ho 2016 | memerlukan `vel` dan `depth` |
| 5 | Raymond & Cole 2001 | |
| 6 | Borge 2004 | memerlukan `vel` dan `depth` |
| 7 | Rosentreter 2016 (CO2) | memerlukan `vel` dan `depth` |
| 8 | Rosentreter 2016 (CH4) | memerlukan `vel` dan `depth` |
| 9 | Liss & Merlivat 1986 | |
| 10 | surface renewal | memerlukan `epsilon` dan `kin_vsc`; tidak dikirim oleh rutin oxygen |

Rumus Schmidt untuk oxygen ditetapkan model 2 (`aed_util.F90:442-444`); tidak ada parameter `oxy_schmidt_model`.

## Menambahkan opsi

Contoh: menambahkan `oxy_piston_model = 11`.

1. Tambahkan `CASE (11)` pada `SELECT CASE (piston_model_l)` di `aed_util.F90:464-520`; `k_wind` masih cm/jam dan dikonversi ke m/s di `:525`.
2. `oxy_piston_model` sudah terdaftar di namelist (`aed_oxygen.F90:203-207`), jadi tidak perlu parameter baru untuk pilihan mode.
3. Bila rumus memerlukan masukan baru, ubah signature `aed_gas_piston_velocity` (`aed_util.F90:374-375`) dan semua pemanggilnya (daftar pada bagian "Pemakai lain fungsi yang sama").
4. Tetapkan `oxy_piston_model = 11` di `&aed_oxygen`, jalankan simulasi, dan periksa flux diagnostik `OXY_oxy_atm`.
5. Perbarui tabel "Opsi yang tersedia" pada kartu ini dan kartu `ch4_piston_model`.

Karena fungsi yang sama dipakai beberapa modul, penambahan `CASE` di `aed_util.F90` otomatis tersedia bagi semua modul tersebut.

## Catatan implementasi

- **Schmidt ditetapkan 2.** Panggilan `:311-315` mengirim `schmidt_model=2`; tidak ada konfigurasi Schmidt pada `&aed_oxygen`.
- **Model 10 tidak lengkap.** `piston_model = 10` memakai `epsilon` dan `kin_vsc` (`aed_util.F90:518`), tetapi rutin oxygen hanya mengirim `vel`, `depth`, `schmidt_model`, dan `piston_model` (`aed_oxygen.F90:311-315`). Argumen itu bersifat opsional (`aed_util.F90:383`); hanya `aed_methane` yang menghitung dan mengirimkannya (`aed_methane.F90:565-578`, `:586-588`).
- **`LA` tidak dikirim.** Jalur luas danau di `aed_util.F90:417-427` tidak aktif untuk oxygen karena argumen `LA` tidak diteruskan.
- **`depth` adalah tebal lapisan.** Di `aed_oxygen.F90:304`, variabel `depth` diisi dari `id_lht` (`layer_ht`), bukan kedalaman absolut.
- **Koreksi tekanan memakai suhu tetap.** `aed_oxygen_fp` dipanggil dengan `air_temp=10` (`:320`), sedangkan `aed_oxygen_sat` memakai suhu lokal (`:321`).
- **`OXY_sat` ditulis dua kali.** Rutin permukaan menulis `Coxy_air` ke `id_oxy_sat` (`:331`), lalu rutin kolom menulis `(oxy/coxy_sat)*100` (`:369`). Karena rutin kolom dipanggil setelah permukaan (`glm_aed.F90:1486`, `:1495`), nilai akhir yang tersimpan adalah persen.

## Lokasi kode

| Bagian | Lokasi |
|---|---|
| Namelist `&aed_oxygen` | `aed_oxygen.F90:203-207` |
| Default `oxy_piston_model`, `altitude` | `:179`, `:187` |
| Registrasi state `OXY_oxy` | `:228-229` |
| Registrasi diagnostik | `:241-257` |
| Pencarian variabel lingkungan | `:259-267` |
| Rutin permukaan | `:273-336` |
| Panggilan `aed_gas_piston_velocity` | `:311-315` |
| Fungsi piston velocity | `aed_util.F90:374-535` |
| Fungsi kelarutan O2 | `aed_util.F90:540-567` |
| Fungsi koreksi tekanan | `aed_oxygen.F90:444-469` |
| Rutin kolom (diagnostik saturasi) | `aed_oxygen.F90:341-370` |
| Dispatcher | `glm_aed.F90:1485-1490`, `aed_api.F90:2060-2065` |
