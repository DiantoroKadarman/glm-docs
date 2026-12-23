# `m_btmbflux` — sumber dan distribusi awal gelembung

> Sumber: `libaed-water` commit `86b892e30c81b297ed40fb59f41d57badaf07b6f`. Nomor baris mengacu pada commit tersebut dan dapat berubah pada commit lain.

Rutin `aed_calculate_column_bubbles` mengubah flux gelembung CH4 dari diagnostik `CH4_ch4_ebb_dsfv` menjadi sumber gas gelembung per lapisan (`m_btmbflux`), lalu menyebarkannya ke kelas radius (`Vbg0`) dan menghitung jumlah gelembung (`bNumb`). Bagian ini tidak memiliki pemilih mode.

## Peta

```mermaid
flowchart TD
    A["aed.nml blok aed_methane_bubbles: nradius, minR, maxR, diag_level"] --> B["aed_define_bubbles — aed_methane_bubbles.F90:189"]
    B -- sekali saat simulasi mulai --> C["id_btmb_ch4_3d = locate CH4_ch4_ebb_dsfv :297; id_sed_load diag :268; gasname :248; airpres :303; dens :306; temp :304; area :308; depth :309"]
    C --> D["aed_calculate_column_bubbles — aed_methane_bubbles.F90:399 lewat hook calculate_column :97"]
    D --> E["airpres = _STATE_VAR_S_(id_airpres) * 100 :432; m_btmbflux = 0 :440"]
    E --> F["loop layer :447: temp :449; vsc :450; gama :451; dens :452; depth :453; sumAz :454; pressure = airpres + dens*Gconst*depth :455"]
    F --> G["m_btmbflux(4,icol) = _DIAG_VAR_(id_btmb_ch4_3d) * 1e-3 :459; m_btmbflux(1,icol) = 0.15 * m_btmbflux(4,icol) :460; diag ch4_sed :462"]
    G --> H["loop radius :464: rr = m_Rb0 :465; wb :466; Vab = wb :467; tmp1 += (pressure*rr + 2*gama)*wb :468; loop gas :469: Vbg0(g,r,icol) = m_btmbflux(g,icol)*(pressure*rr + 2*gama) :470"]
    H --> I["Vbg0 /= (tmp1 + inft) :474; diag Vab :482"]
    I --> J["loop layer :487: temp :489; pressure = airpres + dens*Gconst*depth + 2*gama/rr :496; loop radius :494: bNumb = 0.75*R*temp/(Pi*pressure*rr^3) * sum(Vbg0(:,r,icol)) :498-499; diag bNumb :508"]
    J --> K["dipakai lintasan gelembung: Vbg = Vbg0(:,r,icol) :571; Cbg(:,:,icol-1) = Vbg0(:,:,icol) :557; exlayer memakai Vbg0 :655"]
```

## Istilah yang digunakan

| Istilah | Arti | Di kode |
|---|---|---|
| `m_btmbflux` | flux gas gelembung dari dasar per gas dan per lapisan | `:422`, `:440`, `:459-460` |
| `Vbg0` | sebaran awal gas gelembung per kelas radius dan lapisan | `:417`, `:470`, `:474` |
| `bNumb` | jumlah gelembung per kelas radius | `:419`, `:498-499` |
| `Vab` | kecepatan naik gelembung per kelas radius | `:422`, `:467`, `:482` |
| `pressure` | tekanan air; dihitung dari tekanan udara dan kedalaman | `:455`, `:496` |
| `airpres` | tekanan udara dari sheet global `air_pres` dikali 100 | `:303`, `:432` |
| `inft` | angka kecil `1.d-30` untuk menghindari pembagi nol | `:111` |
| `tmp1` | jumlah terbobot `(pressure*rr + 2*gama)*wb` untuk normalisasi `Vbg0` | `:457`, `:468`, `:474` |

## Aktif jika

1. `aed.nml` → `&aed_models` memuat `'aed_methane_bubbles'`.
2. Hook `calculate_column` (`aed_methane_bubbles.F90:97`) memanggil `aed_calculate_column_bubbles` (`:399`) tiap langkah kolom (`glm_aed.F90:1310`; jalur zona `:1369`; dispatcher `aed_common.F90:455-469`).
3. `CH4_ch4_ebb_dsfv` tersedia dari `aed_methane` (`aed_methane.F90:837`) dan dicari di `:297`; tanpa modul `aed_methane`, nilai sumber menjadi nol atau variabel tidak ditemukan.
4. Variable lingkungan `temperature`, `density`, `depth`, `layer_area`, `layer_ht`, `air_pres` tersedia dari GLM (`:302-311`).
5. `diag_level > 0` hanya menggerbangi diagnosa `ch4_sed`, `Vab`, dan `bNumb` (`:462`, `:478-485`, `:504-511`); perhitungan tetap berjalan.

