# `fsed_ch4` — sumber metana dari sedimen

> Sumber: `libaed-water` commit `86b892e30c81b297ed40fb59f41d57badaf07b6f`. Nomor baris mengacu pada commit tersebut dan dapat berubah pada commit lain.

Modul `aed_methane` menambah flux CH4 dari dasar sedimen ke lapisan air paling bawah. Nilai dasar berasal dari parameter `Fsed_ch4` atau dari variabel sheet milik modul lain (`Fsed_ch4_variable`), lalu dikurangi faktor oksigen dan faktor suhu. Bagian ini tidak memiliki pemilih mode sendiri; cabangnya ditentukan `use_oxy` dan `ebb_model`.

## Peta

```mermaid
flowchart TD
    A["aed.nml blok aed_methane: Fsed_ch4, Ksed_ch4, theta_sed_ch4, Fsed_ch4_variable, methane_reactant_variable"] --> B["aed_define_methane — aed_methane.F90:114"]
    B -- sekali saat simulasi mulai --> C["data%Fsed_ch4 = Fsed_ch4 / 86400 — :260; data%Ksed_ch4 — :261; data%theta_sed_ch4 — :262; data%use_oxy — :329; data%use_sed_model_ch4 — :334; data%id_Fsed_ch4 — :336"]
    C --> D["aed_calculate_benthic_methane — aed_methane.F90:628 dipanggil tiap langkah flux untuk lapisan dasar"]
    D --> E{"use_sed_model_ch4 ? — :679"}
    E -- ya --> F["Fsed_ch4 = _STATE_VAR_S_(id_Fsed_ch4) / 86400 — :680"]
    E -- tidak --> G["Fsed_ch4 = data%Fsed_ch4 — :682"]
    F --> H{"use_oxy ? — :813"}
    G --> H
    H -- tidak --> I["ch4_flux tetap 0 — :661"]
    H -- ya --> J{"ebb_model < 2 ? — :816"}
    J -- ya --> K["ch4_flux = Fsed_ch4 x Ksed_ch4/(Ksed_ch4 + oxy) x theta_sed_ch4^(temp-20) — :817 oxy dari :815, temp dari :666"]
    J -- tidak --> L["ch4_flux = ch4_diff — :819 lihat kartu ebb_model"]
    K --> M["_FLUX_VAR_(id_ch4) += ch4_flux — :865"]
    L --> M
    M --> N["driver integrasi: cc = cc + dt_eff*flux_pel — glm_aed.F90:1060"]
```

## Istilah yang digunakan

| Istilah | Arti | Di kode |
|---|---|---|
| flux sedimen | banyaknya CH4 yang naik dari dasar per m² per detik | `Fsed_ch4`, `ch4_flux` |
| oksigen dasar | oksigen pada lapisan dasar; makin tinggi, sumber CH4 makin kecil | `oxy`, dari `id_oxy` |
| faktor suhu | `theta^(T-20)`; bernilai 1 saat suhu 20 | `theta_sed_ch4` |
| variabel eksternal | nilai `Fsed_ch4` yang disediakan modul lain | `Fsed_ch4_variable` |

## Aktif jika

1. `aed.nml` → `&aed_models` memuat `'aed_methane'`.
2. Dispatcher memanggil rutin bentik untuk lapisan dasar (`glm_aed.F90:1453`; jalur zona `:1396`; `aed_api.F90:2049-2051`).
3. `use_oxy` bernilai benar, yaitu `methane_reactant_variable` terisi (umumnya `'OXY_oxy'`, `:329-332`). Tanpa oksigen, `ch4_flux` tetap nol (`:661`, rumus hanya ada di dalam `:813-820`).
4. `ebb_model < 2` (`0` atau `1`). Untuk `ebb_model = 2`, `ch4_flux` diisi `ch4_diff` (`:819`), bukan rumus `Fsed_ch4`.

## Contoh konfigurasi

Tidak ada contoh `&aed_methane` di `glm-examples`. Contoh minimal dengan parameter `Fsed_ch4`:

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
    Fsed_ch4 = 0.5
    Ksed_ch4 = 30.0
    theta_sed_ch4 = 1.0
    !Fsed_ch4_variable = 'SDF_Fsed_ch4'
    ebb_model = 0
    diag_level = 10
