# Penjelasan Alur Konfigurasi dan Proses GLM-AED v3

> **Folder proyek:** `glm-aed-v3/`

Dokumen ini menerangkan bagaimana pengaturan di file `.nml` diteruskan ke bagian kode yang menjalankan simulasi. Untuk menemukan file sumber dengan cepat, gunakan `04-nml-to-code-map.md`.

## 1. Cara membaca `glm3.nml` dan `aed.nml`

### `glm3.nml`

`glm_init.c` membaca blok konfigurasi utama menggunakan parser C `libutil/src/namelist.c`:

```text
glm_main.c -> run_model() -> init_model() -> init_glm()
                                      -> open_namelist()
                                      -> get_namelist()
```

### `aed.nml`

`glm_init.c` membaca `wq_lib` dan nama file WQ. Untuk `wq_lib = 'aed'`, `glm_aed.F90` membuka file, membaca `&aed_models`, lalu meminta modul masing-masing membaca blok parameternya.

```text
&wq_setup -> prime_wq() -> aed_init_glm()
                       -> READ &aed_models
                       -> aed_define_model()
                       -> model%define() membaca &aed_<model>
```

## 2. Istilah penting

- **Blok**: kelompok pengaturan seperti `&mixing` atau `&sediment`.
- **Parameter**: nilai di dalam blok, misalnya `density_model`.
- **Mode**: pilihan parameter yang mengubah jalur program.
- **Modul**: file kode yang menjalankan pekerjaan tertentu.

## 3. `&glm_setup`: densitas dan lapisan

`max_layers` dan batas ketebalan mengatur jumlah/ukuran layer. `density_model = 0` memakai rumus UNESCO dan `density_model = 1` memakai TEOS. Densitas menentukan kestabilan air dan memengaruhi mixing.

```text
&glm_setup -> glm_init.c -> calculate_density() di glm_util.c
                       -> check_layer_thickness() di glm_layers.c
                       -> do_model() / do_model_non_avg() di glm_model.c
```

## 4. `&mixing`: pencampuran permukaan dan dalam

Koefisien angin, konveksi, geser, dan `surface_mixing` memengaruhi layer atas. `deep_mixing` mengatur difusi layer dalam.

```text
&mixing -> glm_init.c -> glm_mixer.c / glm_mixu.c
                    -> glm_deep.c: do_dissipation() / do_deep_mixing()
```

`deep_mixing = 1` menggunakan difusivitas tetap; `deep_mixing = 2` menghitungnya dari energi pencampuran dan kestabilan.

## 5. `&morphometry`, `&time`, dan `&init_profiles`

- `&morphometry` membentuk hubungan elevasi, luas, dan volume.
- `&time` menentukan jadwal dan langkah simulasi.
- `&init_profiles` menetapkan suhu, salinitas, dan WQ awal.

```text
&morphometry -> create_lake() -> glm_layers.c / glm_flow.c
&time -> init_time() -> glm_model.c
&init_profiles -> initialise_lake() -> Lake[] dan nilai awal WQ
```

`restart_variables` membawa kondisi internal mixing dari konfigurasi/restart v3; cek pembacaan dan pemakaiannya di `glm_init.c`.

## 6. `&meteorology`, `&fetch`, dan `&bird_model`

Cuaca masuk lewat `glm_input.c`, lalu memengaruhi panas permukaan dan pencampuran. Fetch memakai arah angin dan panjang fetch untuk memperkirakan pengaruh angin.

```text
&meteorology -> glm_input.c -> glm_surface.c
&fetch -> glm_input.c / glm_surface.c
&bird_model -> glm_bird.c: calc_bird()
```

`&bird_model` adalah model iradiasi matahari Bird & Hulstrom. Penggunaannya dipilih melalui `rad_mode`, bukan model populasi burung.

## 7. `&light`: cahaya untuk GLM dan AED

```text
&light -> glm_init.c -> glm_surface.c
       -> calc_benthic_light() di glm_model.c
       -> glm_aed.F90 -> modul water/benthic AED
```

Cahaya yang sampai ke layer dan dasar dapat membatasi atau mendorong reaksi biologi.

## 8. `&sediment`: benthic mode dan zona

`benthic_mode` mengatur **di mana dan bagaimana pertukaran sedimen–air dihitung**, misalnya pelepasan nutrien atau konsumsi oksigen oleh sedimen. *Benthic* berarti berkaitan dengan dasar perairan; *flank* adalah lereng dasar danau yang bersentuhan dengan lapisan air di atas lapisan paling bawah.

| Nilai | Artinya | Cara kerjanya pada jalur `wq_lib = 'aed'` |
|---|---|---|
| `0` | Dasar paling bawah saja | Proses benthic dihitung hanya pada lapisan air paling bawah; lereng pada lapisan atas tidak ikut mendapat perhitungan benthic. |
| `1` | Dasar dan lereng, tanpa zona sedimen terpisah | Proses benthic dihitung di lapisan paling bawah dan pada lereng lapisan atas. Pengaruh pada lapisan atas dibobot menurut luas kontak sedimen–air. Tidak ada state sedimen tersendiri per zona seperti pada mode 2. |
| `2` | Dasar/lereng dibagi menjadi zona sedimen | Menggunakan `n_zones` dan `zone_heights`. Kondisi air diagregasikan untuk setiap zona, proses benthic dihitung per zona, lalu pengaruhnya didistribusikan kembali ke lapisan air terkait. |
| `3` | Mode zona dengan proses tepian basah/kering | Seperti mode 2, ditambah pemanggilan proses riparian (tepian danau) dan proses kering ketika zona tidak terendam, sesuai dukungan modul AED. |

