# Penjelasan Alur Konfigurasi dan Proses GLM-AED v4

> **Folder proyek:** `glm-aed/`

Dokumen ini menjelaskan bagaimana pengaturan dalam file `.nml` diteruskan ke bagian kode yang menjalankan simulasi. Untuk menemukan file sumber dengan cepat, gunakan `04-nml-to-code-map.md`.

## 1. Cara membaca `glm4.nml` dan `aed.nml`

### `glm4.nml`

`glm_init.c` membuka file utama dan membaca semua blok melalui parser C `libutil/src/namelist.c`:

```text
glm_main.c -> run_model() -> init_model() -> init_glm()
                                      -> open_namelist()
                                      -> get_namelist()
```

File default dicari berurutan sebagai `glm4.nml`, `glm3.nml`, lalu `glm2.nml` (kecuali nama file diberikan lewat `--nml`).

### `aed.nml`

`glm_init.c` membaca nama file `wq_nml_file`, tetapi isi `aed.nml` dibaca oleh driver Fortran sesuai `wq_lib`:

| `wq_lib` | Pembaca `aed.nml` | Pengatur perhitungan WQ |
| :--- | :--- | :--- |
| `"aed"` | `aed_init_glm()` di `GLM/src/glm_aed.F90` | `aed_do_glm()` -> `calculate_fluxes()` |
| `"api"` | `api_init_glm()` -> `aed_configure_models()` | `aed_run_model()` -> `aed_run_column()` di `libaed-api/src/aed_api.F90` |

Keduanya menggunakan model dari libaed-water dan libaed-benthic. Bedanya adalah file yang mengatur urutan kerjanya.

## 2. Istilah yang dipakai

- **Blok**: kelompok pengaturan seperti `&mixing` atau `&sediment`.
- **Parameter**: satu nama pengaturan di dalam blok, misalnya `benthic_mode`.
- **Mode**: parameter pilihan yang mengubah jalur perhitungan, misalnya `density_model` atau `outlet_type`.
- **Modul**: kode yang menjalankan pekerjaan tertentu, misalnya `glm_surface.c`.

## 3. `&glm_setup`: densitas dan lapisan danau

`max_layers` dan batas ketebalan mengatur pembentukan lapisan. `density_model` memilih cara menghitung densitas air: `0` memakai UNESCO dan `1` memakai TEOS. Densitas berpengaruh pada kestabilan kolom dan proses pencampuran.

```text
&glm_setup -> glm_init.c -> glm_util.c: calculate_density()
                       -> glm_layers.c: check_layer_thickness()
                       -> glm_model.c: pemilihan loop simulasi
```

Mulai dari `glm_init.c` untuk melihat nilai yang dibaca, lalu ikuti `calculate_density()` atau pengelolaan layer sesuai parameter yang diubah.

## 4. `&mixing`: pencampuran permukaan dan lapisan dalam

Koefisien angin, konveksi, geser, dan `surface_mixing` memengaruhi pencampuran lapisan atas. `deep_mixing` mengatur pencampuran lapisan dalam.

```text
&mixing -> glm_init.c
        -> glm_model.c: do_subdaily_loop()
        -> glm_mixer.c / glm_mixu.c: pencampuran permukaan
        -> glm_deep.c: do_dissipation() / do_deep_mixing()
        -> glm_layers.c: pemeriksaan layer
```

`deep_mixing = 1` memakai difusivitas konstan; `deep_mixing = 2` menghitung difusivitas berdasarkan energi dan kestabilan air.

## 5. `&time`, `&morphometry`, dan `&init_profiles`: awal simulasi

Ketiganya menentukan kapan simulasi berjalan, bentuk danau, dan kondisi awalnya:

- `&time`: tanggal awal/akhir dan langkah waktu.
- `&morphometry`: hubungan elevasi, luas, dan volume danau.
- `&init_profiles`: profil suhu, salinitas, kualitas air, atau file restart awal.

```text
&time -> init_time() -> glm_model.c
&morphometry -> create_lake() -> glm_layers.c / glm_flow.c
&init_profiles -> initialise_lake() -> Lake[] dan konsentrasi WQ
```

