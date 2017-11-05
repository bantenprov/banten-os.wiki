Setelah instalasi beberapa pop up yang menyatakan bahwa perangkat keras memerlukan file firmware non-bebas untuk dioperasikan atau firmware missing, contoh kalau mengaktipkan wifi. 

```sh
Hardware needs non-free firmware to run, missing firmwares are:
- rtlwifi/rtl8188efw.bin
- rtl_nic/rtl8106e-1.fw
```

Instal firmware package untuk debian, melalui terminal : 
```sh
dev@bantos:~$ su
Sandi : (root passwd)
root@bantos:/home/dev# cd Unduhan/
root@bantos:/home/dev/Unduhan# wget http://cdimage.debian.org/cdimage/unofficial/non-free/firmware/jessie/current/firmware.tar.gz
root@bantos:/home/dev/Unduhan# tar -xzvf firmware.tar.gz
root@bantos:/home/dev/unduhan# dpkg *_all.deb
```
Melalui perintah diatas secara otomatis system akan menginstall firmware package. Ini akan memakan waktu beberapa detik sampai proses selesai.

