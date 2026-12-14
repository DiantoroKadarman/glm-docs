# `aed_methane.F90` — model metana

Kartu ini mengikuti `libaed-water` commit `86b892e30c81b297ed40fb59f41d57badaf07b6f`. Nomor baris merujuk ke file sumber versi tersebut. Nama fungsi lokal dipakai di narasi; nama lengkap variabel bersama disebutkan saat diperlukan.

## 1. Tujuan dan batas file

Modul `aed_methane` menghitung metana terlarut di air, pertukaran metana di permukaan air, dan pertukaran/proses metana di dasar. Ia juga menyediakan pilihan ebullition (metana yang keluar sebagai gelembung) dan satu formulasi produksi metana di air.

| Bagian | Fungsi | Kapan dipakai |
|---|---|---|
| Persiapan | `aed_define_methane` (:114) | Membaca `&aed_methane`, mendaftarkan state/diagnostik, mencari masukan. |
| Kolom air | `aed_calculate_methane` (:450) | Oksidasi dan produksi oksik di lapisan yang sedang dihitung. |
| Permukaan | `aed_calculate_surface_methane` (:512) | Pertukaran air–udara. |
| Dasar | `aed_calculate_benthic_methane` (:628) | Sumber dan sink sedimen, ebullition, serta flux dasar ke air. |
| Rumus oksidasi | `aed_methane_fch4ox` (:875), `aed_methane_fch4ox_Tott` (:899), `aed_methane_fch4ox_NL` (:929) | Dipilih melalui `MOx_model` dari fungsi kolom air. |

Pendaftaran tipe dan nama model terjadi di luar file ini: `aed_water.F90:109` menghubungkan `aed_methane` ke `aed_methane_data_t` dan prefix `CH4`. Tipe tersebut menghubungkan `define`, `calculate`, `calculate_surface`, dan `calculate_benthic` ke empat rutin di atas (`aed_methane.F90:54-99`).

## 2. Gambaran proses

```text
pengaturan &aed_methane
       |
       v
aed_define_methane: daftarkan state + diagnostik; cari input dari AED/GLM
       |
       +--> aed_calculate_methane: oksidasi CH4, produksi opsional di air
       +--> aed_calculate_surface_methane: CH4 air <--> atmosfer
       +--> aed_calculate_benthic_methane: sedimen --> air / gelembung / atmosfer
                                                |
                                                +--> CH4_ch4_ebb_dsfv dibaca
                                                     aed_methane_bubbles
```

Fungsi model menambahkan laju ke array flux. Penggerak kemudian menerapkan laju itu ke state selama langkah waktu. Untuk urutan seluruh model air, lihat [kontrak inti](../01-CORE-CONTRACT.md).

## 3. Konfigurasi `&aed_methane`

Semua parameter di bawah dibaca oleh namelist `/aed_methane/` pada `aed_define_methane` (:128-223, :236-241). Nilai di kolom default adalah nilai lokal sebelum pembacaan namelist. `simCH4` tidak diberi default pada deklarasi lokal; fungsi menetapkan `data%simCH4=.true.` sebelum membaca, tetapi kemudian menyalin nilai namelist lokal ke `data%simCH4` (:231-260). Perlu pastikan konfigurasi contoh selalu memberikan `simCH4`, atau menguji perilaku compiler untuk variabel namelist yang tidak diinisialisasi; jangan menyimpulkan default aman dari assignment pada `data` saja.

