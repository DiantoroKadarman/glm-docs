# `ch4_piston_model` — tukar gas metana air ↔ udara

> Sumber: `libaed-water` commit `86b892e30c81b297ed40fb59f41d57badaf07b6f`. Nomor baris bisa berubah di commit lain.

Rumus ini menghitung berapa banyak CH4 yang keluar dari air ke udara (atau sebaliknya) lewat permukaan, tiap detik. Analoginya: seperti fungsi `transfer()` yang dipanggil sekali per langkah waktu untuk lapisan paling atas.

## Peta

```mermaid
flowchart TD
    A["aed.nml — models = 'aed_methane'"] --> B["aed_define_methane (aed_methane.F90:114)"]
    B --> C["aed_calculate_surface_methane (aed_methane.F90:512)"]
    C --> D["ch4_piston_model — pilih rumus k (aed_util.F90:464)"]
    C --> E["ch4_schmidt_model — pilih rumus Schmidt (aed_util.F90:439)"]
    C --> F["FCH4 = kCH4 x (ch4 - CH4solub) — aed_methane.F90:613"]
    F --> G["flux lapisan permukaan (_FLUX_VAR_T_ :617)"]
    F --> H["diagnostik CH4_ch4_atm (:619)"]
```

## Istilah di kartu ini

| Istilah | Arti simpel | Di kode |
|---|---|---|
| piston velocity (`k`) | kecepatan gas menyeberang permukaan air | `kCH4`, satuan m/s |
| `ch4_piston_model` | sakelar pemilih **rumus** `k` | `aed_util.F90:464` |
| Schmidt number (`Sc`) | angka masukan buat rumus `k`; makin besar, gas makin lambat menyeberang. Nilainya dihitung dari suhu & garam | variabel `schmidt` |
| `ch4_schmidt_model` | sakelar pemilih **rumus** `Sc` | `aed_util.F90:439` |
| solubility (`CH4solub`) | konsentrasi CH4 saat air dan udara setimbang | `:610` |
| flux (`FCH4`) | banyaknya CH4 yang pindah per m² per detik | `:613` |

## Aktif kalau

1. `glm.nml` → `&wq_setup` mengaktifkan water quality (`wq_lib`, `wq_nml_file`).
2. `aed.nml` → `&aed_models` memuat `'aed_methane'`. Tanpa ini, `aed_define_methane` tidak pernah jalan.
3. **Tidak sedang ada es.** Driver memanggil permukaan hanya saat tidak ber-es (`glm_aed.F90:1485`), dan jalur API mengirim `doSurface = .NOT. ice` (`glm_api_aed.F90:730`, dipakai di `aed_api.F90:2060`).
4. Data angin tersedia. `wind_speed` disediakan GLM (`aed_methane.F90:438`, `glm_aed.F90:248`).

Tidak ada sakelar on/off di `aed_methane`. Selama modulnya ke-load, state `CH4_ch4` selalu didaftarkan (`:310-312`) dan rutin permukaan tidak punya early return. Jadi rumus ini **selalu dihitung** tiap langkah flux, kecuali saat es.

## Rumus

```text
FCH4 = kCH4 × (ch4 − CH4solub)
```

| Simbol | Arti | Satuan di kode |
|---|---|---|
| `ch4` | konsentrasi CH4 lapisan permukaan | `mmol C/m3` |
| `CH4solub` | konsentrasi CH4 saat setimbang dengan udara | `mmol C/m3` (lihat catatan) |
| `kCH4` | kecepatan transfer gas | `m/s` |
| `FCH4` | flux yang dihasilkan | `mmol C/m2/s` (komentar `:612`) |

Bagian-bagiannya:

- **`kCH4`** dihitung `aed_gas_piston_velocity` (`aed_util.F90:374-535`), dipanggil di `:586-588` dengan `ch4_piston_model` dan `ch4_schmidt_model`.
- **`CH4solub`** dari polinomial suhu + salinitas + tekanan parsial atmosfer (`:595-610`). `atm_ch4` default `1.76e-6` atm.
- **Angin** selalu dikoreksi ke tinggi 10 m (`windHt = 10`, `:546`); kecepatan aliran `vel` dipakai model tertentu, kalau tidak ada nilainya dipaksa `0.0001` (`:556-562`).

