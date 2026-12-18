# `fsed_oxy` — flux oksigen sedimen

> Sumber: `libaed-water` commit `86b892e30c81b297ed40fb59f41d57badaf07b6f`. Nomor baris mengacu pada commit tersebut dan dapat berubah pada commit lain.

Modul `aed_oxygen` menghitung flux O2 antara sedimen dan lapisan air dasar. Nilainya berasal dari parameter `Fsed_oxy` atau dari variabel sheet modul lain (`Fsed_oxy_variable`), lalu dikoreksi oleh oksigen dan suhu. Bagian ini tidak memiliki pemilih mode.

## Peta

```mermaid
flowchart TD
    A["aed.nml blok aed_oxygen: Fsed_oxy, Ksed_oxy, theta_sed_oxy, Fsed_oxy_variable, diag_level"] --> B["aed_define_oxygen — aed_oxygen.F90:109"]
    B -- sekali saat simulasi mulai --> C["data%Fsed_oxy = Fsed_oxy / 86400 — :221; data%Ksed_oxy — :220; data%theta_sed_oxy — :222; data%use_sed_model = Fsed_oxy_variable /= '' — :223; data%id_Fsed_oxy dicari bila use_sed_model — :238"]
    C --> D["aed_calculate_benthic_oxygen — aed_oxygen.F90:375 dipanggil tiap langkah flux untuk lapisan dasar"]
    D --> E["baca temp :398; oxy :401"]
    E --> F["fT = theta_sed_oxy^(temp-20) — :404; fDO = oxy/(Ksed_oxy+oxy) — :405"]
    F --> G{"use_sed_model ? — :407"}
    G -- ya --> H{"aed_is_const_var(id_Fsed_oxy) ? — :409"}
    H -- ya --> I["Fsed_oxy = _DIAG_VAR_S_(id_Fsed_oxy) x MIN(3, fDO x fT) / 86400 — :410"]
    H -- tidak --> J["Fsed_oxy = _DIAG_VAR_S_(id_Fsed_oxy) / 86400 — :412"]
    G -- tidak --> K["Fsed_oxy = data%Fsed_oxy x MIN(3, fDO x fT) — :415"]
    I --> L["oxy_flux = Fsed_oxy — :423"]
    J --> L
    K --> L
    L --> M["_FLUX_VAR_(id_oxy) += oxy_flux — :426"]
    M --> N["diag OXY_oxy_dsf = oxy_flux x 86400 — :433; OXY_oxy_dsfv = oxy_flux x 86400 / dz — :437"]
    M --> O["driver integrasi: cc = cc + dt_eff*flux_pel — glm_aed.F90:1060"]
```

## Istilah yang digunakan

| Istilah | Arti | Di kode |
|---|---|---|
| flux sedimen O2 | O2 yang diserap atau dilepas sedimen per m² per detik | `oxy_flux`, `Fsed_oxy` |
| `fDO` | faktor oksigen: makin tinggi O2 air, makin besar faktor (maksimum lewat `MIN`) | `:405` |
| `fT` | faktor suhu `theta^(T-20)`; bernilai 1 saat suhu 20 | `:404` |
| `MIN(3, ...)` | pembatas agar faktor oksigen kali suhu tidak melebihi 3 | `:410`, `:415` |
| variabel eksternal | nilai flux yang disediakan modul lain (mis. `aed_sedflux`) | `Fsed_oxy_variable` |

## Aktif jika

1. `aed.nml` → `&aed_models` memuat `'aed_oxygen'`.
2. Dispatcher memanggil rutin bentik untuk lapisan dasar (`glm_aed.F90:1453`; jalur zona `:1396`; `aed_api.F90:2049-2051`).
3. Tidak ada sakelar on/off; rutin bentik berjalan setiap langkah flux selama modul dimuat.

Nilai default `Fsed_oxy = -20.0` berarti penyerapan O2 dari air (tanda negatif).

## Contoh konfigurasi

```text
&aed_models
    models = 'aed_oxygen',
/

&aed_oxygen
    oxy_initial = 300.0
    Fsed_oxy = -20.0
    Ksed_oxy = 30.0
    theta_sed_oxy = 1.0
    !Fsed_oxy_variable = 'SDF_Fsed_oxy'
    diag_level = 10
/
```

Syarat variabel yang dirujuk:

- `temperature` dan `OXY_oxy` disediakan GLM dan modul `aed_oxygen` sendiri.
- Jalur variabel eksternal (`Fsed_oxy_variable = 'SDF_Fsed_oxy'`) memerlukan `'aed_sedflux'` di `&aed_models` dan pengisian `Fsed_oxy` pada blok `&aed_sed_constant` (`aed_sedflux.F90:480`, `:606-607`).

## Rumus

```text
fT  = theta_sed_oxy^(temp - 20)
fDO = oxy / (Ksed_oxy + oxy)

jalur parameter atau variabel eksternal const:
  Fsed_oxy_eff = Fsed_oxy * MIN(3, fDO * fT)

jalur variabel eksternal non-const:
  Fsed_oxy_eff = variabel_eksternal / 86400

oxy_flux = Fsed_oxy_eff
flux O2 += oxy_flux
```

| Simbol | Arti | Satuan di kode |
|---|---|---|
| `oxy` | O2 lapisan dasar | `mmol O2/m3` |
| `Ksed_oxy` | konstanta separuh-jenuh oksigen | `mmol O2/m3` |
| `theta_sed_oxy` | pengali suhu | tanpa satuan |
| `Fsed_oxy` | flux sedimen | `mmol O2/m2/s` setelah `/86400` |
| `oxy_flux` | flux dasar yang ditambahkan ke O2 | `mmol O2/m2/s` |

