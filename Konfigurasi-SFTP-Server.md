SFTP atau SSH File Transfer Protocol adalah metode untuk menagmankan pengiriman atau pertukaran informasi antara server dengan client. Sesuai dengan kepanjangan nya, SFTP adalah bagian dari SSH (Secure Shell). SSH bisa disebut juga sebagai prosedur yang memungkinkan dua komputer berkomunikasi secara aman dan dalam bahasa yang disepakati. Tanpa SSH, protokol tersebut hanyalah berupa FTP yang artinya, lalu lintas pengiriman file tidak memiliki pengaman. 

Langkah-Langkah Konfigurasi SFTP Server:

1. Langkah pertama, kita masuk ke debian yang sudah terinstall terlebih dahulu lalu masuk sebagai user root dan masukkan perintah su.


   ![](https://github.com/desfitriilaura/prakerin/blob/6eca6aefc68159b72185252f284b77f479430490/1.png)

2. Selanjutnya buatlah group baru dengan menggunakan perintah groupadd namagroup.


   ![](https://github.com/desfitriilaura/prakerin/blob/6eca6aefc68159b72185252f284b77f479430490/Screenshot_1.png)

3. Setelah itu buat dan masukkan user baru menggunakan perintah adduser namauser. Dan buat user kedua dengan 
   menggunakan perintah yang sama.

   ![](https://github.com/desfitriilaura/prakerin/blob/6eca6aefc68159b72185252f284b77f479430490/Screenshot_2.png)


   ![](https://github.com/desfitriilaura/prakerin/blob/6eca6aefc68159b72185252f284b77f479430490/Screenshot_3.png)

4. Kemudian masukkan user kedalam group yang sudah dibuat dengan menggunakan perintah usermod -a -G namagroup 
   namauser.


   ![](https://github.com/desfitriilaura/prakerin/blob/6eca6aefc68159b72185252f284b77f479430490/Screenshot_4.png)

5. Lalu masukkan perintah cat /etc/group untuk mengecek apakah user sudah masuk atau belum. Dan bisa kita lihat bahwa 
   user sudah masuk ke dalam group.

   ![](https://github.com/desfitriilaura/prakerin/blob/6eca6aefc68159b72185252f284b77f479430490/Screenshot_5.png)


   ![](https://github.com/desfitriilaura/prakerin/blob/6eca6aefc68159b72185252f284b77f479430490/Screenshot_5.png)

6. Setelah itu masuk kedalam direktori user yang telah dibuat dengan menggunakan perintah cd /home/user. Kemudian 
   kita buat direktori baru dengan perintah mkdir namafolder dan lakukan pengecekaan menggunakan perintah ls -lah.


   ![](https://github.com/desfitriilaura/prakerin/blob/6eca6aefc68159b72185252f284b77f479430490/Screenshot_7.png)

7. Lalu ubah kepemilikan owner dan group pada direktori yang tadi dibuat dengan memasukkan perintah chown user.group 
   namafolder

   ![](https://github.com/desfitriilaura/prakerin/blob/6eca6aefc68159b72185252f284b77f479430490/Screenshot_8.png)


8. Setelah itu berikan permissions pada direktori tersebut agar hanya anggota dari group itu saja yang dapat merubah 
   direktori tersebut. Dengan menggunakan perintah chmod 755 namafile


   ![](https://github.com/desfitriilaura/prakerin/blob/6eca6aefc68159b72185252f284b77f479430490/Screenshot_9.png)

9. Kemudian pindah ke direktori cd /etc/ssh lalu kita cek apakah ada filename sshd_config seperti gambar dibawah ini.


   ![](https://github.com/desfitriilaura/prakerin/blob/6eca6aefc68159b72185252f284b77f479430490/Screenshot_10.png)

10. Lalu buat backup file tersebut dengan menggunakan perintah cp atau copy.


    ![](https://github.com/desfitriilaura/prakerin/blob/6eca6aefc68159b72185252f284b77f479430490/Screenshot_11.png)


11. Selanjutnya masuk ke perintah nano sshd-config dan konfigurasikan seperti gambar dibawah ini jika sudah klik 
    ctril+x ,y dan enter.

    ![](https://github.com/desfitriilaura/prakerin/blob/6eca6aefc68159b72185252f284b77f479430490/Screenshot_12.png)


    ![](https://github.com/desfitriilaura/prakerin/blob/6eca6aefc68159b72185252f284b77f479430490/Screenshot_13.png)


12. Kemudian restart sshd dengan menggunakan perintah systemctl restart sshd.


    ![](https://github.com/desfitriilaura/prakerin/blob/6eca6aefc68159b72185252f284b77f479430490/Screenshot_14.png)


13. Lalu cek apakah sshd sudah berubah menjadi listen atau belum dengan menggunakan perintah netstat -tulpen. Dan 
    bisa kita lihat bahwa gambar dibawah adalah listen.


    ![](https://github.com/desfitriilaura/prakerin/blob/6eca6aefc68159b72185252f284b77f479430490/Screenshot_15.png)

Pengujian :

1. Pertama silahkan buka WinSCP yang sudah terinstall lalu masukan ip address dan login menggunakan user bserta password yang telah dibuat. Pilih file protocol SFTP.


   ![](https://github.com/desfitriilaura/prakerin/blob/6eca6aefc68159b72185252f284b77f479430490/Screenshot_16.png)

2. Kemudian kita masuk ke direktori yang telah dibuat dan coba untuk mengupload file kesana dengan cara menarik atau men-drag sebuah file direktori atau folder.


   ![](https://github.com/desfitriilaura/prakerin/blob/6eca6aefc68159b72185252f284b77f479430490/Screenshot_18.png)
 
   Lalu disini kita akan melakukan uji coba jika login menggunakan user yang tidak tergabung dalam group, apakah 
   transfer file dapat berhasil atau tidak. 

1. Pertama buka WinSCP, lalu pilih file protocol SFTP dan masukkan ip server serta login menggunakan user yang telah 
   dibuat dan yang tidak masuk kedalam group.


   ![](https://github.com/desfitriilaura/prakerin/blob/c12773cea84fdb21724449f364f322efe06ab602/login.png)

2. Kemudian masuk ke direktori yang telah dibuat dan coba untuk mengupload file disana dengan cara yang sama yaitu 
   men-drag file tersebut.


   ![](https://github.com/desfitriilaura/prakerin/blob/123f685e048881aaf64bdfb71fb797fcbf0ed52d/222.png)

3. Dan disini dapat dilihat permissions denied yang berarti user yang tidak terdaftar kedalam group tersebut tidak 
   dapat melakukan transfer file. 


   ![](https://github.com/desfitriilaura/prakerin/blob/123f685e048881aaf64bdfb71fb797fcbf0ed52d/Screenshot_19.png)

Selamat Mencoba!
