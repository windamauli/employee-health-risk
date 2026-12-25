# AI-Use Log
 
**Winda Mauli Kristy** · Employee Health Risk Early Warning

 
## 1. Business Problem 

| |                                                                                                                                          |
|---|------------------------------------------------------------------------------------------------------------------------------------------|
| **Date + tool** | 12 Des 2026 · Claude                                                                                                                     |
| **Task** | Menentukan business problem untuk capstone project                                                                                       |
| **Prompt** | Lihat di bawah tabel                                                                                                                     |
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
| **Prompt** | Lihat di bawah tabel                                                            |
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
| **Prompt** | Lihat di bawah tabel                                                                                                                                                                                                                                                                                                                                                                  |
| **What AI produced** | program preventif yaitu program pencegahan diabetes cocok digunakan untuk capstone                                                                                                                                                                                                                                                                                                    |
| **Verification done** | Mencocokan dengan data yang ada serta informasi mengenai indicator yang akan digunakan                                                                                                                                                                                                                                                                                                |
| **Decision** | **[x] Accept** · [] Revise · [ ] Reject                                                                                                                                                                                                                                                                                                                                               |                                        |
| **Why** | Program preventif yang diusulkan sebelumnya merupakan program tes lab tambahan, namun program itu ternyata sudah diberikan perusahaan ke semua pegawai. Program pencegahan diabetes dipilih karena kuota perusahaan yang terbatas sehingga tidak semua pegawai bisa mengikutinya. Indicator HbA1c juga masih bisa digunakan untuk memilih pegawai yang perlu mengikuti program ini.SS |

**Prompt:**
> Jika kamu HC, menurutmu program pencegahan diabetes cocok tidak untuk capstone ini? karena program tes lab tambahan sebelumnya ternyata memang sudah diberikan kesemua pegawai. Program pencegahan ini secara harga mahal, jadi perlu dibatasi dan bisa tidak dengan menggunakan indicator HbA1c?