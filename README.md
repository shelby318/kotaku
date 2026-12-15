# KotaKU

Kota kecil 3D yang bisa dijelajahi avatar, dibuka lewat bot Telegram (Mini App).
Bangunan yang sudah terhubung membuka link aplikasi lain saat diketuk.
Tahap pertama, 15 Des 2026. Keputusan Martin malam 15 Des 2026: sementara
**hanya KANTOR yang terhubung** (Virtual Office); bangunan lain tetap ada
di kota dengan papan namanya, tapi belum membuka aplikasi apa pun —
kartunya bertuliskan "Segera hadir", tanpa penanda biru dan tanpa tombol Masuk.

Satu file mandiri: `index.html` (Three.js dari CDN, ringan di HP Android).
Kontrol: ketuk tanah/jalan untuk berjalan ke titik itu, geser satu jari untuk memutar kamera mengelilingi avatar (ala Virtual Office), cubit dua jari atau roda mouse untuk zoom in/out. Di keyboard WASD/panah tetap bisa, relatif arah kamera.
Ketuk bangunan, atau dekati pintunya. Bangunan berpenanda biru bisa dimasuki:
tekan **Masuk** untuk membuka link-nya. Bangunan tanpa penanda belum terhubung.

## Bangunan tahap pertama

| Bangunan | Status |
|---|---|
| KANTOR | Terhubung — Virtual Office Shelby Group, https://t.me/virtual_office_id_bot |
| PERPUSTAKAAN | Segera hadir (belum terhubung) |
| LAMARKU | Segera hadir (belum terhubung) |
| EDITOR KLIP | Segera hadir (belum terhubung) |
| WARUNG | Segera hadir (belum terhubung) |
| TOKO | Segera hadir (belum terhubung) |
| MASJID | Segera hadir (belum terhubung) |
| KEUANGAN | Segera hadir (belum terhubung) |

## Menambah bangunan baru

Semua bangunan diatur dari satu daftar data `BANGUNAN` di bagian atas
`<script>` dalam `index.html`. Tambahkan satu baris:

```js
{ nama:'SEKOLAH', ket:'Keterangan singkat', warna:0xef4444, atap:0x991b1b,
  x:-27, z:-24, lebar:11, tinggi:7, link:'https://t.me/nama_bot' },
```

- `nama` — tulisan di papan nama (huruf besar terbaca paling jelas)
- `warna` / `atap` — warna dinding dan atap (format heksadesimal `0xRRGGBB`)
- `x, z` — posisi. Jalan utama membentang kiri–kanan di `z=0`, jalan tegak di
  `x=0`. Baris bangunan sekarang: atas `z=-13`, bawah `z=13`, di
  `x = -27, -11, 11, 27`. Baris berikutnya bisa di `z=-24` / `z=24`
  (pintu otomatis menghadap jalan utama selama `z` negatif/positif).
  Jaga jarak antar bangunan minimal lebar bangunan + 4 supaya avatar bisa lewat.
- `lebar`, `tinggi` — ukuran bangunan. Kedalaman semua bangunan 9.
- `link` — alamat yang dibuka. Link `t.me/...` dibuka lewat
  `Telegram.WebApp.openTelegramLink` bila di dalam Telegram, selain itu tab baru.
  **Link kosong `link:''` = bangunan belum terhubung**: tidak ada penanda biru,
  kartu bertuliskan "Segera hadir", tanpa tombol Masuk. Untuk mengaktifkan
  bangunan yang sudah ada, cukup isi `link`-nya di daftar `BANGUNAN`.
- `kubah:true` (opsional) — menambah kubah dan menara seperti MASJID.

Pohon, lampu jalan, papan nama, penanda biru (hanya bangunan berlink), dan tabrakan avatar dibuat
otomatis mengikuti daftar ini. Tidak ada data pribadi di aplikasi ini.

## Memasang ke bot Telegram nanti

1. Buat bot baru lewat **@BotFather** (`/newbot`), simpan tokennya dengan aman
   (jangan kirim token di chat biasa).
2. Terbitkan `index.html` ini ke hosting HTTPS (mis. GitHub Pages seperti
   aplikasi lain), dapatkan URL-nya.
3. Di BotFather: `/mybots` → pilih bot → **Bot Settings** → **Menu Button** →
   isi URL KotaKU dan teks tombol, mis. `🏙️ KotaKU`.
4. Buka bot, tekan tombol menu — kota terbuka sebagai Mini App.
   Aplikasi sudah memanggil `Telegram.WebApp.ready()` dan `expand()` sendiri.

Belum diterbitkan ke mana pun; tahap pertama untuk ditunjukkan dulu.
