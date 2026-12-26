# AI-Use Log
 
**Winda Mauli Kristy** · Employee Health Risk Early Warning

 
## 1. Business Problem 

| |                                                                                                                                          |
|---|------------------------------------------------------------------------------------------------------------------------------------------|
| **Date + tool** | 12 Des 2026 · Claude                                                                                                                     |
| **Task** | Menentukan business problem untuk capstone project                                                                                       |
| **What AI produced** | Dikatakan bahwa bisnis problem tersebut perlu menggunakan data science karena memerlukan prediksi namun tetap harus melihat kondisi data |
| **Verification done** | Menimbang jawaban dengan ketersedian data yang belum bisa dilihat                                                                        |
| **Decision** | **[x] Accept** · [] Revise · [ ] Reject                                                                                                  |
| **Why** | Business problemnya untuk saat ini bisa dipakai, namun perlu melihat lagi kondisi data                                                   |

**Prompt:**
> Act like a data scientist 
Context = aku perlu membuat capstone project mengenai hasil MCU pegawai. dan bisnis problem ku ada HC perlu menentukan apakah pegawai tersebut perlu melakukan test lab tamahan di periode MCU berikutnya. Hal ini dikarenakan, perusahaan selanjutnya hanya akan melakukan test MCU basic atau umum kesemua pegawai dan hanya pegawai yang dinilai berisiko tinggi yang perlu melakukan tes lab tambahan. Dari bisnis problem ini apakah bisa menggunakan data science atau cukup data analisis saja?

## 2. Tes Lab yang akan diprediksi

| |                                                                                 |
|---|---------------------------------------------------------------------------------|
| **Date + tool** | 12 Des 2026 · Claude                                                            |
| **Task** | Menentukan variable penentu yang akan diprediksi                                |
| **What AI produced** | Usulan memprediksi hasil gula darah dan HbA1c                                           |
| **Verification done** | Mencocokan dengan isi MCU Umum                                                  |
| **Decision** | [ ] Accept · **[x] Revise** · [ ] Reject |                                        |
| **Why** | Gula darah sudah ada di MCU umum, jadi hanya HbA1c yang dipakai sebagai target. |

**Prompt:**
> dari setiap variable hasil MCU yang, variable mana yang bisa digunakan sebagai prediksi dan penentu bahwa pegawai itu perlu melakukan tes lab tambahan

## 3. Perubahan program preventif yang akan digunakan sebagai option untuk capstone

| |                                                                                                                                                                                                                                                                                                                                                                                       |
|---|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Date + tool** | 24 Des 2026 · Claude                                                                                                                                                                                                                                                                                                                                                                  |
| **Task** | Perubahan program preventif yang akan digunakan sebagai option untuk capstone                                                                                                                                                                                                                                                                                                         |
| **What AI produced** | program preventif yaitu program pencegahan diabetes cocok digunakan untuk capstone                                                                                                                                                                                                                                                                                                    |
| **Verification done** | Mencocokan dengan data yang ada serta informasi mengenai indicator yang akan digunakan                                                                                                                                                                                                                                                                                                |
| **Decision** | **[x] Accept** · [] Revise · [ ] Reject                                                                                                                                                                                                                                                                                                                                               |                                        |
| **Why** | Tes sudah dilakukan ke hampir semua pegawai, jadi keputusan "siapa yang perlu tes" kurang relevan. Keputusannya diganti menjadi siapa yang mengikuti program pencegahan diabetes. |

**Prompt:**
> Jika kamu HC, menurutmu program pencegahan diabetes cocok tidak untuk capstone ini? karena program tes lab tambahan sebelumnya ternyata memang sudah diberikan kesemua pegawai. Program pencegahan ini secara harga mahal, jadi perlu dibatasi dan bisa tidak dengan menggunakan indicator HbA1c?

## 4. Menghitung today's value (recall baseline)

| | |
|---|---|
| **Date + tool** | 24 Des 2026 · Claude |
| **Task** | Menghitung today's value (recall baseline) |
| **What AI produced** | Nilai 52,9% (126 dari 238 pegawai) dan query SQL untuk menghitungnya |
| **Verification done** | Menjalankan query sendiri di PostgreSQL. Hasilnya sama, 52,9% |
| **Decision** | **[x] Accept** · [ ] Revise · [ ] Reject |
| **Why** | Angkanya cocok dengan hasil hitungan saya sendiri. |

**Prompt:**
> Act like senior data scientist, bantu aku untuk menghitung today's value (recall baseline) dari data ini 

## 5. Perhitungan BMI

| |                                                                                                      |
|---|------------------------------------------------------------------------------------------------------|
| **Date + tool** | 25 Des 2026 · Claude                                                                                 |
| **Task** | Memeriksa perhitungan BMI                                                                            |
| **What AI produced** | Kode yang menghitung BMI dari berat dan tinggi badan, walaupun kolom bmi_who sudah ada               |
| **Verification done** | Meminta AI membandingkan keduanya: 99,1% sama, dan 25 nilai bmi_who tidak terbaca                    |
| **Decision** | **[x] Accept** · [ ] Revise · [ ] Reject                                                             |
| **Why** | Hasilnya hampir sama, dan hitungan ulang memberi nilai untuk pegawai yang bmi_who-nya tidak terbaca. |

**Prompt:**
> Bantu untuk mengecek apakah lebih baik menghitung BMI ulang atau menggunakan bmi_who? karena di dataet terdapat value untuk column bmi_who yang isinya empty string atau '-'