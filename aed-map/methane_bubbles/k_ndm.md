# `k_ndm` — pertukaran gas gelembung saat naik

> Sumber: `libaed-water` commit `86b892e30c81b297ed40fb59f41d57badaf07b6f`. Nomor baris mengacu pada commit tersebut dan dapat berubah pada commit lain.

Saat gelembung bergerak naik di `aed_calculate_column_bubbles`, modul menghitung angka Peclet, Reynold, Nusselt, lalu koefisien `k_ndm` dan laju pertukaran `ndm` untuk setiap gas. Hasilnya memperbarui `Vbg` (gas di dalam gelembung), radius, dan posisi gelembung. Bagian ini tidak memiliki pemilih mode; gas dipilih oleh daftar `gasname`.

## Peta

```mermaid
flowchart TD
    A["aed.nml blok aed_methane_bubbles: nradius, minR, maxR, diag_level"] --> B["aed_define_bubbles — aed_methane_bubbles.F90:189"]
    B -- sekali saat simulasi mulai --> C["gasname :248; id_bsolu :259; id_bDiff :260; id_schmidt :261; id_ch4 :293; id_oxy :292; id_pco2 :294; id_temp :304"]
    C --> D["aed_calculate_column_bubbles — aed_methane_bubbles.F90:399 lewat hook calculate_column :97"]
    D --> E["loop lintasan :561: pos = depth - m_dZw :568; rr = m_Rb0 :570; Vbg = Vbg0(:,rIndx,icol) :571; do while (pos < 0 dan rr > e8) :573"]
    E --> F["temp :586; dens :587; vsc :588; wb :589; gama :591; pressure = airpres - dens*Gconst*pos + 2*gama/rr :592"]
    F --> G["loop g = 1..NGAS :595: peclet = rr*wb/bDiff :596; reynold = peclet/schmidt :597"]
    G --> H{"reynold <= 1 ? — :598"}
    H -- ya --> I["nusselt = sqrt(2*Pi*peclet/3) :599"]
    H -- tidak --> J["nusselt = 0.45*reynold^(1/6)*peclet^(1/3) :601"]
    I --> K["k_ndm = -4*Pi*rr*bDiff*nusselt :603; ratio = CalcGasRatioInSingleBubble(Vbg) :604"]
    J --> K
    K --> L["gas_state_var per gas :606-622; ndm = k_ndm*(bsolu*pressure*ratio - gas_state_var) :623-624"]
    L --> M["Vbg += bNumb*ndm*tdelta :625; Vbg negatif -> 0 :627"]
    M --> N["pr_tmp :628; dr_tmp1 :629; dr_tmp2 :630; rr += (dr_tmp1*sum(ndm)+dr_tmp2)*tdelta :631; pos += wb*tdelta :633"]
```

## Istilah yang digunakan

| Istilah | Arti | Di kode |
|---|---|---|
| `peclet` | angka tak berdimensi aliran di sekitar gelembung | `:596` |
| `reynold` | angka tak berdimensi aliran; `peclet / schmidt` | `:597` |
| `nusselt` | angka perpindahan massa di permukaan gelembung | `:598-602` |
| `k_ndm` | koefisien perpindahan gas gelembung | `:603` |
| `ndm` | laju pertukaran gas ke/dari gelembung | `:623-624` |
| `ratio` | fraksi tiap gas di dalam gelembung | `CalcGasRatioInSingleBubble` (`:985-997`) |
| `Vbg` | jumlah gas per gas di dalam gelembung pada lintasan aktif | `:571`, `:625` |
| `gas_state_var` | konsentrasi gas terlarut di air | `:606-622` |
| `bsolu` | kelarutan Henry gas | `:527`, `:623` |
| `bDiff` | difusivitas gas di air | `:528`, `:596`, `:603` |
| `schmidt` | bilangan Schmidt gas | `:529`, `:597` |
| `bNumb` | jumlah gelembung per kelas radius | `:498-499`, `:625` |
| `tdelta` | langkah waktu internal gelembung | `:330`, `:625` |

