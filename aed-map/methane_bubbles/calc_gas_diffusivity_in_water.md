# `CalcGasDiffusivityInWater` — difusivitas gas dalam air untuk gelembung

> Sumber: `libaed-water` commit `86b892e30c81b297ed40fb59f41d57badaf07b6f`. Nomor baris mengacu pada commit tersebut dan dapat berubah pada commit lain.

Modul `aed_methane_bubbles` menghitung difusivitas empat gas (`N2`, `O2`, `CO2`, `CH4`) di air melalui fungsi `CalcGasDiffusivityInWater` (`aed_methane_bubbles.F90:875-891`). Nilai ini dipakai untuk menghitung perpindahan gas di sekitar gelembung yang naik. Bagian ini tidak memiliki pemilih mode; gas dipilih oleh kode integer di dalam fungsi.

## Peta

```mermaid
flowchart TD
    A["aed.nml blok aed_methane_bubbles: nradius, minR, maxR, diag_level"] --> B["aed_define_bubbles — aed_methane_bubbles.F90:189"]
    B -- sekali saat simulasi mulai --> C["gasname :248; id_bDiff didaftarkan selalu :260; id_temp dari temperature :304; NGAS = 4 :151"]
    C --> D["aed_calculate_column_bubbles — aed_methane_bubbles.F90:399 dipanggil lewat hook calculate_column :97"]
    D --> E["baca temp = MAX(temperature + 273.15, T0) :521"]
    E --> F["loop g = 1..NGAS :526; CalcGasDiffusivityInWater(g, temp) :528 -> fungsi :875-891"]
    F --> G{"gas ? — :881-889"}
    G -- 1 N2 --> H["2.57e-9 * (T/273) :882"]
    G -- 2 O2 --> I["2.4e-9 * (T/298) :884"]
    G -- 3 CO2 --> J["1.81e-6 * exp(-2032.6/T) :886"]
    G -- 4 CH4 --> K["1.5e-9 * (T/298) :888"]
    H --> L["_DIAG_VAR_(id_bDiff(g)) = hasil :528; nama BUB_bDiff_<gas> :260"]
    I --> L
    J --> L
    K --> L
    L --> M["dipakai :596: peclet(g) = rr * wb / bDiff(g)"]
    M --> N["dipakai :603: k_ndm(g) = -4*Pi*rr*bDiff(g)*nusselt(g)"]
    N --> O["masuk ndm(g) :623; Vbg(g) diperbarui :625"]
```

## Istilah yang digunakan

| Istilah | Arti | Di kode |
|---|---|---|
| difusivitas | kecepatan sebaran molekul gas di air per luas | `bDiff`, `CalcGasDiffusivityInWater` |
| `gas` | kode gas: 1 = N2, 2 = O2, 3 = CO2, 4 = CH4 | `Wn2`, `Wo2`, `Wco2`, `Wch4` (`:150`) |
| `temp` | suhu air dalam Kelvin; nilai minimum `T0` | `_STATE_VAR_(data%id_temp) + 273.15` (`:521`) |
| `peclet` | angka tak berdimensi aliran gas di sekitar gelembung; memakai `bDiff` sebagai pembagi | `:596` |
| `nusselt` | angka tak berdimensi perpindahan gas di permukaan gelembung | `:598-602` |
| `k_ndm` | koefisien perpindahan massa gas dari gelembung | `:603` |
| `bDiff` | diagnosa difusivitas gas per lapisan | `id_bDiff` (`:260`, `:528`) |

## Aktif jika

1. `aed.nml` → `&aed_models` memuat `'aed_methane_bubbles'`.
2. Hook `calculate_column` (`aed_methane_bubbles.F90:97`) memanggil `aed_calculate_column_bubbles` (`:399`) tiap langkah kolom (`glm_aed.F90:1310`; jalur zona `:1369`; dispatcher `aed_common.F90:455-469`).
3. Fungsi dipanggil untuk setiap lapisan dan setiap gas di `:526-528`, tanpa gerbang `diag_level`.
4. `temperature` tersedia dari GLM (`:304`).

