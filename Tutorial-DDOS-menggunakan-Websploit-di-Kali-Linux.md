
 ## Pengertian Websploit
Websploit adalah software yang di kembangkan oleh team Offensife security, yang mempunyai fungsi untuk menganalisis system dimana sebuah kelemahan atau bug akan dicari dan sudah menjadi tools di Kali Linux.
## Cara Install Websploit

`git clone https://github.com/The404Hacking/websploit.git `

`cd websploit chmod 777 *.py `

`python2 websploit.py`

Atau bisa dilihat gambar dibawah ini :
![](https://github.com/Meilanilani/DDOS_Attack/blob/master/Install%20Websploit.jpg)
## Cara Penyerangan
Pertama, buka Modul Websploit dengan perintah berikut :

`show modules`

Berikut hasil gambar di Kali Linux nya :

![](https://github.com/Meilanilani/DDOS_Attack/blob/master/Show%20Moduls.jpg)

Selanjutnya, pilih network/webkiller dengan perintah :

`use network/webkiller`

Kemudian, buka options yang dibutuhkan dengan perintah :

`show options`

Berikut hasil gambar di Kali Linux nya :

![](https://github.com/Meilanilani/DDOS_Attack/blob/master/Show%20Options.jpg)

Lalu, aktifkan Suricata :

![](https://github.com/Meilanilani/DDOS_Attack/blob/master/Suricata%20Websploit.jpg)

Kemudian masukkan target dengan `set TARGET 139.180.219.239` jika menggunakan jaringan wifi maka `set Interface eth0` kemudian ketik `run`
Hasil penyerangannya, seperti berikut :

![](https://github.com/Meilanilani/DDOS_Attack/blob/master/Set%20Target.jpg)

Dan periksa log di Suricata dengan perintah berikut :

`tail -f /var/log/suricata/fast.log`

![](https://github.com/Meilanilani/DDOS_Attack/blob/master/Log%20Websploit%201.jpg)

![]( https://github.com/Meilanilani/DDOS_Attack/blob/master/Log%20Websploit%202.jpg)
