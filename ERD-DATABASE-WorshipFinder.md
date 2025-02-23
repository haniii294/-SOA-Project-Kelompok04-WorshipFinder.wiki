[ERD Database WorshipFinder](https://app.diagrams.net/#G13DnShzC0F_6JGPyH5kvC5OTb8GftzAjZ#%7B%22pageId%22%3A%22DeXZuMEGWbDlarv7Grsp%22%7D)




Sedikit penjelasan mengenai relasi tiap tabel dalam diagram ERD yang kami buat:

1. Users → Mencari → Tempat_Ibadah  
Relasi antara Tabel Users dan Tabel Tempat_Ibadah ini menggambarkan interaksi Users dalam mencari informasi tentang rumah ibadah terdekat, relasi nya menunjukkan bahwa Users dapat mencari banyak tempat ibadah. Namun, satu tempat ibadah hanya bisa dicari oleh satu Users dalam satu kali pencarian.
  
2. Users → Mendaftar → Kontak
Relasi antara Tabel Users dan Tabel Kontak ini menggambarkan  bahwa Users dapat mendaftar dan memiliki data kontak yang tersimpan di tabel Kontak. Yang dimana data yang ada pada data kontak ini mencakup nama, email, nomor telepon, dan password Users.

3. Tempat_Ibadah → Memiliki → Fasilitas
Relasi antara Tabel Tempat_Ibadah dan Tabel Fasilitas ini memiliki relasi one-to-many yang dimana relasi tersebut menggambarkan bahwa satu tempat ibadah dapat memiliki banyak fasilitas. Sementara untuk satu fasilitas hanya dapat dimiliki oleh satu tempat ibadah.  
   
4. Tempat_Ibadah → Memiliki → Form
Relasi antara Tabel Tempat_Ibadah dengan Tabel Form ini mempunyai relasi one-to-one yang dimana relasi ini menggambarkan bahwa setiap Tempat_Ibadah memiliki satu data tambahan berupa Form yang menyimpan informasi tambahan seperti kapasitas, alamat, kota, dan waktu operasi.