Tanda hasil: `FCH4 > 0` berarti air lebih pekat dari setimbang → CH4 keluar ke udara. State diturunkan lewat `_FLUX_VAR_T_(id_ch4) = -FCH4` (`:617`); driver membagi dengan tebal lapisan lalu menambahkannya ke lapisan permukaan (`glm_aed.F90:1489`, `aed_api.F90:2064`).

Diagnostik (hanya kalau `diag_level > 0`): `CH4_kCH4` (`m/s`, `:590-592`) dan `CH4_ch4_atm` (`mmol C/m2/d`, `:619`).

## Salinan kedua: `aed_carbon`

Rumus yang sama ada juga di `aed_calculate_surface_carbon` (`aed_carbon.F90:474-723`), bagian CH4 di `:682-721`.

| | `aed_methane` (utama) | `aed_carbon` (kembaran) |
|---|---|---|
| Fungsi | `aed_calculate_surface_methane:512` | `aed_calculate_surface_carbon:474` |
| Rumus | `:613` | `:712` |
| Nama state | `CH4_ch4` | `CAR_ch4` |
| Syarat jalan | `'aed_methane'` di `&aed_models` | `'aed_carbon'` di `&aed_models` **dan** `simCH4 = .true.` |
| Sakelar mati | tidak ada | `simCH4` default `.false.` (`:168`); rutin `RETURN` di `:506` |
| Schmidt | dari config (`:588`) | **hardcoded 5** (`:691-692`) |
| Piston | dari config | dari config (`:692`) |

Karena `simCH4` default `false`, contoh bawaan (`Woods`, `FCR`, `LakeAlexandrina`) yang mendaftarkan `'aed_carbon'` tanpa menulis `simCH4` **tidak menghitung CH4 sama sekali**. Parameter `ch4_*` di contoh itu hanya sisa konfigurasi.

⚠️ Kalau mengubah rumus, tentukan dulu modul mana yang dipakai config. Mengubah `aed_methane` tidak berpengaruh kalau simulasi memakai `aed_carbon`.

## Opsi yang sudah ada

`ch4_piston_model` → memilih rumus `kCH4`. Semua ada di `aed_util.F90:464-520`:

| Nilai | Rumus | Catatan |
|---:|---|---|
| 1 | Wanninkhof 1992 | default (`aed_methane.F90:148`) |
| 2 | Wanninkhof 2014 | |
| 3 | Ho 2011 | |
| 4 | Ho 2016 | butuh `vel` dan `depth` |
| 5 | Raymond & Cole 2001 | |
| 6 | Borge 2004 | butuh `vel` dan `depth` |
| 7 | Rosentreter 2016 (CO2) | butuh `vel` dan `depth` |
| 8 | Rosentreter 2016 (CH4) | butuh `vel` dan `depth` |
| 9 | Liss & Merlivat 1986 | |
| 10 | surface renewal | butuh `u_star` dan `Q_net`; dicari di `:369-372`, dipakai `:565-578` |

`ch4_schmidt_model` → memilih rumus bilangan Schmidt (`aed_util.F90:439-460`):

| Nilai | Rumus | Catatan |
|---:|---|---|
| 1 | polinomial O2 (salt 35) | |
| 2 | polinomial O2 | default internal `util` |
| 3 | polinomial O2 (knowledgebook) | |
| 4 | CH4 (Arianto Santoso) | |
| 5 | CH4 (Sturm 2014) | default metana (`aed_methane.F90:149`) |
| 6 | N2O (Sturm 2014) | |

**Jebakan:** kalau `LA > 0`, semua pilihan piston dan schmidt **dilewati** dan dipakai rumus berbasis luas danau (`aed_util.F90:417-427`). `LA` default `0.0` (`aed_methane.F90:180`).

## Cara menambah opsi

Contoh: mau `ch4_piston_model = 11`.