## Aktif jika

1. `aed.nml` → `&aed_models` memuat `'aed_methane_bubbles'`.
2. Hook `calculate_column` (`aed_methane_bubbles.F90:97`) memanggil `aed_calculate_column_bubbles` (`:399`) tiap langkah kolom (`glm_aed.F90:1310`; jalur zona `:1369`; dispatcher `aed_common.F90:455-469`).
3. Loop lintasan hanya berjalan selama `pos < ice_water_interface` dan `rr > e8` (`:573`); `ice_water_interface` diinisialisasi `0.` di `:437`, `e8 = 1.d-8` di `:113`.
4. Data gas tersedia: `bsolu`, `bDiff`, `schmidt`, `id_ch4`, `id_oxy`, `id_pco2`, `id_temp` didaftarkan/dicari di `:258-264`, `:292-295`, `:304`.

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

- `OXY_oxy`, `CH4_ch4`, `CAR_pCO2`, `CAR_pH`, `CH4_ch4_ebb_dsfv` dicari di `aed_methane_bubbles.F90:292-297`; disediakan `aed_oxygen`, `aed_carbon`, dan `aed_methane`.
- `temperature`, `density`, `depth`, `layer_ht`, `layer_area`, `air_pres` disediakan GLM (`:302-311`).
- `nradius`, `minR`, `maxR` menentukan `m_Rb0` (`:326-330`); lihat kartu `nradius`.
- `bsolu`, `bDiff`, `schmidt` dihitung di loop persiapan `:519-531`; lihat kartu `calc_henry_solubility`, `calc_gas_diffusivity_in_water`, dan `calc_schmidt_number`.

## Rumus

```text
peclet(g)  = rr * wb / bDiff(g)

reynold(g) = peclet(g) / schmidt(g)

nusselt(g) = sqrt(2 * Pi * peclet(g) / 3)                         jika reynold(g) <= 1
             0.45 * reynold(g)^(1/6) * peclet(g)^(1/3)           selain itu

k_ndm(g) = -4 * Pi * rr * bDiff(g) * nusselt(g)

ndm(g) = k_ndm(g) * (bsolu(g) * pressure * ratio(g) - gas_state_var(g))

Vbg(g) = Vbg(g) + bNumb(rIndx, icol) * ndm(g) * tdelta
```

`gas_state_var` per gas (`:606-622`):

```text
Wch4 : gas_state_var = _STATE_VAR_(id_ch4) / 1000
Wo2  : gas_state_var = _STATE_VAR_(id_oxy) / 1000
Wco2 : gas_state_var = (_STATE_VAR_(id_pco2) * 101325) / (R * temp)
Wn2  : Hn2 = 6.4e-6 * exp(1300*(1/temp - 1/298))
       gas_state_var = Hn2 * 0.78 * P0
```

Perubahan radius dan posisi setelah pertukaran gas (`:628-633`):

```text
pr_tmp  = 3*airpres - 3*dens*Gconst*pos + 4*gama/rr
dr_tmp1 = 0.75*R*temp / (Pi*rr^2) / pr_tmp
dr_tmp2 = rr*dens*Gconst*wb / pr_tmp
rr      = rr + (dr_tmp1*sum(ndm) + dr_tmp2)*tdelta
pos     = pos + wb*tdelta
```

