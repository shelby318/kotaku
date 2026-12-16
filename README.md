# KotaKU

Template kota promosi usaha, dibuka lewat bot Telegram (Mini App).
Pemilik membagikan **satu link kota**; pengunjung masuk kota, klik gedung
usaha, dan langsung sampai ke halaman/etalase usaha pemilik. Seperti
template Virtual Office, tapi bentuknya kota kecil 3D.
Konsep Martin, 15 Des 2026 malam.

Satu file mandiri: `index.html` (Three.js dari CDN, ringan di HP Android).

## Isi kota

- Tata letak **huruf U**: deretan belakang 4 gedung direnggangkan,
  deretan samping digeser lebih keluar dan jauh lebih ke depan,
  **halaman taman di tengah** (rumput, air mancur, pohon, jalan
  setapak, bangku, lampu taman, petak bunga), gerbang KotaKU di
  sisi terbuka. Avatar mulai di taman. Kamera awal lebih jauh dan
  lebih dari atas.
- **Papan nama billboard** melayang di atas atap tiap gedung, selalu
  menghadap kamera. Dari tampilan awal layar portrait **badan dan
  papan nama semua gedung awal terlihat utuh**, tidak ada yang
  tertutup gedung lain atau terpotong tepi layar — termasuk Toko A
  dan Toko C yang badannya sebelumnya terhalang gedung samping
  (laporan Martin 15 Des 2026 malam, diperbaiki di v4; yang diubah
  hanya tata letak + kamera awal, perilaku klik/link/edit tetap).
- Penanda versi **v11** tampil kecil di header, supaya mudah
  memastikan versi terbaru yang terbuka (bukan cache lama).
- **Ciri khas Indonesia (v11, 16 Des 2026):** Martin
  menyetujui usulan lepas dari kesan AI slop setelah Claude
  menilai tampilan v10 resep bawaan AI tanpa identitas
  lokal. Gerbang polos diganti **gapura** dua menara batu
  putih bertingkat beratap tumpang hitam berlis emas dengan
  bendera merah putih kecil di puncak. Kios polos menjadi
  **warung atap joglo bertingkat** kayu gelap dengan tiang
  kayu, bangku panjang, lampu gantung hangat, dan
  **gerobak angkringan** di sampingnya (tanpa nama toko
  contoh, tanpa teks). Ditambah **becak parkir** di dekat
  gerbang, **pohon beringin** berakar gantung di sudut
  depan, **tiang bendera merah putih** di tengah plaza
  seperti alun-alun, dan sebagian pakaian NPC berwarna
  batik/bumi. **Papan nama khas KotaKU**: siluet atap joglo
  bertingkat, bingkai emas ganda, ornamen kawung di kedua
  ujung, huruf serif emas — sama di semua gedung dan
  gapura, tetap terbaca dari kamera awal. Papan iklan
  berisi ornamen kawung emas. Teks halaman dirapikan:
  emoji di judul/tombol klaim/lencana pemilik dihapus,
  layar pembuka dan placeholder tidak lagi terasa
  template. Tetap gaya elegan v9 (putih/abu/hitam/kayu
  gelap/emas, bendera merah putih sebagai satu-satunya
  aksen warna), hiasan tidak bisa diketuk, tidak menutupi
  badan/papan nama gedung awal, tidak di slot gedung masa
  depan, tidak di rute NPC. Tata letak U, kontrol, edit
  pemilik, tambah gedung, dan link tidak berubah.
- **Lahan kosong diisi (v10, 16 Des 2026):** Martin menilai
  kota terlalu polos dan menyetujui pengisi lahan yang
  disesuaikan. Lahan depan dekat gerbang kini berisi dua
  kolam cermin berlis emas dengan pancuran kecil, dua kios
  kecil putih berkanopi hitam (lambang emas, tanpa nama toko
  contoh), empat mobil dan dua motor parkir di petak parkir
  pinggir jalan samping, plaza lingkaran batu di depan
  gerbang dengan dua tugu hitam berbola emas, dan dua papan
  iklan hitam berbingkai emas berisi lingkaran/garis abstrak
  (tanpa teks). Celah antar gedung belakang, sudut kota, dan
  jalan keluar gerbang (avenue batu bergaris emas) ditambah
  pohon rindang, lampu jalan tinggi hitam berujung emas,
  bangku menghadap kolam/kios, semak pot, dan lampu bollard.
  Semua hiasan geometri sederhana gaya v9 (putih/abu/hitam/
  kayu gelap/emas), ringan di HP, **tidak bisa diketuk**
  sehingga klik gedung/tanah tidak terhalang, tidak menutupi
  badan/papan nama gedung awal, tidak di slot gedung masa
  depan, dan tidak di rute NPC. Tata letak U, kontrol, edit
  pemilik, tambah gedung, dan link tidak berubah.