/
```

Syarat variabel yang dirujuk:

- `OXY_oxy` berasal dari `aed_oxygen`; tanpa ini `use_oxy` salah dan flux sedimen nol.
- `CAR_dic` berasal dari `aed_carbon`; DIC aktif secara default (`dic_initial = 1000.0`).
- `Fsed_ch4` di namelist memakai basis per hari; kode membaginya `86400` (`:260`).
- Untuk jalur variabel eksternal (`Fsed_ch4_variable = 'SDF_Fsed_ch4'`), daftarkan `'aed_sedflux'` di `&aed_models` dan isi `Fsed_ch4` pada blok `&aed_sed_constant` (`aed_sedflux.F90:479-485`).

## Rumus

```text
Fsed_ch4_eff = Fsed_ch4_variable / 86400      bila Fsed_ch4_variable diisi
Fsed_ch4_eff = Fsed_ch4 / 86400               selain itu

ch4_flux = Fsed_ch4_eff * Ksed_ch4/(Ksed_ch4 + oxy) * theta_sed_ch4^(temp - 20)
flux CH4 += ch4_flux
```

| Simbol | Arti | Satuan di kode |
|---|---|---|
| `Fsed_ch4_eff` | sumber CH4 sedimen | `mmol C/m2/s` (setelah `/86400`) |
| `oxy` | oksigen lapisan dasar | mengikuti `OXY_oxy` |
| `Ksed_ch4` | konstanta separuh-jenuh oksigen | sama dengan satuan `oxy` |
| `theta_sed_ch4` | pengali suhu | tanpa satuan |
| `ch4_flux` | flux dasar yang ditambahkan ke CH4 | `mmol C/m2/s` |

Diagnostik `CH4_ch4_dsf` ditulis sebagai `ch4_flux * 86400` bila `diag_level > 0` (`:868`).

Parameter (`aed_methane.F90`):

| Parameter | Default | Dipakai |
|---|---:|---|
| `Fsed_ch4` | 0.0 (`:132`) | sumber CH4; disimpan sebagai per detik (`:260`) |
| `Ksed_ch4` | 30.0 (`:133`) | konstanta oksigen (`:817`) |
| `theta_sed_ch4` | 1.0 (`:134`) | pengali suhu (`:817`) |
| `Fsed_ch4_variable` | `''` (`:135`) | nama variabel sheet pengganti `Fsed_ch4` (`:334-336`) |
| `methane_reactant_variable` | `''` (`:143`) | mengaktifkan `use_oxy` (`:329`) |

Contoh nilai `Fsed_ch4_variable`: `'SDF_Fsed_ch4'` pada `glm-examples/FCR/aed/aed.nml:165`. Variabel itu didaftarkan oleh `aed_sedflux` dari blok `&aed_sed_constant` (`aed_sedflux.F90:479-485`, `:646-648`) dengan satuan `mmol C/m2/d`, sesuai pembagi `86400` di `:680`.

## Salinan kedua: `aed_carbon`

Rumus yang sama ada di `aed_calculate_benthic_carbon` (`aed_carbon.F90:728-845`), blok CH4 di `:773-796`.

| Aspek | `aed_methane` | `aed_carbon` |
|---|---|---|
| Fungsi | `aed_calculate_benthic_methane:628` | `aed_calculate_benthic_carbon:728` |
| Rumus dengan oksigen | `:817` | `:785` |
| Rumus tanpa oksigen | tidak ada; `ch4_flux` tetap 0 | ada: `Fsed_ch4 * theta_sed_ch4^(temp-20)` (`:790`) |
| Sumber eksternal | `Fsed_ch4_variable` (`:334-336`, `:680`) | `Fsed_ch4_variable` (`:336-338`, `:774`) |
| Syarat awal rutin | tidak ada | `IF (.NOT. simDIC) RETURN` (`:755`) |
| Flux CH4 | `:865` | `:813`, hanya bila `simCH4` |
| Diagnostik | `:868` | `:817`, hanya bila `simCH4` |

Perbedaan yang perlu diperhatikan: tanpa oksigen, `aed_carbon` tetap menghitung sumber sedimen (hanya faktor suhu), sedangkan `aed_methane` menghasilkan nol.

## Opsi yang tersedia

Tidak ada parameter pemilih mode untuk bagian ini. Cabang yang ada:

| Kondisi | Rumus yang dipakai |
|---|---|
| `use_oxy` benar, `ebb_model < 2` | `Fsed_ch4 * Ksed_ch4/(Ksed_ch4+oxy) * theta_sed_ch4^(temp-20)` (`:817`) |
| `use_oxy` benar, `ebb_model = 2` | `ch4_diff` dari model sedimen (`:819`) |
| `use_oxy` salah | nol (`:661`) |

## Menambahkan opsi

Bagian ini belum memiliki pemilih rumus. Bila diperlukan, contohnya `fsed_ch4_model`:

1. Tambahkan `INTEGER :: fsed_ch4_model = 1` di blok deklarasi namelist (`aed_methane.F90:130-191`).
2. Tambahkan ke `NAMELIST /aed_methane/` (`:202-223`), salin ke `data%` (`:256-308`).
3. Bila rumus baru memerlukan variabel eksternal, cari di `aed_define_methane` dengan `aed_locate_*` mengikuti pola `Fsed_ch4_variable` (`:334-336`).
4. Ganti isi `IF (data%ebb_model < 2)` pada `:816-820` dengan percabangan `SELECT CASE (data%fsed_ch4_model)`.
5. Tetapkan nilainya di `&aed_methane`, jalankan simulasi, dan periksa keluaran `CH4_ch4_dsf`.
6. Perbarui tabel "Opsi yang tersedia" pada kartu ini.

## Catatan implementasi

- **Tanpa oksigen menghasilkan nol.** `ch4_flux` diinisialisasi `0.` pada `:661` dan rumus hanya dijalankan di dalam `IF (data%use_oxy)` (`:813-820`). Berbeda dengan `aed_carbon` yang punya cabang tanpa oksigen (`aed_carbon.F90:787-792`).
- **`ebb_model = 2` memakai jalur lain.** `Fsed_ch4` tetap dibaca dan dikonversi pada `:679-683`, tetapi `ch4_flux` diisi `ch4_diff` (`:819`) sehingga nilai `Fsed_ch4` tidak dipakai pada cabang itu.
- **Dua pembacaan oksigen.** `oxy` dibaca pada `:671` sebelum pemeriksaan `use_oxy`, lalu dibaca ulang pada `:815` di dalam blok. Jika `use_oxy` salah, `id_oxy` tidak dicari di `aed_define_methane` (`:330-332`) namun `:671` tetap membaca `_STATE_VAR_(data%id_oxy)`.
- **Konsistensi satuan.** `Fsed_ch4` dibagi `86400` saat disimpan (`:260`), variabel eksternal dibagi `86400` saat dibaca (`:680`), dan diagnostik dikali `86400` saat ditulis (`:868`).

## Lokasi kode

| Bagian | Lokasi |
|---|---|
| Namelist `&aed_methane` | `aed_methane.F90:202-223` |
| Default `Fsed_ch4`, `Ksed_ch4`, `theta_sed_ch4`, `Fsed_ch4_variable` | `:132-135` |
| Konversi dan penyimpanan parameter | `:260-262` |
| Pencarian `Fsed_ch4_variable` | `:334-336` |
| Rutin bentik | `:628-872` |
| Pemilihan sumber `Fsed_ch4` | `:679-683` |
| Inisialisasi `ch4_flux` | `:661` |
| Blok `use_oxy` dan rumus | `:813-820` |
| Penulisan flux dan diagnostik | `:865`, `:868` |
| Salinan `aed_carbon` | `aed_carbon.F90:728-845`, CH4 di `:773-796` |
| Penyedia `SDF_Fsed_ch4` | `aed_sedflux.F90:479-485`, `:646-648` |
| Dispatcher | `glm_aed.F90:1453`, `:1396`; `aed_api.F90:2049-2051` |
