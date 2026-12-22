# `CalcBuoyantVelocity` — kecepatan naik gelembung dan properti air

> Sumber: `libaed-water` commit `86b892e30c81b297ed40fb59f41d57badaf07b6f`. Nomor baris mengacu pada commit tersebut dan dapat berubah pada commit lain.

Modul `aed_methane_bubbles` menghitung kecepatan naik gelembung melalui `CalcBuoyantVelocity` (`aed_methane_bubbles.F90:797-813`). Nilainya dipakai untuk merakit flux gelembung awal dan menggerakkan gelembung dari dasar ke permukaan. Dua fungsi pendukung di modul yang sama menyediakan kekentalan air (`CalcDynamicViscosity`, `:708-718`) dan tegangan permukaan (`CalcSurfaceTension`, `:767-788`). Bagian ini tidak memiliki pemilih mode.

## Peta

```mermaid
flowchart TD
    A["aed.nml blok aed_methane_bubbles: nradius, minR, maxR, diag_level"] --> B["aed_define_bubbles — aed_methane_bubbles.F90:189"]
    B -- sekali saat simulasi mulai --> C["m_Rb0 dibentuk di InitializeBubbleStateVariables :321-330"]
    C --> D["aed_calculate_column_bubbles — aed_methane_bubbles.F90:399 via hook calculate_column :97"]
    D --> E["loop 1 :447-476: temp :449; vsc = CalcDynamicViscosity(temp) :450; gama = CalcSurfaceTension(temp) :451; dens :452; pressure :455"]
    E --> F["loop rIndx, rr = data%m_Rb0(rIndx) :464-465; wb = CalcBuoyantVelocity(rr, vsc/dens) :466"]
    F --> G["Vab(rIndx) = wb :467; tmp1 += (pressure*rr + 2*gama)*wb :468; Vbg0(g) = m_btmbflux(g)*(pressure*rr + 2*gama) :470; Vbg0 /= (tmp1 + inft) :474"]
    D --> H["loop lintasan :573-640: temp :586; dens :587; vsc :588; wb = CalcBuoyantVelocity(rr, vsc/dens) :589"]
    H --> I["pressure = airpres - dens*Gconst*pos + 2*gama/rr :592; dr_tmp2 = rr*dens*Gconst*wb/pr_tmp :630; pos += wb*tdelta :633"]
    F --> J["CalcBuoyantVelocity :797-813: vsc > 1e10 -> 1e-30 :804-805; x = G*r^3/vsc^2 :807; y = 10.82/x :808; wb = (2*r^2*G/(9*vsc))*(sqrt(y^2+2*y)-y) :809-810"]
```

## Istilah yang digunakan

| Istilah | Arti | Di kode |
|---|---|---|
| kecepatan naik gelembung | laju gelembung bergerak ke atas, m/s | `wb`, `Vab`, `CalcBuoyantVelocity` |
| kekentalan air | nilai kekentalan yang dihitung dari suhu | `vsc`, `CalcDynamicViscosity` |
| kekentalan kinematik | `vsc / dens`; dipakai sebagai masukan fungsi kecepatan | `:466`, `:589` |
| tegangan permukaan | nilai `gama` dari suhu; masuk tekanan gelembung dan `tmp1` | `gama`, `CalcSurfaceTension` |
| `Gconst` | percepatan gravitasi, 9.8 | `:114` |
| `inft` | angka sangat kecil `1.d-30` untuk menghindari pembagi nol | `:111` |
| `Vab` | diagnosa kecepatan gelembung per kelas radius | `:467`, `:482` |
| `Vbg0` | sebaran awal gas gelembung per kelas radius | `:470`, `:474`, `:571` |

## Aktif jika

