## Konsep fundamental : Hirarki Tmux



ini adalah fundamental tmux, 
ada beberapa analogi / istilah di dalam termux , sebagai berikut 

1. server
2. session
3. windows
4. panel


KITA ASUMSIKAN TMUX ITU SEPERTI GEDUNG APARTEMEN / KOMPLEKS PERUMAHAN

**server**
- kita anggap sebagai pondasi tmux, server ini akan berjalan ketika kita memulai sesi tmux, kita tidak berinteraksi langsung dengan server, server kita asumsikan sebagai gedung aparemen / komplek perumahannya

**session(sesi)**
- sesi , kita anggap adalah satu rumah apartemen/rumah, setiap sesi adalah suatu wadah yang menampung satu projek, dan kita dan di dalam apartemen kita bisa memiliki lebih dari satu sesi, contoh : sesi projek A, sesi projek B, sesi server

**window**
- ini kita asumsikan sebagai suatu ruangan di dalam rumah apartemen tadi , jadi di dalam suatu sesi bisa memiliki banyak windows atau ruangan 

**panel**
- ini kita asumsikan adalah suatu sekat di dalam ruangan, jadi di dalam ruangan tadi kita bisa juga membuat banyak sekat 




** struktural **
secar struktural nya gambaran nya sebagai berikut 



Server
    └── Session 1 ("proyek-kantor")
        ├── Window 0: (bash)
        ├── Window 1: (vim)
        │   ├── Pane 0: (vim server.js)
        │   └── Pane 1: (npm run dev)
        └── Window 2: (bash)
    └── Session 2 ("proyek-pribadi")
        └── Window 0: (bash)


penjelasan 

dari gambar struktural di atas
satu server memiliki 2 sesi,  


Session 1("proyek-kantor")
 di dalam nya memiliki 2 windows (ruangan) yaitu windows 0 dan windows 1, untuk windows 1 memiliki 2 panel (sekat) yaitu panel 0dan panel 1

Session 2("proyek-pribadi")
di dalamnya memiliki satu window, yaitu window 0




