# Peta kode `libaed-water`

Dokumen ini adalah katalog untuk mencari file Fortran di `libaed-water`. Setiap baris menjawab: file ini tugasnya apa, seberapa rinci petanya, dan di mana catatan lanjutannya.

> **Versi sumber yang dipetakan:** `libaed-water` commit `86b892e30c81b297ed40fb59f41d57badaf07b6f`, terpasang sebagai submodule pada `glm-aed` commit `a2545318373818a4c15e76655ba1c514062eef3b`. Nomor baris mengacu pada versi itu dan dapat berubah pada commit berikutnya.

## Cara membaca kolom

- **Baris** adalah jumlah baris fisik saat pemetaan; termasuk baris kosong dan komentar.
- **Prefix** adalah awalan nama variabel yang AED pasangkan ke variabel modul. Contohnya nama lokal `ch4` milik modul metana menjadi `CH4_ch4`. Tanda `—` berarti file itu tidak didaftarkan sebagai model ber-prefix melalui `aed_water`.
- **Tier** menunjukkan bentuk dan kedalaman catatan, bukan peringkat pentingnya file. **1** berarti model proses dibahas sampai konfigurasi, alur data, dan algoritma; **2** berarti fondasi/penghubung bersama dibahas menurut fungsi dan hubungan pemakai; **3** berarti alat bantu khusus dicatat ringkas. **Solver geokimia** diberi label tersendiri karena algoritmanya dibahas setelah penghubung geokimia yang memakainya.
- **Status** membedakan kartu yang sudah ditulis dari yang belum. Pembagian tier selain pilot masih awal dan boleh dikoreksi saat file dibaca.

## Daftar file

