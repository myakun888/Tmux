# prefix ctrl b

Tmux memiliki leadaer key, atau tombol utama, prefix nya adalah `ctrl b`

- hampir semua perintah tmux, diawali dengan leadernya yaitu `ctrl b`
- jadi prefix bawaan dari tmux yaitu `ctrl b`
- akan banyak sekali atau hampir semua perintah pada tmux menggunakan prefix tersebut



contoh
perintah membaut window baru

`ctrl b` lalu `c` --> perintah ini membuat / create window baru 
`ctrl b` lalu `n` --> perintah ini pindah ke window next (selanjutnya)


dan lain sebagianya 
>note untuk perintah perintah akan di bahas di materi terpisah


## cara menekan
jadi secara garis besar di format menjadi
`leaders keyperintahnya`

note: leader ini adalah ctrl b

jadi jika kita membaca dokumentasi nya 
`leader c` ini bearti , `ctrl b` lalu `c`

>note: tombol leader juga kita bisa remap ulang / kita ganti sesuai kita custom




## beberapa prilaku pada tmux

saat kita di dalam terminal mode tmux
ada sebagian key yang tumpang tindih, 

contoh jika kita pada mode tmux , 
saat kita ingin menghapus layar termnial 
linux -> clear
windows -> cls



perintah di atas tidak berjalan, tapi kita harus menggunakan perintah tmux untuk menghapus layar

yaitu 

`ctrl l`


kecuali jika kita berada pada mode terminal normal / telah keluar dari mode tmux
maka perintah terminal akan kembali normal pada umum nya bisa di gunakan

>note perintah perintah akan di bahas pada materi tersendiri 