Diagnostik: `OXY_oxy_dsf` (`mmol O2/m2/d`, `:433`), `OXY_oxy_dsfv` (`mmol O2/m3/d`, `:437`, hanya bila `diag_level > 9`).

Parameter (`aed_oxygen.F90`):

| Parameter | Default | Dipakai |
|---|---:|---|
| `Fsed_oxy` | -20.0 (`:147`) | sumber flux; dibagi `86400` saat disimpan (`:221`) |
| `Ksed_oxy` | 30.0 (`:154`) | pembentuk `fDO` (`:405`) |
| `theta_sed_oxy` | 1.0 (`:162`) | pembentuk `fT` (`:404`) |
| `Fsed_oxy_variable` | `''` (`:170`) | nama variabel sheet pengganti `Fsed_oxy` (`:223`, `:238`) |

## Penyedia eksternal: `aed_sedflux`

`aed_sedflux` mendaftarkan variabel sheet `SDF_Fsed_oxy` (`Fsed_oxy`, `mmol O2/m2/d`) dari blok `&aed_sed_constant` (`aed_sedflux.F90:480`, `:606-607`), menandainya variabel konstan (`:681`), dan menulis nilainya tiap langkah (`:816`).

| Aspek | Nilai |
|---|---|
| Nama variabel | `SDF_Fsed_oxy` |
| Satuan | `mmol O2/m2/d` |
| Dibaca oleh | `aed_oxygen` lewat `Fsed_oxy_variable` (`aed_oxygen.F90:238`) |
| Penentu cabang | `aed_is_const_var` (`aed_oxygen.F90:409`) |

Tidak ada salinan rumus flux sediment O2 di modul air lain.

## Opsi yang tersedia

Tidak ada parameter pemilih mode. Cabang yang ada:

| Kondisi | Perhitungan |
|---|---|
| `use_sed_model` salah | `data%Fsed_oxy * MIN(3, fDO * fT)` (`:415`) |
| `use_sed_model` benar, variabel const | `nilai variabel * MIN(3, fDO * fT) / 86400` (`:410`) |
| `use_sed_model` benar, variabel non-const | `nilai variabel / 86400` (`:412`) |

## Menambahkan opsi

Bagian ini belum memiliki pemilih rumus. Bila diperlukan, contohnya `fsed_oxy_model`:

1. Tambahkan `INTEGER :: fsed_oxy_model = 1` di blok deklarasi namelist (`aed_oxygen.F90:124-192`), daftarkan di `NAMELIST /aed_oxygen/` (`:203-207`), salin ke `data%` (`:220-225`).
2. Ganti blok `:404-416` dengan percabangan `SELECT CASE (data%fsed_oxy_model)`; pertahankan konversi `/86400` saat flux ditulis bila sumber memakai basis per hari.
3. Bila rumus baru memerlukan variabel eksternal, cari dengan pola `Fsed_oxy_variable` (`:223`, `:238`).
4. Tetapkan nilainya di `&aed_oxygen`, jalankan simulasi, dan periksa keluaran `OXY_oxy_dsf`.
5. Perbarui tabel "Opsi yang tersedia" pada kartu ini.

## Catatan implementasi

- **Tanda default negatif.** `Fsed_oxy = -20.0` (`:147`) dan flux ditambahkan langsung ke `_FLUX_VAR_(id_oxy)` (`:426`). Nilai negatif mengurangi O2 air; nilai positif menambah O2 air.
- **`MIN(3, fDO * fT)` tidak berlaku pada variabel eksternal non-const.** Cabang `:412` hanya membagi nilai variabel dengan `86400`; faktor oksigen dan suhu dilewati.
- **Penanda const.** Penentuan cabang memakai `aed_is_const_var` (`aed_oxygen.F90:409`, definisi di `aed_core.F90:1006-1016`); `aed_sedflux` menandai variabelnya lewat `aed_set_const_var` (`aed_sedflux.F90:681`).
- **`use_sed_model` hanya dari string.** Nilainya `Fsed_oxy_variable /= ''` (`:223`); tidak ada pemeriksaan apakah `id_Fsed_oxy` berhasil ditemukan.
- **Satuan `Fsed_oxy` dan variabel eksternal.** Parameter namelist dibagi `86400` saat disimpan (`:221`); variabel eksternal dibagi `86400` saat dibaca (`:410`, `:412`); diagnostik dikali `86400` saat ditulis (`:433`, `:437`).
- **Diagnostik 3D.** `OXY_oxy_dsfv` dibagi tebal lapisan `dz` dari `id_lht` (`:436-437`).

## Lokasi kode

| Bagian | Lokasi |
|---|---|
| Namelist `&aed_oxygen` | `aed_oxygen.F90:203-207` |
| Default `Fsed_oxy`, `Ksed_oxy`, `theta_sed_oxy`, `Fsed_oxy_variable` | `:147`, `:154`, `:162`, `:170` |
| Penyimpanan parameter dan `use_sed_model` | `:220-223` |
| Pencarian `Fsed_oxy_variable` | `:238` |
| Diagnostik | `:245-246`, `:251-252` |
| Rutin bentik | `:375-439` |
| Faktor `fT`, `fDO` dan cabang sumber | `:404-416` |
| Penulisan flux dan diagnostik | `:426`, `:433`, `:437` |
| Penyedia `SDF_Fsed_oxy` | `aed_sedflux.F90:480`, `:606-607`, `:681`, `:816` |
| Dispatcher | `glm_aed.F90:1453`, `:1396`; `aed_api.F90:2049-2051` |
