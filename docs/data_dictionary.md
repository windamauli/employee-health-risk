# Data Dictionary

Data: `data-mcu-employee-refined.csv` (tidak diunggah karena berisi data kesehatan pegawai)

- **Satu baris** = 1 pegawai yang HbA1c-nya normal di MCU tahun n dan punya hasil HbA1c di MCU tahun n+1
- **Key** = `nip` (sudah di-masking)
- **Jumlah** = 2.824 pegawai
- **Tahun n** = 2024, **tahun n+1** = 2025

Semua kolom berasal dari MCU tahun n, kecuali `hba1c_n1` dan `target`.

## Primary Key

| Kolom | Arti | Isi | Kosong | Kegunaan |
|---|---|---|---|---|
| `nip` | ID pegawai, sudah di-masking | teks | 0 | Key |
| `tanggal_mcu` | Tanggal MCU tahun n | tanggal | 0 | Menentukan tahun |
| `tahun` | Tahun dari `tanggal_mcu` | 2024 | 0 | Menentukan tahun |

## Target

| Kolom | Arti | Isi | Kosong | Kegunaan |
|---|---|---|---|---|
| `hba1c_n1` | HbA1c di MCU tahun n+1 | % | 0 | Membuat target. **Tidak boleh jadi input** |
| `target` | Apakah HbA1c tahun n+1 ≥5,7% | 1 = ya (238), 0 = tidak (2.586) | 0 | Yang diprediksi |

## Input: hasil lab

| Kolom | Arti | Satuan | Rentang | Kosong |
|---|---|---|---|---|
| `gula_darah_hba1c` | HbA1c tahun n, bentuk asli (teks) | % | <5,7 | 0 |
| `hba1c` | HbA1c tahun n, sudah menjadi angka | % | <5,7 | 0 |
| `gula_darah_puasa` | Gula darah puasa | mg/dL | 60–126 | 9 |
| `profil_lipid_cholesterol_total` | Kolesterol total | mg/dL | 102–356 | 0 |
| `profil_lipid_hdl` | Kolesterol HDL | mg/dL | 26–128 | 0 |
| `profil_lipid_ldl` | Kolesterol LDL | mg/dL | 46–280 | 0 |
| `profil_lipid_trigliseride` | Trigliserida | mg/dL | 28–726 | 0 |
| `fungsi_hati_sgot` | SGOT, fungsi hati | U/L | 8–311 | 0 |
| `fungsi_hati_sgpt` | SGPT, fungsi hati | U/L | 3–516 | 0 |
| `fungsi_ginjal_kreatinin` | Kreatinin, fungsi ginjal | mg/dL | 0,35–2,05 | 0 |
| `asam_urat` | Asam urat | mg/dL | 0,6–11,4 | 0 |
| `hematologi_hb` | Hemoglobin | g/dL | 7,4–21,9 | 3 |
| `hematologi_leukosit` | Leukosit (sel darah putih) | ribu/µL | 1,6–21,2 | 3 |

## Input: pemeriksaan fisik

| Kolom | Arti | Satuan | Rentang | Kosong |
|---|---|---|---|---|
| `berat_badan` | Berat badan | kg | 34,85–132 | 3 |
| `tinggi_badan` | Tinggi badan | cm | 122,5–197 | 3 |
| `bmi` | Berat badan (kg) ÷ tinggi badan (m)², dihitung di `03_eda` | kg/m² | - | 3 |
| `tekanan_darah_sistol` | Tekanan darah sistol | mmHg | 80–190 | 4 |
| `tekanan_darah_diastol` | Tekanan darah diastol | mmHg | 20–140 | 4 |
| `denyut_nadi` | Denyut nadi | kali/menit | 42–180 | 3 |

## Input: profil dan kebiasaan

| Kolom | Arti | Isi | Kosong |
|---|---|---|---|
| `usia` | Usia saat MCU tahun n | 23–55 tahun | 0 |
| `jenis_kelamin` | Jenis kelamin | Laki - laki (1.790), Perempuan (1.034) | 0 |
| `kebiasaan_merokok` | Pengakuan pegawai tentang merokok | teks, diawali "ya" atau "tidak" | 7 |
| `kebiasaan_olahraga` | Pengakuan pegawai tentang olahraga | teks, diawali "ya" atau "tidak" | 7 |
| `obat_rutin` | Apakah minum obat rutin, dari `kebiasaan_obat_rutin` | 1 = ya, 0 = tidak | 24 |

## Filter ata

| Kolom | Arti | Isi |
|---|---|---|
| `ada_diabetes` | Punya obat atau riwayat diabetes, dari `kebiasaan_obat_rutin` dan `riwayat_penyakit_sendiri` | Semua 0, karena yang bernilai 1 sudah dikeluarkan |

## Kolom yang tidak dipakai

| Kolom | Alasan |
|---|---|
| Semua hasil MCU tahun n+1, kecuali HbA1c untuk target | Belum diketahui saat keputusan dibuat |
| `kesimpulan`, `saran`, `pemeriksaan_fisik`, `status_kesehatan` | Catatan dokter berupa teks bebas |
| `bmi_who` | Sebagian tidak terbaca atau tidak cocok dengan berat dan tinggi badan, jadi BMI dihitung ulang |