- **Tiga gedung terhubung**, berpenanda emas melayang:
  KANTOR → Virtual Office (https://t.me/virtual_office_id_bot),
  **Afafa Video** → YouTube
  (https://www.youtube.com/@afafaaivideo), dimasukkan atas
  permintaan Martin 16 Des 2026 di gedung kosong pertama
  (dulu Toko A), dan **Etalase TikTok** → etalase TikTok
  Martin (https://vt.tokopedia.com/t/ZS9aMU9Rp4EL9-eudv2/),
  dimasukkan atas permintaan Martin 16 Des 2026 di gedung
  kosong berikutnya (dulu Gedung B). Data tersimpan lama yang
  gedung-gedung itu masih bawaan (nama Toko A/Gedung B, link
  kosong) otomatis diperbarui jadi Afafa Video/Etalase TikTok;
  nama/link hasil editan pemilik tidak ditimpa.
- **Tampilan modern minimalis (v9, 16 Des 2026):** Martin
  memilih contoh 2 dari tiga gambar konsep — putih abu kaca
  hitam. Gedung dinding putih/abu terang dengan etalase kaca
  besar berbingkai hitam dua lantai (kilau pantulan, jeruji,
  ambang), atap datar berparapet dengan garis emas tipis,
  pintu kayu gelap daun ganda bergagang emas, kanopi tipis,
  pilaster sudut, lampu dinding, semak pot, jendela samping
  dan lantai atas berbingkai hitam, papan nama hitam huruf
  emas. Ukuran gedung bervariasi sedikit per slot supaya
  tidak seragam kotak. Taman rapi: pelataran batu terang,
  jalan setapak batu bergaris emas, pagar tanaman, petak
  bunga putih, air mancur batu terang berlis emas, lampu
  bollard hitam, bangku palang kayu gelap, siluet kota jauh
  berkabut, cahaya pagi cerah, kamera awal lebih dekat.
  Mengganti tampilan v8 yang dinilai Martin kurang mewah
  seperti AI slop — bentuknya yang diubah, bukan hanya warna.
  Hasil asli di HP lebih sederhana dari gambar konsep.
  Tata letak, kontrol, edit, dan link tidak berubah; data
  tersimpan lama mengikuti tampilan baru (nama/link dan
  kepemilikan tidak disentuh).
- **NPC berjalan-jalan (v7, 16 Des 2026):** 8 warga kota
  sederhana berjalan menyusuri jalan setapak taman dan depan
  gedung, bolak-balik/memutar dengan ayunan kaki/tangan,
  pakaian netral modern (putih, abu, hitam, cokelat), supaya kota
  kelihatan hidup. NPC hanya hiasan: tidak menghalangi klik
  gedung, tidak menembus gedung/air mancur, geometri balok
  ringan di HP.
- Sisanya **gedung kosong siap edit**: Toko C, Gedung D, dst.
  Tanpa nama aplikasi siapa pun, kecuali Afafa Video dan
  Etalase TikTok di atas atas permintaan Martin sendiri.
  Papan nama menampilkan nama gedung saat ini.
- Total 12 slot gedung mengelilingi U; **6 terisi di awal**
  (Afafa Video, KANTOR, Etalase TikTok, Toko C, Gedung D, Toko E), 6 slot kosong
  menunggu fitur **Tambah Gedung**. Bila slot habis, kota dinyatakan penuh.
  Data lama yang belum pernah diedit pemilik otomatis diganti tata
  letak awal terbaru (kepemilikan dipertahankan); data yang sudah
  diedit tidak disentuh.

## Pemilik dan pengunjung

- **Hanya pemilik yang bisa mengedit.** Di Telegram, pemilik dikenali
  dari id akun Telegram yang membuka Mini App. Kota yang belum ada
  pemiliknya menampilkan tombol **Klaim sebagai Pemilik**; pengunjung
  pertama yang mengklaim menjadi pemilik (tersimpan). Sebelum klaim,
  mengetuk gedung memunculkan arahan klaim dan banner klaim berdenyut,
  bukan diam saja.
- Pemilik klik gedung → **menu edit langsung muncul**: ubah nama
  gedung, isi/ubah link yang terhubung, **Simpan**. Tombol **Buka Link**
  untuk menguji link dari menu edit. Papan nama dan penanda emas
  langsung berubah mengikuti editan.
- Pemilik juga punya tombol **＋ Tambah Gedung**: gedung kosong baru
  muncul di slot kosong berikutnya (nama otomatis Toko/Gedung + huruf
  berikutnya) dan menu editnya langsung terbuka.
- **Pengunjung** klik gedung yang sudah berlink → linknya **langsung
  terbuka**, tanpa kartu perantara. Klik gedung kosong → keterangan
  singkat bahwa gedung masih kosong/belum terhubung. Pengunjung tidak
  melihat menu edit dan tombol tambah gedung.
- Penanda emas melayang hanya ada di gedung yang sudah berlink.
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

- Ketuk tanah/taman: avatar berjalan ke titik itu (cincin emas penanda).
- Ketuk gedung: pemilik membuka menu edit; pengunjung membuka link.
  Gedung yang diketuk **berdenyut** dan toast menyebut namanya,
  supaya jelas ketukan diterima. Perbaikan laporan Martin
  15 Des 2026 malam ("gedung ga bisa di klik", dua kali):
  - **Batas durasi ketuk dihapus.** Di HP yang render-nya berat,
    selisih waktu jari turun–lepas bisa melewati batas lama
    (1,5 detik) walau ketukan terasa singkat, sehingga ketukan
    gugur diam-diam. Ketuk sekarang = tekan + lepas tanpa geser,
    berapa pun lamanya.
  - **Klik sintetis sesudah ketukan tidak lagi menutup menu edit**
    yang baru dibuka ketukan itu sendiri.
  - Handler gestur dipasang di **window** (bukan hanya canvas)
    dengan cadangan `touchstart/touchend`, raycast dari posisi
    jari mendarat **dan** lepas, kotak sentuh gedung diperbesar,
    dan `disableVerticalSwipes` Telegram diaktifkan supaya gestur
    tidak dianggap geser-tutup Mini App.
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