Jika simulasi dimulai dari restart, lanjutkan tracing ke `glm_restart.c`.

## 6. `&meteorology`, `&fetch`, dan `&bird_model`: cuaca dan radiasi

Data meteorologi dibaca dari file input, lalu dipakai untuk menghitung panas permukaan dan pencampuran. `fetch_sw` memakai arah angin dan panjang fetch untuk memperkirakan pengaruh angin pada danau.

```text
&meteorology / &fetch / &bird_model
 -> glm_init.c -> glm_input.c
 -> read_sub_daily_met()
 -> glm_surface.c: do_surface_thermodynamics()
```

`&bird_model` mengatur model iradiasi matahari Bird & Hulstrom, bukan populasi burung. Perhitungannya melalui `calc_bird()` di `glm_bird.c` ketika `rad_mode` 3, 4, atau 5.

## 7. `&light`: penetrasi cahaya dan umpan balik biologis

`light_mode`, `n_bands`, `light_extc`, `energy_frac`, dan `Kw` mengatur distribusi cahaya. GLM menghitung cahaya dalam kolom air; AED kemudian dapat memakai PAR dan panjang gelombang lain untuk menghitung reaksi organisme.

```text
&light -> glm_init.c -> glm_surface.c / glm_model.c
       -> glm_api_aed.F90 atau glm_aed.F90 -> modul AED
```

Jika `bioshade_feedback` aktif, perubahan biomassa dari AED dapat mengubah koefisien pemadaman dan cahaya pada langkah GLM berikutnya.

## 8. `&sediment`: benthic mode, zona, dan panas dasar

`benthic_mode` mengatur **di mana dan bagaimana pertukaran sedimen–air dihitung**, misalnya pelepasan nutrien atau konsumsi oksigen oleh sedimen. *Benthic* berarti berkaitan dengan dasar perairan; *flank* adalah lereng dasar danau yang bersentuhan dengan lapisan air di atas lapisan paling bawah.

| Nilai | Artinya | Cara kerjanya pada jalur `wq_lib = 'api'` |
|---|---|---|
| `0` | Dasar paling bawah saja | Proses benthic dihitung hanya pada lapisan air paling bawah; lereng pada lapisan atas tidak ikut mendapat perhitungan benthic. |
| `1` | Dasar dan lereng, tanpa zona sedimen terpisah | Proses benthic dihitung di lapisan paling bawah dan pada lereng lapisan atas. Pengaruh pada lapisan atas dibobot menurut luas kontak sedimen–air. Tidak ada state sedimen tersendiri per zona seperti pada mode 2. |
| `2` | Dasar/lereng dibagi menjadi zona sedimen | Menggunakan `n_zones` dan `zone_heights`. Kondisi air diagregasikan untuk setiap zona, proses benthic dihitung per zona, lalu pengaruhnya didistribusikan kembali ke lapisan air terkait. |
| `3` | Mode zona dengan proses tepian basah/kering | Seperti mode 2, ditambah pemanggilan proses riparian (tepian danau) dan proses kering ketika zona hampir tidak terendam, sesuai dukungan modul AED. |

Angka ini memilih cara pemodelan, bukan tingkatan kualitas. Mode 0 **tidak mematikan seluruh proses sedimen**. Zona sedimen juga berbeda dari lapisan air: zona membagi dasar/lereng menurut elevasi dan memiliki state benthic sendiri.

Dasar penjelasan ini adalah kode sumber di `glm-aed/glm-source/`:

- `GLM/src/glm_init.c:579`: membaca `benthic_mode`, `n_zones`, dan `zone_heights` dari `&sediment`. Pada baris 1171, mode > 1 dengan `n_zones <= 0` dikembalikan ke mode 1.
- `GLM/src/glm_api_aed.F90:213`: meneruskan mode ke konfigurasi coupling AED.
- `libaed-api/src/aed_api.F90:573`: mode > 1 menambahkan akhiran `:za` pada nama model untuk pemrosesan berbasis zona.
- `libaed-api/src/aed_api.F90:1796`: `SELECT CASE (benthic_mode)` membedakan mode 0, 1, dan 2/3. Mode 1 menambahkan perhitungan pada lereng; mode 2/3 menghitung benthic per zona.
- `libaed-api/src/aed_api.F90:1905`: mode 3 memanggil `aed_calculate_riparian()` dan `aed_calculate_dry()`; proses kering dipanggil ketika `z_pc_wet < 0.01`.