| Parameter | Default kode | Dipakai untuk / catatan |
|---|---:|---|
| `ch4_initial` | `4.5` | Nilai awal state air `ch4` (:130, :311-312). |
| `simCH4` | tidak ditetapkan pada deklarasi lokal | Disalin ke `data%simCH4` (:259). Tidak terlihat dipakai sebagai gerbang di tiga rutin hitung pada file ini; verifikasi pemakaiannya sebelum menganggapnya mematikan proses. |
| `methane_reactant_variable` | `''` | Nama variabel oksigen yang diminta; bila tidak kosong, `use_oxy` menjadi true dan ID dicari (:143, :328-332). Contoh konfigurasi memakai `OXY_oxy`. |
| `ch4_oxid_target_variable` | `''` | Variabel tujuan hasil oksidasi, dicari tanpa pemeriksaan kosong di :362; fungsi kolom lalu membaca/menulis ID itu. Konfigurasi perlu menyediakan nama yang valid. |
| `MOx_model` | `1` | Memilih rumus oksidasi air: 1 Michaelis–Menten, 2 Tott, 3 NL (:146, :481-488). Nilai lain membuat laju awal tetap nol. |
| `Rch4ox` | `0.01` | Laju oksidasi air; dibagi `secs_per_day` saat disimpan (:137, :263). |
| `Kch4ox` | `0.01` | Konstanta separuh-jenuh oksigen di rumus Michaelis–Menten (:138, :890). |
| `Kch4ox_ch4` | `20.0` | Konstanta separuh-jenuh metana di rumus Michaelis–Menten (:139, :890). |
| `vTch4ox` | `1.05` | Pengali suhu untuk oksidasi air (:140, :266; pangkat `temp-20`). |
| `beta_ch4` | `1.2` | Pangkat CH4 di rumus NL (:141, :304, :940). |
| `alpha_oxy` | `10.0` | Bentuk respons oksigen di rumus NL (:142, :305, :940). |
| `Fsed_ch4` | `0.0` | Sumber sedimen dasar; dibagi 86400 saat disimpan (:132, :260). Digunakan jika tidak ada variabel sumber eksternal. |
| `Ksed_ch4` | `30.0` | Konstanta penghambatan oksigen pada sumber sedimen (:133, :261, :817). |
| `theta_sed_ch4` | `1.0` | Pengali suhu untuk flux sedimen dan ebullition model 1 (:134, :262, :817, :823). |
| `Fsed_ch4_variable` | `''` | Jika diisi, nama state sheet eksternal untuk laju sumber sedimen; nilainya dibaca di dasar dan dibagi 86400 (:135, :334-336, :679-682). |
| `atm_ch4` | `1.76e-6` | Tekanan parsial CH4 atmosfer yang dipakai menghitung kelarutan permukaan (:136, :267, :596-610). |
| `ch4_piston_model` | `1` | Pilihan rumus kecepatan transfer gas; nilai 10 memakai `u_star` dan `Q_net` (:148, :268, :369-372, :565-588). Rincian rumus berada di `aed_util.F90:374-535`. |
| `ch4_schmidt_model` | `5` | Pilihan rumus bilangan Schmidt untuk transfer gas (:149, :269, `aed_util.F90:439-460`). |
| `LA` | `0.0` | Jika positif, `aed_gas_piston_velocity` memakai hubungan wind–luas dan melewati pilihan Schmidt biasa (:180, :298; `aed_util.F90:415-429`). |
| `ebb_model` | `0` | Memilih struktur dan rumus ebullition: 0 nonaktif, 1 state gelembung di air, 2 state sedimen (:146, :243-247, :313-325, :697-810, :821-860). |
| `Fsed_ch4_ebb` | `0.0` | Sumber ebullition untuk model 1; jika variabel eksternal tidak diberikan (:152, :272, :338-340, :690-694, :823). |
| `Fsed_ebb_variable` | `''` | Nama state sheet laju ebullition eksternal untuk model yang membacanya (:153, :338-340, :690-694). |
| `ch4_bub_aLL`, `ch4_bub_cLL`, `ch4_bub_kLL` | `42.9512677`, `0.634`, `-0.8247` | Disalin ke data (:154-156, :273-275), tetapi persamaan khusus level danau yang terlihat di sekitar :829-833 dikomentari. Tidak memengaruhi hitungan aktif yang tampak pada rutin ini. |
| `ch4_bub_disf1`, `ch4_bub_disf2` | `0.07`, `0.33` | Fraksi flux gelembung model 1 yang larut di air (:157-158, :276-277, :846-848); sisanya dicatat sebagai pelepasan atmosfer. |
| `ch4_bub_disdp` | `20.0` | Ambang kedalaman untuk beralih dari `disf1` ke `disf2` (:159, :278, :847). |
| `ch4_s_initial` | `100.0` | Nilai awal state metana sedimen model 2 (:160, :319-320). |
| `poc_s_initial`, `poc_s_unr` | `600000`, `500000` | Nilai awal state POC sedimen adalah selisih keduanya (:162-163, :321-322). |
| `ch4_bub_s_initial` | `0.0` | Nilai awal simpanan gelembung di sedimen (:161, :323-324). |
| `Rch4ox_sed` | `0.01` | Disimpan sebagai per detik (:164, :279), tetapi rumus oksidasi sedimen lama yang memakainya dikomentari (:756-759). |
| `Kch4ox_sed` | `0.02` | Disalin tanpa konversi (:165, :280); komentar menyebut basis mmol/m²/s, tetapi pemakaian rumus lama dikomentari. |
| `vTch4ox_sed` | `1.05` | Disalin (:166, :281); rumus oksidasi sedimen lama yang menggunakannya dikomentari. |
| `Rpoc_resp` | `0.00011` | Laju respirasi POC, dibagi 86400 (:167, :282, :723-726). |
| `theta_poc_resp` | `1.07` | Respons suhu respirasi POC (:172, :287, :724). |
| `tau_poc_burial` | `1000.0` | Waktu penguburan POC; dikali 86400 saat disimpan, lalu `pocs/tau` dihitung (:168, :283, :728-730). |
| `oxy_sed_p` | `0.03` | Fraksi oksigen air dasar yang dipakai sebagai perkiraan oksigen sedimen (:169, :284, :750). |
| `gamma_max` | `0.7` | Batas atas faktor pembentukan CH4 dari respirasi (:171, :286, :751-752). |
| `theta_CH4prod` | `1.065` | Pengali suhu produksi CH4 sedimen (:173, :288, :752). |
| `Kpocox_sed` | `30` | Mengatur faktor `gamma` menurut oksigen sedimen (:174, :289, :751). |
| `ch4_s_diff_coef` | `0.000001` | Koefisien difusi yang dipakai menghitung difusi bruto (:175, :290, :791-794). |
| `z_dbl` | `0.1` | Tebal lapisan batas difusi, pembagi koefisien difusi (:176, :294, :792). |
| `Phi` | `0.7` | Porositas untuk mengubah simpanan CH4 sedimen menjadi konsentrasi air pori (:177, :295, :736). |
| `sed_z` | `0.5` | Tebal sedimen untuk konsentrasi air pori dan ebullition (:178, :296, :736, :771). |
| `Kch4ox_diff` | `30` | Konstanta pada fraksi difusi yang teroksidasi (:183, :301, :793-794). |
| `ch4_oxic_prod` | `0.05` | Jika positif mengaktifkan produksi oksik; dikalikan diagnostik `PHY_gpp` (:182, :249-253, :300, :364-366, :499-505). |
| `z_ox`, `tau_oxic` | `0.0`, `3600.0` | Disalin ke data (:184-185, :302-303), tetapi blok pembatas oksidasi yang memakainya sedang dikomentari (:796-802). Saat ini bukan sakelar proses aktif. |
| `poc_swi_rate`, `phy_swi_rate` | `0.0`, `0.0` | Laju input POC/fitoplankton ke sedimen; dibagi 86400 (:186-187, :306-307, :699-722). Bisa diganti dengan diagnostik variabel eksternal. |
| `poc_settling_variable`, `phy_settling_variable` | `''`, `''` | Nama diagnostik untuk input pengendapan pada model 2 (:188-189, :342-355, :700-710). |
| `k_ebb` | `log(2)/1800` | Konstanta pelepasan ebullition langsung pada model sedimen 2 (:191, :308, :771-773). |
| `diag_level` | `10` (variabel modul) | Mengatur sebagian besar diagnostik. Satu diagnostik flux gelembung wajib tetap terdaftar karena dibaca modul gelembung (:101-106, :374-385). |