| File | Baris | Modul Fortran | Prefix | Peran singkat | Tier rencana | Catatan |
|---|---:|---|---|---|---:|---|
| `aed_bio_particles.F90` | 570 | `aed_bio_particles` | `PTM` | Biologi partikel bergerak | 1 | Belum ditulis |
| `aed_bio_utils.F90` | 707 | `aed_bio_utils` | — | Bantuan untuk proses biologi | 3 | Belum ditulis |
| `aed_carbon.F90` | 1674 | `aed_carbon` | `CAR` | Siklus karbon | 1 | Belum ditulis |
| `aed_common.F90` | 732 | `aed_common` | — | Menemukan, membuat, dan memanggil model | 2 | Belum ditulis |
| `aed_core.F90` | 1317 | `aed_core` | — | Daftar variabel dan penyimpanan data bersama | 2 | Belum ditulis |
| `aed_csv_reader.F90` | 854 | `aed_csv_reader` | — | Membaca berkas CSV | 3 | Belum ditulis |
| `aed_dummy.F90` | 262 | `aed_dummy` | `DUM` | Model contoh/minimal | 1 | Belum ditulis |
| `aed_external.F90` | 247 | `aed_external` | — | Penghubung data luar ke AED | 2 | Belum ditulis |
| `aed_gclib.F90` | 1790 | `aed_gclib` | — | Dukungan pustaka geokimia | 2 | Belum ditulis |
| `aed_gcsolver.F90` | 4670 | `aed_gcsolver` | — | Mesin penyelesaian hitungan geokimia | solver | Belum ditulis |
| `aed_gctypes.F90` | 1035 | `aed_gctypes` | — | Jenis data geokimia | 2 | Belum ditulis |
| `aed_geochemistry.F90` | 1010 | `aed_geochemistry` | `GEO` | Model proses geokimia | 1 | Belum ditulis |
| `aed_habitat_water.F90` | 321 | `aed_habitat_water` | `HAB` | Model habitat dalam air | 1 | Belum ditulis |
| `aed_methane.F90` | 948 | `aed_methane` | `CH4` | Metana di air, sedimen, dan permukaan air | 1 | [Kartu metana](files/aed_methane.md) |
| `aed_methane_bubbles.F90` | 1032 | `aed_methane_bubbles` | `BUB` | Pergerakan dan pelarutan gelembung metana | 1 | Belum ditulis |
| `aed_nitrogen.F90` | 1017 | `aed_nitrogen` | `NIT` | Siklus nitrogen | 1 | Belum ditulis |
| `aed_noncohesive.F90` | 578 | `aed_noncohesive` | `NCS` | Sedimen non-kohesif | 1 | Belum ditulis |
| `aed_organic_matter.F90` | 1576 | `aed_organic_matter` | `OGM` | Bahan organik | 1 | Belum ditulis |
| `aed_oxygen.F90` | 472 | `aed_oxygen` | `OXY` | Oksigen terlarut | 1 | Belum ditulis |
| `aed_pathogens.F90` | 856 | `aed_pathogens` | `PAT` | Patogen di air | 1 | Belum ditulis |
| `aed_pesticides.F90` | 1044 | `aed_pesticides` | `PST` | Pestisida dan proses terkait | 1 | Belum ditulis |
| `aed_phosphorus.F90` | 604 | `aed_phosphorus` | `PHS` | Siklus fosfor | 1 | Belum ditulis |
| `aed_phyto_abm.F90` | 1583 | `aed_phyto_abm` | `PAM` | Fitoplankton berbasis individu/agen | 1 | Belum ditulis |
| `aed_phytoplankton.F90` | 1664 | `aed_phytoplankton` | `PHY` | Fitoplankton | 1 | Belum ditulis |
| `aed_pibm_utils.F90` | 1103 | `aed_pibm_utils` | — | Bantuan untuk model berbasis individu/partikel | 3 | Belum ditulis |
| `aed_sedflux.F90` | 865 | `aed_sedflux` | `SDF` | Pertukaran materi antara sedimen dan air | 1 | Belum ditulis |
| `aed_silica.F90` | 264 | `aed_silica` | `SIL` | Silika | 1 | Belum ditulis |
| `aed_totals.F90` | 394 | `aed_totals` | `TOT` | Model besaran total | 1 | Belum ditulis |
| `aed_tracer.F90` | 452 | `aed_tracer` | `TRC` | Model zat pelacak | 1 | Belum ditulis |
| `aed_util.F90` | 1835 | `aed_util` | — | Rumus dan fungsi bantu yang dipakai lintas model | 2 | Belum ditulis |
| `aed_water.F90` | 148 | `aed_water` | — | Daftar model air yang dapat dibuat dan prefix-nya | 2 | Belum ditulis |
| `aed_zoop_utils.F90` | 154 | `aed_zoop_utils` | — | Fungsi bantuan zooplankton | 3 | Belum ditulis |
| `aed_zooplankton.F90` | 733 | `aed_zooplankton` | `ZOO` | Zooplankton | 1 | Belum ditulis |

Jumlah: **33 file** dan **32.511 baris fisik** pada commit sumber yang dicatat di atas. Tier 1 berisi 21 model yang tercantum di `aed_water.F90`; tier 2 berisi 7 fondasi/penghubung; tier 3 berisi 4 alat bantu; solver geokimia 1 file. Banyaknya baris membantu memperkirakan waktu baca, bukan mengukur pentingnya file.

## Urutan membaca

Mulai dari [kontrak inti](01-CORE-CONTRACT.md) untuk memahami istilah yang dipakai berulang. Setelah itu baca [kartu metana](files/aed_methane.md) sebagai contoh cara mengikuti satu model dari pengaturan sampai hitungan dan pemanggilnya. File model lain akan mendapat kartu dengan susunan yang sama setelah contoh ini ditinjau.

### Sumber inventaris

Jumlah baris dan nama file dihitung dari `glm-source/libaed-water/src/*.F90`. Nama model dan prefix diperiksa pada `src/aed_water.F90`; untuk file non-model, tanda `—` berarti prefix model tidak berlaku. Deskripsi peran adalah ringkasan untuk navigasi, bukan definisi lengkap isi file.