1. `aed.nml` → `&aed_models` memuat `'aed_methane_bubbles'`.
2. Hook `calculate_column` (`aed_methane_bubbles.F90:97`) memanggil `aed_calculate_column_bubbles` (`:399`) tiap langkah kolom (`glm_aed.F90:1310`; jalur zona `:1369`; dispatcher `aed_common.F90:455-469`).
3. Fungsi dipanggil di dua loop rutin kolom: perakitan sumber gelembung (`:466`) dan lintasan gelembung (`:589`).
4. Variabel lingkungan `temperature`, `density`, `depth`, `layer_ht`, `layer_area`, `air_pres` tersedia dari GLM (`:302-311`).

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

- `temperature` disediakan GLM (`aed_methane_bubbles.F90:304`), dipakai untuk kekentalan dan tegangan permukaan (`:450-451`, `:588`, `:591`).
- `density` disediakan GLM (`:306`), dipakai untuk `vsc/dens` (`:466`, `:589`) dan tekanan (`:455`, `:592`).
- `OXY_oxy`, `CH4_ch4`, `CAR_pCO2`, `CAR_pH`, `CH4_ch4_ebb_dsfv` dicari di `:292-297`; disediakan `aed_oxygen`, `aed_carbon`, `aed_methane`.
- `m_Rb0` dibentuk dari `nradius`, `minR`, `maxR` di `:326-330`; lihat kartu `nradius`.

## Rumus

Kecepatan naik gelembung (`CalcBuoyantVelocity`, `:797-813`):

```text
jika vsc > 1e10:
    wb = 1e-30
selain itu:
    x  = Gconst * radius^3 / vsc^2
    y  = 10.82 / x
    wb = (2 * radius^2 * Gconst / (9 * vsc)) * (sqrt(y^2 + 2*y) - y)
```

Kekentalan air (`CalcDynamicViscosity`, `:708-718`):

```text
CalcDynamicViscosity = 2.414e-5 * (10.0 ** (247.8 / (temp - 140.0)))
```

Tegangan permukaan (`CalcSurfaceTension`, `:767-788`):

```text
r0 = 75.64e-3;  r25 = 71.97e-3;  r50 = 67.91e-3;  T0 = 273.15

jika temp < T0          : gama = r0
jika T0 <= temp < T0+25 : par = (temp - T0)/25
                          gama = r0*(1 - par) + r25*par
jika T0+25 <= temp < T0+50: par = (temp - T0 - 25)/25
                          gama = r25*(1 - par) + r50*par
selain itu              : gama = r50
```

| Simbol | Arti | Satuan di kode |
|---|---|---|
| `wb` | kecepatan naik gelembung | `m/s` (`:801`) |
| `radius` | radius gelembung, dari `m_Rb0` | meter (`:799`) |
| `vsc` | kekentalan dari `CalcDynamicViscosity`; di pemanggil yang dikirim adalah `vsc/dens` | `kg/s/m` pada komentar fungsi (`:711`); kinematik saat dipakai (`:466`) |
| `Gconst` | 9.8 | `m/s2` (`:114`) |
| `gama` | tegangan permukaan | `N/m` (`:770`) |
| `r0`, `r25`, `r50` | tegangan permukaan pada 0, 25, 50 °C | `N/m` (`:771`) |
| `temp` | suhu air Kelvin | Kelvin (`:521`, `:586`) |

## Pemakai dalam modul yang sama

| Tempat | Baris | Fungsi |
|---|---|---|
| Perakitan sumber gelembung awal | `aed_methane_bubbles.F90:466` | `wb = CalcBuoyantVelocity(rr, vsc/dens)`; `Vab` diisi `:467`; `tmp1` dan `Vbg0` memakai `wb` `:468-474` |
| Lintasan gelembung | `:589` | `wb` dipakai menghitung perubahan radius `:630` dan posisi `:633` |
| Fungsi `CalcPecletNumber` | `:943` | `wb = CalcBuoyantVelocity(radius,vsc)`; fungsi ini tidak dipanggil jalur aktif |
| Kekentalan di tiga loop | `:450`, `:490`, `:588` | `CalcDynamicViscosity(temp)` |
| Tegangan permukaan di tiga loop | `:451`, `:491`, `:591` | `CalcSurfaceTension(temp)` |

Tidak ada salinan rumus ini di modul `aed_water` lain.

