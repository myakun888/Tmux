# panel

panel kita analogikan adalah suatu sekat di dalam ruangan ,sehingga di dalam ruganan itu menjadi lebih banyak ruagan kecil lagi di dalam nya

atau bisa juga ktia angap sebagai split screen dari suatu windows

jadi dari materi sebelumnya kita bisa simpulkan 
satu session, dapat menjalankan lebih dari satu window
satu windows, dapat menjalankan lebih dari satu panel atau split scree


## manajeman panel

sudah kita bahas sebelumnya , tmux memiliki leader key, diman leadaer key bawaan nya adalah `ctrl b`, jadi jika kita berbicar mengenai **leader key** maka itu yang di maksud adalah `ctrl b`  

note: leader key , dapat kita setting , atau di ganti sesuai dengan keinginan kita, atau remapulang, jadi jika di ganti maka leader key nya juga berubah


**menambah panel**
- secara vertikal 
`ctrl b` lalu `"` --> ini akan menmbah panel secara vertikal / v split

- secra horizontal 
`ctrl b` lalu `%` --> ini akan menambah panel secra horizontal / mendatar

**menampilkan/ mencari tau index panel**
secara default index juga mirip windows ada nomor index nya
caranya
`ctrl b` lalu `q`  --> ini akan menampilkan / mengidentifiaksi panel berdasarkan nomor


**memilih panel**

- dengan panah / arrow
` ctrl b` lalu `arah panah`  --> ini akan memilih panel sesuai dengan arah panah di pilih 

- dengan bergerak 
`ctrl b` lalu `o`  --> ini akan mengganti panel aktiv  dengan panel yang ada 

- dengan nomor panel
sebelumya kita sudah tau cara menampilkan nomor nya 
caranya
`ctrl b` lalu `q` lalu `nomor indexnya` --> ini akan memilih langsung panel berdasarkan index 



>note: memilih panel dengan mouse, kita bisa aktivkan dengan 
> `ctrl b` lalu `:` lalu masukan perintah `set mouse on`;
> kita bisa menggunakan dengan megklik mouse ke panel yang kita ingin kan


**mengacak posisi panel**
`ctrl b` lalu "spasi" --> ini akan merubah susuan panel saat ini secara random


**memperbesar/ memperkecil layar panel**
kita juga bisa me rize layar panel 

`ctrl b` lalu tetap tahan tombol `ctrl` nya lalu tekan (drag) tanda panah nya (gerakan susuai arah ukuran yang anda inginkan)  

**pindah posisi isi panel**

jika kita ingin memindahkan isi dari panel, contoh kita ingin menukar panel yang kanan, pindah ke kiri / atau sebaliknya

caranya

`ctrl b` lalu tetap tahan tombol `ctrl` nya lalu tekan `o`

**zoom panel**
kita bisa melakukan zoom in panel, jadi yang tampil dan fokus menjadi satu panel, 
caranya
`ctrl b` lalu `z`  --> ini akan menzoom panel saat ini 
lalu untuk zoom out ny , ulangi lagi maka akan menjadi normal 


**scrooling panel**
secara default saat memasuki tmux, layar pada panel tidak bisa melakukan scrooling,

untuk melakukan kita harus menjalankan perintah 
sebagai berikut, denga leader key ny dan kurung kotak

`ctrl b` lalu `[`  --> memasuki panel agar bisa scroll
>note:jika masuk akan ada notif nomor baris di sudut atas kanan

untuk bergerak/ scolling nya , bisa dengan `arrow key` atau `page up` dan `page down` atau scrol dengan mause

untuk keluar dari scrolling
tekan `q`



**menutup panel**
`exit` ---> ini akan menutup panel yang aktiv saat ini


> ***note*** selanjutnya untuk custom config , agar tombol tombol kita bisa gunakan lebih familiar, kita akan membuat file config pada tmux, ini akan di pelajari di materi terpisah


**selamat sampai materi ini , kita sudah bisa menggunakan tmux sebagai tools tambahan, pada terminal kita ,agar kita lebih efisien dan productif**
