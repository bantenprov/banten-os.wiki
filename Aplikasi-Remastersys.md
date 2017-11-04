Remastersys sebenarnya adalah utilitas yang digunakan untuk melakukan fungsi back-up sistem menjadi sebuah Live-CD/DVD. Paket repository remastersys dapat di downlaod di [Download Remastersys](http://ftp.psu.ac.th/pub/remastersys/remastersys_3.0.0-1_all.deb)
Install Remastersys di Debian
Melalui terminal : 
```sh
dev@bantos:~$ su
Sandi : (root passwd)
root@bantos:/home/dev# cd Unduhan/
root@bantos:/home/dev/Unduhan# wget http://ftp.psu.ac.th/pub/remastersys/remastersys_3.0.0-1_all.deb
root@bantos:/home/dev/unduhan# dpkg –i remastersys_3.0.0-1_all.deb
root@bantos:/home/dev/Unduhan# apt-get install -f
```
Melalui perintah-perintah diatas secara otomatis system akan menginstall aplikasi Remastersys. Ini akan memakan waktu beberapa menit sampai proses selesai.