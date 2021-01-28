Assalamualaikum wr.wb

pada kesempatan kali ini saya akan membahas mengenai SFTP.SFTP adalah subsistem SSH, yang berarti mendukung semua metode autentikasi SSH. Selain pembuatan dan penggunaan autentikasi password yang jadi lebih mudah, pembuatan SSH key untuk login SFTP tanpa password juga jauh lebih aman.

SFTP merupakan kombinasi dari FTP dan SCP. SCP yang merupakan singkatan dari Secure Copy berfungsi untuk proses transfer data dengan menggunakan protokol SSH. Sehingga, proses upload dan download file website antara FTP server dan FTP client menjadi lebih aman karena koneksi yang terenkripsi.

jika sudah paham langsung saja ke tutorial nya

1.buat grup untuk sftp 

![](https://github.com/Muhammadgandy/prakerin/blob/main/1%20sftp.jpg)

2.buat dua user baru untuk di masukan kedalam group yang telah di buat

![](https://github.com/Muhammadgandy/prakerin/blob/main/2%20sftp.jpg)

![](https://github.com/Muhammadgandy/prakerin/blob/main/3%20sftp.jpg)

3.masukan user tadi kedalam grup yang sudah di buat dengan perintah **usermod -a -G namagrup nama user**

![](https://github.com/Muhammadgandy/prakerin/blob/main/4%20sftp.jpg)

4.cek lah apakah user sudah masuk kedalam grup atau belum dengan perintah **cat /etc/group**

![](https://github.com/Muhammadgandy/prakerin/blob/main/5%20sftp.jpg)

![](https://github.com/Muhammadgandy/prakerin/blob/main/6%20sftp.jpg)

5.buat file directory untuk root file grup sftp,buat directory pada user direcory yang kalian buat tadi

![](https://github.com/Muhammadgandy/prakerin/blob/main/7%20sftp.jpg)

6.masuk ke directory yang tadi telah di buat file dan lihat apa kah file berhasil di buat atau tidak

![](https://github.com/Muhammadgandy/prakerin/blob/main/8%20sftp.jpg)

7.ubah kepemilikan dari directory yang tadi dibuat dengan perintah **chown namauser.namagrup namafiledirectory**

![](https://github.com/Muhammadgandy/prakerin/blob/main/9%20sftp.jpg)

8.berikan permission pada direcotry tersebut agar hanya anggota dari group itu saja yang dapat merubah dan mengoprasikan directory tersebut,berikan permission denganperintah "chmod 775 namafile"

chmod 775 berarti
-7 pada digit pertama mengartikan bahwa owner debirikan permission read,write dan excute
-7 pada digit ke dua mengartikan bahwa suatu grup dan anggota nya deberikan permission read,write dan execute
-5 pada digit ke tiga mengartikan bahwa suatu other atau user lain hanya mendapatkan permission read dan excute

![](https://github.com/Muhammadgandy/prakerin/blob/main/10%20sftp.jpg)

9.copy lah file sshd_config menjadi sshd_config.backup dengan perintah cp /etc/ssh/sshd_config **/etc/ssh/sshd_config.backup** 

![](https://github.com/Muhammadgandy/prakerin/blob/main/11%20sftp.jpg)

10.buka file dari sshd_config tadi lalu tambahkan konfigurasi sebagai berikut:

Match Group namagrup
  
  X11Forwarding no
  
  Allowforwarding no
  
  ChrootDirectory /home
  
  ForceCommand internal-sftp

np:tambahkan konfigurasi pada bagian paling bawah file sftp_config

![](https://github.com/Muhammadgandy/prakerin/blob/main/11.1%20sftp.jpg)

![](https://github.com/Muhammadgandy/prakerin/blob/main/12%20sftp.jpg)

11. restart sshd dengan perintah **systemctl restart sshd**

![](https://github.com/Muhammadgandy/prakerin/blob/main/13%20sftp.jpg)

PENGUJIAN MENGGUNAKAN WINSCP


1.pilih file protocol SFTP lalu masukan ip server kalian login menggunakan user yang telah tadi dibuat dan yang telah dimasukan kedalam grup

![](https://github.com/Muhammadgandy/prakerin/blob/main/14%20sftp.jpg)

2.masuk ke direcotriy yang telah di buat tadi dan coba lah upload file disana

![](https://github.com/Muhammadgandy/prakerin/blob/main/15%20sftp.jpg)

bisa dilihat gambar di bawah file berhasil di trasnfer

![](https://github.com/Muhammadgandy/prakerin/blob/main/16%20sftp.jpg)

3.cobalah login menggunakan user yang berbeda tetapi satu grup dengan yang tadi dibuat,lalu lakukan trasfer file
 
![](https://github.com/Muhammadgandy/prakerin/blob/main/17%20sftp.jpg)

bisa dilihat gambar dibawah user yang berbeda tetapi satu grup tetap bisa mentrasfer file

![](https://github.com/Muhammadgandy/prakerin/blob/main/18%20sftp.jpg)

untuk memastikan nya coba cek diserver anda apakah benar file yang tadi di transfer milik dari  user tadi

![](https://github.com/Muhammadgandy/prakerin/blob/main/19%20sftp.jpg) 

bisa dilihat gambar di atas file nya berkepemilikan dari user yang tadi mentransfer nya

4.sekarang uji coba menggunakan user yang tidak tergabung dalam grup tersebut untuk melakukan transfer file

![](https://github.com/Muhammadgandy/prakerin/blob/main/20%20sftp.jpg)

bisa dilihat gambar dibawah permission denaid itu artinya user yang bukan / tidak terdaftar dalam grup tersebut tifak dapat mentransfer file

![](https://github.com/Muhammadgandy/prakerin/blob/main/21%20sftp.jpg)

itu lah penjelasan singkat dan konfigursi nya mengenai SFTP pada debian jika ada kekurangan mohon di maaf kan