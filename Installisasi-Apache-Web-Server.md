Apache telah diluncurkan sejak tahun 1995 serta menjadi salah satu web server yang paling populer hingga sekarang ini. Seperti Web Server pada umumnya, Web server Apache adalah salah satu jenis web server yang dapat dijalankan di berbagai sistem operasi seperti Microsoft, Linux, Unix, Novell Netware serta platform lain nya yang digunakan untuk melayani dan melakukan pengaturan fasilitas web menggunakan sebuah protokol. Web server juga biasanya menggunakan server juga browser atau user.  

Alat dan Bahan yang dibutuhkan untuk melakukan Installisasi Apache Web Server adalah : 
1.Aplikasi VirtualBox
2.File ISO debian 9.5 DVD-1
3.Aplikasi PuTTY
4.Browser
5.Dan pastikan Debian 9.5 anda sudah terinstall

Langkah-Langkah Installisasi:
1. Langkah pertama, silahkan anda buka Debian 9.5 yang sebelumnya sudah terinstall di aplikasi VirtualBox. Kemudian anda bisa login menggunakan username dan password setelah itu masukkan perintah su dan masukan password kembali. Disini saya menggunakan Putty karena terdapat masalah pada VirtualBox saya.
![](https://github.com/desfitriilaura/prakerin/blob/11267d8dc9135ef5dea3671f759d4178caa6c21e/login.png)

2. Setelah itu anda bisa masukkan perintah nano /etc/apt/sources.list 
![](https://github.com/desfitriilaura/prakerin/blob/11267d8dc9135ef5dea3671f759d4178caa6c21e/Screenshot_1.png)

3. Lalu selanjutnya anda bisa isi repository seperti contoh gambar dibawah ini. Pada contoh kali ini saya menggunakan repository kambing.ui yang didapat dari internet setelah itu anda bisa copy di Repository debian. Jika sudah, simpan tahap ini dengan cara tekan ctrl+x , y, dan enter.
![](https://github.com/desfitriilaura/prakerin/blob/11267d8dc9135ef5dea3671f759d4178caa6c21e/repo.png)

4. Kemudian masukkan perintah apt-get update untuk meng-update paket yang kita pasang sebelumnya.
![](https://github.com/desfitriilaura/prakerin/blob/11267d8dc9135ef5dea3671f759d4178caa6c21e/apt-get%20update.png)

5. Jika sudah anda bisa masukkan perintah apt-get install apache2. Akan muncul bacaan seperti “do you want to continue?” dan anda bisa ketik y lalu enter.
![](https://github.com/desfitriilaura/prakerin/blob/11267d8dc9135ef5dea3671f759d4178caa6c21e/get%20install%20apache.png)

6. Setelah itu masukkan perintah apt-get install net-tools dan klik enter.
![](https://github.com/desfitriilaura/prakerin/blob/11267d8dc9135ef5dea3671f759d4178caa6c21e/net%20tools.png)

7. Jika anda menggunakan debian, anda bisa kembali ke debian dan ketikkan perintah ifconfig guna untuk melihat IP Address yang saat ini kita gunakan untuk menginstall apache.
![](https://github.com/desfitriilaura/prakerin/blob/11267d8dc9135ef5dea3671f759d4178caa6c21e/ifconfig.png)

8. Kemudian anda kembali lagi pada aplikasi Putty dan masukkan perintah cd /var/www/ untuk berpindah direktori, kemudian ketik ls -lah untuk menampilkan isi direktori tersebut.
![](https://github.com/desfitriilaura/prakerin/blob/11267d8dc9135ef5dea3671f759d4178caa6c21e/cd%20var%20ww%20ls%20lah.png)

9. Lalu buat direktori baru dengan menggunakan perintah mkdir -p nama file. Disini saya memberi contoh membuat direktori baru dengan nama file download.
![](https://github.com/desfitriilaura/prakerin/blob/d2d1a72ce8bf4854b9ca72bc87aaa5d964ddacfe/mkdir.jpg)

10. Kemudian masukkan perintah chmod -R 755 nama file. Sesuai dengan nama file yang telah saya gunakan, maka saya akan memasukkan perintah chmod -R 755 download.
![](https://github.com/desfitriilaura/prakerin/blob/d2d1a72ce8bf4854b9ca72bc87aaa5d964ddacfe/chmod77.jpg)

11. Setelah itu anda bisa masuk ke direktori yang telah anda buat menggunakan perintah cd nama file dan silahkan buat file baru di dalam sana. Disini saya membuat file baru dengan nama filetest menggunakan perintah seperti gambar dibawah ini.
![](https://github.com/desfitriilaura/prakerin/blob/d2d1a72ce8bf4854b9ca72bc87aaa5d964ddacfe/touchfiletest.png)

12. Lalu masuk ke file yang anda buat menggunakan perintah nano test.txt disini saya memasukkan perintah nano filetest.txt
![](https://github.com/desfitriilaura/prakerin/blob/d2d1a72ce8bf4854b9ca72bc87aaa5d964ddacfe/nanofiletest.png)

13. Kemudian anda bisa ketikkan text apa saja sesuai dengan keinginan kalian. Disini saya menulis index server server prakerin, jika sudah simpan dengan cara tekan ctrl+x , y dan enter.
![](https://github.com/desfitriilaura/prakerin/blob/d2d1a72ce8bf4854b9ca72bc87aaa5d964ddacfe/Screenshot_16.png)

14. Selanjutnya anda akan pindah direktori dengan perintah cd /etc/apache2 lalu masukkan perintah cd sites-available. Jika sudah, kembali ketikkan perintah ls -lah untuk menampilkan isi file dalam direktori tersebut.
![](https://github.com/desfitriilaura/prakerin/blob/d2d1a72ce8bf4854b9ca72bc87aaa5d964ddacfe/Screenshot_6.png)

15. Lalu copy atau ikuti file 000-default.conf dengan menggunakan nama file yang berbeda. Sebagai contoh disini saya akan meng-copy perintah cp 000-default.conf download.conf
![](https://github.com/desfitriilaura/prakerin/blob/d2d1a72ce8bf4854b9ca72bc87aaa5d964ddacfe/Screenshot_4.png)

16. Setelah itu buka file yang telah di copy dengan memasukkan perintah nano nama file.conf
![](https://github.com/desfitriilaura/prakerin/blob/d2d1a72ce8bf4854b9ca72bc87aaa5d964ddacfe/Screenshot_7.png)

17. Maka tampilan akan jadi seperti ini, anda bisa menambahkan nama direktori yang telah dibuat pada bagian document root. Sesuai dengan direktori yang saya buat, disini saya menambahkan /download dan menyimpan nya dengan tekan ctrl+x , y, dan enter.
![](https://github.com/desfitriilaura/prakerin/blob/d2d1a72ce8bf4854b9ca72bc87aaa5d964ddacfe/Screenshot_5.png)

18. Kemudian masukkan perintah a2ensite namafile.conf guna untuk mengaktifkan vhost yang sudah dibuat pada apache sebelumnya.
![](https://github.com/desfitriilaura/prakerin/blob/d2d1a72ce8bf4854b9ca72bc87aaa5d964ddacfe/Screenshot_8.png)

19. Lalu masukkan perintah cd /vaw/www/ untuk berpindah direktori. Pindahkan direktori download ke dalam folder html yang ada dengan menggunakan perintah mv namafile -t html. Setelah itu kembali ketikkan perintah ls -lah untuk menampilkan isi direktori.
![](https://github.com/desfitriilaura/prakerin/blob/d2d1a72ce8bf4854b9ca72bc87aaa5d964ddacfe/Screenshot_10.png)

20. Setelah itu anda bisa masuk ke direktori html dengan cara mengetikkan perintah cd html kemudian ls -lah untuk menampilkan isi direktori yang sudah kita pindah tadi.
![](https://github.com/desfitriilaura/prakerin/blob/d2d1a72ce8bf4854b9ca72bc87aaa5d964ddacfe/Screenshot_11.png)

21. Kemudian masukkan perintah systemctl reload apache2 untuk merestart dan menyimpan konfigurasi terakhir.
![](https://github.com/desfitriilaura/prakerin/blob/d2d1a72ce8bf4854b9ca72bc87aaa5d964ddacfe/Screenshot_9.png)

22. Setelah itu, anda buka web browser yang tersedia pada perangkat anda sebagai contoh disini saya menggunakan google Chrome kemudian anda ketikkan IP Address. Disini saya memasukkan IP Address saya yaitu 192.168.43.2 lalu tampilan nya akan menjadi seperti gambar dibawah ini.
![](https://github.com/desfitriilaura/prakerin/blob/d2d1a72ce8bf4854b9ca72bc87aaa5d964ddacfe/Screenshot_15.png)

23. Jika sudah muncul seperti gambar diatas maka klik filtest.txt untuk melihat isi file tersebut. Jika muncul dan bisa dilihat seperti gambar ini maka Apache Web server Apache telah berhasil di install.
![](https://github.com/desfitriilaura/prakerin/blob/d2d1a72ce8bf4854b9ca72bc87aaa5d964ddacfe/Screenshot_13.png)

Selamat Mencoba! 