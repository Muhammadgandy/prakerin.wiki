assalamualaikum wr.wb
pada kesempatan kali ini saya akan membahas cara mengkonfigurasi kan DNS pada debian server bagi yang belum tau apa itu dns,Domain Name Server atau DNS adalah sebuah sistem yang menghubungkan Uniform Resource Locator (URL) dengan Internet Protocol Address (IP Address).

Normalnya, untuk mengakses internet, Anda perlu mengetikkan IP Address sebuah website. Cara ini cukup merepotkan. Sebab, ini artinya, Anda perlu punya daftar lengkap IP Address website yang dikunjungi dan memasukkannya secara manual.

DNS adalah sistem yang meringkas pekerjaan ini untuk Anda. Kini, Anda tinggal mengingat nama domain dan memasukkannya dalam address bar. DNS kemudian akan menerjemahkan domain tersebut ke dalam IP Address yang komputer pahami.

jika sudah paham langsung saja ke konfigurasi nya

1.lakukan  update pada repository kalian **apt-get update**

![](https://github.com/Muhammadgandy/prakerin/blob/main/1%20dns.jpg)

2.lalu install bind9 dengan perintah **apt-get install bind9**

![](https://github.com/Muhammadgandy/prakerin/blob/main/2%20dns.jpg)

3.masuk ke directory pada bind **cd /etc/bind**

![](https://github.com/Muhammadgandy/prakerin/blob/main/3%20dns.jpg)

4.buka file host name **nano /etc/hostname** lalu ubah hostname nya dengan nama domain yang ingin di buat,save file nya 

![](https://github.com/Muhammadgandy/prakerin/blob/main/4%20dns.jpg)

![](https://github.com/Muhammadgandy/prakerin/blob/main/5%20dns.jpg)

5.lalu buka file host **nano /etc/host**lalu ubah ip nya menjadi ip yang ingin digunakan serta ubah nama nya menjadi domain anda dan tambahkan www di belakang nya

![](https://github.com/Muhammadgandy/prakerin/blob/main/6%20dns.jpg)

![](https://github.com/Muhammadgandy/prakerin/blob/main/7%20dns.jpg)

6.setelah itu lakukan konfigurasi pada file named.conf.default.zones **nano named.conf.default-zones** lalu buat zone untuk ip domain dan nama domain anda jangan lupa untuk save hasil konfigurasi nya

![](https://github.com/Muhammadgandy/prakerin/blob/main/8%20dns.jpg)

![](https://github.com/Muhammadgandy/prakerin/blob/main/9%20dns.jpg)

7.setelah itu copy file db.127 dan db.local

![](https://github.com/Muhammadgandy/prakerin/blob/main/10%20dns.jpg)

8.buka file yang tadi anda copy dari file db.127 masuk an nama domain anda seperti pada gambar lalu masukan segmen ip anda seperti pada angka 1 (angka 1 hanya sebuah contoh masuk an segmen ip sesuai dengan ip anda)save hasil konfigurasi

![](https://github.com/Muhammadgandy/prakerin/blob/main/11%20dns.jpg)

BEFORE

![](https://github.com/Muhammadgandy/prakerin/blob/main/12.1%20dns.jpg)

AFTER

![](https://github.com/Muhammadgandy/prakerin/blob/main/12%20dns.jpg)

9.buka file yang tadi anda copy dari file dban.local masuk an nama domain anda seperti gambar lalu masuk an ip yang anda gunakan

![](https://github.com/Muhammadgandy/prakerin/blob/main/13%20dns.jpg)

BEFORE

![](https://github.com/Muhammadgandy/prakerin/blob/main/14.1%20dns.jpg)

AFTER

![](https://github.com/Muhammadgandy/prakerin/blob/main/14%20dns.jpg)

10.masuk ke file resolv.conf **nano /etc/resolv.conf** lalu masuk an search domain anda lalu name server sesuai ip domain anda

![](https://github.com/Muhammadgandy/prakerin/blob/main/15%20dns.jpg)

![](https://github.com/Muhammadgandy/prakerin/blob/main/16%20dns.jpg)ka

11.lakukan restaart pada bind9 

![](https://github.com/Muhammadgandy/prakerin/blob/main/17%20dns%20(2).jpg)

12.lakukan pengecekan port dns dengan perintah **netstat -tulpen**

![](https://github.com/Muhammadgandy/prakerin/blob/main/17%20dns.jpg)

13.lakukan pengecekan nslookup untuk melihat apakah dns nya berjalan atau tidak,sebelum perintah nslookup install lah terlebih dahulu dnsutils **apt-get install dnsutils**

![](https://github.com/Muhammadgandy/prakerin/blob/main/17.1%20dns.jpg)

![](https://github.com/Muhammadgandy/prakerin/blob/main/18%20dns.jpg)


itulah cara konfigurasi dns pada debian 9 jika ada kekurangan mohon di maaf kan