| Simbol | Arti | Satuan di kode |
|---|---|---|
| `rr` | radius gelembung berjalan | meter (`:570`, `:799`) |
| `wb` | kecepatan naik gelembung | m/s (`:589`, `:801`) |
| `bDiff` | difusivitas gas | m2/s (`:260`, `:879`) |
| `schmidt` | bilangan Schmidt | `m2/s` pada label (`:261`); dipakai sebagai rasio (`:597`) |
| `pressure` | tekanan air pada posisi gelembung | Pa (`:592`) |
| `ratio` | fraksi gas dalam gelembung | tanpa satuan (`:985-997`) |
| `gas_state_var` | konsentrasi gas terlarut | mol/m3 (`:608`, `:611`; CO2/N2 mol/m3 di `:614`, `:619`) |
| `P0` | 98150 | Pa (`:118`) |
| `R` | 8.314462175 | `:117` |
| `temp` | suhu air | Kelvin (`:586`) |
| `tdelta` | langkah waktu internal | detik (`:330`) |

`CalcGasRatioInSingleBubble` (`:985-997`) mengembalikan `ratio = bubbleGasCon / abs(sum(bubbleGasCon))`; jika total mutlak `< 1.d-12`, `ratio = (0, 0, 0, 1)` sehingga CH4 mendapat fraksi 1 (`:992-993`). Nilai `Vbg` yang menjadi negatif dipotong ke nol di `:627`.

## Pemakai dalam modul yang sama

| Tempat | Baris | Fungsi |
|---|---|---|
| Perhitungan `peclet`, `reynold`, `nusselt`, `k_ndm`, `ndm` | `aed_methane_bubbles.F90:596-624` | loop pertukaran gas tiap kelas radius dan gas |
| Pembaruan `Vbg` | `:625` | `Vbg(g) = Vbg(g) + bNumb(rIndx,icol)*ndm(g)*tdelta` |
| Pembaruan radius dan posisi | `:631-633` | `rr` dan `pos` memakai `sum(ndm)`, `wb`, `tdelta` |
| Penyalinan `Vbg` ke `Cbg` | `:578`, `:636-638` | hasil lintasan dipakai kartu `m_gasExchange` |
| Fungsi angka tak berdimensi terpisah | `:934-983` | `CalcPecletNumber`, `CalcReynoldNumber`, `CalcNusseltNumber` tidak dipanggil jalur aktif |

Tidak ada salinan rumus ini di modul `aed_water` lain.

## Opsi yang tersedia

Tidak ada parameter namelist pemilih rumus. Cabang yang ada:

| Kondisi | Rumus |
|---|---|
| `reynold(g) <= 1.0` (`:598`) | `nusselt = sqrt(2*Pi*peclet/3)` (`:599`) |
| `reynold(g) > 1.0` (`:600`) | `nusselt = 0.45*reynold^(1/6)*peclet^(1/3)` (`:601`) |
| nama gas `'Wch4'` (`:607`) | `gas_state_var = CH4 / 1000` (`:608`) |
| nama gas `'Wo2'` (`:610`) | `gas_state_var = OXY / 1000` (`:611`) |
| nama gas `'Wco2'` (`:613`) | `gas_state_var = pCO2*101325/(R*temp)` (`:614`) |
| nama gas `'Wn2'` (`:616`) | `Hn2` dan `0.78*P0` (`:617-619`) |

Parameter `diag_level`: `id_bsolu`, `id_bDiff`, `id_schmidt`, dan `id_gas_ex` selalu didaftarkan (`:258-264`); `Cbg` hanya ditulis jika `diag_level > 0` (`:677`). Nilai `bsolu`, `bDiff`, dan `schmidt` dibaca kembali dari `_DIAG_VAR_` di jalur aktif (`:596-597`, `:623`).

## Menambahkan opsi

Bagian ini belum memiliki pemilih rumus. Contoh mengubah rumus Nusselt:

1. Ubah blok `if (reynold(g)<=1.0)` di `aed_methane_bubbles.F90:598-602`.
2. Jika rumus membutuhkan variabel baru, daftarkan variabel lingkungan di `aed_define_bubbles` (`:291-311`) dan simpan ID-nya di `aed_bubbles_data_t` (`:72-83`).
3. Untuk menambah gas baru, perbarui `NGAS` (`:151`), `gasname` (`:248`), cabang `SELECT CASE` `:606-622`, serta fungsi gas lain (`CalcHenrySolubility`, `CalcGasDiffusivityInWater`, `CalcSchmidtNumber`).
4. Tetapkan simulasi, jalankan, dan periksa `Vbg`/diagnosa `Cbg` serta `BUB_gas_exchange_Wch4`.
5. Perbarui tabel "Opsi yang tersedia" pada kartu ini.

