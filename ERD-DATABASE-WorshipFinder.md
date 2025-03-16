# Entity Relationship Diagram WorshipFinder
[ERD Database Sementara](https://drive.google.com/file/d/1z6QJMoFmuas805UI0107L5QQG0xDBfzs/view?usp=sharing)

_ERD Database WorshipFinder ini bersifat sementara, dikarenakan nantinya akan menyesuaikan pembuatan website._

Sedikit penjelasan mengenai relasi tiap tabel dalam diagram ERD yang kami buat:

1. Users → Mengajukan → Tempat Ibadah Request
Relasi ini menunjukkan bahwa seorang pengguna (Users) dapat mengajukan permintaan untuk menambahkan tempat ibadah baru ke dalam sistem. Satu pengguna dapat mengajukan banyak permintaan, tetapi setiap permintaan hanya diajukan oleh satu pengguna.

2. Users → Memverifikasi → Tempat Ibadah Approval
Relasi ini menggambarkan bahwa seorang admin (Users) memiliki kewenangan untuk memverifikasi permintaan penambahan tempat ibadah (Tempat Ibadah Request). Admin dapat memverifikasi banyak permintaan, tetapi satu permintaan hanya dapat diverifikasi oleh satu admin.

3. Tempat Ibadah Request → Memiliki → Tempat Ibadah Approval
Relasi ini menunjukkan bahwa setiap permintaan tempat ibadah (Tempat Ibadah Request) akan memiliki satu entri status verifikasi (Tempat Ibadah Approval), yang dapat berupa pending, konfirmasi, atau gagal.

4. Tempat Ibadah → Memiliki → Fasilitas
Relasi ini menggambarkan bahwa satu tempat ibadah dapat memiliki banyak fasilitas (one-to-many). Sebaliknya, satu fasilitas hanya dapat dimiliki oleh satu tempat ibadah tertentu.

5. Tempat Ibadah → Memiliki → Jadwal Ibadah
Relasi ini menunjukkan bahwa satu tempat ibadah bisa memiliki banyak jadwal ibadah (one-to-many). Namun, setiap jadwal ibadah hanya berlaku untuk satu tempat ibadah.

6. Users → Memberikan → Ulasan
Relasi ini menunjukkan bahwa seorang pengguna dapat memberikan ulasan terhadap tempat ibadah yang ada di sistem. Seorang pengguna bisa memberikan banyak ulasan, tetapi satu ulasan hanya diberikan oleh satu pengguna.

7. Ulasan → Memiliki → Tempat Ibadah
Relasi ini menunjukkan bahwa setiap ulasan yang diberikan oleh pengguna terkait dengan satu tempat ibadah tertentu (one-to-one). Namun, satu tempat ibadah bisa memiliki banyak ulasan dari berbagai pengguna (one-to-many).