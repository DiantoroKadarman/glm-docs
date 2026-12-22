# `CalcSchmidtNumber` — bilangan Schmidt gas untuk gelembung

> Sumber: `libaed-water` commit `86b892e30c81b297ed40fb59f41d57badaf07b6f`. Nomor baris mengacu pada commit tersebut dan dapat berubah pada commit lain.

Modul `aed_methane_bubbles` menghitung bilangan Schmidt empat gas (`N2`, `O2`, `CO2`, `CH4`) melalui `CalcSchmidtNumber` (`aed_methane_bubbles.F90:902-924`). Nilainya dipakai untuk mengubah angka Peclet menjadi angka Reynold dalam perhitungan pertukaran gas gelembung. Bagian ini tidak memiliki pemilih mode; gas dipilih oleh kode integer di dalam fungsi.

## Peta

```mermaid
flowchart TD
    A["aed.nml blok aed_methane_bubbles: nradius, minR, maxR, diag_level"] --> B["aed_define_bubbles — aed_methane_bubbles.F90:189"]
    B -- sekali saat simulasi mulai --> C["gasname :248; id_schmidt didaftarkan selalu :261; id_temp dari temperature :304; NGAS = 4 :151"]
    C --> D["aed_calculate_column_bubbles — aed_methane_bubbles.F90:399 dipanggil lewat hook calculate_column :97"]
    D --> E["baca temp = MAX(temperature + 273.15, T0) :521"]
    E --> F["loop g = 1..NGAS :526; CalcSchmidtNumber(g, temp) :529 -> fungsi :902-924"]
    F --> G["T = min(temp - T0, 30.0) :909"]
    G --> H{"T < 0 ? — :910"}
    H -- ya --> I["Sc = inf = 1e30 :911, :115"]
    H -- tidak --> J{"gas ? — :913-921"}
    J -- 1 N2 --> K["1970.7 - 131.45*T + 4.139*T^2 - 0.052106*T^3 :914"]
    J -- 2 O2 --> L["1800.6 - 120.1*T + 3.7818*T^2 - 0.047608*T^3 :916"]
    J -- 3 CO2 --> M["1911 - 113.7*T + 2.967*T^2 - 0.02943*T^3 :918"]
    J -- 4 CH4 --> N["1898 - 110.1*T + 2.834*T^2 - 0.02791*T^3 :920"]
    I --> O["_DIAG_VAR_(id_schmidt(g)) = Sc :529; nama BUB_schmidt_<gas> :261"]
    K --> O
    L --> O
    M --> O
    N --> O
    O --> P["dipakai :597: reynold(g) = peclet(g) / schmidt(g)"]
    P --> Q["nusselt(g) dari reynold :598-602; k_ndm(g) :603"]
```

## Istilah yang digunakan

| Istilah | Arti | Di kode |
|---|---|---|
| bilangan Schmidt | rasio kekentalan terhadap difusivitas gas; dipakai sebagai pembagi Peclet untuk mendapat Reynold | `schmidt`, `Sc` |
| `temp` | suhu air dalam Kelvin | `_STATE_VAR_(data%id_temp) + 273.15` (`:521`) |
| `T` | suhu dalam Celsius yang dipakai polinomial, dibatasi maksimum 30 | `min(temp - T0, 30.0)` (`:909`) |
| `T0` | titik beku air dalam Kelvin, 273.15 | `:112` |
| `peclet` | angka Peclet gelembung; dihitung dari `bDiff` | `:596` |
| `reynold` | angka Reynold gelembung; `peclet / schmidt` | `:597` |
| `nusselt` | angka Nusselt; memilih rumus berdasarkan `reynold` | `:598-602` |
| `schmidt` | diagnosa Schmidt per gas per lapisan | `id_schmidt` (`:261`, `:529`) |

## Aktif jika

