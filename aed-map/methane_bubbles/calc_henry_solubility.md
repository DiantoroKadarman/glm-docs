# `CalcHenrySolubility` — kelarutan gas dalam air untuk gelembung

> Sumber: `libaed-water` commit `86b892e30c81b297ed40fb59f41d57badaf07b6f`. Nomor baris mengacu pada commit tersebut dan dapat berubah pada commit lain.

Modul `aed_methane_bubbles` menghitung kelarutan empat gas (`N2`, `O2`, `CO2`, `CH4`) melalui fungsi `CalcHenrySolubility` (`aed_methane_bubbles.F90:825-859`). Nilainya dipakai untuk menghitung pertukaran gas antara gelembung dan air. Bagian ini tidak memiliki pemilih mode; gas dipilih oleh kode integer di dalam fungsi.

## Peta

```mermaid
flowchart TD
    A["aed.nml blok aed_methane_bubbles: nradius, minR, maxR, diag_level"] --> B["aed_define_bubbles — aed_methane_bubbles.F90:189"]
    B -- sekali saat simulasi mulai --> C["gasname :248; id_bsolu didaftarkan selalu :259; id_ph dari CAR_pH :295; id_temp dari temperature :304; NGAS = 4 :151"]
    C --> D["aed_calculate_column_bubbles — aed_methane_bubbles.F90:399 dipanggil lewat hook calculate_column :97"]
    D --> E["baca temp = MAX(temperature + 273.15, T0) :521; pH = CAR_pH :522"]
    E --> F["loop g = 1..NGAS :526; CalcHenrySolubility(g, temp, pH) :527 -> fungsi :825-859"]
    F --> G{"gas ? — :833-857"}
    G -- 1 N2 --> H["6.1e-6 * exp(1300*(1/T - 1/298)) :837"]
    G -- 2 O2 --> I["interpolasi SOLO2 untuk T0..T0+50, fallback exp :838-847"]
    G -- 3 CO2 --> J["3.4e-4 * exp(2400*(1/T - 1/298)) x faktor pH :848-854"]
    G -- 4 CH4 --> K["1.3e-5 * exp(1700*(1/T - 1/298)) :855-857"]
    H --> L["_DIAG_VAR_(id_bsolu(g)) = hasil :527; nama BUB_bsolu_<gas> :259"]
    I --> L
    J --> L
    K --> L
    L --> M["dipakai di :623: ndm(g) = k_ndm(g) * (bsolu(g)*pressure*ratio(g) - gas_state_var)"]
    M --> N["Vbg(g) diperbarui :625"]
```

## Istilah yang digunakan

| Istilah | Arti | Di kode |
|---|---|---|
| kelarutan Henry | banyaknya gas yang larut per tekanan parsial gas | `CalcHenrySolubility`, `bsolu` |
| `gas` | kode gas: 1 = N2, 2 = O2, 3 = CO2, 4 = CH4 | `Wn2`, `Wo2`, `Wco2`, `Wch4` (`:150`) |
| `temp` | suhu air dalam Kelvin | `_STATE_VAR_(data%id_temp) + 273.15` (`:521`) |
| `pH` | derajat keasaman air dari `CAR_pH`; hanya dipakai cabang CO2 | `:522`, `:850` |
| `ratio` | fraksi tiap gas di dalam satu gelembung | `CalcGasRatioInSingleBubble` (`:604`, `:985-997`) |
| `gas_state_var` | konsentrasi gas terlarut saat ini dalam air, mol/m3 | `:606-622` |
| `bsolu` | diagnosa kelarutan gas per lapisan | `id_bsolu` (`:259`, `:527`) |

## Aktif jika

1. `aed.nml` → `&aed_models` memuat `'aed_methane_bubbles'`.
2. Hook `calculate_column` (`aed_methane_bubbles.F90:97`) memanggil `aed_calculate_column_bubbles` (`:399`) tiap langkah kolom (`glm_aed.F90:1310`; jalur zona `:1369`; dispatcher `aed_common.F90:455-469`).
3. Fungsi dipanggil untuk setiap lapisan dan setiap gas di `:526-530`, tanpa gerbang `diag_level`.
4. `CAR_pH` tersedia dari `aed_carbon` (`:295`, `:522`); `temperature` tersedia dari GLM (`:304`).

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

