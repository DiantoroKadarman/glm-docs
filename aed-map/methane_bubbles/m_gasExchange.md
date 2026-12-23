# `m_gasExchange` — redistribusi gelembung dan flux CH4 keluar

> Sumber: `libaed-water` commit `86b892e30c81b297ed40fb59f41d57badaf07b6f`. Nomor baris mengacu pada commit tersebut dan dapat berubah pada commit lain.

Bagian akhir `aed_calculate_column_bubbles` mengumpulkan perubahan gas antarlapisan ke `m_gasExchange`, mengubahnya menjadi diagnostik `gas_exchange_Wch4`, dan menangani gelembung yang tertahan es. Rutin `aed_calculate_bubbles` kemudian menambahkan nilai tersebut ke flux CH4. Bagian ini tidak memiliki pemilih mode.

## Peta

```mermaid
flowchart TD
    A["aed.nml blok aed_methane_bubbles: nradius, minR, maxR, diag_level"] --> B["aed_define_bubbles — aed_methane_bubbles.F90:189"]
    B -- sekali saat simulasi mulai --> C["gasname :248; id_gas_ex :262-263; id_bubble_fluxes :284; id_ch4 :293; id_dz :307; id_area :308; id_ice_b/id_ice_w :310-311"]
    C --> D["aed_calculate_column_bubbles — aed_methane_bubbles.F90:399 lewat hook calculate_column :97"]
    D --> E["m_gasExchange = 0 :540; m_topbflux = 0 :541; loop layer :545: sumAz :548; m_dZw :549"]
    E --> F{"m_btmbflux(4,icol) < 1e-12 ? — :550"}
    F -- ya --> G["m_gasExchange(4,icol) += m_btmbflux(4,icol)*sumAz/m_Az(icol)/m_dZw :551; cycle :552"]
    F -- tidak --> H["m_topbflux += m_btmbflux(4,icol)*sumAz/topAz :554; Cbg :555-558; lintasan gelembung :561-640"]
    H --> I["loop ii = icol..top :644: exlayer :654-658; m_gasExchange(4,ii) += exlayer/m_dZw :666 atau exlayer*sumAz/m_Az(ii)/m_dZw :668-669"]
    G --> J["loop lapisan :686: m_topbflux -= m_gasExchange(4,locIndx)*m_dZw*m_Az(locIndx)/topAz :689-690; diag gas_ex(4) :691"]
    I --> J
    J --> K{"tebal es > 1e-4 ? — :694"}
    K -- ya --> L["diag gas_ex(4) += m_topbflux*1000*secs_per_day/m_dZw :698-699; m_topbflux = 0 :700"]
    K -- tidak --> M["lanjut"]
    L --> N["diag bubble_fluxes(4) = m_topbflux*1000*secs_per_day :704"]
    M --> N
    N --> O["aed_calculate_bubbles — aed_methane_bubbles.F90:381 lewat hook calculate :92: _FLUX_VAR_(id_ch4) += _DIAG_VAR_(id_gas_ex(4))/secs_per_day :393-394"]
    O --> P["driver integrasi: cc = cc + dt_eff*flux_pel — glm_aed.F90:1060"]
```

## Istilah yang digunakan

| Istilah | Arti | Di kode |
|---|---|---|
| `m_gasExchange` | perubahan gas per lapisan dari lintasan gelembung | `:421`, `:540`, `:551`, `:666`, `:668-669` |
| `m_topbflux` | sisa flux gelembung yang mencapai permukaan | `:423`, `:541`, `:554`, `:689-690` |
| `m_Az` | luas kumulatif dari lapisan dasar sampai lapisan tertentu | `:421`, `:524-525` |
| `topAz` | total luas kumulatif seluruh kolom | `:423`, `:533` |
| `m_dZw` | tebal lapisan; dipakai untuk mengubah per m2 menjadi per m3 | `:549`, `:648`, `:688` |
| `exlayer` | selisih gas gelembung yang melewati lapisan | `:427`, `:654-658` |
| `Vab` | kecepatan naik gelembung per kelas radius | `:422`, `:655`, `:657` |
| `gas_ex` | diagnostik pertukaran gas gelembung per lapisan | `id_gas_ex` (`:262-263`, `:691`) |
| `bubble_fluxes` | diagnostik flux gelembung di permukaan | `id_bubble_fluxes` (`:284`, `:704`) |

## Aktif jika

1. `aed.nml` → `&aed_models` memuat `'aed_methane_bubbles'`.
2. Hook `calculate_column` (`aed_methane_bubbles.F90:97`) memanggil `aed_calculate_column_bubbles` (`:399`) tiap langkah kolom (`glm_aed.F90:1310`; jalur zona `:1369`; dispatcher `aed_common.F90:455-469`).
3. Hook `calculate` (`aed_methane_bubbles.F90:92`) memanggil `aed_calculate_bubbles` (`:381`) untuk setiap lapisan (`glm_aed.F90:1495`; dispatcher `aed_common.F90:357-371`).
4. `CH4_ch4` dan `id_gas_ex(4)` tersedia; `id_gas_ex` didaftarkan tanpa gerbang `diag_level` (`:258-264`), `id_bubble_fluxes` di dalam `IF (diag_level>0)` (`:283-287`).
5. `delzBlueIce` dan `delzWhiteIce` tersedia dari GLM (`:310-311`) untuk pemeriksaan es.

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

