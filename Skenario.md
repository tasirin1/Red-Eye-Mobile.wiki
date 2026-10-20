# Skenario Harian

Contoh pakai nyata, tinggal tiru.

## Anak berangkat sekolah

1. Sekali saja: `/school <lat,lon,300>` + `/home <lat,lon,200>`.
2. Sekali saja: `/jampulang 21:30`.
3. Tiap pagi: cek otomatis — alert masuk bila keluar area sekolah jam 08:00–16:00.
4. Sore: `/digest` buat ringkasan hari itu.

## Curiga pergaulan / penipuan

1. `/watch judol,pinjol,giveaway,transfer` — tiap SMS/notif mengandung kata itu prioritas + label.
2. `/watchnomor 0812...` — awasi nomor mencurigakan, cocok lintas format.
3. `/history <nomor>` — gabungan call + SMS nomor itu.
4. `/minggu` tiap akhir pekan — top kontak + jam begadang.

## Keadaan darurat

- `/darurat` — lokasi + foto + baterai sekaligus, tembus jeda monitoring.
- Baterai HP anak sekarat? `/battery` dulu; bila <15% owner otomatis dikabari.
- HP hilang? `/hilang` — bunyi + lokasi + foto sekaligus.

## Malam hari

- `/night on` (atau biarkan default) — 23:00–05:00 foto + patroli berhenti sendiri, SMS/panggilan/notif tetap jalan.
- Pagi: `/lastnotif` + `/lastsms` buat kilas balik semalam.

## HP anak hilang di rumah

- `/ring 30` — bunyi 30 detik walau mode senyap (volume dikembalikan otomatis).
- Kalau perlu lihat sekitar: `/photo` atau `/screenshot`.
- `/hilang` menggabungkan bunyi + lokasi + foto.

## Kuota menipis

- `/hematdata on` — foto/video/rekaman ditahan sampai ada Wi-Fi; SMS, lokasi, dan notifikasi tetap jalan.
- Cek sisa kuota? Fitur ini tidak membaca paket data; yang ditahan hanya media.

## Anak pasang/hapus aplikasi

- Tidak perlu perintah: bot otomatis mengabari nama aplikasi + nama paket saat ada pemasangan/penghapusan.
- Daftar aplikasi terpasang: `/apps` (atau `/apps 50`).

## HP restart / service mati

- Biasanya service hidup sendiri; owner dapat kabar berisi perkiraan jam berhentinya.
- Cek dengan `/alive`; kalau perlu paksa pulih, kirim `/sembuh`.
- Di Setup, tombol **Anti-kill & Autostart** + **Tes anti-mati** membantu memastikan pemulihan benar-benar jalan.