- `CAR_pH` dan `CAR_pCO2` berasal dari `aed_carbon` (`aed_methane_bubbles.F90:294-295`), masing-masing dipakai di `:522` dan `:614`.
- `CH4_ch4` dan `OXY_oxy` berasal dari `aed_methane` dan `aed_oxygen` (`:292-293`), dipakai untuk `gas_state_var` di `:608` dan `:611`.
- `CH4_ch4_ebb_dsfv` berasal dari `aed_methane` (`:297`), menjadi sumber flux gelembung di `:459`.
- `temperature` disediakan GLM (`:304`); nilai dibaca dalam Kelvin di `:521`.

## Rumus

```text
T0 = 273.15;  P0 = 98150;  Xo2 = 0.21;  MasO2 = 32

Gas 1 (N2):
  H = 6.1e-6 * exp(1300 * (1/T - 1/298))

Gas 2 (O2):
  jika T0 <= T <= T0 + 50:
    indx = min(int((T - T0)/5) + 1, 10)
    par  = (T - T0 - 5*indx + 5) / 5
    H = (SOLO2(indx+1)*par + SOLO2(indx)*(1 - par)) / MasO2 / P0 / Xo2
  selain itu:
    H = 1.3e-5 * exp(1500 * (1/T - 1/298))

Gas 3 (CO2):
  H = 3.4e-4 * exp(2400 * (1/T - 1/298)) * (1 + kc1/Hplus + kc1*kc2/Hplus^2)
  Hplus = 10^(-pH)
  kc1   = 4.3e-7  * exp(-921.4  * (1/T - 1/298))
  kc2   = 4.7e-11 * exp(-1787.4 * (1/T - 1/298))

Gas 4 (CH4):
  H = 1.3e-5 * exp(1700 * (1/T - 1/298))
```

| Simbol | Arti | Satuan di kode |
|---|---|---|
| `H` | hasil `CalcHenrySolubility` | komentar fungsi `:830` menulis `umol/(m3*Pa)`; pemakaian di `:623` cocok dengan `mol/(m3*Pa)` |
| `T` | suhu air, minimal `T0` | Kelvin (`:521`) |
| `pH` | pH air dari `CAR_pH` | tanpa satuan (`:522`) |
| `SOLO2(11)` | tabel 11 nilai untuk interpolasi O2 | `:168-169` |
| `kc1`, `kc2` | konstanta reaksi CO2 yang bergantung suhu | di dalam fungsi (`:852-853`) |

Nilai tabel `SOLO2`: `14.6, 12.8, 11.3, 10.1, 9.1, 8.3, 7.6, 7.0, 6.5, 6.0, 5.6` (`:168-169`).

## Pemakai dalam modul yang sama

| Tempat | Baris | Fungsi |
|---|---|---|
| Pengisian diagnosa `bsolu` per lapisan | `aed_methane_bubbles.F90:527` | `_DIAG_VAR_(id_bsolu(g)) = CalcHenrySolubility(g, temp, pH)` |
| Perhitungan pertukaran gas gelembung | `:623-625` | `bsolu(g)` dipakai dalam `ndm(g)`, lalu memperbarui `Vbg(g)` |

Tidak ada salinan rumus ini di modul `aed_water` lain.

## Opsi yang tersedia

Tidak ada parameter pemilih mode. Empat cabang gas ditentukan kode integer `gas`:

| Gas | Kode | Rumus | `pH` dipakai |
|---|---:|---|---|
| N2 | 1 | `6.1e-6 * exp(1300*(1/T - 1/298))` (`:837`) | tidak |
| O2 | 2 | interpolasi `SOLO2` atau fallback `1.3e-5 * exp(1500*(1/T - 1/298))` (`:838-847`) | tidak |
| CO2 | 3 | `3.4e-4 * exp(2400*(1/T - 1/298))` dikali faktor `kc1/Hplus + kc1*kc2/Hplus^2` (`:848-854`) | ya (`:850`) |
| CH4 | 4 | `1.3e-5 * exp(1700*(1/T - 1/298))` (`:855-857`) | tidak |

