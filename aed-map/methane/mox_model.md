# `mox_model` — oksidasi metana di kolom air

> Sumber: `libaed-water` commit `86b892e30c81b297ed40fb59f41d57badaf07b6f`. Nomor baris mengacu pada commit tersebut dan dapat berubah pada commit lain.

Modul `aed_methane` menghitung konsumsi CH4 oleh oksidasi pada setiap lapisan air yang dipanggil dispatcher `aed_calculate`. Hasil perhitungan mengurangi flux CH4, mengurangi flux oksigen, dan menambah flux variabel target. Pemilihan rumus dilakukan melalui parameter `MOx_model`.

## Peta

```mermaid
flowchart TD
    A["aed.nml blok aed_methane: MOx_model, Rch4ox, Kch4ox, Kch4ox_ch4, vTch4ox, beta_ch4, alpha_oxy, methane_reactant_variable, ch4_oxid_target_variable"] --> B["aed_define_methane — aed_methane.F90:114"]
    B -- sekali saat simulasi mulai --> C["data%MOx_model — :271; data%Rch4ox dibagi 86400 — :263; data%use_oxy — :329; data%id_oxy — :331; data%id_ch4_oxid_target — :362"]
    C --> D["aed_calculate_methane — aed_methane.F90:450 dipanggil untuk tiap lapisan air"]
    D --> E["ch4 = _STATE_VAR_(id_ch4) — :469; oxy dari id_oxy bila use_oxy — :472-476; target dibaca — :467"]
    E --> F{"MOx_model ? — :481"}
    F -- 1 --> G["aed_methane_fch4ox — :876 cabang use_oxy di :889"]
    F -- 2 --> H["aed_methane_fch4ox_Tott — :899 hanya jika use_oxy, selain itu 0 — :921"]
    F -- 3 --> I["aed_methane_fch4ox_NL — :929 hanya jika use_oxy, selain itu 0 — :941"]
    G --> J["ch4oxidation"]
    H --> J
    I --> J
    J --> K["_FLUX_VAR_(id_ch4) -= ch4oxidation — :490"]
    J --> L["_FLUX_VAR_(id_oxy) -= 2.0 x ch4oxidation — :492"]
    J --> M["_FLUX_VAR_(id_ch4_oxid_target) += ch4oxidation — :493"]
    K --> N["driver integrasi: cc = cc + dt_eff*flux_pel — glm_aed.F90:1060"]
```

Pemilihan rumus di sini tidak memakai fungsi di `aed_util.F90`. Pemilihnya berupa `IF` dan `ELSEIF` pada `data%MOx_model` di `aed_methane.F90:481-488`, dan ketiga fungsi rumus berada di file yang sama (`:876-945`).

## Istilah yang digunakan

| Istilah | Arti | Di kode |
|---|---|---|
| oksidasi CH4 | konsumsi CH4 di kolom air oleh proses biologis | `ch4oxidation` |
| target oksidasi | variabel yang menerima hasil oksidasi (umumnya DIC) | `ch4_oxid_target_variable` |
| oksigen terhubung | `methane_reactant_variable` terisi sehingga `use_oxy` bernilai benar | `data%use_oxy` |
| GPP | produksi primer fitoplankton; dipakai oleh produksi oksik di rutin yang sama (:498-505) | `PHY_gpp` |

## Aktif jika

1. `aed.nml` → `&aed_models` memuat `'aed_methane'`.
2. Dispatcher memanggil rutin kolom pada setiap lapisan air (`glm_aed.F90:1495`, `aed_api.F90:2071`).
3. `MOx_model` bernilai 1, 2, atau 3. Nilai lain membuat laju tetap nol (`:481-488`).
4. Mode 2 dan 3 menghasilkan nol bila oksigen tidak terhubung (`use_oxy` salah, `:914-923`, `:938-943`). Mode 1 tetap berjalan tanpa oksigen.

Tidak ada sakelar on/off khusus untuk oksidasi. Selama modul dimuat, rutin ini dijalankan.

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
    MOx_model = 1
    Rch4ox = 0.01
    Kch4ox = 0.01
    Kch4ox_ch4 = 20.0
    vTch4ox = 1.05
    beta_ch4 = 1.2
    alpha_oxy = 10.0
    diag_level = 10
/
```

Syarat variabel yang dirujuk:

- `OXY_oxy` berasal dari `aed_oxygen`; mode 2 dan 3 memerlukan oksigen (mode 1 tidak wajib).
- `CAR_dic` berasal dari `aed_carbon`; DIC aktif secara default (`dic_initial = 1000.0`).
- `beta_ch4` dan `alpha_oxy` hanya dipakai mode 3.

## Rumus

Mode 1 — Michaelis-Menten (`aed_methane_fch4ox`, `:876-895`):

```text
dengan oksigen:
  ch4oxidation = Rch4ox * O2/(Kch4ox+O2) * CH4/(Kch4ox_ch4+CH4) * vTch4ox^(T-20)

tanpa oksigen:
  ch4oxidation = Rch4ox * vTch4ox^(T-20)
```

Mode 2 — Tott (`aed_methane_fch4ox_Tott`, `:899-925`):

```text
ln_rate = 20.8 + 0.79*ln(CH4) - 5669.61/Tabs + ln(exp(-0.01*O2) - exp(-0.19*O2))
ch4oxidation = exp(ln_rate) / 86400
```

Mode 3 — NL (`aed_methane_fch4ox_NL`, `:929-945`):

```text
ch4oxidation = Rch4ox * max(CH4,0)^beta_ch4 * exp(-alpha_oxy*O2)
               * (1-exp(-18*alpha_oxy*O2)) * vTch4ox^(T-20)
