# `ch4_oxic_prod` — produksi metana oksik

> Sumber: `libaed-water` commit `86b892e30c81b297ed40fb59f41d57badaf07b6f`. Nomor baris mengacu pada commit tersebut dan dapat berubah pada commit lain.

Modul `aed_methane` menambah flux CH4 berdasarkan GPP fitoplankton. Perhitungan berada di rutin yang sama dengan oksidasi (`aed_calculate_methane`), tetapi memakai sakelar sendiri. Tidak ada pemilih mode untuk bagian ini.

## Peta

```mermaid
flowchart TD
    A["aed.nml blok aed_methane: ch4_oxic_prod"] --> B["aed_define_methane — aed_methane.F90:114"]
    B -- sekali saat simulasi mulai --> C["cek data%ch4_oxic_prod > 0 — :249; simpan data%ch4_oxic_prod = ch4_oxic_prod — :300"]
    C --> D{"simoxicCH4 ? — :234, :249"}
    D -- benar --> E["aed_locate_variable('PHY_gpp') — :365; daftar diag CH4_ch4_oxic_prod — :423"]
    D -- salah --> F["produksi tidak dihitung — :499"]
    E --> G["aed_calculate_methane — aed_methane.F90:450 tiap lapisan air"]
    G --> H["gpp = _DIAG_VAR_(data%id_gpp) — :500"]
    H --> I["prodch4oxic = gpp x data%ch4_oxic_prod — :501"]
    I --> J["diag CH4_ch4_oxic_prod = prodch4oxic — :503"]
    I --> K["_FLUX_VAR_(id_ch4) += prodch4oxic / 86400 — :504"]
    K --> L["driver integrasi: cc = cc + dt_eff*flux_pel — glm_aed.F90:1060"]
```

## Istilah yang digunakan

| Istilah | Arti | Di kode |
|---|---|---|
| produksi oksik | produksi CH4 di bagian air yang mengandung oksigen | `prodch4oxic` |
| GPP | produksi primer kotor fitoplankton | `PHY_gpp`, variabel `gpp` |
| fitoplankton | modul `aed_phytoplankton` yang menyediakan `PHY_gpp` | `aed_phytoplankton.F90` |

## Aktif jika

1. `aed.nml` → `&aed_models` memuat `'aed_methane'`.
2. `simoxicCH4` bernilai benar. Nilai ini ditentukan di `:249` dari `data%ch4_oxic_prod > 0.0` (lihat "Catatan implementasi").
3. Fitoplankton aktif dan mendaftarkan `PHY_gpp`, yaitu saat `diag_level >= 2` di `aed_phytoplankton.F90:737-744`.
4. Dispatcher memanggil rutin kolom pada setiap lapisan air (`glm_aed.F90:1495`, `aed_api.F90:2071`).

Produksi oksik tidak bergantung pada `MOx_model` maupun oksigen.

## Contoh konfigurasi


```text
&aed_models
    models = 'aed_oxygen',
             'aed_phytoplankton',
             'aed_carbon',
             'aed_methane',
/

&aed_methane
    ch4_initial = 4.5
    ch4_oxic_prod = 0.05
    methane_reactant_variable = 'OXY_oxy'
    ch4_oxid_target_variable = 'CAR_dic'
    MOx_model = 1
    ebb_model = 0
    diag_level = 10
/
```

Syarat variabel yang dirujuk:

- `OXY_oxy` berasal dari `aed_oxygen`.
- `CAR_dic` berasal dari `aed_carbon`, hanya ada bila DIC aktif (`dic_initial` terisi).
- `PHY_gpp` berasal dari `aed_phytoplankton`, didaftarkan bila `diag_level >= 2` di blok `&aed_phytoplankton` (default 10).

## Rumus

```text
prodch4oxic = gpp * ch4_oxic_prod
flux CH4   += prodch4oxic / 86400
```