- `CH4_ch4` dan `CH4_ch4_ebb_dsfv` berasal dari `aed_methane` (`aed_methane.F90:311-312`, `:384-385`) dan dicari di `aed_methane_bubbles.F90:293`, `:297`.
- `OXY_oxy`, `CAR_pCO2`, `CAR_pH` dicari di `:292`, `:294-295`; disediakan `aed_oxygen` dan `aed_carbon`.
- `temperature`, `pressure`, `density`, `depth`, `layer_ht`, `layer_area`, `air_pres`, `delzBlueIce`, `delzWhiteIce` disediakan GLM (`:302-311`).
- `m_btmbflux` dan `Vbg0` dibentuk di `:459-474`; lihat kartu `m_btmbflux`.

## Rumus

```text
m_gasExchange(:, :) = 0
m_topbflux = 0

untuk tiap lapisan icol:
  jika m_btmbflux(4, icol) < 1e-12:
      m_gasExchange(4, icol) += m_btmbflux(4, icol) * sumAz / m_Az(icol) / m_dZw
      lanjut ke lapisan berikutnya
  m_topbflux += m_btmbflux(4, icol) * sumAz / topAz

  untuk tiap hulu gelembung:
      exlayer = (Vbg0(4, rIndx, ii) - Cbg(4, rIndx, ii)) * Vab(rIndx, icol)       jika ii == 1
                (Cbg(4, rIndx, ii-1) - Cbg(4, rIndx, ii)) * Vab(rIndx, icol)     selain itu
      jika ii == icol:
          m_gasExchange(4, ii) += exlayer / m_dZw
      selain itu:
          m_gasExchange(4, ii) += exlayer * sumAz / m_Az(ii) / m_dZw

untuk tiap lapisan locIndx:
  m_topbflux = m_topbflux - m_gasExchange(4, locIndx)*m_dZw*m_Az(locIndx)/topAz
  gas_ex(4)  = m_gasExchange(4, locIndx) * 1000 * secs_per_day

jika delzBlueIce + delzWhiteIce > 1e-4:
    gas_ex(4) += m_topbflux * 1000 * secs_per_day / m_dZw   (lapisan top)
    m_topbflux = 0

bubble_fluxes(4) = m_topbflux * 1000 * secs_per_day

flux CH4 += gas_ex(4) / secs_per_day
```

| Simbol | Arti | Satuan di kode |
|---|---|---|
| `m_gasExchange` | perubahan gas per lapisan | nilai internal; diagnostik `gas_ex` dikali `1000 * secs_per_day` (`:691`) |
| `m_btmbflux(4)` | flux gelembung CH4 dari sumber | mol/m2/s setelah `:459` (`:459`) |
| `m_Az`, `topAz` | luas kumulatif dan total luas | m2 (`:524-525`, `:533`) |
| `m_dZw` | tebal lapisan | m (`:549`, `:567`) |
| `Vab` | kecepatan naik gelembung | m/s (`:467`, `:482`) |
| `gas_ex(4)` | diagnostik `BUB_gas_exchange_Wch4` | dikali `1000 * secs_per_day` saat ditulis (`:691`) |
| `bubble_fluxes(4)` | diagnostik `BUB_bub_fluxes_Wch4` | `m_topbflux * 1000 * secs_per_day` (`:704`) |

## Pemakai dalam modul yang sama

| Tempat | Baris | Fungsi |
|---|---|---|
| `aed_calculate_bubbles` | `aed_methane_bubbles.F90:381-396` | menambahkan `_DIAG_VAR_(id_gas_ex(4))/secs_per_day` ke `_FLUX_VAR_(id_ch4)` (`:393-394`) |
| `aed_calculate_column_bubbles` | `:685-704` | menghitung `m_topbflux`, menulis `gas_ex(4)`, menangani es, menulis `bubble_fluxes(4)` |
| `m_gasExchange` | `:540`, `:551`, `:666`, `:668-669` | akumulasi perubahan gas per lapisan |
| `m_topbflux` | `:554`, `:689-690`, `:700`, `:704` | sisa flux gelembung di permukaan |

`aed_calculate_benthic_bubbles` (`:734-753`) terdaftar sebagai hook `calculate_benthic` (`:93`), tetapi badannya kosong.

## Opsi yang tersedia

Tidak ada parameter namelist pemilih mode. Kondisi dan sakelar yang memengaruhi jalur:

