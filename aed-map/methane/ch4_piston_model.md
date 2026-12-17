# `ch4_piston_model` — tukar gas metana air ↔ udara

> Sumber: `libaed-water` commit `86b892e30c81b297ed40fb59f41d57badaf07b6f`. Nomor baris mengacu pada commit tersebut dan dapat berubah pada commit lain.

Modul `aed_methane` menghitung pertukaran CH4 pada batas air–udara. Hasilnya ditambahkan sebagai flux pada lapisan permukaan dan diintegrasikan oleh driver. Pemilihan rumus kecepatan transfer gas dilakukan melalui parameter `ch4_piston_model`.

## Peta

```mermaid
flowchart TD
    A["aed.nml blok aed_methane: ch4_piston_model, ch4_schmidt_model, LA"] --> B["aed_define_methane — aed_methane.F90:114 baca setelan"]
    B -- sekali saat simulasi mulai --> C["data%ch4_piston_model — aed_methane.F90:268; data%ch4_schmidt_model — :269; data%LA — :298"]
    C --> D["aed_calculate_surface_methane — aed_methane.F90:512 dipanggil tiap langkah flux"]
    D --> E["baca masukan: wind — aed_methane.F90:547; windHt = 10 — :546; temp — :548; salt — :549; depth — :550"]
    E --> F["kCH4 = aed_gas_piston_velocity(...) — aed_methane.F90:586"]
    F --> G["masuk fungsi aed_gas_piston_velocity — aed_util.F90:374"]
    G --> H{"LA > 0 ? — aed_util.F90:417"}
    H -- tidak --> I["SELECT CASE (schmidt_model_l) — aed_util.F90:439 hasil: variabel schmidt"]
    I --> J["SELECT CASE (piston_model_l) — aed_util.F90:464 rumus memakai schmidt"]
    H -- ya --> K["k_wind = 2.51 + 1.48*windsp + 0.39*windsp*log10(LA) — aed_util.F90:427"]
    J --> L["k_wind = k_wind / 3.6e5 — aed_util.F90:525 satuan cm/jam ke m/s"]
    K --> L
    L --> M["aed_gas_piston_velocity = k_flow + k_wind — aed_util.F90:533"]
    M --> N["kembali ke pemanggil: kCH4 — aed_methane.F90:586"]
    N --> O["FCH4 = kCH4 x (ch4 - CH4solub) — aed_methane.F90:613 ch4 dari :552, CH4solub dari :610"]
    O --> P["_FLUX_VAR_T_(data%id_ch4) = -FCH4 — aed_methane.F90:617"]
    P --> Q["flux_atm(:)/dz(wlev) ditambahkan ke lapisan permukaan — glm_aed.F90:1489"]
```

## Istilah yang digunakan

| Istilah | Arti | Di kode |
|---|---|---|
| piston velocity (`k`) | kecepatan gas menyeberang permukaan air | `kCH4`, satuan m/s |
| `ch4_piston_model` | sakelar pemilih **rumus** `k` | `aed_util.F90:464` |
| Schmidt number (`Sc`) | angka masukan untuk rumus `k`; makin besar, gas makin lambat menyeberang. Nilainya dihitung dari suhu dan garam | variabel `schmidt` |
| `ch4_schmidt_model` | sakelar pemilih **rumus** `Sc` | `aed_util.F90:439` |
| solubility (`CH4solub`) | konsentrasi CH4 saat air dan udara setimbang | `:610` |
| flux (`FCH4`) | banyaknya CH4 yang pindah per m² per detik | `:613` |

## Aktif jika

1. `glm.nml` → `&wq_setup` mengaktifkan water quality (`wq_lib`, `wq_nml_file`).
2. `aed.nml` → `&aed_models` memuat `'aed_methane'`. Tanpa entri ini, `aed_define_methane` tidak dijalankan.
3. Tidak ada lapisan es. Driver memanggil dispatcher permukaan hanya saat `ice` bernilai salah (`glm_aed.F90:1485`; `glm_api_aed.F90:730` → `aed_api.F90:2060`).
4. Data angin tersedia. `wind_speed` disediakan GLM (`aed_methane.F90:438`; `glm_aed.F90:248`).

Modul ini tidak memiliki sakelar on/off. Selama modul dimuat, state `CH4_ch4` selalu didaftarkan (`:310-312`) dan rutin permukaan tidak memiliki early return. Rumus dihitung pada setiap langkah flux, kecuali saat es.

## Contoh konfigurasi