Nilai default bukan jaminan semua kombinasi parameter valid. Beberapa pilihan memerlukan variabel eksternal yang benar-benar didaftarkan modul lain atau penggerak.

## 4. State, input, dan diagnostik

### State yang dibuat

| Nama lokal | Nama AED | Kondisi pendaftaran | Satuan deklarasi |
|---|---|---|---|
| `ch4` | `CH4_ch4` | Selalu (:310-312) | `mmol C/m3` |
| `ch4_bub` | `CH4_ch4_bub` | `ebb_model=1` (:313-317) | `mmol C/m3` |
| `ch4_sed` | `CH4_ch4_sed` | `ebb_model=2` (:318-320) | `mmol C/m2` |
| `poc_sed` | `CH4_poc_sed` | `ebb_model=2` (:321-322) | `mmol C/m2` |
| `ch4_bub_s` | `CH4_ch4_bub_s` | `ebb_model=2` (:323-324) | `mmol C/m2` |

`simCH4` disimpan, tetapi pencarian di rutinitas hitung file ini tidak menunjukkan bahwa ia menghalangi perhitungan. Menonaktifkan state lewat pengaturan tidak boleh diasumsikan hanya dari nama sakelar.

### Input dari luar

| Data | Nama yang dicari | Penggunaan |
|---|---|---|
| Oksigen | konfigurasi `methane_reactant_variable`, contoh `OXY_oxy` | Oksidasi air, pembatas sumber dasar, dan proses sedimen. Bila kosong, `use_oxy` false. Beberapa akses di rutinitas bentik tetap membaca `id_oxy`; model/konfigurasi dasar perlu menyediakan oksigen untuk jalur itu. |
| Tujuan oksidasi | `ch4_oxid_target_variable` | Menerima hasil oksidasi. Dicari tanpa gerbang nama kosong pada :362. |
| Sumber CH4 sedimen | `Fsed_ch4_variable` | Opsional; dicari sebagai state sheet. Jika aktif menggantikan nilai parameter `Fsed_ch4`. |
| Sumber gelembung | `Fsed_ebb_variable` | Opsional; dipakai oleh jalur model gelembung eksternal. |
| Pengendapan POC/fitoplankton | `poc_settling_variable`, `phy_settling_variable` | Opsi untuk model sedimen 2; jika nama kosong, pakai laju parameter. |
| Produksi fitoplankton | `PHY_gpp` | Dicari ketika `ch4_oxic_prod > 0`; produksi air dihitung dari GPP. |
| Lingkungan | `temperature`, `salinity`, `extc_coef`, `par`, `layer_ht`, `cell_vel`, `depth`, `wind_speed`, `taub`, `col_depth`, `density`, `air_pres`, `layer_area` | Dicari sebagai nilai lingkungan/GLM pada :429-443; akses yang digunakan berbeda antara rumus. |
| Surface renewal | `u_star`, `Q_net` | Dicari bila `ch4_piston_model=10` (:368-372). |

