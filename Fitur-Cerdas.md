# Fitur Cerdas

## 👁️ Watch kata — `/watch kata1,kata2|status|off`

Awasi kata berbahaya (`judi,pinjol,bully,...`, maks 10 kata, min 3 huruf). Tiap SMS/notifikasi mengandung kata itu:

- dilabeli `⚠️ Watch: <kata>`,
- notifikasi prioritas langsung terkirim (lewati batch).

## 📵 Watch nomor — `/watchnumber 0812,...|status|off`

Awasi nomor tertentu (maks 10, min 7 digit, cocok lintas format `08...`/`628...`). SMS/panggilan dari nomor itu dilabeli `🚨 Nomor diawasi` dan dihitung di digest.

## 📍 Geofence rumah & sekolah

- `/home lat,lon,radius|status|off` dan `/school ...` (radius 50–5000 m, default 200).
- Alert sekali tiap **masuk/keluar** area. Contoh: `/home -6.2,106.8,200`.
- Pengecekan tetap jalan walau patroli sedang mati.

## 🌙 Jam malam & jam sekolah — `/curfew HH:MM|off`

- Alert 1x/hari bila lewat jam malam masih di luar rumah. Contoh: `/curfew 21:30`.
- Mode malam (`/night`, default nyala) menyunyikan foto + patroli 23:00–05:00; SMS/panggilan/notifikasi tetap masuk.
- Otomatis juga cek jam sekolah (Senin–Jumat 08:00–16:00 di luar area sekolah).
- Bila posisi basi, dicek ulang via GPS (maks tiap 30 menit, hanya di jam jaga).

## 📰 Digest & laporan

- Otomatis: ringkasan tiap 6 jam + ringkasan harian tiap jam 21:00+.
- `/digest` — 24 jam terakhir: SMS/panggilan, kontak teratas, watch hit, antrean, baterai.
- `/weekly` — 7 hari: top kontak, jam tersibuk, begadang (23–05), watch hit.
- `/screentime [1-24]` — aplikasi paling banyak memakai layar (butuh Screen time access).

## 🆕 Nomor baru & frekuensi

SMS/panggilan dari nomor tak ada di kontak dilabeli `🆕 Nomor baru`; nomor yang muncul ≥3x sehari dilabeli `🔁 Nx hari ini`. SMS juga dilabeli `🔑 Kemungkinan OTP` / `📢 Kemungkinan promo`.

## 👣 Jejak & jemput

`/track` tampilkan 24 titik terakhir + tautan rute. `/pickup 500` (butuh `/home`) kabari sekali saat anak dalam radius, lalu mati sendiri.

## 🛡️ Skor waspada & begadang

`/alertness` nilai 0–100 dari watch hit, nomor baru, begadang, dan posisi luar rumah. Tiap pagi otomatis alert bila aktivitas 23–05 >10.

## 🔐 Login PIN saat owner kosong

Isi **PIN akses bot** (6-12 digit) di Setup. Selama owner belum tertaut, user lain bisa mengirim `/login <PIN>` dari private chat; PIN benar menjadikan akun itu owner dan mengganti Chat ID tujuan ke chat tersebut. PIN salah dibatasi 5 kali per akun dan 20 kali total. PIN tidak ikut backup, dan link pairing otomatis nonaktif selama PIN dipakai.

Saat sudah login, `/logout` dari private chat owner (atau tombol **🚪 Logout owner** di **⚙️ Alat & kontrol**) menghapus owner ID dan mengunci perintah owner sampai `/login <PIN>` lagi. Logout hanya mencabut akses perintah; Chat ID dan pengiriman monitoring tetap sampai owner baru login.

## 🩺 Sentinel & pemulihan otomatis

- Otomatis kabari owner bila: data sepi >48 jam, lokasi gagal 5x beruntun, antrean ≥50, izin dicabut, baterai <15%. Throttle 12–24 jam biar tak spam.
- Deteksi "hidup tapi bisu": kalau >90 menit tak ada kiriman padahal antrean ada dan jaringan normal, service memulihkan sendiri bertahap tiap 45 menit (putar antrean → bersihkan webhook + daftar menu → hidupkan ulang loop) lalu mengabari hasilnya.
- `/recover` menjalankan pemulihan penuh kapan pun. `/alive` dan `/checkdead` untuk memastikan service serta anti-mati bekerja.

## 📦 Kabar aplikasi

Begitu ada aplikasi dipasang (bukan bawaan sistem) atau dihapus di HP anak, owner langsung dapat nama aplikasi + nama paketnya. Berguna untuk melihat anak pasang/hapus aplikasi.

## 🔋 Hemat baterai & kuota

- Sync merenggang otomatis saat sepi (sampai 4x interval / 30 mnt), rapat lagi saat ada data baru.
- Lokasi tak dikirim ulang bila <100 m dari terakhir. Foto gelap/duplikat dilewati.
- Baterai ≤15% dan tidak di-charge: interval foto dilipatgandakan dan patroli diliburkan sementara, dengan kabar saat mulai dan normal.
- Tugas kirim dibatasi (maks 3 antre + 1 jalan): offline lama tak numpuk puluhan jadwal.
- `/datasaver on`: foto/video/rekaman hanya dikirim saat tidak memakai kuota (Wi-Fi); SMS/lokasi/notifikasi tetap jalan.
