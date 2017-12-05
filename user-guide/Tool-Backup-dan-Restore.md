Tool *Backup dan Restore Database OpenRetail* digunakan untuk keperluan maintenance database server OpenRetail. Tool ini berfungsi untuk membuat salinan/duplikasi database dalam bentuk file (Backup) dan sewaktu-waktu bisa digunakan untuk keperluan restore data apabila terjadi kerusakan pada pc/server yang digunakan sebagai tempat penyimpanan database.

## Menjalankan Tool Backup dan Restore Database OpenRetail

Setelah proses [instalasi](Instalasi-Tool-Backup-dan-Restore-Database-OpenRetail) selesai, tool *Backup dan Restore Database OpenRetail* siap untuk dijalankan. Adapun langkah-langkahnya seperti berikut:

1. Klik ganda icon Tool Backup dan Restore OpenRetail Database yang ada di desktop atau bisa juga melalui menu Start -> All Programs -> Tool Backup dan Restore OpenRetail Database -> Tool Backup dan Restore OpenRetail Database

   [[images/backup-restore-database-01.png]]

1. Setelah itu akan tampil jendela tool Backup dan Restore Database OpenRetail

   [[images/backup-restore-database-02.png]]
   
## Backup Database

Backup database berfungsi untuk membuat salinan/duplikasi database dalam bentuk file. Lakukan backup database secara berkala, untuk menghindari kehilangan data akibat terjadi kerusakan database yang disebabkan oleh kerusakan hardisk, virus dan dan lain-lain.

Berikut langkah-langkah untuk melakukan backup database:

1. Cek lagi informasi alamat/ip dari server database, disesuaikan dengan alamat/ip dari server database Anda

   [[images/backup-restore-database-03.png]]

1. Aktifkan tab *Backup Database*
          
   Untuk nama file backup database akan terisi secara otomatis dengan format: `DbOpenRetail_Tahun_Bulan_Hari_JamMenitDetik.backup`. Contoh: `DbOpenRetail_2017_11_30_10230.backup`. Kemudian tentukan lokasi penyimpanan file backup dengan menekan tombol [[images/tombol-browser.png]].

   [[images/backup-restore-database-04.png]]

   File hasil backup sebaiknya disimpan terpisah dari server database OpenRetail, seperti di server cadangan atau bisa juga menggunakan media penyimpanan eksternal seperti flash disk. Ini untuk menjaga terjadinya kerusakan hard disk di server database OpenRetail.

   Backup sebaiknya dilakukan secara rutin, misal setelah toko tutup atau minimal seminggu sekali.

1. Untuk memulai proses backup, klik tombol proses

   [[images/backup-restore-database-05.png]]

   Setelah proses backup selesai, perhatikan log proses backupnya, jika gagal silahkan diulangi lagi.

   [[images/backup-restore-database-06.png]]

## Restore Database

Restore database berfungsi untuk mengembalikan database ke kondisi sesuai file backup yang dipilih. Restore database hanya dilakukan jika terjadi kerusakan pada pc/server yang digunakan sebagai tempat penyimpanan database.

Berikut langkah-langkah untuk melakukan restore database:

1. Cek lagi informasi alamat/ip dari server database, disesuaikan dengan alamat/ip dari server database Anda

   [[images/backup-restore-database-03.png]]

1. Aktifkan tab *Restore Database*

   Kemudian pilih file backup yang benar dengan menekan tombol [[images/tombol-browser.png]]. Biasanya file backup yang dipilih adalah file backup terbaru/terakhir.

   [[images/backup-restore-database-07.png]]

   **Peringatan:**
   
   * Restore database akan menggantikan seluruh isi database, sehingga data yang ada sebelumnya akan terhapus. Jadi harus hati-hati dalam memilih file backup database yang akan direstore.

   * Jangan melakukan restore database jika tidak terjadi masalah dengan database OpenRetail.

1. Untuk memulai proses restore, klik tombol proses

   [[images/backup-restore-database-08.png]]

   Setelah proses restore selesai, perhatikan log proses restorenya, jika gagal silahkan diulangi lagi.

   [[images/backup-restore-database-09.png]]