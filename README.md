# 🏫 LAPORAN PRAKTIKUM P5 - SMP Mentari

Aplikasi website sekolah berbasis Laravel yang menampilkan informasi kegiatan sekolah dan fitur buku tamu digital untuk SMP Mentari Ceria.

# Feature Tests 
Test yang menguji keseluruhan flow aplikasi:

✅ Akses Halaman

Halaman buku tamu dapat diakses
View dan data ditampilkan dengan benar
✅ CRUD Operations

Dapat menyimpan pesan tamu dengan data valid
Dapat menampilkan daftar pesan tamu
Pesan ditampilkan berurutan dari yang terbaru
✅ Validasi Form

Validasi nama wajib diisi
Validasi email wajib diisi
Validasi email harus format yang benar
Validasi pesan wajib diisi
Validasi maksimal panjang nama (255 karakter)
Validasi maksimal panjang email (255 karakter)
✅ Edge Cases

Old input tetap ada setelah validasi gagal
Form menampilkan pesan kosong jika belum ada data
Dapat mengirim pesan dengan nama yang mengandung karakter khusus
Dapat mengirim pesan dengan teks panjang
Total: 14 Feature Tests

Unit Tests (tests/Unit/PesanTamuTest.php)
Test yang menguji Model secara isolated:

✅ Model Properties

Model adalah instance dari Eloquent Model
Fillable attributes terdefinisi dengan benar
Model memiliki table name yang benar
Model memiliki primary key yang benar
✅ Mass Assignment

Model memiliki atribut nama yang dapat diisi
Model memiliki atribut email yang dapat diisi
Model memiliki atribut pesan yang dapat diisi
Model dapat menggunakan fill method
Model dapat membuat instance dengan constructor array
✅ Attribute Management

Model dapat set individual attributes
Model dapat get attributes dengan method getAttribute
Model dapat set attributes dengan method setAttribute
✅ Data Types & Length

Model dapat menyimpan nama dengan panjang 255 karakter
Model dapat menyimpan email dengan format panjang
Model dapat menyimpan pesan dengan teks yang sangat panjang
Model dapat menyimpan karakter khusus dalam nama
Model dapat menyimpan unicode characters
✅ Serialization

# Preview Aplikasi SMP Ceria
- Halaman Utama
![WhatsApp Image 2025-10-24 at 23 59 50_7887979e](https://github.com/user-attachments/assets/5026dff1-930a-472f-90c6-88ac8036da24)


- Contoh Inputan
![WhatsApp Image 2025-10-24 at 23 59 50_022ec782](https://github.com/user-attachments/assets/d825c533-6d10-4e25-b855-ade798a020a9)


- Setelah menginput
![WhatsApp Image 2025-10-24 at 23 59 50_5a06cf5f](https://github.com/user-attachments/assets/a0f5ddcc-971e-4a14-9424-3cc289fadf7e)



Model dapat mengkonversi ke array
Model dapat mengkonversi ke JSON
