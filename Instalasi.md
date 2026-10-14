# Instalasi

## 1. Bikin bot Telegram

1. Chat ke `@BotFather`, kirim `/newbot`, ikuti langkahnya, simpan tokennya.
2. Chat ke `@userinfobot` buat ambil ID Telegram kamu — itu Chat ID owner.

## 2. Ambil APK

- Buka halaman **Releases** repo, unduh `redeye-vX.Y.Z-release.apk` terbaru (atau `*-debug.apk` buat coba-coba).
- Alternatif: tab **Actions > Build APK > Run workflow**, ambil dari artifacts `apks`.

## 3. Pasang di HP anak

1. Copy APK ke HP anak, buka dari file manager.
2. Izinkan install dari sumber tak dikenal.
3. Kalau Play Protect protes: Details > Install anyway.
4. Buka aplikasinya (tampilannya kalkulator biasa — memang begitu).

## 4. Setup (sekali saja)

1. Di kalkulator ketik `1234` lalu tekan `=` — halaman Setup kebuka.
2. Isi token bot + Chat ID + interval, tap **Save**.
3. Tap **Test Connection**, pastikan pesan masuk ke Telegram.
4. Tap **Grant permissions** sampai semua hijau, lalu berikan background location (Allow all the time).
5. Nyalakan akses notifikasi kalau mau forward notifikasi.
6. Tap **Capture Screen** + izinkan sekali kalau mau pakai `/screenshot`.
7. Matikan batasan baterai (unrestricted) biar tak dimatikan Doze.
8. Nyalakan Device Admin kalau perlu proteksi uninstall.
9. Tap **Enable monitoring**, selesai. Cek via **Send Status**.

## 5. Pairing owner (wajib untuk perintah)

1. Di status Setup ada kode pairing 6 digit + Chat ID.
2. Dari Telegram kamu (private chat dengan bot), kirim `/start <chat ID> <kode>`.
3. Bot balas owner tertaut. Mulai sekarang perintah owner hanya jalan dari kamu.

Catatan: kalkulatornya beneran bisa dipakai. Ketik angka setelah `=` mulai hitungan baru, maksimal 12 digit.