## Catatan implementasi

- **Nilai `bsolu`, `bDiff`, `schmidt` diambil dari array diagnosa.** Jalur aktif membaca `_DIAG_VAR_(data%id_bsolu(g))` dan `_DIAG_VAR_(data%id_schmidt(g))` (`:596-597`, `:623`), bukan variabel lokal. Karena itu pendaftaran ketiganya dilakukan tanpa gerbang `diag_level` (`:258-264`, komentar `:250-257`).
- **`CalcGasRatioInSingleBubble` memakai `Vbg` yang sedang berjalan.** Fraksi gas dihitung sebelum `ndm` dan pembaruan `Vbg` (`:604`), sehingga `ratio` mencerminkan isi gelembung pada awal sub-langkah.
- **Fungsi angka tak berdimensi terpisah tidak dipakai.** `CalcPecletNumber` (`:934-947`), `CalcReynoldNumber` (`:949-962`), dan `CalcNusseltNumber` (`:965-983`) memiliki rumus sendiri; jalur aktif memakai rumus inline `:596-602`. Rumus Nusselt di `CalcNusseltNumber` (`:977-979`) berbeda dari cabang aktif `reynold > 1` di `:601`.
- **`CalcNusseltNumber` hanya memakai cabang `reynold` sendiri.** Fungsi `:965-983` memanggil `CalcReynoldNumber` dan `CalcPecletNumber`, tetapi tidak pernah dipanggil oleh `aed_calculate_column_bubbles`.
- **Tidak ada `CASE DEFAULT` untuk nama gas.** `SELECT CASE (gas)` di `:606-622` hanya menangani empat nama; jika `gasname` diubah tanpa menambah cabang, `gas_state_var` tetap `0.` dari `:429`.
- **Gaya penulisan `ratio` dan `ndm`.** `CalcGasRatioInSingleBubble` memakai `abs(sum(bubbleGasCon))` (`:991`) sehingga tanda total gas diabaikan; `ndm` memakai `k_ndm` negatif (`:603`) dan selisih konsentrasi `bsolu*pressure*ratio - gas_state_var` (`:623-624`).
- **Loop berhenti berdasarkan `rr` dan `pos`.** `do while (pos < ice_water_interface .and. rr > e8)` (`:573`) memakai `e8 = 1.d-8` (`:113`) dan `ice_water_interface = 0.` (`:437`); tidak ada batas iterasi terpisah di deklarasi loop.

## Lokasi kode

| Bagian | Lokasi |
|---|---|
| Pendaftaran `id_bsolu`, `id_bDiff`, `id_schmidt`, `id_gas_ex` | `aed_methane_bubbles.F90:258-264` |
| Pencarian variabel gas/lingkungan | `:292-311` |
| Fungsi `CalcGasRatioInSingleBubble` | `:985-997` |
| Fungsi `CalcPecletNumber`, `CalcReynoldNumber`, `CalcNusseltNumber` | `:934-983` |
| Loop lintasan gelembung | `:561-640` |
| Rumus `peclet`, `reynold`, `nusselt`, `k_ndm` | `:596-603` |
| `ndm` dan pembaruan `Vbg` | `:623-625` |
| Pembaruan radius dan posisi | `:628-633` |
| Hook dan dispatcher kolom | `aed_methane_bubbles.F90:97`; `aed_common.F90:455-469` |
| Pemanggil driver | `glm_aed.F90:1310`, `:1369` |
| Nama model dan prefix | `aed_water.F90:110` |
