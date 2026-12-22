# `nradius` — grid radius gelembung dan langkah waktu internal

> Sumber: `libaed-water` commit `86b892e30c81b297ed40fb59f41d57badaf07b6f`. Nomor baris mengacu pada commit tersebut dan dapat berubah pada commit lain.

Modul `aed_methane_bubbles` memakai daftar radius gelembung untuk menghitung gerakan dan pertukaran gas gelembung. Parameter `nradius`, `minR`, dan `maxR` membentuk array `m_Rb0` dan `tdelta` di `aed_define_bubbles`. Bagian ini tidak memiliki pemilih mode; semuanya ditentukan parameter namelist.

## Peta

```mermaid
flowchart TD
    A["aed.nml blok aed_methane_bubbles: nradius, minR, maxR, diag_level"] --> B["aed_define_bubbles — aed_methane_bubbles.F90:189"]
    B -- sekali saat simulasi mulai --> C["baca namelist :223; NRLAYER = nradius :230; alokasi id_Cbg/id_bsolu/id_Vab/id_bNumb :236-243; alokasi data%m_Rb0(NRLAYER+1) :315; panggil InitializeBubbleStateVariables :317"]
    C --> D["dr = (maxR - minR) / NRLAYER :326; m_Rb0(k) = minR + dr*(k-1) :327; m_Rb0 = 1e-3 * m_Rb0 :328; rratio = minR / 0.1 :329; tdelta = 2 / (0.1418*rratio^2 + 0.05579*rratio + 0.7794) :330"]
    D --> E["aed_calculate_column_bubbles — aed_methane_bubbles.F90:399"]
    E --> F["loop rIndx = 1..NRLAYER+1 :464, :494, :561, :650; rr = data%m_Rb0(rIndx) :465, :495, :570"]
    F --> G["rr dipakai untuk tekanan, kecepatan naik, bNumb, pertukaran gas :466-499, :573-640"]
    G --> H["tdelta dipakai untuk update Vbg :625, radius :631, posisi :633"]
```

## Istilah yang digunakan

| Istilah | Arti | Di kode |
|---|---|---|
| `nradius` | jumlah selang kelas radius gelembung; default 1 | `aed_methane_bubbles.F90:209` |
| `minR`, `maxR` | batas bawah dan atas radius gelembung dalam mm | `:210-211` |
| `NRLAYER` | salinan `nradius` yang dipakai sebagai ukuran array | `:230` |
| `m_Rb0` | daftar radius awal gelembung dalam meter; ukuran `NRLAYER+1` | `:315`, `:327-328` |
| `rratio` | rasio `minR / 0.1` (keduanya dalam mm) | `:329` |
| `tdelta` | langkah waktu internal model gelembung (s) | `:182`, `:330` |
| `rIndx` | indeks kelas radius, 1 sampai `NRLAYER+1` | `:464`, `:561` |

## Aktif jika

1. `aed.nml` → `&aed_models` memuat `'aed_methane_bubbles'` (prefix `BUB` di `aed_water.F90:110`).
2. Saat startup, hook `define` (`aed_methane_bubbles.F90:91`) memanggil `aed_define_bubbles`.
3. Tiap langkah, driver memanggil dispatcher `aed_calculate_column` (`glm_aed.F90:1310`; jalur zona `:1369`) yang menjalankan hook `calculate_column` (`aed_methane_bubbles.F90:97`) → `aed_calculate_column_bubbles` (`:399`).
4. `diag_level > 0` hanya menggerbangi pendaftaran diagnostik (`:266-288`); perhitungan gelembung tetap berjalan tanpa diagnostik.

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

- `OXY_oxy`, `CH4_ch4`, `CH4_ch4_ebb_dsfv` dicari di `aed_methane_bubbles.F90:292-297`; disediakan `aed_oxygen`, `aed_carbon`, dan `aed_methane`.
- `CAR_pCO2`, `CAR_pH` dicari di `:294-295`; disediakan `aed_carbon`.
- Variabel lingkungan `pressure`, `air_pres`, `temperature`, `col_depth`, `density`, `layer_ht`, `layer_area`, `depth`, `delzBlueIce`, `delzWhiteIce` disediakan GLM (`:302-311`).

## Rumus

```text
dr       = (maxR - minR) / nradius

m_Rb0(k) = 1e-3 * (minR + dr * (k - 1)),   k = 1 .. nradius + 1

rratio   = minR / 0.1

tdelta   = 2 / (0.1418*rratio^2 + 0.05579*rratio + 0.7794)
```

| Simbol | Arti | Satuan di kode |
|---|---|---|
| `minR`, `maxR` | batas radius dari namelist | mm (`:210-211`) |
| `dr` | jarak antar kelas radius | mm (`:326`) |
| `m_Rb0` | radius awal tiap kelas | meter (`:327-328`) |
| `rratio` | rasio radius minimum terhadap 0.1 | tanpa satuan (`:329`) |
| `tdelta` | langkah waktu internal gelembung | detik (`:182`, `:330`) |

`m_Rb0` berisi `nradius + 1` nilai karena memuat kedua batas. Nilai `minR` dan `maxR` dikonversi dari mm ke meter pada `:328`; `rratio` dihitung dari `minR` dalam mm pada `:329`.

