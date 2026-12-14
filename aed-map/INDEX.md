# Peta rumus AED

Dokumen ini memetakan rumus AED beserta lokasi implementasi dan kondisi aktifnya. Setiap kartu mencatat commit sumber dan nomor baris yang dirujuk.

> Sumber: `libaed-water` commit `86b892e30c81b297ed40fb59f41d57badaf07b6f` (submodule `glm-aed` commit `a254531`). Nomor baris terikat ke commit itu.

## Peta besar — dari nml sampai rumus

```mermaid
flowchart TD
    A["glm.nml — wq_setup: wq_lib dan wq_nml_file"] --> B["aed.nml — aed_models dan blok parameter"]
    B --> C["aed_methane — jalan jika 'aed_methane' ada di models"]
    C --> D["aed_define_methane (aed_methane.F90:114)"]
    D --> E["ch4_piston_model — tukar gas permukaan (:613)"]
    D --> F["mox_model — oksidasi di kolom air (:490)"]
    D --> G["ch4_oxic_prod — produksi dari GPP (:498)"]
    D --> H["fsed_ch4 — sumber dari sedimen (:817)"]
    D --> I["ebb_model — gelembung dan sedimen (:628)"]
```

Kedua file nml memiliki peran berbeda:

| File | Isinya | Kode pembacanya |
|---|---|---|
| `glm.nml` | `&wq_setup`: pakai plugin apa (`wq_lib`) dan file config AED mana (`wq_nml_file`) | `glm_init.c:153-164` |
| `aed.nml` | `&aed_models`: daftar modul yang di-load. Sisanya blok parameter per modul (`&aed_methane`, dst.) | `glm_aed.F90:273-284` atau `aed_api.F90:561-574` |

Modul yang namanya **tidak** ada di `&aed_models` tidak pernah dipanggil, walaupun blok parameternya ditulis lengkap.

## Daftar rumus — metana

| Kartu | Proses | Kode | Aktif jika | Status |
|---|---|---|---|---|
| [ch4_piston_model](methane/ch4_piston_model.md) | CH4 keluar/masuk lewat permukaan air | `aed_methane.F90:613` | `'aed_methane'` di `&aed_models`, tidak sedang es | ✅ ditulis |
| `mox_model` | Oksidasi CH4 di kolom air | `aed_methane.F90:490` | `'aed_methane'` di `&aed_models` | ⬜ belum |
| `ch4_oxic_prod` | Produksi CH4 dari GPP fitoplankton | `aed_methane.F90:498` | `ch4_oxic_prod > 0` | ⬜ belum |
| `fsed_ch4` | Sumber CH4 dari sedimen | `aed_methane.F90:817` | `'aed_methane'` + oksigen terhubung | ⬜ belum |
| `ebb_model` | Gelembung dan model sedimen | `aed_methane.F90:628` | `ebb_model > 0` untuk bagian sedimen | ⬜ belum |

Setiap rumus metana memiliki salinan pada `aed_carbon.F90` yang aktif melalui jalur konfigurasi berbeda. Perbedaan tersebut dicatat pada masing-masing kartu.

## Peta balik — file → kartu

| File | Kartu yang menyentuhnya |
|---|---|
| `aed_methane.F90` | `ch4_piston_model`, `mox_model`, `ch4_oxic_prod`, `fsed_ch4`, `ebb_model` |
| `aed_carbon.F90` | `ch4_piston_model` (salinan), `mox_model` (salinan), `fsed_ch4` (salinan), `ebb_model` (salinan) |
| `aed_util.F90` | `ch4_piston_model` (fungsi `aed_gas_piston_velocity`) |
| `glm_aed.F90` / `aed_api.F90` | pemanggil dispatcher (lihat bagian "Aktif jika" pada tiap kartu) |

## Model lain

Belum dipetakan. Pola yang dipakai sama: satu kartu per sakelar/rumus, bukan satu kartu per file.