Angka ini memilih cara pemodelan, bukan tingkatan kualitas. Mode 0 **tidak mematikan seluruh proses sedimen**. Zona sedimen juga berbeda dari lapisan air: zona membagi dasar/lereng menurut elevasi dan memiliki state benthic sendiri.

Dasar penjelasan ini adalah kode sumber di `glm-aed-v3/glm-source/`:

- `GLM/src/glm_init.c:522`: membaca `benthic_mode`, `n_zones`, dan `zone_heights` dari `&sediment`.
- `GLM/src/glm_aed.F90:1201`: cabang mode > 1 menghitung proses per zona, lalu mendistribusikan fluks ke lapisan air.
- `GLM/src/glm_aed.F90:1239`: mode 3 memanggil `aed_calculate_riparian()` dan `aed_calculate_dry()`; proses kering dipanggil ketika `z_pc_wet == 0`.
- `GLM/src/glm_aed.F90:1311`: cabang tanpa zona menghitung benthic di lapisan paling bawah; hanya mode 1 menambahkan perhitungan pada lereng lapisan atas.

Arti dasar mode 0–3 sama dengan v4, tetapi implementasinya tidak identik. Pada v3 jalur ini berada di `glm_aed.F90`; pada v4 jalur API berada di `libaed-api/src/aed_api.F90`. Contohnya, proses kering pada mode 3 dipanggil saat fraksi basah tepat 0 di v3, sedangkan jalur API v4 memakai ambang < 0,01.

Jika mode zona dipilih tanpa zona, inisialisasi mengembalikannya ke mode 1. `sed_heat_model` memilih pola suhu sedimen musiman atau model tanah dinamis.

Alur mode zona: **baca konfigurasi -> validasi zona -> agregasikan kondisi air ke zona (`copy_to_zone`) -> hitung benthic per zona -> distribusikan fluks ke lapisan air -> perbarui state air dan sedimen (`copy_from_zone`)**. Untuk mode 0/1, perhitungan langsung memakai lapisan air tanpa agregasi zona.

```text
&sediment -> glm_init.c -> glm_surface.c: sed_heat_sw()
          -> glm_zones.F90 -> glm_aed.F90
          -> aed_calculate_benthic() dan modul AED
```

## 9. `&wq_setup` dan urutan kualitas air

`wq_lib` memilih driver AED/AED2/FABM. Pada jalur `aed`, WQ dipanggil setiap langkah sub-harian:

```text
glm_model.c -> wq_do_glm() -> aed_do_glm() di glm_aed.F90
            -> mobility / keseimbangan kimia
            -> calculate_fluxes()
            -> hitungan kolom air dan benthic
```

`split_factor`, `mobility_off`, `repair_state`, dan `bioshade_feedback` mengubah cara driver menjalankan proses tersebut.

## 10. `aed.nml`: memilih dan mengatur modul AED

`&aed_models` menyatakan modul yang aktif. `aed_define_model()` mencari modul water atau benthic, lalu `model%define(namlst)` membaca blok konfigurasi yang sesuai.

```text
&aed_models -> aed_define_model()
            -> model water/benthic
            -> model%define() membaca &aed_<model>
            -> model%calculate() saat simulasi
```

Parameter water ada di `libaed-water/src`; parameter benthic ada di `libaed-benthic/src`. Untuk urutan jalannya, ikuti `glm_aed.F90` terlebih dahulu.

## 11. `&inflow`, `&groundwater`, dan `&outflow`

```text
&inflow / &groundwater -> glm_input.c -> do_inflows() di glm_flow.c
&outflow -> glm_input.c -> do_outflows() di glm_flow.c
```

Pada v3, aliran masuk/keluar diterapkan **sebelum** loop sub-harian. Ini penting saat menelusuri perubahan WQ karena urutannya berbeda dari v4. Kriteria outflow berbasis oksigen juga bergantung pada variabel yang didaftarkan AED.

## 12. `&snowice`, meteorologi, dan penguapan

```text
&snowice + &meteorology + data evaporation
 -> glm_input.c
 -> glm_surface.c: do_surface_thermodynamics()
```

Ketiganya bersama-sama memengaruhi suhu permukaan, es/salju, dan perubahan tinggi air.

## 13. `&output` dan `&mass_balance`

```text
&output -> glm_output.c -> glm_ncdf.c / glm_csv.c / glm_plot.c
&mass_balance -> glm_balance.c
```

Telusuri dulu apakah nilai internalnya benar sebelum menyimpulkan ada masalah pada rumus; bila nilai internal benar, lanjutkan ke jalur output.

## 14. Cara menelusuri perubahan

1. Cari blok/parameter di `04-nml-to-code-map.md`.
2. Mulai dari `glm_init.c` untuk pembacaan.
3. Cari variabel yang diisi dan pemakaiannya.
4. Ikuti alur ke `glm_model.c`, `glm_aed.F90`, atau modul AED.
5. Untuk `aed.nml`, bedakan pembaca konfigurasi dari file modul yang melakukan hitungan.

Pola umumnya: **baca -> simpan -> teruskan -> hitung -> tulis hasil**.
