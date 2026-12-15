# KotaKU

Template kota promosi usaha, dibuka lewat bot Telegram (Mini App).
Pemilik membagikan **satu link kota**; pengunjung masuk kota, klik gedung
usaha, dan langsung sampai ke halaman/etalase usaha pemilik. Seperti
template Virtual Office, tapi bentuknya kota kecil 3D.
Konsep Martin, 15 Des 2026 malam.

Satu file mandiri: `index.html` (Three.js dari CDN, ringan di HP Android).

## Isi kota

- Tata letak **huruf U**: deretan gedung mengelilingi tiga sisi
  (belakang 4, kiri, kanan) dengan **jarak antar gedung 16 satuan
  (celah 6)** supaya tidak saling menutupi, **halaman taman di tengah**
  (rumput, air mancur, pohon, jalan setapak, bangku, lampu taman,
  petak bunga), gerbang KotaKU di sisi terbuka. Avatar mulai di taman.
  Tampilan awal cukup jauh untuk melihat seluruh deretan belakang;
  papan nama gedung samping terbaca setelah kamera diputar.
- **Satu gedung contoh terhubung**: KANTOR → Virtual Office
  (https://t.me/virtual_office_id_bot), berpenanda biru melayang.
- Sisanya **gedung kosong siap edit**: Toko A, Gedung B, Toko C, dst.
  Tanpa nama aplikasi siapa pun. Papan nama menampilkan nama gedung
  saat ini.
- Total 12 slot gedung mengelilingi U; 8 terisi di awal, 4 slot kosong
  menunggu fitur **Tambah Gedung**. Bila slot habis, kota dinyatakan penuh.

## Pemilik dan pengunjung

- **Hanya pemilik yang bisa mengedit.** Di Telegram, pemilik dikenali
  dari id akun Telegram yang membuka Mini App. Kota yang belum ada
  pemiliknya menampilkan tombol **Klaim sebagai Pemilik**; pengunjung
  pertama yang mengklaim menjadi pemilik (tersimpan).
- Pemilik klik gedung → **menu edit langsung muncul**: ubah nama
  gedung, isi/ubah link yang terhubung, **Simpan**. Tombol **Buka Link**
  untuk menguji link dari menu edit. Papan nama dan penanda biru
  langsung berubah mengikuti editan.
- Pemilik juga punya tombol **＋ Tambah Gedung**: gedung kosong baru
  muncul di slot kosong berikutnya (nama otomatis Toko/Gedung + huruf
  berikutnya) dan menu editnya langsung terbuka.
- **Pengunjung** klik gedung yang sudah berlink → linknya **langsung
  terbuka**, tanpa kartu perantara. Klik gedung kosong → keterangan
  singkat bahwa gedung masih kosong/belum terhubung. Pengunjung tidak
  melihat menu edit dan tombol tambah gedung.
- Penanda biru melayang hanya ada di gedung yang sudah berlink.
- Di luar Telegram (browser biasa) kota terbuka dalam **mode pemilik
  untuk pengujian**, karena tidak ada akun Telegram yang bisa dikenali.

## Penyimpanan — batas jujur tahap ini

Data gedung (nama, link, gedung tambahan, pemilik) tersimpan di
**localStorage perangkat pemilik** dan tetap ada saat kota dibuka lagi
di perangkat yang sama.

Artinya: **editan baru tersimpan di perangkat pemilik saja.**
Pengunjung yang membuka kota dari perangkat lain **belum melihat
editan** (mereka melihat kota awal) sampai ada server bersama.
Tahap berikutnya: pindahkan data ke server bersama dengan pola
Supabase seperti Virtual Office, supaya satu kota yang dibagikan
benar-benar sama untuk semua pengunjung. Jangan mengklaim editan
sudah terlihat semua orang sebelum tahap itu selesai.

## Kontrol

- Ketuk tanah/taman: avatar berjalan ke titik itu (cincin biru penanda).
- Ketuk gedung: pemilik membuka menu edit; pengunjung membuka link.
  Ambang ketuk dilonggarkan untuk jari sungguhan (geser sampai 24px,
  durasi sampai 1,5 detik, posisi jari mendarat yang dipakai), dan tiap
  gedung punya kotak sentuh tak terlihat sedikit lebih besar dari
  bangunannya — perbaikan laporan Martin 15 Des 2026 malam bahwa
  gedung tidak bisa diklik di HP.
- Geser satu jari: memutar kamera mengelilingi avatar (ala Virtual Office).
- Cubit dua jari / roda mouse: zoom in/out.
- Keyboard WASD/panah tetap bisa di desktop, relatif arah kamera.
- Avatar tidak menembus gedung dan air mancur; bila tujuan terhalang,
  avatar bergeser menyusuri dinding sebisanya lalu berhenti
  (belum ada pencarian jalan memutar).

## Bot Telegram

Bot **@kotaku_id_bot** sudah dibuat dan tombol menunya diarahkan ke
KotaKU yang terbit di https://shelby318.github.io/kotaku/
(repo https://github.com/shelby318/kotaku). Revisi di folder ini belum
diterbitkan sampai diverifikasi; menerbitkan = mengganti `index.html`
dan `README.md` di repo itu. Token bot tidak ditulis di mana pun di
folder ini.

Tidak ada data pribadi di aplikasi ini.
