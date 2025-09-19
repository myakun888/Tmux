# plugins pada tmux


setelah kita bisa melakukan configurasi dasar agar tmux lebih nyaman di gunakan, kita harus menconfig nya, 

tapi kita jika kita lebih ingin simpel kita tidak harus melakukan configurasi secara manual


kita memanfaatkan tmux plugins manager, 
dimana dengan ini kita bisa menginstal semua plugins yang kita perlukan , termasuk plugins yang menghandle configurasi dasar pada tmux itu sendiri



## plugins manager

sebelum kita menginstal plugins nya, kita harus menginstal plugins manager nya dalam hal ini  adalah `TPM` (tmux plugins manager) ini adalah plugin manager tmux yang populer
dengan ini kita bisa mengelola baik itu menginstal, dan Uninstall nya dengan tpm ini



banyak sekali di github nya plugins plugins yang memudah kan kita dalam menggunakan tmux
baik untuk config dasar, coloschem, tools,dll nya


sehingga tmux kita lebih menarik


## MENGINSTALL TMUX PLUGIN MANANGER(TPM)

1. clone dari repository nya
>note: silahkan ambil di github nya

saat kita clone otomatis / arahkan dan buat di foler `~./tmux/plugins`

di folder inilah semua plugins kita yang di install akan di simpan



2. configurasi

kita masuk ke file `tmux.conf` lalu masukan teks berikut

```vim

set -g @plugin 'tmux-plugins/tpm'  --> ini adalah plugins manager


### lokasi semua plugin kita harus berada diantara plugin manager dan inisiasi nya


#contoh plugins
set -g @plugin 'jimeh/tmux-themepack'





run `~/.tmux/plugins/tpm/tpm`   --> ini adalah ini siasi nya
```


***penjelasan***

- penulisan plugin
set -g @plugin `nama repo/namaplugin`

- pastikan inisiasi / code run nya harus di baris akhir setelah semua plugin
karena code ini yang akan meload nya


3. install/update/delete


***install***

setelah kita config plugins apa saja yang ingin di gunakan, kita harus menginstal nya terlebih dahulu

dengan cara 

`prefix I`
contoh
`ctrl b` lalu `I`  --> (i besar) ini akan menjalankna perintah install

setelah proses instal selesai tekan `q` untuk masuk ke layar lagi




- setelah install
lakukan reload ulang, dengan cara tutup dan keluar / kill server dan buka ulang

atau jika sudah membuat remap untuk reload 
bisa kita gunakan

contoh karena di sini kita sudah remap key 
`ctrl a` lalu `r`


jika belum di remap customne, lebih baik di tutup dan dibuka ulang


>note:untuk memastikan apakah sudah benar teristal , silahkan lihat di folder plugin apakah ada folder dari plugin yang barusan kita install



***remove/ uninstal***

jika kita ingin meremove

pada file config kita , kita cukup hapus saja nama plugin nya
atau cukup komentari / berikan tanda komentar 
agar tidak di ekseksi
```vim

set -g @plugin 'tmux-plugins/tpm'  --> ini adalah plugins manager




# ini di hapus , dengan cara di  komentari 
#set -g @plugin 'jimeh/tmux-themepack'





run `~/.tmux/plugins/tpm/tpm`   --> ini adalah ini siasi nya
```

- lakukan uninstall


setelah kita hapus / kita beri tanda komentar 

kita jalankan perintah

`prefix ` lalu `alt` lalu `u`  --> perintah ini akan me remove plugins nya

contoh
`ctrl a` lalu `alt` lalu `u`


***update****

jika kita ingin mengupdate, 


cukup jalankan
`prefix ` lalu `alt` lalu `U`  --> U besar, perintah ini akan mengupdate plugins dari repository nya




 ### rangkuman


- format menulsi plugins `set -g @plugins namaplugin/namapluings`
- pastikan kode loard / run nya berada setelah semua dari plugins atau di baris terakhir
- perintah install : `prefix` lalu `I` 
- perintah remove 
 - hapus plugins dahulu di config , atau cukup komentari
 - jalankan perintah : `prefix` lalu `alt` lalu `u`
- perintah update : `prefix` lalu `alt` lalu `U` 

