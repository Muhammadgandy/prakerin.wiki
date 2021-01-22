assalamualaikum wr.wb
pada kesempatan kali ini saya akan memberikan tutorial cara menginstall proftp pada debian bagi yang belum tau ftp.FTP (File Transfer Protocol) adalah internet service yang dirancang untuk membuat sambungan ke server internet tertentu atau komputer, sehingga user dapat mengirimkan file ke komputer (download) atau mengirimkan file ke server (upload). FTP saat ini banyak digunakan untuk melakukan pertukaran data, karena lebih mudah daripada menggunakan perangkat kabel atau fisik

jika sudah paham langsung saja ke tutorialalnya

1.update repository kalian terlebih dahulu

![](https://github.com/Muhammadgandy/prakerin/blob/main/1.png)

2.setelah update repository lakukan penginstall an proftp

![](https://github.com/Muhammadgandy/prakerin/blob/main/3.png)

3.lakukan pengecekan versi proftp anda

![](https://github.com/Muhammadgandy/prakerin/blob/main/5.png)

4.selanjutnya buka file proftpd.conf **nano /etc/proftpd/proftpd.conf** lalu ubah servername menjadi nama domain anda 

![](https://github.com/Muhammadgandy/prakerin/blob/main/1%20ftp%202.jpg)

![](https://github.com/Muhammadgandy/prakerin/blob/main/2%20ftp%202.jpg)

5.buat directory yang baru

![](https://github.com/Muhammadgandy/prakerin/blob/main/3%20ftp%202.jpg)

6.buat dua user baru

![](https://github.com/Muhammadgandy/prakerin/blob/main/4%20ftp%202.jpg)

![](https://github.com/Muhammadgandy/prakerin/blob/main/5%20ftp%202.jpg)

7.buat grup baru untuk menjadi tempat untuk mengirim file

![](https://github.com/Muhammadgandy/prakerin/blob/main/6%20ftp%202.jpg)

8.tambahkan user tadi ke dalam grup 

![](https://github.com/Muhammadgandy/prakerin/blob/main/7%20ftp%202.jpg)

9.cek apakah user ada pada grup tadi

![](https://github.com/Muhammadgandy/prakerin/blob/main/8%20ftp%202.jpg)

10.buka lagi file proftpd.conf **nano /etc/proftpd/proftpd.conf** lalu cari defaultroot dan tambahkan nama directory yang tadi sudah di buat serta tambahkan nama grup dibelakang nama file

![](https://github.com/Muhammadgandy/prakerin/blob/main/9%20ftp%202.jpg)

![](https://github.com/Muhammadgandy/prakerin/blob/main/10%20ftp%202.jpg)

11.lalu restart proftpd nya

![](https://github.com/Muhammadgandy/prakerin/blob/main/11%20ftp%202.jpg)

12.ubah kepemilikan dari darictory yang tadi sudah di buat dengan perintah chgrp

![](https://github.com/Muhammadgandy/prakerin/blob/main/12%20ftp%202.jpg)

13.berikan perizin an untuk user pada file direcotory yang anda buat

![](https://github.com/Muhammadgandy/prakerin/blob/main/12.1%20ftp%202.jpg)

14.lakukan pengujian menggunakan winscp

disini saya menguji dengan mengirim file b.inggris.docx menggunakan user morgan ke file drectory yang telah di buat tadi dan saya mengirim file biodata.docx menggunakan user zikaru ke file directory yang telah di buah tadi

![](https://github.com/Muhammadgandy/prakerin/blob/main/13%20ftp%202.jpg)

bisa dilihat pada directory /home/ftp file b.inggris.docx memiliki kepemilikan user morgan dan file biodata.docx berkepemilikan zikaru 

![](https://github.com/Muhammadgandy/prakerin/blob/main/14%20ftp%202.jpg)

itulah tutorial cara mengkonfigurasi kan proftpd.bila ada kesalahan mohon di maaf kan