1. Tambah `CASE (11)` di `SELECT CASE (piston_model_l)` — `aed_util.F90:464-520`. Nilai `k_wind` di situ masih dalam cm/jam; konversi ke m/s otomatis di `:525`.
2. Tidak perlu parameter baru. `ch4_piston_model` sudah ada di namelist (`aed_methane.F90:208`) dan disimpan ke `data%` (`:268`).
3. Kalau rumus baru butuh masukan yang belum dikirim, ubah signature `aed_gas_piston_velocity` (`:374-375`) **dan** kedua pemanggilnya: `aed_methane.F90:586-588` dan `aed_carbon.F90:691-692`.
4. Tulis `ch4_piston_model = 11` di blok `&aed_methane`, jalankan, lalu cek output `CH4_kCH4`.
5. Perbarui tabel "Opsi yang sudah ada" di kartu ini.

Karena dua salinan memanggil fungsi `util` yang sama, piston model baru otomatis berlaku di `aed_carbon` juga. Yang tidak ikut: schmidt (`aed_carbon` hardcoded 5).

## Catatan untuk pengubah kode

Bukan tugas pembaca. Ini hal yang ketemu saat membaca kode, beserta cara mengeceknya kalau nanti rumusnya diubah.

- **Label satuan `CH4solub`** — komentar `:595` menulis `mol/L/atm`, padahal nilainya dipakai bersama `ch4` yang `mmol C/m3`. Hitungan cepat: pada 25 °C dan `atm_ch4 = 1.76e-6`, rumus `:610` menghasilkan ±0,0024, sedangkan nilai setimbang CH4 ±0,0025 `mmol/m3`. Angkanya sudah sesuai; cuma komentarnya yang menyesatkan. Kalau nanti rumus diubah, bandingkan hasil `CH4solub` dengan angka 25 °C itu.
- **`aed_carbon` pakai Schmidt 5 hardcoded** (`:691-692`), sedangkan `aed_methane` bisa diatur (`:588`). Mengubah `ch4_schmidt_model` tidak berpengaruh ke `aed_carbon`. Perlu diputuskan: disamakan atau dibiarkan.
- **`LA > 0`** mematikan pilihan piston dan schmidt tanpa peringatan (`aed_util.F90:417-427`). Kalau hasil tidak berubah setelah ganti mode, cek dulu nilai `LA`.
- **Piston model 10** butuh `u_star` dan `Q_net` dari driver (`aed_methane.F90:369-372`); kalau driver tidak mengirimnya, belum pernah dicoba.

## Apakah rumus ini final?

Tidak ada rumus yang "final". Yang stabil cuma tiga hal: nama parameter (`ch4_piston_model`), letak nilainya (`CH4_ch4`, `CH4_ch4_atm`), dan arti flux-nya. Isi rumus bisa berubah tiap rilis; commit `86b892e` adalah versi yang dipetakan di dokumen ini.

Bukti rumusnya memang pernah diubah: `aed_carbon.F90:689-690` mencatat Schmidt diganti dari 2 ke 5, dan ada komentar bahwa model Schmidt 4 dulu salah (`/600`) lalu diperbaiki di `aed_util.F90`.

Penulis yang tercatat di kode:

| Lokasi | Keterangan |
|---|---|
| `aed_methane.F90:583` | `Algorithm from Arianto Santoso <abs11@students.waikato.ac.nz>` untuk blok CH4 flux |
| `aed_carbon.F90:683` | komentar yang sama di salinan |
| `aed_util.F90:450` | `CASE(4)` Schmidt CH4 dari Arianto Santoso |
| `aed_carbon.F90:689-690` | catatan P. Huang: Schmidt diganti 2 → 5, model 4 diperbaiki |

## Lokasi kode

| Bagian | Lokasi |
|---|---|
| Namelist `&aed_methane` | `aed_methane.F90:202-223` |
| Default `ch4_piston_model`, `ch4_schmidt_model`, `LA` | `:148-149`, `:180` |
| Registrasi state `CH4_ch4` | `:310-312` |
| Rutin permukaan (metana) | `:512-623` |
| Rumus flux | `:613` |
| Salinan rutin permukaan (karbon) | `aed_carbon.F90:474-723`, CH4 di `:682-721` |
| Fungsi piston velocity | `aed_util.F90:374-535` |
| Pemanggil dispatcher | `glm_aed.F90:1485-1490`, `aed_api.F90:2060-2065` |
| Syarat es | `glm_aed.F90:1485`, `glm_api_aed.F90:730` |