1. `aed.nml` → `&aed_models` memuat `'aed_methane_bubbles'`.
2. Hook `calculate_column` (`aed_methane_bubbles.F90:97`) memanggil `aed_calculate_column_bubbles` (`:399`) tiap langkah kolom (`glm_aed.F90:1310`; jalur zona `:1369`; dispatcher `aed_common.F90:455-469`).
3. Fungsi dipanggil untuk setiap lapisan dan setiap gas di `:526-530`, tanpa gerbang `diag_level`.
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
- Variabel lingkungan `col_depth`, `depth`, `pressure`, `density`, `layer_ht`, `layer_area`, `air_pres`, `delzBlueIce`, `delzWhiteIce` disediakan GLM (`:302-311`).

## Rumus

```text
T0 = 273.15
T  = min(temp - T0, 30.0)

jika T < 0:
    Sc = 1e30
selain itu:
    Gas 1 (N2)  : Sc = 1970.7 - 131.45*T + 4.139*T^2 - 0.052106*T^3
    Gas 2 (O2)  : Sc = 1800.6 - 120.1*T + 3.7818*T^2 - 0.047608*T^3
    Gas 3 (CO2) : Sc = 1911 - 113.7*T + 2.967*T^2 - 0.02943*T^3
    Gas 4 (CH4) : Sc = 1898 - 110.1*T + 2.834*T^2 - 0.02791*T^3
```

| Simbol | Arti | Satuan di kode |
|---|---|---|
| `Sc` | hasil `CalcSchmidtNumber` | didaftarkan `m2/s` (`:261`), dipakai sebagai rasio tanpa satuan (`:597`, `:956`) |
| `temp` | suhu air Kelvin | Kelvin (`:521`) |
| `T` | suhu Celsius, maksimum 30 | derajat Celsius (`:909`) |
| `T0` | 273.15 | Kelvin (`:112`) |

## Pemakai dalam modul yang sama

| Tempat | Baris | Fungsi |
|---|---|---|
| Pengisian diagnosa `schmidt` per lapisan dan gas | `aed_methane_bubbles.F90:529` | `_DIAG_VAR_(id_schmidt(g)) = CalcSchmidtNumber(g, temp)` |
| Perhitungan `reynold` | `:597` | `reynold(g) = peclet(g) / _DIAG_VAR_(id_schmidt(g))` |
| Pemilihan rumus `nusselt` | `:598-602` | `reynold <= 1` memakai `sqrt(2*Pi*peclet/3)`, lainnya memakai `0.45*reynold^(1/6)*peclet^(1/3)` |
| Pemakaian dalam `CalcReynoldNumber` | `:958-960` | `Pe = CalcPecletNumber(...)`; `Schmidt = CalcSchmidtNumber(gas,temp)`; `Re = Pe/Schmidt` |
| Pemakaian dalam `CalcNusseltNumber` | `:974-977` | `ReN = CalcReynoldNumber(...)`; `PeN = CalcPecletNumber(...)` |

`CalcNusseltNumber` (`:965-983`) tidak dipanggil rutin aktif; perhitungan `peclet`, `reynold`, dan `nusselt` aktif dilakukan langsung di `:596-602`. Tidak ada salinan rumus ini di modul `aed_water` lain.

## Opsi yang tersedia

Tidak ada parameter pemilih mode. Empat cabang gas:

| Gas | Kode | Polinomial `Sc(T)` | Sumber |
|---|---:|---|---|
| N2 | 1 | `1970.7 - 131.45*T + 4.139*T^2 - 0.052106*T^3` | `aed_methane_bubbles.F90:914` |
| O2 | 2 | `1800.6 - 120.1*T + 3.7818*T^2 - 0.047608*T^3` | `:916` |
| CO2 | 3 | `1911 - 113.7*T + 2.967*T^2 - 0.02943*T^3` | `:918` |
| CH4 | 4 | `1898 - 110.1*T + 2.834*T^2 - 0.02791*T^3` | `:920` |

Parameter yang memengaruhi hasil:

