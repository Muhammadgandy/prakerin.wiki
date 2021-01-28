Assalamualaikum wr.wb
pada kesempatan saya hari ini saya akan memberikan tutorial cara menginstall apache2 pada debian dan memberikan cara untuk membuat virtual host.bagi yang belum tau apa itu apache ini sedikit penjelasan nya.Server HTTP Apache atau Server Web/WWW Apache adalah server web yang dapat dijalankan di banyak sistem operasi (Unix, BSD, Linux, Microsoft Windows dan Novell Netware serta platform lainnya) yang berguna untuk melayani dan memfungsikan situs web. Protokol yang digunakan untuk melayani fasilitas web/www ini menggunakan HTTP.

Apache memiliki fitur-fitur canggih seperti pesan keslalahan yang dapat dikonfigur, autentikasi berbasis basis data dan lain-lain. Apache juga didukung oleh sejumlah antarmuka pengguna berbasis grafik (GUI) yang memungkinkan penanganan server menjadi mudah.

Apache merupakan perangkat lunak sumber terbuka dikembangkan oleh komunitas terbuka yang terdiri dari pengembang-pengembang di bawah naungan Apache Software Foundation.

jika sudah jelas langsung saja ke tutorial nya




1.lakukan pengistallan apache2 dengan perintah:**apt install apache2**

![](https://github.com/Muhammadgandy/prakerin/blob/main/2%20vh.png)

2.lalu install lynx,bagi yang belum tau Lynx Browser adalah Browser non Grafik untuk sistem UNIX dan DOS. Lynx merupakan salah satu solusi bagi anda yang ingin browsing dengan kuota terbatas karena tidak menampilkan gambar dan elemen kode lain seperti html, css, js, dll, browser ini hanya akan menampilkan teks dan tidak ada elemen lain yang akan muncul dalam jendela browsingnya. Lynx tersedia untuk sistem operasi Linux (defaultnya) dan Windows.
cara menginstall nya dengan perintah:**apt-get install lynx**

![](https://github.com/Muhammadgandy/prakerin/blob/main/6%20vh.png)

3.masuk kedirectory dari apache2 lalu cek directory atau file yang ada di apache2

![](https://github.com/Muhammadgandy/prakerin/blob/main/16%20vh.png)

4.lalu buka file ports.conf dan tambahkan listen ports 8080 untuk membuat virtual host lalu save hasil konfigurasi nya

![](https://github.com/Muhammadgandy/prakerin/blob/main/17%20vh.png)

![](https://github.com/Muhammadgandy/prakerin/blob/main/18.png)

5.selanjutnya masuk ke directory apache2/sites-available dan cek file directory nya

![](https://github.com/Muhammadgandy/prakerin/blob/main/19.png)

6.copy dan buat file dari 000-defaullt.conf

![](https://github.com/Muhammadgandy/prakerin/blob/main/20.png)

7.buka file yang sudah anda copy tadi,lalu ubah virtual host nya menajadi port 8080  yang sebelumnya port 80,lalu save hasil konfigurasi nya

![](https://github.com/Muhammadgandy/prakerin/blob/main/21.png)

![](https://github.com/Muhammadgandy/prakerin/blob/main/22.png)

8.selanjutnya masuk kedirectory var/www dan cek file yang ada di sana

![](https://github.com/Muhammadgandy/prakerin/blob/main/23.png)

9.buat file directory baru di var/www

![](https://github.com/Muhammadgandy/prakerin/blob/main/24.png)

10.masuk ke directory yang baru saja anda buat tadi dan buat file baru disana

![](https://github.com/Muhammadgandy/prakerin/blob/main/25.png)

11.buka file yang tadi di buat dan tulis suatu kata kata disana

![](https://github.com/Muhammadgandy/prakerin/blob/main/26.png)

![](https://github.com/Muhammadgandy/prakerin/blob/main/27.png)

12.keluar dari directory yang anda buat tadi ke var/www lalu berikan perizin an pada directory yang anda buat dengan perintah chmod

![](https://github.com/Muhammadgandy/prakerin/blob/main/28.png)

13.selanjutnya masuk kedirectory etc/apache2/sites-available

![](https://github.com/Muhammadgandy/prakerin/blob/main/29.png) 

14.buka file yang sudah anda copy tadi,lalu ubah document root nya menjadi directory yang anda buat tadi di var/www jangan lupa save hasil  konfigurasi

![](https://github.com/Muhammadgandy/prakerin/blob/main/30.png)

![](https://github.com/Muhammadgandy/prakerin/blob/main/31.png)

15.lakukan perintah a2ensite pada file directory anda agar sistem dapat berjalan

![](https://github.com/Muhammadgandy/prakerin/blob/main/32.png)

16.lakukan restart sistem apache nya

![](https://github.com/Muhammadgandy/prakerin/blob/main/33.png)

itulah cara konfigurasi dan install apache2 pada debian jika ada kekurangan mohon di maaf kan sekian dan terima kasih