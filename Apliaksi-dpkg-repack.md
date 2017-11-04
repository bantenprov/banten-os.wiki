dpkg-repack adalah sebuah aplikasi untuk membuat file .deb dari aplikasi yang sudah terinstall di distro linux berbasis Debian (Debian, Ubuntu, Linux Mint, Elementary OS, Blankon, dsb). Install Aplikasi dpkg-repack Melalui terminal :
```sh
dev@bantos:~$ su
Sandi : (root passwd)
root@bantos:/home/dev# apt-get install dpkg-repack
```
Melalui perintah-perintah diatas secara otomatis system akan menginstall aplikasi dpkg-repack. Ini akan memakan waktu beberapa detik sampai proses selesai.

Contoh repack aplikasi linphone melalui terminal
```sh 
dev@bantos:~$ su
Sandi : (root passwd)
root@bantos:/home/dev# dpkg-repack linphone
```
![Repack](https://2.bp.blogspot.com/-2iGtfe_0Psk/WfVKnZ-ufUI/AAAAAAAAA54/ei7cUhcR8N4vZW6K9Jh-DUubKGl587jWQCLcBGAs/s1600/repack.png)