| Parameter | Default | Dipakai |
|---|---:|---|
| `diag_level` | 10 (`:101`) | `id_schmidt` tetap didaftarkan di `:261`; diagnosa lain digerbangi `:266-288` |
| `nradius`, `minR`, `maxR` | 1, 1.0, 5.0 (`:209-211`) | tidak memengaruhi rumus Schmidt; hanya jumlah kelas radius |

## Menambahkan opsi

Untuk mengganti rumus salah satu gas, ubah cabang `if (gas==...)` di `CalcSchmidtNumber` (`:913-921`), lalu perbarui tabel kartu ini. Untuk menambah gas baru:

1. Tambahkan kode dan nama di konstanta gas (`:150`) dan `gasname` (`:248`), serta ubah `NGAS` (`:151`).
2. Tambahkan cabang di `CalcSchmidtNumber` (`:913-921`), `CalcGasDiffusivityInWater` (`:881-889`), `CalcHenrySolubility` (`:836-857`), dan `SELECT CASE` untuk `gas_state_var` (`:606-622`).
3. Periksa array berukuran `NGAS` di `aed_bubbles_data_t` (`:82-83`) dan pendaftaran diagnosa (`:258-264`).
4. Tetapkan simulasi, jalankan, dan periksa diagnosa `BUB_schmidt_<gas>`.
5. Perbarui tabel "Opsi yang tersedia" pada kartu ini dan kartu gas terkait.

## Catatan implementasi

- **Label satuan berbeda dari pemakaian.** `id_schmidt` didaftarkan dengan satuan `m2/s` (`:261`), tetapi nilai yang sama dipakai sebagai pembagi `peclet` untuk menghasilkan `reynold` (`:597`) dan ditulis sebagai `Pe = Re*Schmidt` di komentar `:956`; pemakaian efektifnya sebagai rasio tanpa satuan.
- **Suhu dipotong di 30 °C.** `T = min(temp - T0, 30.0)` di `:909`; di jalur aktif `temp` sudah dibatasi minimum `T0` di `:521`, sehingga cabang `T < 0` (`:910-911`) tidak tercapai dari rutin kolom.
- **`inf` untuk suhu negatif.** Jika `T < 0`, fungsi mengembalikan `inf = 1.d+30` (`:911`, `:115`), bukan angka hasil polinomial.
- **Tidak ada cabang default.** `CalcSchmidtNumber` hanya mengisi hasil untuk `gas` 1..4 (`:913-921`); kode gas lain tidak diberi nilai kembalian.
- **Tidak digerbangi `diag_level`.** `id_schmidt` didaftarkan tanpa syarat (`:258-264`) dan ditulis di `:529`; nilai itu dibaca kembali di `:597`.
- **Fungsi angka Reynold/Nusselt terpisah tidak dipakai jalur aktif.** `CalcReynoldNumber` (`:949-962`) dan `CalcNusseltNumber` (`:965-983`) memakai `CalcSchmidtNumber`, tetapi rutin aktif menghitung `reynold` dan `nusselt` inline (`:597-602`).

## Lokasi kode

| Bagian | Lokasi |
|---|---|
| Fungsi Schmidt | `aed_methane_bubbles.F90:902-924` |
| Kode dan nama gas | `:150-151`, `:248` |
| Pendaftaran `id_schmidt` | `:258-264` |
| Loop pemanggil dan penyimpanan diagnosa | `:519-531` |
| Pemakaian di `reynold`, `nusselt`, `k_ndm` | `:596-603` |
| Fungsi `CalcReynoldNumber` dan `CalcNusseltNumber` | `:949-983` |
| Pencarian `temperature` | `:304` |
| Hook dan dispatcher kolom | `aed_methane_bubbles.F90:97`; `aed_common.F90:455-469` |
| Pemanggil driver | `glm_aed.F90:1310`, `:1369` |
| Nama model dan prefix | `aed_water.F90:110` |