## Opsi yang tersedia

Tidak ada parameter pemilih mode atau parameter namelist yang mengubah rumus kecepatan. Nilai yang memengaruhi hasil:

| Parameter | Default | Dipakai |
|---|---:|---|
| `nradius` | 1 (`:209`) | jumlah kelas radius; loop `rIndx` di `:464`, `:561` |
| `minR`, `maxR` | 1.0, 5.0 (`:210-211`) | membentuk `m_Rb0` (`:326-328`), yang menjadi `radius` |
| `diag_level` | 10 (`:101`) | gerbang diagnosa `Vab`/`bNumb`/`Cbg` (`:266-288`, `:478-485`); perhitungan `wb` tetap berjalan |

## Menambahkan opsi

Bagian ini belum memiliki pemilih rumus. Untuk mengganti salah satu fungsi:

1. Ubah rumus di `CalcBuoyantVelocity` (`:797-813`), `CalcDynamicViscosity` (`:708-718`), atau `CalcSurfaceTension` (`:767-788`).
2. Jika perlu parameter baru, deklarasikan di namelist `aed_methane_bubbles` (`:209-216`), tambahkan field di `aed_bubbles_data_t` (`:85-88`), dan salin nilainya di `aed_define_bubbles`.
3. Pertahankan satuan masukan `radius` dalam meter dan `temp` dalam Kelvin; pemanggil di `:466`, `:589`, `:450-451`, `:588`, `:591` memakai konvensi itu.
4. Tetapkan simulasi, jalankan, dan periksa diagnosa `Vab_<r>` atau `bNumb_<r>`.
5. Perbarui tabel "Opsi yang tersedia" dan kartu ini.

## Catatan implementasi

- **Pemanggil mengirim kekentalan kinematik.** `vsc` dihitung dari `CalcDynamicViscosity(temp)` (`:450`, `:490`, `:588`), lalu yang dikirim ke `CalcBuoyantVelocity` adalah `vsc/dens` (`:466`, `:589`). Komentar fungsi menulis `vsc` sebagai kekentalan kinematik (`:800`).
- **Batas `vsc > 1e10`.** Fungsi mengembalikan `1.e-30` (`:804-805`) alih-alih menghitung `x` dan `y`.
- **`CalcDynamicViscosity` adalah fungsi internal.** Definisi ada di dalam `aed_calculate_column_bubbles` (`CONTAINS`, `:707-718`), sehingga tidak bisa dipanggil dari subrutin lain di luar rutin itu.
- **Tegangan permukaan memakai tiga titik.** `CalcSurfaceTension` (`:767-788`) memakai interpolasi linear antara `r0`, `r25`, dan `r50`; di luar 0-50 °C dipakai nilai batas.
- **Fungsi `CalcPecletNumber` tidak dipanggil jalur aktif.** Fungsi itu memanggil `CalcBuoyantVelocity` (`:943`), tetapi jalur aktif menghitung `peclet`, `reynold`, dan `nusselt` inline di `:596-602`; `CalcBuoyantVelocity` sendiri tetap dipakai langsung di `:466` dan `:589`.

## Lokasi kode

| Bagian | Lokasi |
|---|---|
| Fungsi `CalcBuoyantVelocity` | `aed_methane_bubbles.F90:797-813` |
| Fungsi `CalcDynamicViscosity` (internal) | `:707-718` |
| Fungsi `CalcSurfaceTension` | `:767-788` |
| Konstanta `Gconst`, `inft` | `:111`, `:114` |
| Perakitan sumber gelembung awal | `:447-476` |
| Lintasan gelembung | `:573-640` |
| Pemakaian `wb` untuk `Vab`, `Vbg0`, radius, posisi | `:466-474`, `:589`, `:630`, `:633` |
| Hook dan dispatcher kolom | `aed_methane_bubbles.F90:97`; `aed_common.F90:455-469` |
| Pemanggil driver | `glm_aed.F90:1310`, `:1369` |
| Nama model dan prefix | `aed_water.F90:110` |
