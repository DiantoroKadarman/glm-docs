# `aed_oxygen_sat` — kelarutan O2 dan koreksi tekanan

> Sumber: `libaed-water` commit `86b892e30c81b297ed40fb59f41d57badaf07b6f`. Nomor baris mengacu pada commit tersebut dan dapat berubah pada commit lain.

Kelarutan O2 di air dihitung fungsi `aed_oxygen_sat` (`aed_util.F90:540-567`). Nilainya dipakai di dua tempat pada modul `aed_oxygen`: sebagai konsentrasi setimbang untuk flux permukaan dan sebagai pembanding diagnostic saturasi. Koreksi tekanan untuk ketinggian dihitung fungsi `aed_oxygen_fp` (`aed_oxygen.F90:444-469`). Bagian ini tidak memiliki pemilih mode.

## Peta

```mermaid
flowchart TD
    A["aed.nml blok aed_oxygen: altitude, diag_level"] --> B["aed_define_oxygen — aed_oxygen.F90:109"]
    B -- sekali saat simulasi mulai --> C["data%altitude = altitude — :225; data%id_temp — :260; data%id_salt — :261; data%id_oxy_sat didaftarkan bila diag_level > 0 — :242-243"]
    C --> D1["aed_calculate_surface_oxygen — aed_oxygen.F90:273"]
    C --> D2["aed_calculate_oxygen — aed_oxygen.F90:341 untuk tiap lapisan air"]
    D1 --> E1["baca temp :300; salt :301"]
    E1 --> F1["f_pres = 1; jika altitude > 1 f_pres = aed_oxygen_fp(altitude, 10) — :319-320 fungsi :444-469"]
    F1 --> G1["Coxy_air = f_pres x aed_oxygen_sat(salt, temp) — :321 fungsi aed_util.F90:540-567"]
    G1 --> H1["oxy_atm_flux = koxy_trans x (Coxy_air - oxy) — :324"]
    H1 --> I1["_FLUX_VAR_T_(id_oxy) = oxy_atm_flux — :327"]
    D2 --> E2["baca temp :357; salt :358; oxy :361"]
    E2 --> F2["f_pres = 1; jika altitude > 1 f_pres = aed_oxygen_fp(altitude, 10) — :364-365"]
    F2 --> G2["coxy_sat = f_pres x aed_oxygen_sat(salt, temp) — :366"]
    G2 --> H2["diag OXY_sat = (oxy/coxy_sat) x 100 — :369"]
```

## Istilah yang digunakan

| Istilah | Arti | Di kode |
|---|---|---|
| kelarutan O2 | konsentrasi O2 saat air setimbang dengan udara pada suhu dan salinitas tertentu | `aed_oxygen_sat`, `Coxy_air`, `coxy_sat` |
| saturasi | persen O2 aktual terhadap nilai setimbang | `OXY_sat` |
| `altitude` | ketinggian lokasi dalam meter; mengubah tekanan udara | `aed_oxygen.F90:187`, `:225` |
| `f_pres` | faktor koreksi tekanan akibat ketinggian | `:319-320`, `:364-365` |

## Aktif jika

1. `aed.nml` → `&aed_models` memuat `'aed_oxygen'`.
2. Rutin permukaan (`aed_oxygen.F90:273`) dipanggil saat tidak ada es (`glm_aed.F90:1485`; `glm_api_aed.F90:730` → `aed_api.F90:2060`).
3. Rutin kolom (`aed_oxygen.F90:341`) dipanggil untuk setiap lapisan air (`glm_aed.F90:1495`, `aed_api.F90:2071`).
4. Koreksi tekanan aktif bila `altitude > 1` (`:320`, `:365`); selain itu `f_pres = 1.0`.

## Contoh konfigurasi

```text
&aed_models
    models = 'aed_oxygen',
/

&aed_oxygen
    oxy_initial = 300.0
    altitude = 0.0
    diag_level = 10
/
```

Syarat variabel yang dirujuk:

- `temperature` dan `salinity` disediakan GLM (`aed_oxygen.F90:260-261`).
- `altitude > 1` menyalakan koreksi tekanan; satuan meter.
- Diagnostik `OXY_sat` didaftarkan bila `diag_level > 0` (`:241-243`).

## Rumus

Kelarutan O2 (`aed_oxygen_sat`, `aed_util.F90:540-567`, sumber Riley dan Skirrow 1974):

```text
Tabs = temp + 273.15
buf1 = -173.4292 + 249.6339*100/Tabs + 143.3483*ln(Tabs/100)
buf2 = 21.8492*Tabs/100
buf3 = salt * (-0.033096 + 0.014259*Tabs/100 - 0.0017*(Tabs/100)^2)

sol_coeff    = buf1 - buf2 + buf3
aed_oxygen_sat = 1.42763 * exp(sol_coeff) / 32 * 1e3     ! g/m3 -> mmol O2/m3
```

Koreksi tekanan (`aed_oxygen_fp`, `aed_oxygen.F90:444-469`):

```text
p_SL = 101.325
p_H  = p_SL * exp((9.81/(287.0*0.0065)) * ln((288.0 - 0.0065*altitude)/288.0))
p_vap = exp((-216961/air_temp - 3840.7)/air_temp + 16.4754)   ! bila air_temp > 0

f_pres = (p_H/p_SL) * ((1.0 - p_vap/p_H) / (1.0 - p_vap/p_SL))
```