```

Penulisan flux (`:490-493`):

```text
flux CH4    -= ch4oxidation
flux O2     -= 2.0 * ch4oxidation
flux target += ch4oxidation
```

Diagnostik `CH4_ch4ox` ditulis dalam satuan per hari bila `diag_level > 0` (`:496`).

Parameter (`aed_methane.F90`):

| Parameter | Default | Dipakai |
|---|---:|---|
| `MOx_model` | 1 | pemilih rumus (`:147`) |
| `Rch4ox` | 0.01 | laju dasar; disimpan sebagai per detik (`:137`, `:263`) |
| `Kch4ox` | 0.01 | konstanta separuh-jenuh O2, mode 1 (`:138`) |
| `Kch4ox_ch4` | 20.0 | konstanta separuh-jenuh CH4, mode 1 (`:139`) |
| `vTch4ox` | 1.05 | pengali suhu, pangkat `T-20` (`:140`) |
| `beta_ch4` | 1.2 | pangkat CH4, mode 3 (`:141`) |
| `alpha_oxy` | 10.0 | bentuk respons oksigen, mode 3 (`:142`) |

## Salinan kedua: `aed_carbon`

`aed_carbon` memiliki oksidasi CH4 dengan satu rumus, tanpa `MOx_model` (`aed_carbon.F90:454-466`, fungsi `aed_carbon_fch4ox` di `:1185-1203`).

| Aspek | `aed_methane` | `aed_carbon` |
|---|---|---|
| Pemilih rumus | `MOx_model` 1/2/3 | tidak ada |
| Rumus | tiga model | `Rch4ox * O2/(Kch4ox+O2) * vTch4ox^(T-20)` |
| Stoikiometri O2 | 2.0 (`:492`) | 1.0 (`:462`) |
| Syarat jalan | modul dimuat | `simCH4 = .true.` |
| Parameter | `&aed_methane` | `&aed_carbon` |

Perubahan pada `mox_model` tidak memengaruhi jalur `aed_carbon`.

## Opsi yang tersedia

| Nilai | Rumus | Sumber |
|---:|---|---|
| 1 | Michaelis-Menten dua pembatas (O2 dan CH4) | `:876` |
| 2 | Tott, fungsi non-linear oksigen dengan bentuk logaritmik | `:899` |
| 3 | NL, pangkat CH4 dan respons oksigen eksponensial | `:929` |

Produksi oksik (`ch4_oxic_prod`, `:498-505`) berada pada rutin yang sama dan dibahas pada kartu terpisah.

## Menambahkan opsi

Contoh: menambahkan `MOx_model = 4`.

1. Tambahkan fungsi baru di dekat `:876-945`. Semua fungsi oksidasi bersifat `PURE` dan mengembalikan laju per detik.
2. Tambahkan cabang `ELSEIF (data%MOx_model == 4)` pada `:481-488`.
3. Bila memerlukan parameter baru: deklarasikan di blok namelist (`:130-191`), tambahkan ke `NAMELIST /aed_methane/` (`:202-223`), salin ke `data%` (`:256-308`), lalu kirim sebagai argumen fungsi.
4. Tetapkan `MOx_model = 4` pada blok `&aed_methane`, jalankan simulasi, dan periksa keluaran `CH4_ch4ox`.
5. Perbarui tabel "Opsi yang tersedia" pada kartu ini.

Mode baru hanya berlaku pada `aed_methane`; salinan `aed_carbon` tidak mengikuti `MOx_model`.

## Catatan implementasi

- **Variabel `temp` tidak diisi di rutin ini.** `temp` dideklarasikan pada `:460`, dipakai pada `:479`, `:482`, dan `:487`, tetapi tidak pernah diberi nilai di `aed_calculate_methane`. Hanya rutin permukaan (`:548`) dan bentik (`:666`) yang mengisinya. Akibatnya faktor suhu pada ketiga mode memakai nilai yang tidak diinisialisasi.
- **`dic` tidak terpakai.** Nilai `_STATE_VAR_(data%id_ch4_oxid_target)` dibaca ke variabel `dic` pada `:467`, tetapi tidak dipakai lagi; pembacaan target yang sebenarnya terjadi pada `:493`.
- **Flux oksigen ditulis tanpa syarat.** `_FLUX_VAR_(data%id_oxy)` ditulis pada `:492` walaupun `use_oxy` salah; kondisi hanya membungkus pembacaan oksigen (`:471-477`).
- **Komentar stoikiometri.** Komentar `:491` menyebut `1:1`, sedangkan kode memakai `2.0`.
- **Nama target tanpa pemeriksaan kosong.** `ch4_oxid_target_variable` dicari langsung pada `:362`; konfigurasi harus mengisi nama yang valid.
- **Label satuan.** Komentar `:480` menulis `mmol C/m3/day`, sedangkan `Rch4ox` dan hasil mode 1/3 memakai basis per detik (`:263`) dan mode 2 dibagi `86400` di dalam fungsi.

## Lokasi kode

| Bagian | Lokasi |
|---|---|
| Namelist `&aed_methane` | `aed_methane.F90:202-223` |
| Default parameter oksidasi | `:137-142`, `:147` |
| Konversi `Rch4ox` ke per detik | `:263` |
| Pencarian variabel target | `:362` |
| Rutin kolom air | `:450-507` |
| Pemilihan mode | `:481-488` |
| Penulisan flux | `:490-493` |
| Fungsi mode 1/2/3 | `:876-895`, `:899-925`, `:929-945` |
| Salinan `aed_carbon` | `aed_carbon.F90:454-466`, `:1185-1203` |
| Dispatcher | `glm_aed.F90:1495`, `aed_api.F90:2071` |