## Contoh konfigurasi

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
/

&aed_methane_bubbles
    nradius = 1
    minR = 1.0
    maxR = 5.0
    diag_level = 10
/
```

Syarat variabel yang dirujuk:

- `CH4_ch4_ebb_dsfv` berasal dari `aed_methane` (`aed_methane.F90:384-385`, ditulis `:837`); nilai sumber `m_btmbflux(4)` dibaca di `aed_methane_bubbles.F90:459`.
- `OXY_oxy`, `CAR_pCO2`, `CAR_pH`, `CH4_ch4` dicari di `:292-295`; disediakan `aed_oxygen`, `aed_carbon`, `aed_methane`.
- `air_pres`, `temperature`, `density`, `depth`, `layer_area`, `layer_ht`, `delzBlueIce`, `delzWhiteIce` disediakan GLM (`:302-311`).
- `m_Rb0` dibentuk dari `nradius`, `minR`, `maxR` (`:326-330`); lihat kartu `nradius`.

## Rumus

```text
airpres = _STATE_VAR_S_(id_airpres) * 100
pressure = airpres + dens * Gconst * depth

m_btmbflux(4, icol) = _DIAG_VAR_(id_btmb_ch4_3d) * 1e-3
m_btmbflux(1, icol) = 0.15 * m_btmbflux(4, icol)

untuk setiap rIndx dan icol:
    rr   = m_Rb0(rIndx)
    wb   = CalcBuoyantVelocity(rr, vsc/dens)
    Vab(rIndx, icol) = wb
    tmp1 += (pressure*rr + 2*gama) * wb
    Vbg0(g, rIndx, icol) = m_btmbflux(g, icol) * (pressure*rr + 2*gama)
    Vbg0(g, rIndx, icol) /= (tmp1 + inft)

untuk bNumb:
    pressure = airpres + dens * Gconst * depth + 2*gama/rr
    bNumb(rIndx, icol) = 0.75*R*temp/(Pi*pressure*rr^3) * sum_g(Vbg0(g,rIndx,icol))
