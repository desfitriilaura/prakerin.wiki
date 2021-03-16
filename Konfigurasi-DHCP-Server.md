DHCP (Dynamic host Configuration protocol) adlah protokol yang dipakai untuk memudahkan penyebaran alamat IP internet protocol secara otomatis ke perangkat lain nya. Sedangkan untuk DHCP server sendiri adalah sebuah perangkat yang bertugas untuk mengatur dan memberikan alamat IP secara otomatis kepada computer client yang ada. Sementara itu, komputer atau perangkat lain seperti handphone yang menerima alamat IP dari DHCP server disebut DHCP client. 

DHCP server biasanya memberikan alamat IP khusus yang dinamis pada setiap komputer client. Jadi, alamat IP yang dikirim oleh DHCP server dapat kadaluarsa pada waktu yang ditetapkan. Namun biasanya DHCP server akan memperbarui masa alamat IP tersebut secara otomatis. 

Cara Konfigurasi DHCP Server :
1. Langkah pertama, silahkan anda Login terlebih dahulu menggunakan username dan password yang sudah dibuat. Kemudian masukkan perintah su lalu masukkan ulang password anda. 

![](https://github.com/desfitriilaura/prakerin/blob/c3db40d022605cdfd707a311a1e21fe7cf82c3b1/Screenshot_1.png)

2. Kemudian masukkan perintah nano /etc/sources.list dan anda akan masuk kedalam repository lokal. Disini saya menggunakan repository kambing ui yang saya dapatkan dari  https://www.linuxsec.org/2019/01/repo-lokal-debian-stretch.html

![](https://github.com/desfitriilaura/prakerin/blob/c3db40d022605cdfd707a311a1e21fe7cf82c3b1/Screenshot_2.png)

3. Setelah meng-copy repository anda bisa ketikkan perintah apt-get update untuk mengupdate repository yang kita copy tadi. Gunakan adapter Bridge yang sudah terhubung dengan internet agar bisa melakukan update repository.

![](https://github.com/desfitriilaura/prakerin/blob/c3db40d022605cdfd707a311a1e21fe7cf82c3b1/Screenshot_3.png)

4. Lalu install DHCP server nya, bisa dilalukan dengan cara mengetikkan perintah apt-get install isc-dhcp-server. Maka tampilan akan menjadi seperti ini dan akan terdapat pilihan y/n disini anda bisa ketik y untuk yes.

![](https://github.com/desfitriilaura/prakerin/blob/c3db40d022605cdfd707a311a1e21fe7cf82c3b1/Screenshot_4.png)

5. Kemudian masukkan perintah nano /etc/network/interfaces

![](https://github.com/desfitriilaura/prakerin/blob/c3db40d022605cdfd707a311a1e21fe7cf82c3b1/Screenshot_5.png)

6. Ubah Address, gateway dan name server sesuai ip yang terkoneksi dalam jaringan. Disini saya membuat koneksi sendiri yaitu 24.24.24.1

![](https://github.com/desfitriilaura/prakerin/blob/c3db40d022605cdfd707a311a1e21fe7cf82c3b1/Screenshot_6.png)

7. Setelah itu masukkan perintah nano /etc/hosts untuk mengganti hostname lama menjadi hostname yang baru.

![](https://github.com/desfitriilaura/prakerin/blob/c3db40d022605cdfd707a311a1e21fe7cf82c3b1/Screenshot_7.png)

8. Disini anda bisa ganti hostname dan ganti IP Address yang sesuai pada Laptop atau Komputer anda.

![](https://github.com/desfitriilaura/prakerin/blob/c3db40d022605cdfd707a311a1e21fe7cf82c3b1/Screenshot_8.png)

9. Kemudian masukkan perintah nano /etc/resolv.conf seperti gambar dibawah ini.

![](https://github.com/desfitriilaura/prakerin/blob/c3db40d022605cdfd707a311a1e21fe7cf82c3b1/Screenshot_9.png)

![](https://github.com/desfitriilaura/prakerin/blob/c3db40d022605cdfd707a311a1e21fe7cf82c3b1/Screenshot_10.png)

10. Dan masukkan perintah nano /etc/dhcp/dhcpd.conf guna untuk pemberian alamat IP Address yang akan dibagikan kepada client. Lalu hapus tanda pagar bagian yang saya merahkan, disini guna menghilangkan pagar adalah untuk mengaktifkan nya.

![](https://github.com/desfitriilaura/prakerin/blob/c3db40d022605cdfd707a311a1e21fe7cf82c3b1/Screenshot_12.png)

![](https://github.com/desfitriilaura/prakerin/blob/c3db40d022605cdfd707a311a1e21fe7cf82c3b1/Screenshot_18.png)

![](https://github.com/desfitriilaura/prakerin/blob/c3db40d022605cdfd707a311a1e21fe7cf82c3b1/Screenshot_19.png)


11. Kemudian anda cari “A slightly different configuration for an internal subnet” lalu ubah subnet, range, domain name server, routers, dan broadcast address. Hilangkan setiap tanda pagar (#) pada awal kalimat dan baris mulai dari subnet hingga kurung kurawal.

![](https://github.com/desfitriilaura/prakerin/blob/c3db40d022605cdfd707a311a1e21fe7cf82c3b1/Screenshot_13.png)

12. Masukkan perintah nano /etc/default/isc-dhcp-server untuk memasukkan interface yang dijadikan DHCP server.

![](https://github.com/desfitriilaura/prakerin/blob/c3db40d022605cdfd707a311a1e21fe7cf82c3b1/Screenshot_14.png)

13. Kemudian cari “interfacesc4” dan ubah menjadi “enp0s8” lalu hilangkan tanda # pada awal baris atau kalimat tersebut.

![](https://github.com/desfitriilaura/prakerin/blob/c3db40d022605cdfd707a311a1e21fe7cf82c3b1/Screenshot_15.png)

14. Setelah itu ketikkan perintah nano /etc/sysctl.conf dan hapus pagar pada bagian yang saya beri warna merah dan ubah menjadi route 1. 

![](https://github.com/desfitriilaura/prakerin/blob/c3db40d022605cdfd707a311a1e21fe7cf82c3b1/Screenshot_16.png)

![](https://github.com/desfitriilaura/prakerin/blob/c3db40d022605cdfd707a311a1e21fe7cf82c3b1/Screenshot_17.png)

15. Lalu masukkan perintah nano /etc/init.d/networking restart untuk merestart konfigurasi dhcp server.

![](https://github.com/desfitriilaura/prakerin/blob/c3db40d022605cdfd707a311a1e21fe7cf82c3b1/Screenshot_23.png)

16. Kemudian anda bisa masukkan perintah systemctl status isc-dhcp-server dan jika berhasil hasilnya akan berwarna hijau dan terlihat active seperti gambar dibawah ini. 

![](https://github.com/desfitriilaura/prakerin/blob/c3db40d022605cdfd707a311a1e21fe7cf82c3b1/Screenshot_26.png)

17. Jika sudah berhasil, kita bisa lakukan pengujian dengan cara Setting adapter DHCP client sebagai Internal network pada adapter 1 dan matikan adapter 2. Kemudian masuk ke dalam DHCP client open network & internet settings lalu klik interfaces, status dan details. Jika IP sudah berubah dan tampilan menjadi seperti ini makan Konfigurasi DHCP telah berhasil dilakukan. 

![](https://github.com/desfitriilaura/prakerin/blob/c3db40d022605cdfd707a311a1e21fe7cf82c3b1/Screenshot_27.png)

Selamat Mencoba!