Linux menerapkan hak akses file atau biasa disebut Linux Permissions yang sangat ketat, setiap file akan diberi label ( file attribute ) yang menjabarkan hak akses untuk user dan group terhadap file tersebut. Hanya user dan group tertentu yang bisa membaca, memodifikasi dan mengeksekusi file tersebut. 

Tujuan diberlakukan / set file permissons pada Linux adalah untuk alasan keamanan yang tujuan utamanya adalah membatasi akses user terhadap suatu file. Cara ini sangat efektif untuk memproteksi file sistem dari modifikasi user yang tidak bertanggung jawab atau hacker. Di dalam Linux kita dapat menemukan 3 jenis atau kelas diantaranya :
1. Owner, Pengguna yang membuat dan memiliki file atau direktori bisa disebut sebagai tangan pertama.
2. Group, Semua pengguna yang merupakan anggota dalam sebuah grup yang sama.
3. Others, Semua pengguna lain nya dalam satu system yang bukan owner atau anggota dari sebuah group.

CHMOD adalah kepanjangan dari Change Mode, sebuah perintah untuk memberi hak akses atau permissions kepada pemili, user biasa dan non user. CHMOD inilah yang menjaga keamanan dari suatu data jika ada user lain yang berusaha untuk mengakses, mengubah, bahkan membaca data yang bukan hak miliknya. 

0 = Tidak ada hak akses
1 = Hak akses untuk masuk dan mengeksekusi ( execute ) 
2 = Hak akses untuk menulis atau mengubah ( write ) suatu data atau folder
4 = Hak akses untuk membaca ( read ) suatu data atau folder

Ada tiga jenis permissions yang dapat diubah yaitu :

-r untuk Read.
-w untuk write.
-x untuk execute.

Jadi jika semuanya dijumlahkan akan menjadi 7, yang berarti suatu user mempunyai hak penuh akan data atau folder direktori tersebut. Suatu data dapat diakses oleh 3 user yaitu root atau pemilik data, user group, dan user non-group. Kira-kira seperti ini contohnya : 

Chmod 753 berarti :
7 = 4+2+1 : root atau pemilik file mempunyai hak untuk execute (1), write (2), dan read (4) suatu data atu direktori. 
5 = 4+1 : user group mempunyai hak untuk membaca atau read (4), dan mengekseskusi atau execute (1) suatu data atau direktori.
3 = 2+1 : user non group mempunyai hak untuk write (2) dan execute suatu data atau direktori. 

Contoh:
1. Login dan masuk ke debian Linux anda yang telah diinstal. Kemudian masuk kedalam folder yang sudah terdapat file yang dibuat menggunakan perintah cd namafolder. Lalu ketikkan perintah ls -lah seperti gambar dibawah ini. Disini kita akan merubah permissions nya menjadi 755 dengan perintah berikut ini.
![](https://github.com/desfitriilaura/prakerin/blob/9f889870033e227db1d937e6d7fb2cceedece25d/Screenshot_1.png)

2. Masukkan perintah chmod 755 namafile.txt setelah itu ketikkan kembali perintah ls -lah untuk melihat apakah permissions nya sudah berubah atau belum. Disini dapat terlihat bahwa permissions nya sudah berubah.
![](https://github.com/desfitriilaura/prakerin/blob/9f889870033e227db1d937e6d7fb2cceedece25d/Screenshot_2.png)

3. Kita beri contoh yang lain misalnya disini kita akan mengubah permissions menjadi 543, anda bisa masukkan perintah chmod 543 namafile.txt lalu periksa kembali dengan perintah ls -lah. Bisa terlihat disini bahwa permissions sudah berubah.
![](https://github.com/desfitriilaura/prakerin/blob/9f889870033e227db1d937e6d7fb2cceedece25d/Screenshot_3.png)


Chown adalah perintah Linux yang berasal dari singkatan Change Owner atau ubah mode dan kepemilikan. Perintah ini biasa digunakan untuk mengubah kepemilikan pada suatu file atau folder terhadap user tertentu. Tujuan Chown sendiri adalah supaya hanya user yang mempunyai file atau folder ituyang membisa membukanya. 
Contoh : 
1. Langkah pertama, kita masuk ke dalam direktori atau folder yang telah dibuat sebelumnya dengan cara menggunakan perintah cd namafolder kemudian masukkan perintah chown -R user: namafile.txt seperti gambar dibawah ini. Masukkan perintah ls -lah untuk mengecek, disini bisa dilihat bahwa kepemilikan telah berubah.
![](https://github.com/desfitriilaura/prakerin/blob/9f889870033e227db1d937e6d7fb2cceedece25d/Screenshot_4.png)

2. Kemudian kita lakukan pengujian untuk hak akses tersebut dengan cara masukkan perintah su nama user. Disini anda bisa menggunakan user lain selain nama anda. Lalu masukkan perintah nano namafile.txt dan tekan enter seperti gambar dibawah ini. 
![](https://github.com/desfitriilaura/prakerin/blob/9f889870033e227db1d937e6d7fb2cceedece25d/Screenshot_5.png)

3. Tampilan akan menjadi seperti ini. Dan bisa kita lihat pada bagian bawah terdapat pemberitahuan bahwa File.txt is unwriteable yang berarti user adelia tidak diberikan akses untuk menulis di dalam file tersebut. Setelah itu tekan ctrl+O dan ctrl+x, dan y. 
Kita akan coba untuk menulis dan akan ada pemberitahuan error Writing file.txt Permissons danied yang berarti kita tidak diberikan izin untuk user tersebut. 
![](https://github.com/desfitriilaura/prakerin/blob/9f889870033e227db1d937e6d7fb2cceedece25d/Screenshot_6.png)
![](https://github.com/desfitriilaura/prakerin/blob/9f889870033e227db1d937e6d7fb2cceedece25d/Screenshot_7.png)

4. Selanjutnya kita lihat apakah kalimat yang kita ketikan tersebut dapat muncul atau tidak dengan menggunakan perintah cat namafile.txt masukkan juga perintah chown -R user:group namafile.txt dan lakukan pengecekan menggunakan perintah ls -lah.
![](https://github.com/desfitriilaura/prakerin/blob/9f889870033e227db1d937e6d7fb2cceedece25d/Screenshot_8.png)

5. Kemudian kita lakukan pengujian lagi dengan memasukkan perintah su namauser. Disini saya akan mencoba memakai user daffa yang merupakan user tidak termasuk ke dalam group ini. Lalu masukkan perintah nano namafile.txt kemudian tekan Enter. Dan akan ada pemberitahuan error reading namafile.txt Permisson daniad yang berarti tidak diberikan izin untuk user tersebut. 
![](https://github.com/desfitriilaura/prakerin/blob/9f889870033e227db1d937e6d7fb2cceedece25d/Screenshot_10.png)

6. Terakhir, kita lihat apakah kalimat yang kita ketik tersebut muncul atau tidak dengan memasukkan perintah cat namafile.txt jika tampilan menjadi seperti ini maka user atau pemilik hanya dapat membaca. Group hanya dapat membaca dan mengeksekusi sedangkan other tidak dapat membaca, hanya menulis dan bisa mengeksekusi.
![](https://github.com/desfitriilaura/prakerin/blob/9f889870033e227db1d937e6d7fb2cceedece25d/Screenshot_11.png)


Selamat Mencoba!