```

| Simbol | Arti | Satuan di kode |
|---|---|---|
| `m_btmbflux(4)` | flux gelembung CH4 dari diagnostik `CH4_ch4_ebb_dsfv`; `1e-3` mengubah mmol ke mol | mmol/m2/s pada diagnostik; mol/m2/s setelah `:459` |
| `m_btmbflux(1)` | flux gelembung N2; ditetapkan 15% dari flux CH4 | mol/m2/s (`:460`) |
| `Vbg0` | sebaran awal gas per kelas radius; komentar `:444` menulis `umol/(m3*mm)` | mengikuti komentar (`:444`) |
| `pressure` | tekanan air | Pa (`:455`, `:496`) |
| `rr` | radius gelembung dari `m_Rb0` | meter (`:465`, `:495`) |
| `wb` | kecepatan naik gelembung | m/s (`:466`, `:801`) |
| `gama` | tegangan permukaan | N/m (`:451`) |
| `temp` | suhu air | Kelvin (`:449`, `:489`) |
| `R` | konstanta gas 8.314462175 | `:117` |
| `inft` | `1.d-30` | `:111` |

Diagnosa: `ch4_sed` = `m_btmbflux(4) * secs_per_day * sumAz * 1000` (`:462`); `Vab` = `Vab(r,locIndx)` (`:482`); `bNumb` = `bNumb(r,locIndx)` (`:508`).

## Pemakai dalam modul yang sama

| Nilai | Dipakai | Lokasi |
|---|---|---|
| `Vbg0` | nilai awal `Vbg` tiap lintasan gelembung | `aed_methane_bubbles.F90:571` |
| `Vbg0` | inisialisasi `Cbg` untuk lapisan sebelumnya | `:556-558` |
| `Vbg0` | `exlayer` pada perhitungan pertukaran antarlapisan | `:655` |
| `Vab` | konversi `exlayer` menjadi perubahan gas | `:655`, `:657` |
| `Vab` | diagnosa kecepatan per kelas radius | `:482` |
| `bNumb` | pengali `ndm(g)` saat memperbarui `Vbg(g)` | `:625` |
| `m_btmbflux` | kondisi sumber nol dan kontribusi `m_gasExchange` | `:550-554` |

Tidak ada salinan rumus ini di modul `aed_water` lain.

## Opsi yang tersedia

Tidak ada parameter pemilih mode. Parameter yang memengaruhi hasil:

| Parameter | Default | Dipakai |
|---|---:|---|
| `nradius` | 1 (`:209`) | jumlah kelas radius di loop `:464`, `:494` |
| `minR`, `maxR` | 1.0, 5.0 (`:210-211`) | membentuk `m_Rb0` (`:326-328`) |
| `diag_level` | 10 (`:101`) | gerbang diagnosa `ch4_sed`, `Vab`, `bNumb` (`:462`, `:478-485`, `:504-511`); perhitungan tetap jalan |
| `air_pres` (GLM) | dari driver | sumber `airpres` (`:432`) |

## Menambahkan opsi

Bagian ini belum memiliki pemilih rumus. Contoh mengubah komposisi gas gelembung:

1. Ubah penetapan `m_btmbflux(4)` atau `m_btmbflux(1)` di `aed_methane_bubbles.F90:459-460`, atau tambahkan parameter baru di namelist `aed_methane_bubbles` (`:209-216`) dan field di `aed_bubbles_data_t` (`:85-88`).
2. Jika menambah gas baru, perbarui `NGAS` (`:151`), kode/`gasname` (`:150`, `:248`), serta fungsi gas terkait (`CalcHenrySolubility`, `CalcGasDiffusivityInWater`, `CalcSchmidtNumber`, `SELECT CASE` di `:606-622`).
3. Jika mengubah sebaran radius, ubah perhitungan `Vbg0` atau `bNumb` (`:464-474`, `:494-499`).
4. Tetapkan simulasi, jalankan, dan periksa diagnosa `ch4_sed`, `Vab_<r>`, `bNumb_<r>`.
5. Perbarui tabel "Opsi yang tersedia" pada kartu ini.

## Catatan implementasi

- **Hanya dua gas yang diberi sumber.** `m_btmbflux` diinisialisasi nol (`:440`), lalu hanya indeks 4 (CH4) dan 1 (N2) yang diisi (`:459-460`); indeks 2 (O2) dan 3 (CO2) tetap nol.
- **Rasio N2 tetap.** `m_btmbflux(1) = 0.15 * m_btmbflux(4)` ditulis langsung di `:460`; tidak ada parameter namelist untuk mengubah rasio.
- **Label satuan `air_pres`.** `:432` mengalikan `_STATE_VAR_S_(id_airpres)` dengan 100 dan komentarnya menyebut konversi hPa ke Pa, sedangkan GLM mendaftarkan `air_pres` dengan satuan `Pa` (`glm_aed.F90:266`). Perlu dicek apakah nilai GLM memang Pa atau hPa.
- **`bNumb` dihitung berulang di loop gas.** Baris `:498-499` berada di dalam `do g=1, NGAS` (`:497-500`), padahal ekspresinya memakai `sum(Vbg0(:,rIndx,icol))` yang tidak bergantung pada `g`; nilai akhirnya sama, tetapi perhitungan diulang `NGAS` kali.
- **Suhu awal tidak dibatasi di loop pertama.** Loop `:449` memakai `_STATE_VAR_(id_temp) + 273.15` tanpa `MAX(..., T0)`, berbeda dengan loop `:489`, `:521`, dan `:586`. Nilai suhu beku ke bawah masuk langsung ke `CalcDynamicViscosity` dan `CalcSurfaceTension`.
- **Tekanan berbeda antara `Vbg0` dan `bNumb`.** `Vbg0` memakai `pressure = airpres + dens*Gconst*depth` (`:455`), sedangkan `bNumb` memakai tekanan yang ditambah suku Laplace `2*gama/rr` (`:496`).
- **`m_btmbflux` bergantung pada diagnostik modul lain.** Sumbernya `CH4_ch4_ebb_dsfv` (`:459`) yang didaftarkan dan ditulis `aed_methane` (`aed_methane.F90:384-385`, `:837`); tanpa `aed_methane`, sumber tidak memiliki nilai.

## Lokasi kode

| Bagian | Lokasi |
|---|---|
| Definisi diagnostik dan pencarian variabel | `aed_methane_bubbles.F90:258-264`, `:268`, `:297`, `:302-311` |
| Awal rutin kolom dan `airpres` | `:399-440` |
| Loop sumber `m_btmbflux`, `Vbg0`, `Vab` | `:447-476` |
| Diagnosa `Vab` | `:478-485` |
| Perhitungan `bNumb` | `:487-511` |
| `m_btmbflux` dipakai untuk jalur tanpa gelembung | `:550-554` |
| `Vbg0` untuk inisialisasi lintasan | `:556-558`, `:571` |
| `Vbg0` dan `Vab` pada `exlayer` | `:654-658` |
| `bNumb` pada update `Vbg` | `:625` |
| Hook dan dispatcher kolom | `aed_methane_bubbles.F90:97`; `aed_common.F90:455-469` |
| Pemanggil driver | `glm_aed.F90:1310`, `:1369` |
| Nama model dan prefix | `aed_water.F90:110` |