## Contoh konfigurasi

```text
&aed_models
    models = 'aed_oxygen',
             'aed_carbon',
             'aed_methane',
             'aed_methane_bubbles',
/

&aed_methane_bubbles
    nradius = 1
    minR = 1.0
    maxR = 5.0
    diag_level = 10
/
```

Syarat variabel yang dirujuk:

- `temperature` disediakan GLM (`aed_methane_bubbles.F90:304`), dibaca sebagai suhu Kelvin di `:521`.
- `OXY_oxy`, `CH4_ch4`, `CAR_pCO2`, `CAR_pH`, dan `CH4_ch4_ebb_dsfv` dicari di `:292-297`; disediakan `aed_oxygen`, `aed_carbon`, dan `aed_methane`.
- `col_depth`, `depth`, `pressure`, `density`, `layer_ht`, `layer_area`, `air_pres`, `delzBlueIce`, `delzWhiteIce` disediakan GLM (`:302-311`).

## Rumus

```text
T = MAX(temperature + 273.15, 273.15)      ! Kelvin

Gas 1 (N2)  : D = 2.57e-9 * (T / 273.0)
Gas 2 (O2)  : D = 2.4e-9 * (T / 298.0)
Gas 3 (CO2) : D = 1.81e-6 * exp(-2032.6 / T)
Gas 4 (CH4) : D = 1.5e-9 * (T / 298.0)
```

| Simbol | Arti | Satuan di kode |
|---|---|---|
| `D` | hasil `CalcGasDiffusivityInWater` | `m2/s` (`:879`, `:260`) |
| `T` | suhu air, minimal `T0 = 273.15` | Kelvin (`:521`) |
| `gas` | kode gas integer 1..4 | tanpa satuan (`:150`) |

Tidak ada fallback untuk kode gas lain: fungsi hanya memiliki empat cabang `if (gas==...)` (`:881-889`).

## Pemakai dalam modul yang sama

| Tempat | Baris | Fungsi |
|---|---|---|
| Pengisian diagnosa `bDiff` per lapisan dan gas | `aed_methane_bubbles.F90:528` | `_DIAG_VAR_(id_bDiff(g)) = CalcGasDiffusivityInWater(g, temp)` |
| Perhitungan `peclet` di loop gelembung | `:596` | `peclet(g) = rr * wb / _DIAG_VAR_(id_bDiff(g))` |
| Perhitungan koefisien perpindahan massa | `:603` | `k_ndm(g) = -4*Pi*rr * _DIAG_VAR_(id_bDiff(g)) * nusselt(g)` |
| Pemakaian dalam fungsi `CalcPecletNumber` | `:944-945` | `diffusivity = CalcGasDiffusivityInWater(gas,temp)`; `radius*wb/(diffusivity+inft)` |
| Pemakaian tidak langsung di `CalcReynoldNumber` | `:958-960` | `Pe = CalcPecletNumber(...)`; `Re = Pe/Schmidt` |
| Pemakaian dalam `CalcNusseltNumber` | `:974-977` | `ReN = CalcReynoldNumber(...)`; `PeN = CalcPecletNumber(...)` |

`CalcNusseltNumber` (`:965-983`) tidak dipanggil oleh rutin aktif; rutin aktif menghitung `peclet`, `reynold`, dan `nusselt` langsung di `:596-602`. Tidak ada salinan rumus ini di modul `aed_water` lain.

## Opsi yang tersedia

Tidak ada parameter pemilih mode. Empat cabang gas:

| Gas | Kode | Rumus `D` | Sumber |
|---|---:|---|---|
| N2 | 1 | `2.57e-9 * (T/273)` | `aed_methane_bubbles.F90:882` |
| O2 | 2 | `2.4e-9 * (T/298)` | `:884` |
| CO2 | 3 | `1.81e-6 * exp(-2032.6/T)` | `:886` |
| CH4 | 4 | `1.5e-9 * (T/298)` | `:888` |