### Diagnostik yang penting

Diagnostik tidak semuanya hanya untuk dilihat pengguna. `CH4_ch4_ebb_dsfv` didaftarkan tanpa syarat di :384-385 dan ditulis di :837, sebab `aed_methane_bubbles.F90:297` mencari tepat nama itu. Jika pendaftaran ini dipindahkan ke dalam gerbang `diag_level`, modul gelembung dapat gagal menemukan variabel. Diagnostik lainnya sebagian besar baru didaftarkan saat `diag_level>0` (:387-426).

Diagnostik utama mencakup `CH4_ch4ox` (oksidasi di air), `CH4_ch4_dsf` (flux sedimen), `CH4_ch4_atm` (pertukaran permukaan), `CH4_kCH4` (piston velocity), serta kelompok diagnostik produksi, difusi, dan ebullition sedimen. Satuan yang ditulis di definisi diagnostik perlu dibandingkan dengan faktor `secs_per_day` pada penulisannya; label satuan tidak selalu seragam.

## 5. Algoritma per lokasi

### A. Oksidasi dan produksi di air — `aed_calculate_methane` (:450-507)

1. Mulai dengan laju oksidasi nol; baca CH4, oksigen jika terhubung, dan target hasil oksidasi (:465-477).
2. Pilih rumus lewat `MOx_model` (:481-488):
   - **1:** `Rch4ox × oxy/(Kch4ox+oxy) × ch4/(Kch4ox_ch4+ch4) × vTch4ox^(temp−20)` bila oksigen terhubung. Tanpa oksigen, fungsi pembantu mengembalikan `Rch4ox × vTch4ox^(temp−20)`.
   - **2:** fungsi `aed_methane_fch4ox_Tott`; fungsi menggunakan log(CH4), suhu Kelvin, dan respons oksigen, lalu membagi hasil dengan 86400.
   - **3:** fungsi `aed_methane_fch4ox_NL`; memakai pangkat CH4, respons eksponensial oksigen, dan pengali suhu.
