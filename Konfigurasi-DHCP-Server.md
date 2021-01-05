Assalamualaikum Wr Wb

dikesempatan kali ini saya akan meberikn tutorial cara mengkonfigurasi kan DHCP serever,di tutorial kali ini saya mengkonfigurasikan DHCP menggunakan os debian,bagi kalian yang belum tau tentang DHCP.DHCP (Dynamic Host Configuration Protocol) adalah protokol yang dipakai untuk memudahkan penyebaran alamat IP (internet protocol) secara otomatis ke perangkat lainnya. 

jangan buang waktu lagi kita langsung ke tutorial nya

1.periksa dan update repository yang kalian gunakan dengan menggunakan perintah: **nano /etc/apt/sources.list**

![](https://github.com/Muhammadgandy/prakerin/blob/main/1.png)

![](https://github.com/Muhammadgandy/prakerin/blob/main/2.png)

2.jika sudah memeriksa lakukan update repository dengan perintah: **apt-get update**

![](https://github.com/Muhammadgandy/prakerin/blob/main/3.png)

3.lakukan penginstallan DHCP dengan perintah: **apt-get install isc-dhcp-server-ldap**

![](https://github.com/Muhammadgandy/prakerin/blob/main/4.png)

4.masuk ke direktori etc dhcp seperti perintah pada gambar dan copy file dhcp.conf 

![](https://github.com/Muhammadgandy/prakerin/blob/main/5.png)

5.lalu buka fie dari dhco.conf dengan perintah: **nano dhcp.conf** lalu ubah file seperti pada gambar (step ini dilakukan untuk menyeting ip dhcp yang akan diberikan pada client)

![](https://github.com/Muhammadgandy/prakerin/blob/main/6.png)

![](https://github.com/Muhammadgandy/prakerin/blob/main/7.png)

6.buka file isc-dhcp-server dengan perintah: **nano /etc/default/isc-dhcp-server** lalu masuk an interfaces yang digunakan untuk setting dhcp

![](https://github.com/Muhammadgandy/prakerin/blob/main/8.png)

![](https://github.com/Muhammadgandy/prakerin/blob/main/9.png)

7.masuk ke file untuk settting ip interfaces dengan perintah: **nano /etc/network/interfaces**

![](https://github.com/Muhammadgandy/prakerin/blob/main/10.png)

![](https://github.com/Muhammadgandy/prakerin/blob/main/11.png)

8.lalu restart netwrok dengan perintah: **/etc/init.d/neworking restart**

![](https://github.com/Muhammadgandy/prakerin/blob/main/12.png)

9.setelah itu resart dhcp dengan perintah: **systemctl dhcp restart**

![](https://github.com/Muhammadgandy/prakerin/blob/main/13.png)

10.lakukan pengujian pada clint

![](https://github.com/Muhammadgandy/prakerin/blob/main/14.png)

bisa dilihat ip dan broadcast nya sama dengan yang kita kofiguasi tadi pada file dhcp.conf

sekian tutorial kali ini jika ada kekurangan mohon di maaf kan 

