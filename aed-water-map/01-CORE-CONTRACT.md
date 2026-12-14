# Cara AED menjalankan satu model

Dokumen ini menjelaskan jalur bersama yang perlu dipahami sebelum membaca algoritma tiap model. Istilah sederhananya: AED menyiapkan daftar model, tiap model mendaftarkan data yang perlu disimpan, lalu penggerak memanggil hitungannya pada waktu dan bagian danau yang sesuai.

## Jalur model dari nama sampai dihitung

1. **Penggerak meminta nama model.** Di `aed_common.F90`, `aed_define_model` menerima nama dan mencari pembuatnya.
2. **`aed_water` membuat jenis model yang cocok.** `aed_new_wat_model` memilih tipe Fortran dan prefix. Contoh `aed_methane` mendapat tipe `aed_methane_data_t` dan prefix `CH4`.
3. **Pengaturan model dibaca.** `aed_build_model` menandai model dan prefix yang sedang disiapkan, lalu memanggil `model%define(namlst)`. Pada metana, fungsi yang dijalankan adalah `aed_define_methane`.
4. **Model mendaftarkan datanya.** Fungsi `aed_define_*` di `aed_core.F90` menambahkan variabel ke daftar bersama dan mengembalikan nomor/ID yang disimpan model. Fungsi `aed_locate_*` mencari variabel yang disediakan model lain atau GLM.
5. **Penggerak menyediakan kolom data.** `aed_column_t` berisi pointer menuju nilai, perubahan/pengaruh hitungan (flux), dan diagnostik. Makro di `include/aed.h` membuat akses seperti `_STATE_VAR_(id)` berarti nilai variabel untuk lapisan yang sedang dihitung.
6. **Dispatcher memanggil model yang sesuai.** `aed_calculate`, `aed_calculate_surface`, dan `aed_calculate_benthic` di `aed_common.F90` berjalan melewati daftar model lalu memanggil fungsi milik tiap model. Pada metana, pemetaan fungsi tercatat di kartu metana.
7. **Penggerak menerapkan hasil hitungan.** Fungsi model biasanya menambahkan atau mengurangi nilai pada array flux. Penggerak kemudian mengalikan flux dengan langkah waktu dan memperbarui nilai state. Model menghitung laju perubahan; penggerak mengatur kapan hasil itu menjadi perubahan konsentrasi.

Jalur pemanggilan bisa berbeda menurut penghubung GLM yang dipakai. Jalur `aed` di GLM memanggil dispatcher dari `glm_aed.F90`; jalur API melewati `aed_api.F90`. Keduanya akhirnya memakai model AED, tetapi pengaturan kolom dan urutan integrasinya tidak seluruhnya sama. Kartu model harus menyebut jalur yang benar-benar relevan, bukan menganggap kedua penghubung identik.

## Istilah penting

| Istilah kode | Arti sederhana |
|---|---|
| `module` | Ruang bernama dalam Fortran yang mengelompokkan tipe data dan fungsi. Bukan berarti satu proses kimia. |
| `TYPE` | Bentuk data yang menyimpan ID, pengaturan, dan status sebuah model. |
| `extends(aed_model_data_t)` | Tipe model khusus membawa data umum AED sekaligus data miliknya sendiri. |
| `procedure => routine` | Menghubungkan nama fungsi yang dikenal AED, misalnya `calculate`, ke fungsi tertentu milik model. |
| `define` | Membaca pengaturan, mendaftarkan variabel, lalu mencari data dari luar yang dibutuhkan model. |
| `state` | Nilai yang disimpan antar-langkah waktu, misalnya konsentrasi metana. |
| `flux` | Laju perubahan state. Penggerak mengintegrasikannya dengan langkah waktu. |
| `diagnostic` | Nilai laporan untuk melihat laju atau proses. Bisa saja juga dibaca model lain; jangan otomatis menganggap semua diagnostik hanya untuk output. |
| `sheet` | Nilai yang disimpan per kolom, permukaan, atau dasar, bukan satu nilai untuk setiap lapisan air. Arti pastinya bergantung pada cara penggerak menghubungkannya. |
| `external` | Nilai yang disediakan lingkungan/penggerak, misalnya GLM menyediakan suhu air. |
| `column(:)` | Kumpulan pintu akses untuk data variabel pada kolom/lapisan dan batas air. Ini bukan salinan semua data model. |
| `layer_idx` | Nomor lapisan yang sedang dihitung. |
| `aed_locate_*` | Minta AED mencari variabel yang dimiliki pihak lain. Nama yang diminta harus cocok dengan nama yang didaftarkan. |

## Nama dan prefix variabel

Saat `aed_common.F90` sedang menyiapkan suatu model, ia memasang prefix model. `aed_core.F90` menggunakan prefix itu ketika membuat variabel state, sehingga nama lokal `ch4` dari model metana menjadi nama bersama `CH4_ch4`. Karena itu model lain dapat meminta nama tersebut secara eksplisit. Prefix dapat dilihat pada pilihan model di `aed_water.F90`.

