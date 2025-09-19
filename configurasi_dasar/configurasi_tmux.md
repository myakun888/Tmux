## configurasi Tmux

kita dapat melakukan configurasi tmux / custimze tombol tombol apapun termasuk `prefix` key 
agar kita lebih nyaman menggunakan nya

misalnya untuk prefix / leader keybawaan nya adalah `ctrl b`, ini mungkin pada layout agak aneh

kita bisa mengconfig kita sesuaikan agar kita nyaman

>note: pastikan anda sudah memahami dasar dasar tmux , sebelum ke materi ini


## tahapan configurasi

untuk melakukan config, kita harus membuat file dengan nama `tmux.conf`
di mana difile ini lah kita akan memasukan semua config kita


pada linux 

- cek file
`ll -a | grep tmux` --> ini akan mengecek apakah file tmux sudah ada atau belum, jika belum ada kita buat
- stukur file/folder
pada linux, letakan di home kita 

dengan struktur sebagai berikut
`~/.tmux.conf`
atau jika ingin lebih modular kita buat dia di alam folder teresendiri
`~/.tmux/tmux.conf`

note: `.` pada nama file / folder pada penamaan di linux, itu menandakan bahwa file / folder itu di sembunyikan / novisbile, , untuk menampilkan nya jalanakn perintah `ll`

pada contoh ini kita membuat yang modular sebagai berikut
- membuat file config
jalankan perintah
`touch ~/.tmux/tmux.conf


lalu kita masuk ke file tersebut
silahkan buka dengan code editor kalian masing masing ,file yang di buat td


## jenis jenis configura

sekarang kita sudah berada dalam file `tmux.conf`


- **mengganti prefix**

set -g prefix C-a    -->  ini akan mengganti prefix bawaan yaiut `ctrl b`, ke `ctrl a`



**untuk melihat hasil**
- cara 1
keluar pada tmux
lalu jalankan
`soucre absolutPathFileTmuxConf`
contoh
`source ~/.tmux/tmux.conf`     

silahkan test configurasi nya

----
jika cara pertama tidak berjalan / tidak ada efek

- cara 2
silahkan keluar dan tutup / matikan semua sesi yang ada, lalu masuk lagi
maka configurasi yang baru akan berjalan



---

- **untuk config lain beberapa yang umum diantarnya**

- `set -g base-index 1` --> ini membuat nomor index windows dari bawaan 0 di ganti ke 1
- `setw -g pane-base-index 1 --> ini membuat nomor index bawaan panel menjadi 1

- `set -g mouse on` --> ini agar kita dapat menggunakan mouse untuk berpindah panel 


> ingat setelah melakukan config keluar dan masuk lagi (pastikan server dimatikan / kill semua sesi)

> note : jika tidak berjalan denga `set` ganti dengan `set-option` 

### update atau reload otomatis

mungkin agak memakan waktu jika selesai config, kita harus tutup keluar dan masuk ke sesi baru

untuk mengatasi itu kita bisa tambahkan config lagi yang berguna untuk reload tanpa menutup sesi


`bind r source-file ~/.tmux.conf \; displas " konfigurasi berhasil di reload "



jika sudah kita cukup gunakan/ jalankan perintah berikut tanpa harus keluar atau mematikan sesi tmux
`keyprefix` lalu `r`

contoh, key prefix adalah `ctrl a`
`ctrl a` lalu `r`




### ambil config


untuk lebih simpel silahkan copy configurasi file yang ada pada folder ini
dengan nama
`tmux.conf.bak`

silahkan ambil atau copy sesuai keingian configurasi nya 
lalu paste di configurasi anda


silahkan baca isi nya untuk mengetahui fungsi tiap dari config nya


