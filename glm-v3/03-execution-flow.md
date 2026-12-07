# Alur Eksekusi Simulasi — GLM v3

Folder proyek: `glm-aed-v3/`

Dokumen ini menjelaskan **urutan kerja program GLM v3** dari saat tombol Enter ditekan di terminal hingga hasil simulasi keluar. Penjelasan dibuat bertahap supaya mudah diikuti tanpa harus membaca seluruh kode C/Fortran.

File utama yang berperan: `glm_main.c`, `glm_init.c`, `glm_model.c`, dan `glm_aed.F90`.

---

## 1. Alur Besar Program (Dari Awal Sampai Selesai)

Setiap kali program GLM v3 (`glm.exe`) dijalankan, program melewati 4 fase utama:

```mermaid
flowchart TD
    A["1. Mulai Program (glm_main.c): baca flag CLI seperti --nml"] --> B["2. Persiapan Awal (glm_init.c): baca glm3.nml, bentuk profil danau, aktifkan AED, buat file output.nc"]
    B --> C{"Cek non_avg di glm3.nml"}
    C -- "non_avg = .false." --> D["3A. Loop Harian dengan rata-rata data kemarin & hari ini (do_model)"]
    C -- "non_avg = .true." --> E["3B. Loop Harian pakai data hari ini langsung (do_model_non_avg)"]
    D --> F["4. Penutupan (end_model): bersihkan memori AED & tutup file output"]
    E --> F
```

---

## 2. Apa yang Terjadi di Fase Persiapan (`init_model` & `init_glm`)?

Sebelum hari ke-1 disimulasikan, GLM melakukan langkah berurutan ini:
1. **Membuka file konfigurasi:** mencari `glm3.nml` (atau nama file dari flag `--nml`).
2. **Membentuk bentuk danau (`create_lake`):** membaca tabel kedalaman (`H`) dan luas permukaan (`A`) di `&morphometry` untuk membuat tabel interpolasi volume danau.
3. **Menyiapkan file input & output:** membaca pengaturan cuaca, sungai masuk/keluar, dan konfigurasi folder `output/`.
4. **Menyalakan modul kualitas air (`prime_wq` & `wq_init_glm`):**
   - Memilih mesin sesuai `wq_lib` (`'aed'`, `'aed2'`, atau `'fabm'`).
   - Membuka `aed.nml`, membaca daftar model di `&aed_models`, lalu mendaftarkan semua variabel kimia/biologi (seperti `OXY_oxy`, `NIT_amm`, dll.).
5. **Mengisi kondisi awal hari ke-0 (`initialise_lake`):** membaca suhu, salinitas, dan nilai awal zat kimia dari `&init_profiles`, lalu membagi kolom air menjadi beberapa lapisan awal.
6. **Membuat kerangka file output (`init_output`):** membuat file `output.nc` beserta daftar variabel yang akan direkam, dan menyiapkan file CSV (`lake.csv`, dll.).

---

## 3. Apa yang Terjadi Setiap 1 Hari Simulasi (`do_model`)?

Di GLM v3, urutan kerja dalam **1 hari** berjalan seperti ini:
1. **Baca data hari ini:** mengambil data debit/kualitas air sungai masuk (*inflow*), debit air keluar (*outflow*), suhu penarikan, dan tingkat kekeruhan air (`Kw`).
2. **Masukkan inflow & tarik outflow di AWAL hari:**
   - Memanggil `do_inflows()` (air sungai masuk ke lapisan danau yang densitasnya cocok).
   - Memanggil `do_outflows()` dan `do_overflow()` (air ditarik keluar atau meluap jika melebihi bibir bendungan).
   - Merapikan ketebalan lapisan air (`check_layer_thickness`).
   *(Catatan penting: pada GLM v4, langkah inflow/outflow ini dipindah ke SETELAH loop sub-harian.)*
3. **Baca data cuaca & jalankan loop per langkah waktu (`do_subdaily_loop`):** menghitung fisika dan kualitas air setiap `dt` detik (misalnya setiap 3600 detik / 1 jam) selama 24 jam penuh.
4. **Tutup harian:** mencatat neraca volume/panas ke `lake.csv` dan `mass_balance`.

---

