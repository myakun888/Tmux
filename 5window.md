# window

adalah tempat dimana kita akan melakukan suatu tugas dan di dalamnya bisa kita membuat lebih dari 1 panel

## manajemen windows

berikut keyfunction nya

> note : ingat leader key bawaan tmux adalah `ctrl b` jadi kalau ada istilah `leader` bearti `ctrl b`

- `ctrl b` lalu `c` --> **membuat / create jendela baru**
  kita bisa lebih membuat lebih dari satu window
  secara default

- `ctrl b` lalu `n` --> **pindah/ bergerak maju ke windows ,next (selanjutnya)**
  ini akan membuka windows selanjutnya

- `ctrl b` lalu `p` --> **pindah / bergerak ke windows , previous (sebelumnya)**
  ini akan bergerak / berpindah windows ke kiri, atau sebelumnya

- `ctrl b` lalu `index windows` --> **ini akan bergerak ke windows berdasarkan index nya kita pilih**
  perhatikan pada nama windows nya itu ada nomor, nomor ini adalah index nya, jadi kita bisa manfaatkan untuk berpindah ke window yang kita tuju

  > cara lain berpindah, selain menggunakan key n dan p, kita juga bisa menggunakan index nya `ctrl b` lalu `indexwindow nya`

- `ctrl b`, lalu `,` --> **memberi nama windows** ,
  secar default saat kita membuat windows baru, nama nya adalah nama dari terminal yang yang kita pakai, conto `:bash`

tapi kita bisa mengganti nya dengan perintah di atas, sebelum menjalankan perintahnya pastikan kita berada di windows yang ingi kita ganti nama nya

- `ctrl b`, lalu `w` --> **melihat daftar window yang ada**
  perintah ini akan menampillkan semua window dari setiap sesi / session yang ada
  , gerakan panah keatas / kebawah untuk melihat priview panel nya

- `ctrl b` lalu `&` --> ini akan menghapus windows saat ini
  > menghapus dari terminal: jika kalian berada terminal di dalam tmux , bisa menjalankan perintah `tmux kill-window -t nomorwindow`

> silahkan lihat informasi nya pada gambar

## keterangan dalam gambar

**berikut informasi yang di tampilkan di window kita**

![informasi yang ada pada tampilan windows](./gambar/informasi_window.png)

keterangan

1. adalah nama sesi yang aktiv / attach saat ini
2. nama nama windows yang ada di dalam sesi ini,
   > 0,1,2,3 itu adalah index window nya,
3. window yang aktv / terbuka saat ini, di tandai dengan tanda \*, di belakang dari nama window nya
4. adalah nama file saat ini

**informasi yang di tampilkan saat melihat daftar window**

berikut tampilan saat kita menekan `ctrl b` lalu `w` , untuk melihat daftar window yang ada

\*\*informasi dari `ctrl b` lalu `w`
![informasi window dengan ctrl b w](./gambar/melihat_window.png)
didalam contoh ini ada 2 sesi
yaitu

- belajar
- testing

- warna kuning

1. adalah nama sesi belajar, dan jumlah windows yang aktiv
   dalam contoh ini yang aktiv adalah 4 window
   **attach** berarti sesi yang aktiv saat ini
2. nama window yang aktiv saat ini
3. nama nama windows yang berada dalam sesi ini
4. hasil priview panel yang ada di window, yang di sorot dengan kursor / tanda panah
5. hasil priview panel yang ada di window, yang di sorot dengan kursor / tanda panah

> note: priview panel akan menampilkan sebanyak panel yang ada di dalam suatu window

> materi panel akan di bahas di materi terpisah

- warna hijau

4. nama sesi testing dan jumlah window yang aktiv
5. nama-nama windows yang ada di dalam sesi testing
