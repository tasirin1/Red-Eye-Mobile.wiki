# Privasi & Batasan

## Data milik siapa

- Data (SMS, panggilan, foto, lokasi) mengalir **HP anak → bot Telegram milikmu**. Tak ada server pihak ketiga milik pengembang.
- Token bot hanya tersimpan terenkripsi di HP anak (`EncryptedSharedPreferences`), diisi manual via Setup. Tak pernah dibake ke APK.
- Backup setelan (`.redeyebak`) juga terenkripsi PIN dan hanya kamu yang menyimpannya. Kalau file dikirim ke bot lewat `/restore`, file itu sempat tersimpan di Telegram; bot menghapus pesan file dan PIN setelah diproses, tapi tetap pakai PIN minimal 8 digit dan hapus juga dari sisi Telegram kalau perlu.

## Yang TIDAK dilakukan app ini

- Tak ada akses jarak jauh selain perintah Telegram yang kamu kirim sendiri.
- Tak membaca isi aplikasi lain selain notifikasi yang diteruskan (bisa dimatikan via `/notify off`). Angka OTP/bank 4–8 digit disamarkan secara default saat notifikasi mengandung kata OTP/kode/verifikasi; ubah lewat `/notify otp on|off|status`.
- Audit perintah sensitif disimpan lokal maksimal 50 entri dan hanya bisa dibaca owner lewat `/audit`.
- PIN akses bot disimpan di penyimpanan terenkripsi, tidak ikut file backup, dan dihapus saat token bot diganti atau kredensial dibersihkan. Pesan `/login` dihapus dari chat setelah diproses.
- Tak ada iklan, analitik, atau pelacakan pengembang.

## Batasan wajar

- Lokasi butuh GPS + izin latar; dalam gedung akurasinya turun.
- Foto butuh izin kamera. Screenshot lewat **Capture Screen** biasanya minta izin ulang tiap reboot; jalur **Aksesibilitas** (disarankan) tetap jalan setelah restart. Di Android 13+ sideload perlu **Izinkan setelan terbatas**, dan sebagian merek punya pemblokir tambahan.
- Doze / mode hemat ekstrem bisa menunda kirim — matikan optimasi baterai untuk app ini.
- Riwayat `/history` mencakup ±12 bulan terakhir; antrean offline kedaluwarsa 7 hari.
- Notifikasi yang diteruskan bergantung pada izin Notification access dan bisa dimatikan sistem kapan saja.
- Telegram membatasi ukuran/bentuk media; video panjang atau file besar bisa gagal terkirim.

## Aturan pakai

Hanya untuk monitoring legal orang tua ke HP anak sendiri. Jangan mata-matai orang lain. Patuhi hukum setempat.