## 4. Apa yang Terjadi di Setiap Langkah Waktu (`dt` / Sub-Harian)?

Di dalam 1 hari, `do_subdaily_loop` (`glm_model.c`) berulang setiap `dt` detik dengan urutan berikut:

```mermaid
flowchart TD
    S1["1. Jika subdaily=.true., baca data cuaca jam ini"] --> S2["2. Hitung panas permukaan, penguapan, es/salju, & panas dasar sedimen (glm_surface.c)"]
    S2 --> S3["3. Pencampuran permukaan oleh angin (do_mixing di glm_mixer.c)"]
    S3 --> S4["4. Rapikan ketebalan & stabilitas lapisan air (glm_layers.c)"]
    S4 --> S5["5. Pencampuran air dalam jika aktif (do_deep_mixing di glm_deep.c)"]
    S5 --> S6["6. Hitung ulang penetrasi cahaya & tegangan geser dasar"]
    S6 --> S7{"Kualitas air aktif (wq_calc)?"}
    S7 -- "Ya" --> S8["7. Jalankan modul AED (aed_do_glm di glm_aed.F90)"]
    S7 -- "Tidak" --> S9
    S8 --> S9{"Waktunya simpan output (nsave)?"}
    S9 -- "Ya" --> S10["8. Tulis hasil ke output.nc & CSV"]
    S9 -- "Tidak" --> S11["Lanjut ke timestep berikutnya"]
    S10 --> S11
```

---

## 5. Cara Membaca Langkah Kualitas Air (`aed_do_glm`) Secara Sederhana

Saat tahap nomor 7 (`aed_do_glm` di `glm_aed.F90`) dipanggil pada satu *timestep*, berikut urutan yang terjadi di dalam mesin ekologi AED:

1. **Sinkronisasi geometri lapisan:** Fortran membaca ketebalan (`dz`), kedalaman, dan luas tiap lapisan air terbaru dari C.
2. **Gerakan partikel vertikal (*settling/rising*):** Jika `mobility_off = .false.`, partikel yang bisa mengendap atau mengapung (misalnya fitoplankton atau padatan tersuspensi) digeser ke atas/bawah antar-lapisan air melalui fungsi `doMobility` (`glm_mobl.c`).
3. **Menghitung intensitas cahaya (PAR/UV/NIR):** Fungsi `update_light()` menghitung cahaya matahari yang menembus tiap lapisan air. Jika `bioshade_feedback = .true.`, kekeruhan dari alga/zat terlarut ikut mengurangi cahaya yang masuk ke fisika GLM.
4. **Menghitung 3 sumber perubahan reaksi kimia/biologi (`calculate_fluxes`):**
   - **Langkah A — Reaksi Dasar Danau (Benthic):**
     - Jika `benthic_mode = 0`: reaksi dasar hanya dihitung di lapisan air paling bawah (`lev = 1`).
     - Jika `benthic_mode = 1`: reaksi dasar dihitung di lapisan bawah **dan** tepian samping (*flank*) setiap lapisan di atasnya.
     - Jika `benthic_mode = 2` atau `3`: data kolom air dikelompokkan dulu ke **zona kedalaman** (`copy_to_zone` di `glm_zones.F90`), reaksi bentik dihitung per zona, lalu hasilnya dibagikan kembali ke lapisan air (`copy_from_zone`). Khusus mode `3`, ikut menghitung area kering/riparian dan hambatan vegetasi.
   - **Langkah B — Pertukaran Permukaan Udara-Air:** Jika permukaan air tidak tertutup es, hitung pertukaran gas (misal oksigen dengan atmosfer).
   - **Langkah C — Reaksi di Kolom Air (Pelagic):** Untuk setiap lapisan dari dasar ke permukaan, hitung proses biokimia (fotosintesis, respirasi, dekomposisi bahan organik, nitrifikasi, dll.).
5. **Perbarui nilai konsentrasi:** Tambahkan total perubahan (`flux * dt_eff`) ke nilai konsentrasi tiap zat, lalu pastikan tidak ada nilai negatif atau melebihi batas (`check_states` jika `repair_state = .true.`).
   *(Jika `split_factor > 1`, langkah 3–5 diulang sebanyak `split_factor` kali dengan langkah waktu lebih kecil.)*
