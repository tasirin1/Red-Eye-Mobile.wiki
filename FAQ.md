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
| Antrean menumpuk | `/flush` untuk kirim sekarang, `/clearqueue` untuk buang |
| Notifikasi penting tenggelam | Notif OTP/bank/missed-call selalu prioritas; riwayat tampilkan 20 terakhir |
| Test Connection sukses tapi tak ada pesan | Memang begitu — tombol itu tidak mengirim pesan. Pakai Send Status Now |
| HP restart, service tidak jalan | Cek autostart/baterai, lalu `/alive`, `/cekmati`, atau `/sembuh` |
| Media tidak terkirim saat kuota | Matikan `/hematdata` atau sambungkan Wi-Fi |

Masih buntu? Buka **Issues** di repo dengan info: versi APK (`/version`), gejala, dan langkah yang sudah dicoba. Jangan pernah tempel token bot di issue.