## Menambahkan opsi

Bagian ini belum memiliki pemilih rumus. Untuk mengganti rumus salah satu gas, ubah cabang `if (gas==...)` di `CalcHenrySolubility` (`:836-857`) lalu perbarui tabel di kartu ini. Untuk menambah gas baru:

1. Tambahkan kode dan nama di konstanta `Wn2`, `Wo2`, `Wco2`, `Wch4` (`:150`) dan `gasname` (`:248`), serta ubah `NGAS` (`:151`).
2. Tambahkan cabang di `CalcHenrySolubility` (`:836-857`).
3. Tambahkan cabang di `CalcGasDiffusivityInWater` (`:875-891`), `CalcSchmidtNumber` (`:902-924`), dan `SELECT CASE` untuk `gas_state_var` (`:606-622`).
4. Periksa array berukuran `NGAS` di tipe data (`:82-83`, `:236-243`) dan pendaftaran diagnostik (`:258-264`).
5. Tetapkan simulasi, jalankan, dan periksa diagnostik `BUB_bsolu_<gas>`.
6. Perbarui tabel "Opsi yang tersedia" pada kartu ini.

## Catatan implementasi

- **Komentar satuan berbeda dari pemakaian.** Komentar fungsi menulis `umol/(m3*Pa)` (`:830`), sedangkan pendaftaran diagnostik memakai `mol/m3/Pa` (`:259`) dan `:623` membandingkan hasilnya dengan `gas_state_var` dalam `mol/m3` (`:608`, `:611`).
- **`pH` hanya memengaruhi CO2.** Argumen `pH` dipakai di `:850` untuk `Hplus = 10**(-pH)`; cabang N2, O2, dan CH4 mengabaikan `pH`.
- **Suhu dibatasi minimum.** Di `:521`, suhu Kelvin diambil `MAX(_STATE_VAR_(data%id_temp) + 273.15, T0)`; nilai `T0 = 273.15` didefinisikan di `:112`.
- **Interpolasi O2 memakai indeks 1..11.** `indx = min(int((T - T0)/5) + 1, 10)`; rumus memakai `SOLO2(indx+1)` dan `SOLO2(indx)`, sehingga batas atas tabel `SOLO2(11)` tercapai. Di luar rentang `T0..T0+50`, dipakai rumus fallback `1.3e-5 * exp(1500*(1/T - 1/298))`.
- **Penulisan diagnostik tidak digerbangi.** `id_bsolu(g)` didaftarkan di `:259` tanpa `diag_level` dan ditulis di `:527` setiap langkah kolom; alasannya dijelaskan komentar `:250-257`. Nilai `bsolu` juga dibaca kembali di `:623` untuk perhitungan.
- **Rasio gas nol.** `CalcGasRatioInSingleBubble` (`:985-997`) mengembalikan `(0, 0, 0, 1)` jika total gas sangat kecil (`:992-993`), sehingga cabang tanpa gas mengarah ke fraksi CH4.

## Lokasi kode

| Bagian | Lokasi |
|---|---|
| Fungsi kelarutan | `aed_methane_bubbles.F90:825-859` |
| Tabel `SOLO2` | `:168-169` |
| Konstanta `T0`, `P0`, `Xo2`, `MasO2` | `:112-120` |
| Kode gas `Wn2`..`Wch4` dan `NGAS` | `:150-151` |
| Nama gas | `:248` |
| Pendaftaran `id_bsolu` | `:258-264` |
| Pencarian `CAR_pH` dan `temperature` | `:295`, `:304` |
| Pemanggilan di rutin kolom | `:519-531` |
| Pemakaian `bsolu` di pertukaran gas | `:623-625` |
| Hook dan dispatcher kolom | `aed_methane_bubbles.F90:97`; `aed_common.F90:455-469` |
| Pemanggil driver | `glm_aed.F90:1310`, `:1369` |
| Nama model dan prefix | `aed_water.F90:110` |