3. Kurangi flux CH4, kurangi flux oksigen sebesar dua kali laju oksidasi bila oksigen dipakai, lalu tambahkan laju ke variabel target (:490-493). Hubungan stoikiometri yang tertulis di kode adalah faktor 2 untuk oksigen.
4. Jika diagnostik aktif, tulis laju oksidasi dalam basis per hari (:495-496).
5. Bila `ch4_oxic_prod>0`, baca `PHY_gpp`, kalikan dengan koefisien tersebut, lalu tambahkan produksi ke flux CH4 setelah dibagi 86400 (:498-505).

**Catatan yang perlu diuji:** baris :473-477 mengatur `oxy` nol saat tidak ada oksigen, tetapi baris :492 tetap menulis ke flux ID oksigen. Perilaku aman bergantung pada bagaimana ID bernilai nol ditangani oleh penghubung/array; jangan menyimpulkan jalur tanpa oksigen aman hanya dari fungsi pembantu. Selain itu, rumus Tott mengambil `log(ch4)` tanpa pelindung nilai nonpositif, sedangkan rumus NL secara eksplisit membatasi CH4 dengan `MAX(ch4,0)` (:939-940).

### B. Pertukaran permukaan — `aed_calculate_surface_methane` (:512-623)

1. Baca angin, suhu, salinitas, kedalaman, kecepatan aliran, densitas, CH4 dan tekanan atmosfer. Kedalaman dibatasi minimum 1 m (:545-562).
2. Jika `ch4_piston_model=10`, hitung parameter turbulensi dari `u_star`, `Q_net`, suhu, dan densitas (:564-578).
3. Panggil `aed_gas_piston_velocity` di `aed_util.F90:374-535` dengan pilihan Schmidt dan piston yang dikonfigurasi (:585-588). Helper menghitung kecepatan transfer gas dalam m/s.
4. Hitung kelarutan CH4 berdasarkan suhu, salinitas, dan tekanan parsial atmosfer (:595-610).
5. Hitung `FCH4 = kCH4 × (ch4 − CH4solub)` (:612-613). Tanda positif berarti air lebih pekat daripada kesetimbangan dan flux menuju atmosfer menurut definisi diagnostik.
6. Tulis kebalikan flux ke batas atmosfer (`_FLUX_VAR_T_ = -FCH4`) dan diagnostik `FCH4 × 86400` (:616-619).

### C. Sedimen dan dasar — `aed_calculate_benthic_methane` (:628-872)

