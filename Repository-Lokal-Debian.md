### Menambahkan Repository Lokal Debian
Berikut dibawah ini adalah langkah-langkah untuk menambahkan repository :
Melalui terminal : 
1. Menjalankan perintah : `su`
2. Memasukan Password root ( password saat pertama instalasi )
3. Menjalankan perintah : `pico /etc/apt/sources.list`
4. Menambahkan repository dari Kambing.ui.ac.id di baris paling bawah.
 - `deb http://kambing.ui.ac.id/debian/ jessie main contrib non-free`
 - `deb http://kambing.ui.ac.id/debian/ jessie-updates main contrib non-free`
 - `deb http://kambing.ui.ac.id/debian-security/ jessie/updates main contrib non-free`

5. Menjalankan perintah : `apt-get update`