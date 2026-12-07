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

`benthic_mode` adalah **mode pemetaan dasar danau**, bukan nama modul biologi. Mode ini menentukan benthic dihitung di dasar saja, di dasar dan flank, atau memakai beberapa zona.

- `0`: dasar paling sederhana.
- `1`: dasar dan flank tanpa zona aktif.
- `2`: memakai `n_zones` dan `zone_heights`.
- `3`: zona dengan proses riparian/kering bila modul mendukungnya.

Jika mode zona dipilih tanpa zona, inisialisasi mengembalikannya ke mode 1. `sed_heat_model` memilih pola suhu sedimen musiman atau model tanah dinamis.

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