Mode 0–3 juga ada di v3 dengan arti dasar yang sama, tetapi implementasinya tidak identik. Pada v3 jalur AED berada di `glm_aed.F90`; misalnya, proses kering pada mode 3 memakai syarat fraksi basah tepat 0, sedangkan jalur API v4 memakai ambang < 0,01. Nomor baris di atas merujuk salinan source yang diperiksa dan dapat bergeser setelah perubahan kode.

Alur mode zona pada jalur API: **baca konfigurasi -> validasi zona -> kirim mode ke AED -> hitung luas zona -> agregasikan kondisi air ke zona (`p_copy_to_zone`) -> hitung benthic per zona -> distribusikan fluks ke lapisan air -> perbarui state air dan sedimen**. Untuk mode 0/1, perhitungan langsung memakai lapisan air tanpa agregasi zona.

`benthic_mode` dan `sed_heat_model` memilih hal berbeda: yang pertama mengatur pemetaan/perhitungan benthic, yang kedua memilih cara menghitung panas sedimen. Jika `sed_heat_sw` aktif, `glm_surface.c:1118` memakai satu set parameter suhu sedimen untuk dasar dan lereng pada mode 1; mode 2 memakai pemetaan zona dan pilihan `sed_heat_model`.

`sed_heat_model` mengatur panas dasar:

- `1`: suhu sedimen berpola musiman.
- `2`: suhu dihitung dari lapisan tanah dinamis; memerlukan zona dan konfigurasi lapisan tanah yang valid.
- `3`: fluks panas per zona diberikan melalui `sed_zone_heat`.

```text
&sediment -> glm_init.c: validasi dan peta zona
           -> glm_surface.c: sed_heat_sw()
           -> glm_api_zones.F90 / glm_zones.F90: data zona
           -> glm_api_aed.F90 / glm_aed.F90
           -> aed_api.F90 atau calculate_fluxes() di glm_aed.F90
           -> perhitungan benthic AED
```

Pada jalur `api`, API menyiapkan zona dan menghubungkan data ke `aed_api.F90`. Pada jalur `aed`, orkestrasi dilakukan `glm_aed.F90`. Modul benthic sendiri berada di `libaed-benthic`.

### Parameter sedimen tanah

Untuk `sed_heat_model = 2`, parameter `n_sed_layers`, `sed_layer_depth`, `sed_vwc`, `sed_k_*`, `sed_c_*`, densitas, porositas, dan `sed_deep_temp` menggambarkan grid dan sifat termal tanah. `sed_spinup_days` menentukan masa penyesuaian awal. Validasi dan inisialisasi grid ada di `glm_init.c`; perhitungan temperatur berlanjut lewat `ZSoilTemp` dari WQ dan pertukaran energi zona.

### Apa arti nilai panas?

`sed_zone_heat[z]` pada mode 3 dinyatakan sebagai daya panas per zona (W). GLM mengubahnya menjadi pengaruh suhu lapisan dasar sesuai luas zona dan durasi langkah. Periksa urutan satuan di `glm_surface.c` sebelum mengubah formula.

## 9. `&wq_setup` dan `aed.nml`: pemilihan model kualitas air

`wq_lib` memilih driver, sedangkan `wq_nml_file` menentukan file konfigurasi AED. `prime_wq()` di `glm_wqual.c` mengikat nama fungsi GLM ke driver yang dipilih.

```text
&wq_setup -> glm_init.c -> prime_wq() -> glm_wqual.c
          -> wq_init_glm() membaca konfigurasi AED
          -> wq_do_glm() dipanggil pada tiap langkah sub-harian
```