1. Inisialisasi flux sementara, lalu baca kondisi lapisan dasar, CH4 air, dan nilai lingkungan (:659-677).
2. Tentukan sumber CH4 dasar: variabel sheet eksternal dibagi 86400 bila dikonfigurasi, jika tidak gunakan `Fsed_ch4` yang sudah dikonversi saat define (:679-683).
3. Jika `ebb_model=2`, hitung input POC dari diagnostik pengendapan eksternal atau laju parameter. Kurangi input itu dari state POC dasar (:697-722).
4. Hitung respirasi POC `Rpoc_resp × POC × theta_poc_resp^(temp−20)` dan penguburan `POC/tau_poc_burial`; keduanya mengurangi state POC (:723-730).
5. Hitung konsentrasi CH4 air pori `ch4_sed/(Phi × sed_z)`. Dari suhu, tekanan udara, densitas, dan kedalaman hitung ambang pembentukan gelembung (:732-746).
6. Perkirakan oksigen sedimen sebagai `oxy_sed_p × oksigen air`; hitung `gamma=min(Kpocox_sed/(Kpocox_sed+oxy_sed), gamma_max)`. Produksi CH4 adalah `min(gamma × theta_CH4prod^(temp−20), 0.9) × poc_resp` (:748-754).
7. Hitung ebullition langsung `max(0, k_ebb × (ch4_pw − 1000×ch4_cr) × sed_z)` (:769-773). Simpan sebagai pengurangan state CH4 sedimen.
8. Hitung difusi bruto menuju air hanya dari selisih positif antara CH4 efektif dan CH4 air. CH4 efektif dibatasi ambang gelembung. Bagian yang teroksidasi ditentukan oleh `oxy_sed/(oxy_sed+Kch4ox_diff)`; sisa dan bagian teroksidasi sama-sama mengurangi CH4 sedimen (:789-808).
9. Pilih sumber dasar ke kolom air. Untuk `ebb_model<2`, gunakan `Fsed_ch4 × Ksed_ch4/(Ksed_ch4+oxy) × theta_sed_ch4^(temp−20)`. Untuk model 2, gunakan flux difusi (:813-820).
10. Untuk `ebb_model=1`, gunakan sumber ebullition parameter/eksternal lalu bagi flux gelembung: fraksi menurut kedalaman larut ke CH4 air, sisanya masuk diagnostik atmosfer (:821-860).
11. Tulis flux CH4 dasar ke flux pelagik dan diagnostik harian (:863-868).

**Pembatas penting:** pekerjaan sedimen di langkah 3–8 hanya berjalan jika `simCH4ebb` benar dan `ebb_model=2`. Perhitungan sumber dasar pada langkah 9 juga berada di dalam `IF (data%use_oxy)` (:813-827), jadi bila oksigen tidak terhubung, sumber dan flux dasar tersebut tidak dihitung di cabang itu. `simCH4ebb` disetel true ketika `ebb_model>0` (:243-247); pembagian gelembung model 1 berlangsung sesudah blok `use_oxy` (:840-861).

## 6. Konversi waktu dan titik rawan satuan

Konstanta `secs_per_day` adalah 86400. Beberapa laju masukan diubah menjadi basis per detik saat define, lalu diagnostik tertentu dikembalikan ke basis per hari sebelum ditulis. Contoh: `Fsed_ch4`, `Rch4ox`, `Rpoc_resp`, `poc_swi_rate`, `phy_swi_rate` dibagi 86400; `tau_poc_burial` dikali 86400 (:256-308). Jangan mengubah rumus sebelum melacak konversi di kedua ujungnya.

State air memakai `mmol C/m3`, sedangkan state sedimen memakai `mmol C/m2`. Diagnostik mencampur basis per detik dan per hari, serta beberapa label satuan tidak konsisten (`ch4_crit` diberi `mmol/m2/day` walaupun nilainya dibentuk dari konsentrasi ambang). Perlakukan ketidakcocokan label dan hitungan sebagai temuan untuk verifikasi, bukan bukti otomatis ada bug.

## 7. Hubungan pemanggilan, maju dan balik

```text
Konfigurasi daftar model (aed.nml)
  -> penggerak AED memanggil aed_define_model
  -> aed_common.aed_define_model
  -> aed_water.aed_new_wat_model('aed_methane') [prefix CH4]
  -> aed_build_model -> model%define -> aed_define_methane

Per langkah waktu:
  glm_model.c:1040 -> wq_do_glm
    -> jalur wq_lib='aed': glm_aed.F90:aed_do_glm
       -> calculate_fluxes
       -> aed_common:aed_calculate / aed_calculate_surface / aed_calculate_benthic
       -> aed_methane.F90 rutin yang terhubung
    -> jalur wq_lib='api': glm_api_aed.F90:api_do_glm
       -> aed_api.F90:aed_run_model
       -> calculate_fluxes / glm_benthics
       -> dispatcher aed_common yang sesuai
       -> aed_methane.F90 rutin yang terhubung

Koneksi antarmodel:
  aed_methane.F90 mendaftarkan CH4_ch4_ebb_dsfv
    -> aed_methane_bubbles.F90:297 mencari CH4_ch4_ebb_dsfv
    -> bubble model memakai nilai flux untuk hitungan gelembung
```

