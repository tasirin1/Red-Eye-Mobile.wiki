# Fitur Cerdas

## 👁️ Watch kata — `/watch kata1,kata2|status|off`

Awasi kata berbahaya (`judi,pinjol,bully,...`, maks 10 kata, min 3 huruf). Tiap SMS/notifikasi mengandung kata itu:

- dilabeli `⚠️ Watch: <kata>`,
- notifikasi prioritas langsung terkirim (lewati batch).

## 📵 Watch nomor — `/watchnomor 0812,...|status|off`

Awasi nomor tertentu (maks 10, min 7 digit, cocok lintas format `08...`/`628...`). SMS/panggilan dari nomor itu dilabeli `🚨 Nomor diawasi` dan dihitung di digest.

## 📍 Geofence rumah & sekolah

- `/home lat,lon,radius|status|off` dan `/school ...` (radius 50–5000 m, default 200).
- Alert sekali tiap **masuk/keluar** area. Contoh: `/home -6.2,106.8,200`.

## 🌙 Jam malam & jam sekolah — `/jampulang HH:MM|off`

- Alert 1x/hari bila lewat jam malam masih di luar rumah. Contoh: `/jampulang 21:30`.
- Otomatis juga cek jam sekolah (Senin–Jumat 08:00–16:00 di luar area sekolah).
- Bila posisi basi, dicek ulang via GPS (maks tiap 30 menit, hanya di jam jaga).

## 📰 Digest & laporan

- Otomatis: ringkasan 6 jam + ringkasan harian tiap jam 21:00+.
- `/digest` — 24 jam terakhir: SMS/panggilan, kontak teratas, watch hit, antrean, baterai.
- `/minggu` — 7 hari: top kontak, jam tersibuk, begadang (23–05), watch hit.

## 🆕 Nomor baru & frekuensi

SMS/panggilan dari nomor tak ada di kontak dilabeli `🆕 Nomor baru`; nomor yang muncul ≥3x sehari dilabeli `🔁 Nx hari ini`. SMS juga dilabeli `🔑 Kemungkinan OTP` / `📢 Kemungkinan promo`.

## 👣 Jejak & jemput

`/jejak` tampilkan 24 titik terakhir + tautan rute. `/jemput 500` (butuh `/home`) kabari sekali saat anak dalam radius, lalu mati sendiri.

## 🛡️ Skor waspada & begadang

`/waspada` nilai 0–100 dari watch hit, nomor baru, begadang, dan posisi luar rumah. Tiap pagi otomatis alert bila aktivitas 23–05 >10.

## 🩺 Sentinel kesehatan

Otomatis kabari owner bila: data sepi >48 jam, lokasi gagal 5x beruntun, antrean ≥50, izin dicabut, baterai <15%. Throttle 12–24 jam biar tak spam.

## 🔋 Hemat baterai

- Sync merenggang otomatis saat sepi (sampai 4x interval / 30 mnt), rapat lagi saat ada data baru.
- Lokasi tak dikirim ulang bila <100 m dari terakhir. Foto gelap/duplikat dilewati.
- Tugas kirim dibatasi (maks 3 antre + 1 jalan): offline lama tak numpuk puluhan jadwal.