Parameter yang memengaruhi hasil:

| Parameter | Default | Dipakai |
|---|---:|---|
| `diag_level` | 10 (`:101`) | `id_bDiff` tetap didaftarkan di `:260`; diagnosa lain digerbangi `:266-288` |
| `nradius`, `minR`, `maxR` | 1, 1.0, 5.0 (`:209-211`) | tidak memengaruhi rumus difusivitas, hanya jumlah kelas radius pemanggil |

## Menambahkan opsi

Untuk mengganti rumus salah satu gas, ubah cabang `if (gas==...)` di `CalcGasDiffusivityInWater` (`:881-889`), lalu perbarui tabel di kartu ini. Untuk menambah gas baru:

1. Tambahkan kode dan nama di konstanta gas (`:150`) dan `gasname` (`:248`), serta ubah `NGAS` (`:151`).
2. Tambahkan cabang di `CalcGasDiffusivityInWater` (`:881-889`), `CalcHenrySolubility` (`:836-857`), `CalcSchmidtNumber` (`:913-921`), dan `SELECT CASE` untuk `gas_state_var` (`:606-622`).
3. Periksa array berukuran `NGAS` di `aed_bubbles_data_t` (`:82-83`) dan pendaftaran diagnosa (`:258-264`).
4. Tetapkan simulasi, jalankan, dan periksa diagnosa `BUB_bDiff_<gas>`.
5. Perbarui tabel "Opsi yang tersedia" pada kartu ini dan kartu gas terkait.

## Catatan implementasi

- **Tanpa gerbang `diag_level`.** `id_bDiff` didaftarkan tanpa syarat `diag_level` (`:258-264`) dan ditulis di `:528` setiap langkah; komentar `:250-257` mencatat bahwa nilai ini dibaca kembali di `:596` dan `:603`.
- **Suhu dibatasi minimum.** `temp` dihitung `MAX(_STATE_VAR_(data%id_temp) + 273.15, T0)` di `:521`; `T0 = 273.15` di `:112`.
- **Tidak ada cabang default.** Jika `gas` bukan 1..4, `CalcGasDiffusivityInWater` tidak mengisi nilai kembalian karena hanya ada empat `if` (`:881-889`).
- **Fungsi hitung angka tak berdimensi terpisah tidak dipakai.** `CalcPecletNumber` (`:934-947`), `CalcReynoldNumber` (`:949-962`), dan `CalcNusseltNumber` (`:965-983`) memakai `CalcGasDiffusivityInWater`, tetapi rutin aktif memakai perhitungan inline di `:596-602`; ketiganya tidak dipanggil oleh `aed_calculate_column_bubbles`.
- **`inft` hanya di fungsi `CalcPecletNumber`.** Pembagi `(diffusivity+inft)` ada di `:945` dengan `inft = 1.d-30` (`:111`); jalur aktif di `:596` tidak menambah `inft`.

## Lokasi kode

| Bagian | Lokasi |
|---|---|
| Fungsi difusivitas | `aed_methane_bubbles.F90:875-891` |
| Kode dan nama gas | `:150-151`, `:248` |
| Pendaftaran `id_bDiff` | `:258-264` |
| Loop pemanggil per lapisan dan gas | `:519-531` |
| Pemakaian `bDiff` di `peclet` dan `k_ndm` | `:596`, `:603` |
| Fungsi turunan `CalcPecletNumber`, `CalcReynoldNumber`, `CalcNusseltNumber` | `:934-983` |
| Pencarian `temperature` | `:304` |
| Hook dan dispatcher kolom | `aed_methane_bubbles.F90:97`; `aed_common.F90:455-469` |
| Pemanggil driver | `glm_aed.F90:1310`, `:1369` |
| Nama model dan prefix | `aed_water.F90:110` |