Jalur GLM memanggil `wq_do_glm` pada loop sub-harian (`glm_model.c:1040`). Jalur API memasuki `aed_run_model` dari `api_do_glm` (`glm_api_aed.F90:731`); keduanya memanggil keluarga dispatcher yang sama, tetapi detail pengaturan kolom dan zona ada di penggerak masing-masing.

## 8. Jika ingin mengubah sesuatu

| Tujuan perubahan | Mulai periksa |
|---|---|
| Oksidasi CH4 di air | `MOx_model`, fungsi yang dipilih (:481-488), helper (:875-945), konversi `Rch4ox`, flux CH4/O2/target (:260, :490-496). |
| Pertukaran CH4 dengan atmosfer | `ch4_piston_model`, `ch4_schmidt_model`, `LA`, rumus kelarutan dan tanda flux (:564-619), serta helper `aed_util.F90`. |
| Sumber metana dari sedimen | `Fsed_ch4`, `Ksed_ch4`, `theta_sed_ch4`, input eksternal opsional, dan rumus dasar (:679-683, :813-820). |
| Model gelembung | `ebb_model`; periksa pendaftaran state, hitungan dasar, pembagian flux, serta pasangan `aed_methane_bubbles.F90`. |
| Produksi/difusi metana di sedimen | `ebb_model=2`, parameter POC/porositas/difusi/oksigen, dan blok :697-810. |
| Produksi metana oksik di air | `ch4_oxic_prod`, input `PHY_gpp`, diagnostik, dan flux (:249-253, :364-366, :498-505). |
| Menambah state/diagnostik | Pendaftaran di :310-426, ID dalam tipe di :54-93, lalu semua pembacaan/penulisan; cek apakah modul lain mencari nama lengkapnya. |
| Menambah input dari modul lain | Deklarasi namelist, `aed_locate_*` di `aed_define_methane`, syarat kapan dicari, dan lokasi nilai dibaca. Pastikan nama/satuan penyedia cocok. |

Sebelum mengubah algoritma, cari semua pemakai nama variabel dan periksa pendaftaran yang tidak boleh digerbangkan karena dibaca modul lain. Setelah perubahan, verifikasi satuan, tanda flux, nilai batas, serta jalur `aed` dan/atau `api` yang dipakai konfigurasi sasaran.

## 9. Hal yang perlu dipastikan saat eksperimen kode

- `simCH4` disalin tetapi tidak terlihat sebagai gerbang di rutin hitung file ini.
- `ch4_oxid_target_variable` kosong menghasilkan pencarian nama kosong; konfigurasi harus memberi target yang valid.
- Jalur tanpa oksigen perlu ditinjau: rutin kolom tetap menulis flux pada ID oksigen; bagian dasar membaca oksigen sebelum gerbang `use_oxy` dan sumber dasar berada di dalam gerbang tersebut (:665-672, :813-827).
- Rumus Tott menghitung `log(ch4)` tanpa penjagaan nilai nol/negatif.
- `z_ox` dan `tau_oxic` ada di konfigurasi tetapi batas oksidasi yang menggunakannya dikomentari.
- Parameter koreksi level danau `ch4_bub_aLL/cLL/kLL` disalin tetapi potongan pemakai yang terlihat juga dikomentari.
- Label satuan diagnostik perlu diuji terhadap nilai yang benar-benar ditulis dan konversi 86400.

Catatan ini menandai lokasi untuk diuji; tidak menyatakan bug tanpa menelusuri inisialisasi, penghubung, data konfigurasi, dan perilaku runtime terkait.
