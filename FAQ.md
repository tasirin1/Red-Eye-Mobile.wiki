# FAQ

| Gejala | Obatnya |
|--------|---------|
| Play Protect blokir | Install anyway (Details) |
| App not installed | Backup setelan, uninstall versi lama (beda signature), install baru, restore |
| Sepi, nggak ada pesan | Test Connection ulang, cek token/Chat ID, lalu Send Status Now |
| Monitoring mati | Cek izin + matikan optimasi baterai + pakai tombol **Anti-kill & Autostart** |
| Lokasi gagal | Nyalakan Precise location + GPS + background location |
| `/screenshot` selalu gagal | Nyalakan **Aktifkan Aksesibilitas** di Setup (tahan reboot); Capture Screen biasa hangus tiap reboot |
| Android 13+ blokir Aksesibilitas/notifikasi | Info aplikasi → menu tiga titik → **Izinkan setelan terbatas** |
| Masih diblokir di ColorOS/Xiaomi | Opsi pengembang → **Nonaktifkan pemantauan izin** |
| Tombol menu basi | Ketuk lagi, bot kirim menu baru |
| Perintah ditolak "kedaluwarsa" | Kirim ulang (batas 5 menit untuk perintah sensitif) |
| Balasan angka tombol tidak diterima | Balas dalam 5 menit sejak tombol ditekan; kirim ulang tombolnya |
| Nggak bisa uninstall | Matikan Device Admin dulu di Settings HP |
| Interval tak bisa disimpan offline | Wajar bila token/chat ikut diubah; interval saja bisa disimpan offline bila kredensial sama |
| Ganti bot baru | Aturan lama (watch, geofence, curfew) ikut ter-reset otomatis |
| Mau ganti token/Chat ID/owner dari jauh | Kirim `/restore` dari private chat owner, lalu file `.redeyebak` + PIN. Bot validasi token/chat + tes kirim, beri jeda batal 60 detik, lalu validasi ulang; kalau gagal, setelan lama tetap. Buka bot baru dan `/start` sekali dari chat tujuan dulu |
| `/restore` minta kode 6 digit | Mode ketat sedang nyala. Buka Setup → **Kode restore ketat**, salin kode, lalu kirim `/restore <kode>`. Kode berputar tiap 10 menit |
| Notif OTP jadi bintang | Masking OTP/bank nyala (default). Matikan lewat saklar **Masking OTP** di menu **📱 Komunikasi**, atau `/notify otp off`, kalau perlu angka asli |
| Restore via bot gagal / bot lama mati | Cek kode error yang dibalas bot (token/chat/tes kirim). Setelan lama tidak diubah kalau validasi gagal. Kalau sudah terlanjur ganti dan bot baru tidak merespons, buka Setup di HP dan restore manual |
| Antrean menumpuk | `/flush` untuk kirim sekarang, `/clearqueue` untuk buang |
| Notifikasi penting tenggelam | Notif OTP/bank/missed-call selalu prioritas; riwayat tampilkan 20 terakhir |
| Test Connection sukses tapi tak ada pesan | Memang begitu — tombol itu tidak mengirim pesan. Pakai Send Status Now |
| HP restart, service tidak jalan | Cek autostart/baterai, lalu `/alive`, `/checkdead`, atau `/recover` |
| Media tidak terkirim saat kuota | Matikan `/datasaver` atau sambungkan Wi-Fi |

Masih buntu? Buka **Issues** di repo dengan info: versi APK (`/version`), gejala, dan langkah yang sudah dicoba. Jangan pernah tempel token bot di issue.