| Simbol | Arti | Satuan di kode |
|---|---|---|
| `gpp` | GPP fitoplankton lapisan saat ini | `mmol C/m3/d` (`aed_phytoplankton.F90:744`) |
| `ch4_oxic_prod` | koefisien produksi | tanpa satuan di deklarasi |
| `prodch4oxic` | laju produksi | `mmol C/m3/d` |
| flux CH4 | tambahan flux pada lapisan | `mmol C/m3/s` setelah dibagi `86400` |

Diagnostik `CH4_ch4_oxic_prod` ditulis dalam basis per hari (`:503`) bila `diag_level > 0`. Pendaftarannya memerlukan `simoxicCH4` dan `diag_level > 0` (`:422-425`).

## Salinan kedua

Tidak ada. `aed_carbon` tidak memiliki perhitungan produksi oksik; pencarian `oxic_prod` di `aed_carbon.F90` tidak menemukan hasil.

## Opsi yang tersedia

| Parameter | Default | Dipakai |
|---|---:|---|
| `ch4_oxic_prod` | 0.05 (`aed_methane.F90:182`) | koefisien pengali GPP (`:501`) |

Sakelar yang ada hanya on/off (`> 0`), bukan pilihan mode.

## Menambahkan opsi

Bagian ini belum memiliki pemilih mode. Bila diperlukan, contohnya `ch4_oxic_prod_model`:

1. Tambahkan `INTEGER :: ch4_oxic_prod_model = 1` di blok deklarasi namelist (`aed_methane.F90:130-191`).
2. Tambahkan ke `NAMELIST /aed_methane/` (`:202-223`), salin ke `data%` (`:256-308`).
3. Tambahkan penyimpanan nilai dan pencarian variabel tambahan bila rumus baru memerlukannya (`:364-366`).
4. Ganti blok `:499-505` dengan percabangan berdasarkan `data%ch4_oxic_prod_model`; pertahankan pembagian `secs_per_day` saat flux ditulis.
5. Tetapkan nilainya di `&aed_methane`, jalankan simulasi, dan periksa keluaran `CH4_ch4_oxic_prod`.
6. Perbarui tabel "Opsi yang tersedia" pada kartu ini.

## Catatan implementasi

- **Urutan pemeriksaan `simoxicCH4`.** `data%ch4_oxic_prod > 0.0` diperiksa pada `:249`, sedangkan `data%ch4_oxic_prod = ch4_oxic_prod` baru dijalankan pada `:300`. Komponen `data%ch4_oxic_prod` belum diisi pada `:249`, sehingga `simoxicCH4` tidak ditentukan oleh parameter namelist `ch4_oxic_prod`.
- **Sumber `PHY_gpp`.** Variabel didaftarkan oleh `aed_phytoplankton` hanya bila `diag_level >= 2` (`aed_phytoplankton.F90:737-744`). Tanpa fitoplankton atau dengan `diag_level < 2`, `aed_locate_variable('PHY_gpp')` pada `:365` tidak menemukan variabel yang terisi oleh modul fitoplankton.
- **Satuan.** `ch4_oxic_prod` tidak dibagi `86400` saat disimpan (`:300`); pembagian dilakukan saat flux ditulis (`:504`). Diagnostik ditulis sebelum pembagian (`:503`), sehingga konsisten dengan label `mmol/m3/day`.
- **Posisi di rutin.** Blok produksi (`:499-505`) berjalan sesudah blok oksidasi (`:481-496`) pada rutin yang sama. `ch4oxidation` diinisialisasi nol di `:465`; blok produksi tidak memakainya.

## Lokasi kode

| Bagian | Lokasi |
|---|---|
| Namelist `&aed_methane` | `aed_methane.F90:202-223` |
| Default `ch4_oxic_prod` | `:182` |
| Penentuan `simoxicCH4` | `:249-253` |
| Penyimpanan `data%ch4_oxic_prod` | `:300` |
| Pencarian `PHY_gpp` | `:364-366` |
| Pendaftaran diagnostik | `:422-425` |
| Blok perhitungan | `:498-505` |
| Definisi `PHY_gpp` | `aed_phytoplankton.F90:737-744` |
| Dispatcher | `glm_aed.F90:1495`, `aed_api.F90:2071` |
