# Memulai Tmux

## Session

sudah kita bahas sebelumnya , session kita analogikan sebagai rumah apartemen,dimana ini sebagai tempat , segala bentuk aktivitas kita 

- dalam satu sesi di dalamnya bisa menjalankan lebih dari satu window
- dan di dalam windows bisa menjalankan lebih dari satu panel
- saat kita memulai satu sesi, secara otomatis akan menjalankan
  - 1 window
  - 1 panel


## manajeman sesi

### memulai sesi

untuk memulai sesi kita bisa menjalankan dengan 2 cara 

1. jalankan perintah `tmux` lalu enter
cara ini akan menjalankan atau membuat suatu sesi tmux dengan nama berupa hanya index nya , (start dari 0), 
jika kita membuat sesi kedua maka nama sesi nya adalah `1` dan seterus nya

2. jalankan perintah `tmux new -s namaSesi`

cara kedua ini, adalah cara membuat sesi dengan langsung memberi nya nama 
format nya adalah : `tmux new -s namaSesi`
ket:
- new, adalah baru
- -s, adalah sesi
- namasesi, nama sesi yang inginn kita buat

contoh
`tmux new -s project`  artinya kita membuat sesi dengan nama project 

### melihat ,keluar dan masuk kembali ke sesi

- **melihat sesi yang ada**
`tmux ls` --> ini akan menampilkan sesi yang ada 
hasil nya

```cmd
belajar: 3 windows (created Sat Sep 13 06:58:58 2025)
testing: 1 windows (created Sat Sep 13 09:53:53 2025) (attached)

```
dari keterangan di atas ada 2 sesi
1. sesi dengan nama belajarm, dan terbuka dengan 3 windows
2. sesi dengan nama testing, dan terbuka dengan 1 windows

attached --> artinya sesi yang sedang aktiv saat ini




- **keluar**
saat kita keluar sesi, segala yang sudah kita jalankan di tmux, akan tetap aktiv selama sessi nya belum di hapus / di kill

ingat dalam pengertian ini, keluar / menghapus itu berbeda

cukup jalankan perintah, berikut gunakan prefix bawaan dari tmux yaitu `ctrl b`

> prefix ini akan di bahas di materi kusus

perintah nya keluar sebagai berikut 

`ctrl b` lalu `d`

keterangan :
ctrl b , adalah prefix bawaan dari tmux
d , adalah detach yang berarti lepaskan 


setelaah melakukan itu maka kita akan berada pada mode terminal normal



**masuk kembali kesesi**
terdapat dua perintah untuk masuk kembali kesesi yang ada

1. `tmux attach`
ini akan masuk ke sesi terakhir dari temux anda


2. `tmux attach -t namasesi`
ini akan masuk ke sesi sesuai dengan nama sesi

contoh kita ada sesi berikut ini 

```cmd
1: 2 windows (created Sat Sep 13 06:58:58 2025)
belajar: 3 windows (created Sat Sep 13 06:58:58 2025)
testing: 1 windows (created Sat Sep 13 09:53:53 2025)
```
ada 3 sesi dari contoh diatas,

jika ingin masuk ke sesi belajar
`tmux attach -t belajar` --> ini akan masuk ke sesi belajar
`tmux attach -t 1 ` --> ini akan masuk ke sesi dengan nama index 1


note: ingat untuk nama sesi dengan nomor index, itu saat membuat sesi nya tidak dengan nama , jadi tmux mengggunakan index sebagai nama nya



## menganti nama sesi 

ganti sesi sedang aktiv
`ctl b` lalu `%`

### hapus sesi / kill sesi

saat kita keluar dari sesi , semua yang berjalan di terminal tetap berjalan

tetapi jika ingin benar benar menutup nya dan menghentikan semua proses yang berjalan di tmux, kita harus menghapus / kill sesi

berikut cara nya



1. menutup semua panel dan window
jika inig menutup panel jalankan perintah 
`exit ` lalu enter

sampai semua panel tertutup 
dan pastikan semua window juga tertutp


maka satu sesi ini juga akan berakhir


2. dari dalam sesi 

ini di lalukan di sesi saat ini

**cara 1**
jalan dengan perintah prefix `ctrl b` lalu x


ini akan menutup satu sesi saat ini termasuk window dan semua panel di dalamnya 

ini akan menampilkan confirmasi 
y/n, y adalah yess , dan n adalah no

silahkan tekan salah satu tombol diatas

**cara 2**
dengan menjalankan perintah  
`tmux kill-session`

3. menutup dari luar sesi
- pastikan kita di luar dari sesi (jika belum kluar, keluar dahulu , `ctrl b` lalu `d`

- lalu jalankan perintah `tmux kill-sesi -t namasesi`


4. mentup semua sesi dengan mematikan server

`tmux kill-server` 

ini akan mematikan semua sesi

## masuk ke mode command / command mode

kita bisa masuk ke command mode / terminal di tmux dengan cara 

menekan `leader` lalu `:`
atau dalam contoh normal
`ctrl` lalu `b` lalu `:`

ini akan beralih ke command mode , silahkan masukan perintah nya 
contoh untuk melihat list session 
`ls`   

> note : jika diluar tmux , kita harus menekan `tmux` lalu perintah nya 
contoh `tmux ls` 
jika di dalam command mode /mode terminal tidak usah gunakan kata tmux , tapi langsung saja ke perintah nya  


