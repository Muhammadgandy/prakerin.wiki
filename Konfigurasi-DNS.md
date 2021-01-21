assalamualaikum wr.wb
pada kesempatan kali ini saya akan membahas cara mengkonfigurasi kan DNS pada debian server bagi yang belum tau apa itu dns,Domain Name Server atau DNS adalah sebuah sistem yang menghubungkan Uniform Resource Locator (URL) dengan Internet Protocol Address (IP Address).

Normalnya, untuk mengakses internet, Anda perlu mengetikkan IP Address sebuah website. Cara ini cukup merepotkan. Sebab, ini artinya, Anda perlu punya daftar lengkap IP Address website yang dikunjungi dan memasukkannya secara manual.

DNS adalah sistem yang meringkas pekerjaan ini untuk Anda. Kini, Anda tinggal mengingat nama domain dan memasukkannya dalam address bar. DNS kemudian akan menerjemahkan domain tersebut ke dalam IP Address yang komputer pahami.

jika sudah paham langsung saja ke konfigurasi nya

1.lakukan  update pada repository kalian 

![](https://github.com/Muhammadgandy/prakerin/blob/main/1%20dns.jpg)

2.lalu install bind9 dengan perintah **apt-get install bind9**

![](https://github.com/Muhammadgandy/prakerin/blob/main/2%20dns.jpg)

3.