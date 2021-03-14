File Transfer Protocol (FTP) merupakan protokol yang bertugas untuk menjembatani pertukaran informasi di dalam suatu komputer. Jika anda mengunduh dan mengunggah file, maka semua aktivitas tersebut dapat dilakukan dengan adanya bantuan FTP. Dua hal penting dalam FTP adalah FTP server dan FTP client. FTP server adalah server yang menjalankan software dengan fungsi memberikan layanan tukar menukar file yang selalu siap apabila ada permintaan dari FTP client. 

Cara konfigurasi FTP Server :
1. Langkah pertama, kita masuk terlebih dahulu ke debian yang sudah terinstall lalu login sebagai user root dan masukkan perintah su.
![](https://github.com/desfitriilaura/prakerin/blob/086ef2117cfada195131ceed01eebef47a11f465/Screenshot_1png.png)

2. Kemudian siapkan repository yang terdapat pada nano /etc/apt/sources.list dan copy atau masukkan repository, disini saya menggunakan repository kambing ui.
![](https://github.com/desfitriilaura/prakerin/blob/086ef2117cfada195131ceed01eebef47a11f465/Screenshot_1.png)

3. Lalu kita update dengan menggunakan perintah apt-get update.
![](https://github.com/desfitriilaura/prakerin/blob/086ef2117cfada195131ceed01eebef47a11f465/Screenshot_2.png)

4. Setelah itu kita install paket proftp dengan perintah apt-get install proftpd seperti gambar dibawah ini. 
![](https://github.com/desfitriilaura/prakerin/blob/086ef2117cfada195131ceed01eebef47a11f465/Screenshot_3.png)

5. Kemudian buatlah user baru untuk mengakses FTP dan buatlah password. Setelah itu tekan enter saja seterunya dan ketikkan y untuk yes.
![](https://github.com/desfitriilaura/prakerin/blob/086ef2117cfada195131ceed01eebef47a11f465/Screenshot_5.png)

6. Lalu kita pindah ke direktori proftpd dengan menggunakan perintah cd /etc/proftpd.
![](https://github.com/desfitriilaura/prakerin/blob/086ef2117cfada195131ceed01eebef47a11f465/Screenshot_6.png)

7. Kemudian buat direktori baru dengan menggunakan perintah mkdir nama folder.
![](https://github.com/desfitriilaura/prakerin/blob/086ef2117cfada195131ceed01eebef47a11f465/Screenshot_7.png)

8. Lalu kita ubah permissions nya menggunakan perintah chmod 655 namafolder
![](https://github.com/desfitriilaura/prakerin/blob/086ef2117cfada195131ceed01eebef47a11f465/Screenshot_8.png)

9.Kemudian kita buat group baru dengan menggunakan perintah addgroup namagroup.
![](https://github.com/desfitriilaura/prakerin/blob/086ef2117cfada195131ceed01eebef47a11f465/Screenshot_9.png)

10. Setelah itu restart FTP dengan menggunakan perintah systemctl restart proftpd.
![](https://github.com/desfitriilaura/prakerin/blob/086ef2117cfada195131ceed01eebef47a11f465/Screenshot_10.png)

11. Kemudian cek status FTP apakah sudah running atau belum dengan menggunakan perintah systemctl status proftpd.
![](https://github.com/desfitriilaura/prakerin/blob/086ef2117cfada195131ceed01eebef47a11f465/Screenshot_11.png)

Pengujian : 

12. Langkah pertama kita buka WinSPC yang sudah terinstall, lalu login dengan memasukkan ip address pada bagian hostname. Masukkan username dan password yang telah dibuat, pilih login.
![](https://github.com/desfitriilaura/prakerin/blob/086ef2117cfada195131ceed01eebef47a11f465/Screenshot_12.png)

13. Kemudian transfer file dari file manager kita ke FTP server dengan cara menarik atau men-drage file nya. Setelah itu klik OK untuk mempersetujui transfer file.
![](https://github.com/desfitriilaura/prakerin/blob/086ef2117cfada195131ceed01eebef47a11f465/Screenshot_13.png)

14. Setelah itu kita buka FTP server pada browser dengan mengetikkan ftp://ipaddress lalu login dengan memasukkan username dan password yang telah dibuat.
![](https://github.com/desfitriilaura/prakerin/blob/086ef2117cfada195131ceed01eebef47a11f465/Screenshot_14.png)

15.Kemudian tampilan akan menjadi seperti ini, kita download file tersebut dengan cara klik saja file nya.
![](https://github.com/desfitriilaura/prakerin/blob/086ef2117cfada195131ceed01eebef47a11f465/Screenshot_15.png)

16. Jika file sudah ter-download dan tersimpan maka pemasangan FTP server sudah berhasil.
![](https://github.com/desfitriilaura/prakerin/blob/086ef2117cfada195131ceed01eebef47a11f465/Screenshot_16.png)

Selamat Mencoba!