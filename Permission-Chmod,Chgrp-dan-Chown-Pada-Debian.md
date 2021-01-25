Asslamualaikum wr.wb

pada kesempatan kali ini saya akan memberikan penjelasan tentang permission yang ada pada debian,permission bertujuan untuk memberikan accsses pada user hal apa saja yang boleh di lakukan pada suatu directory atau file sehingga user lain tidak dapat berbuat sesuka nya pada suatu file atau directory

pada sebuah file terdapat 3 kelas yaitu sebagai berikut

- owner = user yang memiliki suatu file atau directory
- grup  = subuah tempat dari beberapa user untuk menjadi satu
- other = merupakan user yang bukan owner dan bukan user yang tergabung pada grup

terdapat 2 type file yaitu

-(d) : menandakan jenis file adalah directory
-(-) : menendakan bukan jenis file directory

jenis jenis permission terdapat 3 jenis permission berikut

-(r) : read merupakan permision agar user daoar membaca file 
-(w) : write merupakan permision agar user dapat mengubah/memodifikasi file 
-(x) : execute merupakan permission agar user dapat menjalakan file 
-(-) : berarti file tidak memiliki permission

lihat lah gambar di bawah ini untuk lebih memahami

![](https://github.com/Muhammadgandy/prakerin/blob/main/unnamed.jpg)

metode untuk menentukan permission

terdapat 2 metode untuk menentukan permission
- metode numbring
- metode symbol

METODE NUMBERING

metode angka digunakan untuk mnenetukan permission dengan angka

-(0) : melambangkan tanpa permission 
-(1) : melambangkan permission read
-(2) : melambangkan permission write
-(4) : melambangkan permission execute

jika ingin menuliskan permission tinggal ditambahkan contoh

- jika kalian ingin memberikan permission read berarti 1+0+0=1 jika diterjemahkan r--
- jika kalian ingin memberikan permission write berarti 0+2+0=2 jika diterjemahkan -w-
- jika kalian ingin memberikan permission execute berarti 0+0+4=4 jika diterjemahkan --x
- jika kalian ingin memberikan permission read dan write berarti 1+2+0=3 jika diterjemahkan rw-
- jika kalian ingin memberikan permission read dan excute berarti 1+0+4=5 jika diterjemahkan r-x
- jika kalian ingin memberikan permission write dan excute berarti 0+2+4=6 jika diterjemahkan -wx
- jika kalian ingin memberikan permission read,write dan excute berarti 1+2+4=7jika diterjemahkan rwx

lihat lah gambar di bawah 

![](https://github.com/Muhammadgandy/prakerin/blob/main/46%20acc.jpg)

contoh chmod 764 berarti:
-digit pertama 7 : permission read,write dan excute untuk owner
-digit kedua 6   : permission write dan excute untuk grup
-digit ketiga 4 : permission excute untuk other
 
lihat lah gambar di bawah ini untuk memahami nya

![](https://github.com/Muhammadgandy/prakerin/blob/main/unnamed2.png)

METODE SYMBOL

symbol untuk operation 
-(+) : symbol untuk menambahkan permission
-(-) : symbol untuk mengurangi permission
-(=) : symbol untuk menambah permission dan menimpa permissionyang sembelumnya

symbol untuk tingkatan 
-(u) : symbol untuk owner
-(g) : symbol untuk grup
-(o) : symbol untuk other
-(a) : symbol untuk semua (owner,grup dan other)

contoh chmod nya
- chmod u+w untuk menambahkan permission write pada owner
- chmod g-w untuk mengurangi permission write pada grup
- chmod o+r untuk menabahkan permission raed pada other
- chmod a=rwx untuk menabahkan permission read,write dan excute pada semua dan menimpa permission sebelumnya


pengujian pada debian

1.buat lah sebuah directory dan lihat lah permision nya

permision nya adalah drwxr-xr-x jika di artikan menjadi
- (d) : file type nya adalah dirctory
- (rwx) : perizinan untuk owner read,write dan execute
- (r-x) : perizinan untuk grup read dan execute
- (r-x) : perizinan untuk other read dan execute

![](https://github.com/Muhammadgandy/prakerin/blob/main/1%20acc.jpg)

2.masuk ke directori yang sudah dibuat tadi dan buat lah file baru 

![](https://github.com/Muhammadgandy/prakerin/blob/main/2%20acc.jpg) 

3.gunakan user kedua dan masuk ke directory yang sudah di buat tadi

![](https://github.com/Muhammadgandy/prakerin/blob/main/3%20acc.jpg)

4.buat lah sebuah file baru

bisa dilihat permission denied karena permission untuk other hanya read dan excute

![](https://github.com/Muhammadgandy/prakerin/blob/main/4%20acc.jpg)

5.gunakan lagi user pertama yang tadi membuat ke directory lalu berikan permission write untuk other

![](https://github.com/Muhammadgandy/prakerin/blob/main/5%20acc.jpg)

BEFORE

![](https://github.com/Muhammadgandy/prakerin/blob/main/6%20acc.jpg)

AFTER

![](https://github.com/Muhammadgandy/prakerin/blob/main/7%20acc.jpg)

6.gunakan user kedua lagi,masuk ke directory yang sudah dichmod lalu buat lah file baru

![](https://github.com/Muhammadgandy/prakerin/blob/main/8%20acc.jpg)

bisa dilihat file sudah bisa dibuat itu dikarenakan tadi kita sudah memberikan permission write untuk other

![](https://github.com/Muhammadgandy/prakerin/blob/main/9%20acc.jpg)

7.selanjutnya coba ubah file yang di buat oleh user pertama 

![](https://github.com/Muhammadgandy/prakerin/blob/main/11%20acc.jpg)

![](https://github.com/Muhammadgandy/prakerin/blob/main/12.1%20acc.jpg)

![](https://github.com/Muhammadgandy/prakerin/blob/main/13%20acc.jpg)

![](https://github.com/Muhammadgandy/prakerin/blob/main/14%20acc.jpg)

![](https://github.com/Muhammadgandy/prakerin/blob/main/15%20acc.jpg)

bisa dilihat terdapat eror itu dikarenakan user dua tidak memiliki access write pada file yang di buat user pertama

![](https://github.com/Muhammadgandy/prakerin/blob/main/16%20acc.jpg)

8.gunakan lagi user pertama yang membuat file nya dan berikan permission pada file tersebut

![](https://github.com/Muhammadgandy/prakerin/blob/main/17%20acc.jpg)

coba lah berikan permission menggunakan metode symbol

![](https://github.com/Muhammadgandy/prakerin/blob/main/18%20acc.jpg)

9.masuk ke user kedua lalu coba lah ubah lah file nya 

![](https://github.com/Muhammadgandy/prakerin/blob/main/8%20acc.jpg)

![](https://github.com/Muhammadgandy/prakerin/blob/main/19%20acc.jpg)

![](https://github.com/Muhammadgandy/prakerin/blob/main/20%20acc.jpg)

![](https://github.com/Muhammadgandy/prakerin/blob/main/21%20acc.jpg)

![](https://github.com/Muhammadgandy/prakerin/blob/main/22%20acc.jpg)

lakukan pengecekan dengan perintah cat

![](https://github.com/Muhammadgandy/prakerin/blob/main/48%20acc.jpg)


CHGRP PERMISSION

CHGRP merupakan perintah untuk mengubah kepemilikan grup file 

1.buat lah suatu directory

bisa di lihat gambar di bawah permission nya adalah drwxr-xr-x root root jika di artikan menjadi

-d : menandkan file directory
-rwx : permission untuk owner read,write dan execute
-r-x : permission untuk grup read dan execute
-r-x : permission untuk other read dan execute
root pertama : menandakan pemilik file adalah root
root kedua : menandakan pemilik grup file adalah root

![](https://github.com/Muhammadgandy/prakerin/blob/main/23%20acc.jpg)

2.buat lah sebuah grup

![](https://github.com/Muhammadgandy/prakerin/blob/main/24%20acc.jpg)

3.buat lah sebuah user untuk di masukan kedalam  group tadi dan masuk an user ke grup menggunakan perintah usermod serta 
cek lah apakah ada user tersebut di dalam grup

![](https://github.com/Muhammadgandy/prakerin/blob/main/25%20acc.jpg)

![](https://github.com/Muhammadgandy/prakerin/blob/main/26%20acc.jpg)

![](https://github.com/Muhammadgandy/prakerin/blob/main/27%20acc.jpg)

![](https://github.com/Muhammadgandy/prakerin/blob/main/28%20acc.jpg)

4,ubah lah kepemilikan grup directori dengan perintah cgrp

BEFORE

![](https://github.com/Muhammadgandy/prakerin/blob/main/29%20acc.jpg)

AFTER

![](https://github.com/Muhammadgandy/prakerin/blob/main/30%20acc.jpg)

5.pindah lah ke user yang sudah di buat tadi setelah itu masuk ke directory yang sudah di buat dan coba lah untuk membuat file di sana

![](https://github.com/Muhammadgandy/prakerin/blob/main/31%20acc.jpg)

bisa dilihat permission denied ini dikarenakan kita belum memberikan permission untuk grup

![](https://github.com/Muhammadgandy/prakerin/blob/main/32%20acc.jpg)

6.ganti lagi user nya menjadi user pemilik directory untuk memberikan permission

![](https://github.com/Muhammadgandy/prakerin/blob/main/33%20acc.jpg)

BEFORE

![](https://github.com/Muhammadgandy/prakerin/blob/main/34%20acc.jpg)

AFTER

![](https://github.com/Muhammadgandy/prakerin/blob/main/35%20acc.jpg)

7.kembali lagi ke user yang ada digrup lalu cobalah untuk membuat file

![](https://github.com/Muhammadgandy/prakerin/blob/main/36%20acc.jpg)

![](https://github.com/Muhammadgandy/prakerin/blob/main/37%20acc.jpg)

![](https://github.com/Muhammadgandy/prakerin/blob/main/38%20acc.jpg)

8.coba buat file dengan user lain yang tidak termasuk ke dalam grup

bisa dilihat permission denied itu di karena kan permission tidak di izin kan

![](https://github.com/Muhammadgandy/prakerin/blob/main/39%20acc.jpg)

CHOWN PERMISSION

chown merupakan perintah untuk mengubah kepemilikan dari directory

1.gunakan user yang bukan pemilik dari suatu folder

![](https://github.com/Muhammadgandy/prakerin/blob/main/40%20acc.jpg)

bisa dilihat kepemilikan nya root

![](https://github.com/Muhammadgandy/prakerin/blob/main/41%20acc.jpg)

2.coba ubah kepemilikan nya dengan chown 

bisa dilihat permission chown tidak bisa dilakukan itu dikarena kan user yang saya gunakan bukan user pemilik dari directory tersebut

![](https://github.com/Muhammadgandy/prakerin/blob/main/42%20acc.jpg)

3.gunakan user yang memiliki kepemilikan directory lalu ubah kepemilikan nya menjadi user yang di inginkan

bisa dilihat kepemilikan nya sudah di uba

![](https://github.com/Muhammadgandy/prakerin/blob/main/43%20acc.jpg)

4.selanjutnya tes menggunakan user yang tadi kepimilikan nya di ubah lalu lakukan perintah chmod lagi

BEFORE

![](https://github.com/Muhammadgandy/prakerin/blob/main/44%20acc.jpg)

AFTER

bisa dilihat kepemilikan nya sudah berubah dan sudah bisa melakukan chmod terhadap directory

![](https://github.com/Muhammadgandy/prakerin/blob/main/45%20acc.jpg)

itu lah pembahasan tentang permission chmod,chgrp,dan chown jika ada kekurangan mohon di maaf kan sekian dan termiakasih