Tidak ada contoh `&aed_methane` di `glm-examples`. Contoh minimal:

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
    ch4_piston_model = 1
    ch4_schmidt_model = 5
    LA = 0.0
    atm_ch4 = 1.76e-6
    diag_level = 10
/
```

Syarat variabel yang dirujuk:

- `OXY_oxy` berasal dari `aed_oxygen`.
- `CAR_dic` berasal dari `aed_carbon`; DIC aktif secara default (`dic_initial = 1000.0`).
- `wind_speed` disediakan GLM dari data meteorologi.
- `LA > 0` mengaktifkan jalur rumus luas danau dan mengabaikan pilihan piston/Schmidt (lihat "Opsi yang tersedia").

## Rumus

```text
FCH4 = kCH4 x (ch4 - CH4solub)
```

| Simbol | Arti | Satuan di kode |
|---|---|---|
| `ch4` | konsentrasi CH4 lapisan permukaan | `mmol C/m3` |
| `CH4solub` | konsentrasi CH4 saat setimbang dengan udara | `mmol C/m3` (lihat "Catatan implementasi") |
| `kCH4` | kecepatan transfer gas | `m/s` |
| `FCH4` | flux yang dihasilkan | `mmol C/m2/s` (komentar `:612`) |

Bagian-bagian rumus:

- `kCH4` dihitung oleh `aed_gas_piston_velocity` (`aed_util.F90:374-535`), dipanggil pada `:586-588` dengan `ch4_piston_model` dan `ch4_schmidt_model`.
- `CH4solub` dihitung dari polinomial suhu, salinitas, dan tekanan parsial atmosfer (`:595-610`). Nilai default `atm_ch4` adalah `1.76e-6` atm.
- Kecepatan angin dikoreksi ke ketinggian 10 m (`windHt = 10`, `:546`). Kecepatan aliran `vel` dipakai oleh model tertentu; bila tidak tersedia, nilainya ditetapkan `0.0001` (`:556-562`).

Tanda hasil: `FCH4 > 0` berarti air lebih pekat daripada kondisi setimbang, sehingga CH4 keluar ke udara. State diturunkan melalui `_FLUX_VAR_T_(id_ch4) = -FCH4` (`:617`); driver membagi nilai dengan tebal lapisan lalu menambahkannya ke lapisan permukaan (`glm_aed.F90:1489`, `aed_api.F90:2064`).

Diagnostik yang ditulis bila `diag_level > 0`: `CH4_kCH4` (`m/s`, `:590-592`) dan `CH4_ch4_atm` (`mmol C/m2/d`, `:619`).

## Salinan kedua: `aed_carbon`

Rumus yang sama terdapat pada `aed_calculate_surface_carbon` (`aed_carbon.F90:474-723`), bagian CH4 di `:682-721`.

| Aspek | `aed_methane` (utama) | `aed_carbon` (salinan) |
|---|---|---|
| Fungsi | `aed_calculate_surface_methane:512` | `aed_calculate_surface_carbon:474` |
| Rumus | `:613` | `:712` |
| Nama state | `CH4_ch4` | `CAR_ch4` |
| Syarat jalan | `'aed_methane'` di `&aed_models` | `'aed_carbon'` di `&aed_models` **dan** `simCH4 = .true.` |
| Sakelar mati | tidak ada | `simCH4` default `.false.` (`:168`); rutin `RETURN` di `:506` |
| Rumus Schmidt | dari konfigurasi (`:588`) | ditetapkan langsung 5 (`:691-692`) |
| Rumus piston | dari konfigurasi | dari konfigurasi (`:692`) |

Karena `simCH4` bernilai `.false.` secara default, konfigurasi contoh (`Woods`, `FCR`, `LakeAlexandrina`) yang memuat `'aed_carbon'` tanpa menetapkan `simCH4` tidak menghitung CH4. Parameter `ch4_*` pada konfigurasi tersebut tidak berpengaruh.

Perubahan pada `aed_methane` tidak memengaruhi simulasi yang memakai `aed_carbon`.

## Opsi yang tersedia

`ch4_piston_model` memilih rumus `kCH4`. Semua opsi berada di `aed_util.F90:464-520`:

| Nilai | Rumus | Catatan |
|---:|---|---|
| 1 | Wanninkhof 1992 | default (`aed_methane.F90:148`) |
| 2 | Wanninkhof 2014 | |
| 3 | Ho 2011 | |
| 4 | Ho 2016 | memerlukan `vel` dan `depth` |
| 5 | Raymond & Cole 2001 | |
| 6 | Borge 2004 | memerlukan `vel` dan `depth` |
| 7 | Rosentreter 2016 (CO2) | memerlukan `vel` dan `depth` |
| 8 | Rosentreter 2016 (CH4) | memerlukan `vel` dan `depth` |
| 9 | Liss & Merlivat 1986 | |
| 10 | surface renewal | memerlukan `u_star` dan `Q_net`; dicari di `:369-372`, dipakai di `:565-578` |

`ch4_schmidt_model` memilih rumus bilangan Schmidt (`aed_util.F90:439-460`):

| Nilai | Rumus | Catatan |
|---:|---|---|
| 1 | polinomial O2 (salinitas 35) | |
| 2 | polinomial O2 | default internal `aed_util` |
| 3 | polinomial O2 (knowledgebook) | |
| 4 | CH4 (Arianto Santoso) | |
| 5 | CH4 (Sturm 2014) | default metana (`aed_methane.F90:149`) |
| 6 | N2O (Sturm 2014) | |

Bila `LA > 0`, seluruh pilihan piston dan Schmidt diabaikan dan rumus berbasis luas danau dipakai (`aed_util.F90:417-427`). Nilai default `LA` adalah `0.0` (`aed_methane.F90:180`).

## Aturan Menambahkan opsi

Contoh: menambahkan `ch4_piston_model = 11`.

1. Tambahkan `CASE (11)` pada `SELECT CASE (piston_model_l)` di `aed_util.F90:464-520`. Pada blok tersebut `k_wind` masih dalam cm/jam; konversi ke m/s dilakukan di `:525`.
2. Tidak diperlukan parameter baru. `ch4_piston_model` sudah terdaftar pada namelist (`aed_methane.F90:208`) dan disalin ke `data%` (`:268`).
3. Bila rumus memerlukan masukan baru, ubah signature `aed_gas_piston_velocity` (`:374-375`) dan kedua pemanggilnya (`aed_methane.F90:586-588`, `aed_carbon.F90:691-692`).
4. Tetapkan `ch4_piston_model = 11` pada blok `&aed_methane`, jalankan simulasi, dan periksa keluaran `CH4_kCH4`.
5. Perbarui tabel "Opsi yang tersedia" pada kartu ini.

Karena kedua implementasi memanggil fungsi yang sama, case piston baru berlaku juga untuk `aed_carbon`. Pengecualiannya adalah rumus Schmidt pada `aed_carbon`, yang ditetapkan langsung sehingga tidak mengikuti `ch4_schmidt_model`.

## Catatan implementasi

- **Label satuan `CH4solub`.** Komentar `:595` mencantumkan `mol/L/atm`, sedangkan nilai tersebut dipakai bersama `ch4` yang bersatuan `mmol C/m3`. Perhitungan pada 25 °C dengan `atm_ch4 = 1.76e-6` menghasilkan 0,0024; nilai setimbang CH4 sekitar 0,0025 `mmol/m3`. Angka yang dipakai konsisten dengan `mmol/m3`; komentar satuan merupakan sisa dokumentasi lama.
- **Rumus Schmidt pada `aed_carbon`.** Nilai `schmidt_model=5` ditetapkan langsung (`aed_carbon.F90:691-692`), berbeda dengan `aed_methane` yang mengikuti `ch4_schmidt_model` (`:588`). Parameter tersebut tidak berpengaruh pada jalur `aed_carbon`.
- **`LA > 0`.** Nilai ini mengabaikan pilihan piston dan Schmidt (`aed_util.F90:417-427`). Jika perubahan mode tidak mengubah hasil, periksa nilai `LA` terlebih dahulu.
- **Piston model 10.** Membutuhkan `u_star` dan `Q_net` dari driver (`aed_methane.F90:369-372`). Perilaku saat nilai tersebut tidak tersedia belum diuji.

## Lokasi kode

| Bagian | Lokasi |
|---|---|
| Namelist `&aed_methane` | `aed_methane.F90:202-223` |
| Default `ch4_piston_model`, `ch4_schmidt_model`, `LA` | `:148-149`, `:180` |
| Registrasi state `CH4_ch4` | `:310-312` |
| Rutin permukaan (metana) | `:512-623` |
| Rumus flux | `:613` |
| Rutin permukaan (karbon) | `aed_carbon.F90:474-723`, CH4 di `:682-721` |
| Fungsi piston velocity | `aed_util.F90:374-535` |
| Pemanggil dispatcher | `glm_aed.F90:1485-1490`, `aed_api.F90:2060-2065` |
| Syarat es | `glm_aed.F90:1485`, `glm_api_aed.F90:730` |