Jangan mengira semua variabel yang didaftarkan lewat `aed_define_*` otomatis memakai prefix: cara `aed_core` membuat atau mencari nama juga bergantung pada prefix aktif dan jenis operasi. Kartu file akan mencatat nama lengkap yang benar-benar dipakai oleh pembacanya.

## Fungsi registrasi variabel

| Fungsi | Kegunaan umum |
|---|---|
| `aed_define_variable` | Daftarkan state untuk tiap lapisan air. |
| `aed_define_sheet_variable` | Daftarkan state yang tersimpan di lokasi sheet/kolom, sering untuk dasar atau permukaan. |
| `aed_define_diag_variable` | Daftarkan nilai diagnostik per lapisan. |
| `aed_define_sheet_diag_variable` | Daftarkan diagnostik sheet. |
| `aed_provide_global` / `aed_provide_sheet_global` | Tandai nilai yang disediakan penggerak atau lingkungan. |
| `aed_locate_variable` / `aed_locate_sheet_variable` | Cari nilai state milik model lain. |
| `aed_locate_global` / `aed_locate_sheet_global` | Cari nilai lingkungan/penggerak. |

Argumen pendaftaran menetapkan nama, satuan, keterangan, nilai awal atau batas bila ada, serta pilihan penyimpanan tertentu. ID yang dikembalikan dipakai model; saat membaca kartu, cocokkan ID tersebut ke tempat ia dibaca dan ditulis.

## Fungsi hitung bukan daftar wajib

`aed_model_data_t` menyediakan sejumlah pintu fungsi umum: `initialize`, `calculate`, `calculate_surface`, `calculate_benthic`, `calculate_column`, `calculate_riparian`, `calculate_dry`, `equilibrate`, dan beberapa fungsi lain. Model khusus menghubungkan pintu yang diperlukan ke rutinnya sendiri. Pintu yang tidak diisi memakai fungsi umum bawaan; tidak ada aturan bahwa setiap model harus memiliki empat fungsi hitung yang sama.

Dispatcher umum menentukan kapan sebuah pintu dipanggil:

| Dispatcher | Umumnya untuk |
|---|---|
| `aed_calculate` | Hitungan proses pada lapisan air. |
| `aed_calculate_surface` | Proses pada batas permukaan air dan udara. |
| `aed_calculate_benthic` | Proses pada dasar/sedimen atau zona dasar. |
| `aed_calculate_column` | Proses yang membutuhkan kolom penuh, bukan satu lapisan saja. |
| `aed_calculate_riparian` / `aed_calculate_dry` | Proses pada zona tepi atau zona yang kering. |

Lokasi tepat suatu proses bergantung pada penggerak dan konfigurasi. Baca pemanggil dispatcher sebelum menyimpulkan bahwa sebuah rutinitas berjalan setiap langkah.

## Cara membaca alur flux

Contoh pola umum:

```fortran
_FLUX_VAR_(id) = _FLUX_VAR_(id) + rate
```

Ini menambahkan laju ke flux variabel, bukan langsung menaikkan state. Tanda minus mengurangi kontribusi laju. Sesudah model-model menyumbang flux, penggerak mengintegrasikan flux menggunakan panjang langkah waktunya. Periksa satuan di tiga tempat: nilai state, laju dalam rumus, dan konversi waktu pada saat parameter dibaca atau diagnostik ditulis.

Nama `_FLUX_VAR_`, `_FLUX_VAR_T_`, dan `_FLUX_VAR_B_` menunjuk lokasi flux yang berbeda; makro aksesnya ada di `include/aed.h`. Jangan menyamakan flux air, permukaan, dan bentik.

## Cara memakai peta saat akan mengubah kode

1. Cari file proses di [indeks](00-INDEX.md).
2. Di kartu file, cari parameter, state, dan fungsi yang menulis flux terkait.
3. Ikuti nama lengkap variabel yang dibaca dengan `aed_locate_*` ke modul penyedianya.
4. Cari dispatcher dan penggerak yang memanggil fungsi itu.
5. Periksa satuan, nilai awal, batas nilai, pilihan model, dan konversi waktu di sepanjang jalur.
6. Setelah perubahan, buat atau jalankan pemeriksaan yang sesuai dengan aturan kontribusi proyek.

## Rujukan sumber

- `libaed-water/src/aed_common.F90`: pencarian model, penyiapan prefix, dispatcher.
- `libaed-water/src/aed_water.F90`: daftar model air dan prefix.
- `libaed-water/src/aed_core.F90`: tipe dasar, penyimpanan variabel, fungsi define/locate.
- `libaed-water/include/aed.h`: arti makro akses state, flux, dan diagnostik.
- Penggerak GLM yang relevan: `GLM/src/glm_aed.F90` atau `libaed-api/src/aed_api.F90`, bergantung pada jalur konfigurasi.