| Simbol | Arti | Satuan di kode |
|---|---|---|
| `aed_oxygen_sat` | konsentrasi O2 setimbang | `mmol O2/m3` |
| `temp` | suhu air lokal | derajat Celsius |
| `salt` | salinitas | psu |
| `altitude` | ketinggian lokasi | meter |
| `air_temp` | suhu udara untuk koreksi tekanan; selalu dikirim `10.` (`:320`, `:365`) | derajat Celsius |

Pemakaian di modul:

| Lokasi | Hasil | Dipakai untuk |
|---|---|---|
| `aed_oxygen.F90:321` | `Coxy_air = f_pres * aed_oxygen_sat(salt, temp)` | flux permukaan `:324` |
| `aed_oxygen.F90:366` | `coxy_sat = f_pres * aed_oxygen_sat(salt, temp)` | diagnostic saturasi `:369` |

## Pemakai dalam modul yang sama

| Rutin | Lokasi | Keluaran |
|---|---|---|
| `aed_calculate_surface_oxygen` | `aed_oxygen.F90:273-336` | `Coxy_air` (`:321`), flux permukaan (`:324`, `:327`) |
| `aed_calculate_oxygen` | `aed_oxygen.F90:341-370` | `coxy_sat` (`:366`), diagnostic `OXY_sat` (`:369`) |

Tidak ada salinan rumus ini di modul `aed_water` lain; fungsi `aed_oxygen_sat` hanya dipanggil dari dua titik di atas.

## Opsi yang tersedia

Tidak ada parameter pemilih rumus untuk kelarutan O2. Parameter yang memengaruhi hasil:

| Parameter | Default | Dipakai |
|---|---:|---|
| `altitude` | 0.0 (`aed_oxygen.F90:187`) | menyalakan koreksi tekanan bila `> 1` (`:320`, `:365`) |

## Menambahkan opsi

Bagian ini belum memiliki pemilih rumus. Bila diperlukan, contohnya `oxy_sat_model`:

1. Tambahkan `INTEGER :: oxy_sat_model = 1` di blok deklarasi namelist (`aed_oxygen.F90:124-192`), lalu daftarkan di `NAMELIST /aed_oxygen/` (`:203-207`).
2. Salin ke `data%` di `aed_define_oxygen` (mengikuti pola `:220-225`).
3. Tambahkan fungsi rumus lain di `aed_util.F90` di dekat `aed_oxygen_sat` (`:540-567`).
4. Ganti panggilan `aed_oxygen_sat` di dua titik (`aed_oxygen.F90:321`, `:366`) dengan percabangan `data%oxy_sat_model`.
5. Tetapkan nilainya di `&aed_oxygen`, jalankan simulasi, dan periksa `OXY_sat` serta flux `OXY_oxy_atm`.
6. Perbarui tabel "Opsi yang tersedia" pada kartu ini.

## Catatan implementasi

- **`f_pres` dihitung dua kali.** Rutin permukaan (`:319-320`) dan rutin kolom (`:364-365`) masing-masing menghitung `f_pres` dengan rumus yang sama.
- **`air_temp` tetap 10 °C.** `aed_oxygen_fp` menerima `air_temp` sebagai argumen, tetapi kedua pemanggil selalu mengirim `10.` (`:320`, `:365`), tidak memakai suhu udara sebenarnya.
- **Ambang `altitude > 1`.** Nilai tepat `1` belum mengaktifkan koreksi tekanan (`:320`, `:365`).
- **`OXY_sat` ditulis dua kali.** Rutin permukaan menulis `Coxy_air` (mmol O2/m3) ke `id_oxy_sat` (`:331`), lalu rutin kolom menulis persen `(oxy/coxy_sat)*100` (`:369`). Rutin kolom dipanggil setelah rutin permukaan (`glm_aed.F90:1486`, `:1495`), sehingga nilai akhir yang tersimpan adalah persen.
- **Pembulatan ke satuan mol.** `aed_oxygen_sat` mengonversi g/m3 dengan `/32 * 1e3`, sesuai satuan state `mmol O2/m3` (`aed_oxygen.F90:228`).
- **Nilai `p_vap` dijaga.** Ekspresi eksponen hanya dihitung bila `air_temp > 0` dan nilai eksponennya di atas ambang `1+MINEXPONENT/2` (`:461-465`).

## Lokasi kode

| Bagian | Lokasi |
|---|---|
| Namelist `&aed_oxygen` | `aed_oxygen.F90:203-207` |
| Default `altitude` | `aed_oxygen.F90:187` |
| Penyimpanan `data%altitude` | `:225` |
| Data lingkungan `temp`, `salt` | `:260-261` |
| Diagnostik `OXY_sat` | `:241-243` |
| Fungsi kelarutan O2 | `aed_util.F90:540-567` |
| Fungsi koreksi tekanan | `aed_oxygen.F90:444-469` |
| Pemakaian di rutin permukaan | `aed_oxygen.F90:319-324`, `:331` |
| Pemakaian di rutin kolom | `aed_oxygen.F90:364-369` |
| Dispatcher | `glm_aed.F90:1485-1490`, `:1495`; `aed_api.F90:2060-2071` |