Pada `aed.nml`, `&aed_models` menyebut model yang diaktifkan. Fungsi `aed_define_model()` mencari model water/benthic dan memanggil `model%define(namlst)` untuk membaca blok parameter seperti `&aed_oxygen`. Untuk mengetahui rumusnya, lanjutkan ke file modul; untuk mengetahui urutan pemanggilan, tetap mulai dari driver `glm_aed.F90` atau `aed_api.F90`.

## 10. `&particles`: gerak partikel dan BGC

`ptm_sw` mengaktifkan pelacakan partikel. Parameter lain mengatur jumlah kelompok, ukuran, settling, difusi, dan masukan partikel dari sungai.

```text
&particles -> glm_init.c -> glm_ptm.c: do_ptm_update()
           -> posisi/settling/resuspensi partikel
           -> jika do_particle_bgc aktif, AED menghitung reaksi terkait partikel
```

Mulai dari `glm_ptm.c` untuk gerak partikel. Untuk reaksi biologi partikel, cek `aed_calculate_particles` di jalur API atau bagian particle BGC pada driver AED yang dipakai.

## 11. `&inflow`, `&groundwater`, dan `&outflow`: pertukaran air

```text
&inflow / &groundwater -> glm_input.c -> do_inflows() di glm_flow.c
&outflow                -> glm_input.c -> do_outflows() / do_overflow() di glm_flow.c
```

Pada v4, aliran volume diterapkan setelah loop sub-harian. Inflow juga dapat membawa konsentrasi WQ yang diperbarui lewat `wq_inflow_update()`. Untuk outflow, `outlet_type` dan parameter `crit_*` menentukan aturan pengambilan air.

## 12. `&evaporation` dan `&snowice`: perubahan air dan panas permukaan

Evaporasi, hujan, salju/es, dan cuaca bertemu dalam termodinamika permukaan. Karena itu, jika tinggi air atau suhu permukaan tidak sesuai, cek blok-blok ini bersama-sama.

```text
&evaporation / &snowice / &meteorology
 -> glm_init.c dan glm_input.c
 -> glm_surface.c: do_surface_thermodynamics()
```

## 13. `&heat_pump`, `&oxygenation`, dan `&bubbler`

Fitur-fitur ini menambahkan sumber panas, oksigen, atau pencampuran buatan:

- Heat pump: `heat_pump_insert_inflow()` di `glm_heatexchange.c`.
- Oxygenation: `do_oxygenation()` dan `oxy_do_recirculation()` di `glm_oxygenation.c`.
- Bubbler: `do_bubbler()` di `glm_bubbler.c`, dipanggil selama loop sub-harian.

Alur dimulai dari pembacaan blok di `glm_init.c`, lalu ikuti pemanggilan fitur tersebut dari `glm_model.c`.

## 14. `&output` dan `&mass_balance`: menyimpan hasil

`&output` menentukan format, lokasi, dan frekuensi output. File restart menyimpan keadaan model agar dapat dilanjutkan. `&mass_balance` mengatur laporan neraca massa.

```text
&output -> glm_output.c -> glm_ncdf.c / glm_csv.c / glm_plot.c
        -> glm_restart.c untuk restart
&mass_balance -> glm_balance.c
```

Saat restart akhir simulasi dibuat, state WQ harus ditulis sebelum `wq_clean_glm()` membersihkan memori.

## 15. `&debugging`: pemeriksaan dan diagnostik

`debug_mixer` menambah informasi pemeriksaan proses mixing; `disable_evap` dapat mematikan evaporasi. Mulai dari pembacaan di `glm_init.c`, lalu cari flag yang sama di modul pemakai.

## 16. Cara menelusuri perubahan

Contoh `benthic_mode`:

1. Temukan pembacaan di `glm_init.c`.
2. Periksa validasi zona.
3. Ikuti panas di `glm_surface.c`.
4. Ikuti pertukaran data zona di `glm_api_zones.F90` atau `glm_zones.F90`.
5. Ikuti hitungan benthic di driver/API dan modul benthic.

Pola umumnya: **baca konfigurasi -> simpan nilai -> teruskan ke modul -> hitung pada loop -> tulis output**.