## Pemakai parameter

| Nilai | Dipakai | Lokasi |
|---|---|---|
| `NRLAYER` | ukuran array gelembung dan batas loop | `:236-243`, `:270-286`, `:464`, `:561`, `:650` |
| `m_Rb0` | radius acuan tiap kelas di rutin kolom | `:465`, `:495`, `:570` |
| `tdelta` | update `Vbg`, radius, dan posisi gelembung | `:625`, `:631`, `:633` |

## Opsi yang tersedia

Tidak ada parameter pemilih mode. Parameter yang memengaruhi grid:

| Parameter | Default | Dipakai |
|---|---:|---|
| `nradius` | 1 (`:209`) | jumlah selang radius; `NRLAYER` (`:230`), ukuran array (`:236-243`, `:315`) |
| `minR` | 1.0 (`:210`) | `dr` (`:326`), `rratio` (`:329`) |
| `maxR` | 5.0 (`:211`) | `dr` (`:326`) |
| `diag_level` | 10 (`:101`) | gerbang diagnostik (`:266-288`); `id_bsolu`, `id_bDiff`, `id_schmidt`, `id_gas_ex` tetap didaftarkan (`:258-264`) |

## Menambahkan opsi

Bagian ini belum memiliki pemilih rumus grid. Contoh: menambahkan `radius_spacing_model`.

1. Tambahkan parameter di blok deklarasi `aed_methane_bubbles.F90:209-214` dan daftarkan di `NAMELIST /aed_methane_bubbles/` (`:216`).
2. Salin nilainya ke field baru `aed_bubbles_data_t` (`:85-88`) bila dipakai di luar `InitializeBubbleStateVariables`, atau gunakan langsung di subrutin itu (`:321-334`).
3. Ganti rumus `dr` atau `m_Rb0` di `:326-328` sesuai model; pertahankan ukuran `NRLAYER+1` karena loop memakai `1..NRLAYER+1` (`:464`, `:561`).
4. Tetapkan nilai di `&aed_methane_bubbles`, jalankan simulasi, dan periksa diagnostik `Vab_<r>` atau `bNumb_<r>`.
5. Perbarui tabel "Opsi yang tersedia" pada kartu ini.

## Catatan implementasi

- **Array berisi `nradius + 1` elemen.** Alokasi `m_Rb0(NRLAYER+1)` di `:315` dan loop `1..NRLAYER+1` di `:464`, `:561`, `:650`. Dengan default `nradius = 1`, terdapat dua radius: `minR` dan `maxR`.
- **`rratio` memakai `minR` dalam mm.** Konversi mm ke meter baru dilakukan untuk `m_Rb0` di `:328`, sedangkan `rratio = minR / 0.1` di `:329` memakai nilai namelist.
- **`tdelta` hanya bergantung pada `minR`.** Rumus `:330` memakai `rratio`; `maxR` tidak muncul. `tdelta` adalah langkah internal model gelembung (`:182`), bukan `dt_eff` milik driver.
- **Tidak ada validasi nilai.** `read` hanya memeriksa keberhasilan pembacaan namelist (`:223-227`). Nilai `nradius`, `minR`, dan `maxR` tidak dibatasi sebelum alokasi.
- **Pendaftaran diagnostik dibagi dua.** `id_bsolu`, `id_bDiff`, `id_schmidt`, dan `id_gas_ex` didaftarkan tanpa syarat `diag_level` (`:258-264`); `Vab`, `bNumb`, `Cbg`, dan `bubble_fluxes` didaftarkan di dalam `IF (diag_level>0)` (`:266-288`). Alasannya dicatat pada komentar `:250-257`.
- **Parameter tautan tidak terpakai.** `ch4_btmb_target_variable` dideklarasikan (`:214`) dan masuk namelist (`:216`) tetapi tidak dibaca atau disimpan. `ch4_diss_target_variable` dicari ID-nya (`:298`) ke `data%id_ch4_diss_target` (`:76`) tetapi ID itu tidak dipakai setelahnya.
- **Fungsi jumlah gelembung tidak dipanggil.** `GetBubbleAmount` didefinisikan di `:999-1012`, tetapi jumlah gelembung dihitung langsung sebagai `bNumb` di `:498-499`.

## Lokasi kode

| Bagian | Lokasi |
|---|---|
| Namelist dan default `nradius`, `minR`, `maxR` | `aed_methane_bubbles.F90:209-216` |
| Pembacaan namelist dan `NRLAYER` | `:223-230` |
| Alokasi array dan pemanggilan inisialisasi radius | `:236-243`, `:315-317` |
| Rumus `dr`, `m_Rb0`, `rratio`, `tdelta` | `:326-330` |
| Hook `define` dan `calculate_column` | `:91`, `:97` |
| Rutin kolom | `:399-729` |
| Pemakaian `m_Rb0` | `:465`, `:495`, `:570` |
| Pemakaian `tdelta` | `:625`, `:631`, `:633` |
| Dispatcher kolom | `aed_common.F90:455-469` |
| Pemanggil driver | `glm_aed.F90:1310`, `:1369` |
| Nama model dan prefix | `aed_water.F90:110` |