| Kondisi | Efek |
|---|---|
| `m_btmbflux(4,icol) < 1e-12` (`:550`) | lapisan diberi kontribusi sumber langsung ke `m_gasExchange` lalu `cycle` (`:551-552`) |
| `delzBlueIce + delzWhiteIce > 1e-4` (`:694`) | `m_topbflux` dialihkan ke `gas_ex(4)` lapisan top sebagai CH4 terlarut (`:698-700`) |
| `diag_level > 0` | `Cbg` ditulis (`:677`) dan `bubble_fluxes(4)` didaftarkan/ditulis (`:284`, `:704`) |
| `diag_level` | `id_gas_ex` selalu didaftarkan (`:258-264`) dan ditulis (`:691`) |

## Menambahkan opsi

Bagian ini belum memiliki pemilih rumus. Contoh menambahkan ambang es sebagai parameter namelist:

1. Tambahkan parameter di blok namelist `aed_methane_bubbles.F90:209-216`.
2. Simpan nilainya di `aed_bubbles_data_t` (`:85-88`) dan salin di `aed_define_bubbles` (`:223-317`).
3. Ganti konstanta `1.0e-4` di `:694` dengan parameter tersebut.
4. Tetapkan simulasi, jalankan, dan periksa `BUB_gas_exchange_Wch4` serta `BUB_bub_fluxes_Wch4`.
5. Perbarui tabel "Opsi yang tersedia" pada kartu ini.

Untuk mengubah besaran yang dikeluarkan ke CH4, ubah `aed_calculate_bubbles` (`:393-394`) dan periksa kartu `ebb_model` untuk sisi `aed_methane`.

## Catatan implementasi

- **Urutan pemanggilan penting.** `aed_calculate_column_bubbles` menghitung `id_gas_ex(4)` (`:691`) pada tahap `aed_calculate_column` (`glm_aed.F90:1310`), lalu `aed_calculate_bubbles` menambahkannya ke flux pada loop kinetika tiap lapisan (`glm_aed.F90:1495`). Jika urutan tahap diubah, flux memakai nilai lama.
- **Hanya gas CH4 yang disalurkan ke `m_gasExchange`.** Loop lintasan memperbarui `Vbg` untuk semua gas (`:595-625`), tetapi akumulasi `m_gasExchange`, `m_topbflux`, `gas_ex`, dan `bubble_fluxes` memakai indeks 4 (`:551`, `:554`, `:655-669`, `:689-704`).
- **Lapisan dengan sumber kecil langsung dihitung.** Jika `m_btmbflux(4,icol) < 1e-12`, sumber masuk ke `m_gasExchange` lewat rumus `:551` dan lapisan tidak menjalankan lintasan gelembung (`cycle :552`).
- **`m_topbflux` memakai luas kumulatif.** `m_Az(locIndx)` adalah jumlah luas dari `bot` sampai `locIndx` (`:523-525`), `topAz` adalah jumlah seluruhnya (`:533`); rumus `:689-690` memakai rasio `m_Az(locIndx)/topAz`.
- **Pemeriksaan es memakai dua ketebalan.** Kondisi `_STATE_VAR_S_(id_ice_b) + _STATE_VAR_S_(id_ice_w) > 1.0e-4` (`:694`) memakai `delzBlueIce` dan `delzWhiteIce` (`:310-311`), lalu menambahkan `m_topbflux` ke `gas_ex(4)` lapisan `top` (`:698-699`).
- **Label satuan diagnostik masih placeholder.** Pendaftaran `gas_exchange_` memakai satuan `'unit'` (`:262-263`) dan `bub_fluxes_` memakai `'units/m2'` (`:284`); nilai yang ditulis sudah dikali `1000 * secs_per_day` (`:691`, `:704`).
- **`aed_calculate_benthic_bubbles` kosong.** Hook `calculate_benthic` (`:93`) mengarah ke rutin `:734-753` yang tidak mengisi apa pun.

## Lokasi kode

| Bagian | Lokasi |
|---|---|
| Deklarasi lokal `m_gasExchange`, `m_Az`, `Vab`, `m_topbflux` | `aed_methane_bubbles.F90:416-427` |
| Penghitungan `m_Az` dan `topAz` | `:516-533` |
| Inisialisasi dan loop `m_gasExchange` | `:540-558` |
| Perhitungan `exlayer` dan akumulasi `m_gasExchange` | `:644-680` |
| Update `m_topbflux`, `gas_ex(4)` | `:685-692` |
| Penanganan es | `:694-701` |
| Diagnostik `bubble_fluxes(4)` | `:704` |
| `aed_calculate_bubbles` | `:381-396` |
| Hook `calculate` dan `calculate_column` | `:92`, `:97` |
| Dispatcher dan pemanggil driver | `aed_common.F90:357-371`, `:455-469`; `glm_aed.F90:1310`, `:1369`, `:1495`, `:1060` |
| Nama model dan prefix | `aed_water.F90:110` |
