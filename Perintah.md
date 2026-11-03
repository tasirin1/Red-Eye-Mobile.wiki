# Perintah Telegram

Semua perintah owner — kirim dari akun yang sudah pairing (lihat [[Instalasi]]). Bila owner belum tertaut dan **PIN akses bot** diisi di Setup, login dulu dengan `/login <PIN>` dari private chat. Rincian sensitif (`/home`, `/school`, `/curfew`, `/watch`, `/watchnumber` status) hanya dijawab via **private chat**.

## Menu tombol (disarankan)

Kirim `/help` untuk membuka menu interaktif. Menu utama berisi tombol cepat (Foto, Tangkap layar, Lokasi, Status, Baterai, Darurat) dan pintu kategori:

| Kategori | Isi |
|----------|-----|
| **📷 Media** | Foto, tangkap layar, pilih kamera depan/belakang, rekam audio/video |
| **📱 Komunikasi** | Panggilan, SMS terakhir, kirim SMS, SMS tertunda, saklar notifikasi & masking OTP, notifikasi terakhir, cari kontak, riwayat nomor |
| **🗺️ Lokasi & jejak** | Lokasi, jejak 24 jam, jemput, kendara, geofence rumah/sekolah |
| **ℹ️ Info & data** | Status, ringkas, baterai, uptime, versi, izin, penyimpanan, aplikasi, pemakaian layar, sinyal hidup, uji anti-mati, audit |
| **🛡️ Pengawasan** | Saklar patroli, mode malam, alert app, pantau app, proteksi, hemat data; awasi kata/nomor, jam pulang, kewaspadaan, HP hilang, pemulihan |
| **⚙️ Alat & kontrol** | Jeda/lanjut, kunci, bunyi, kirim/buang antrean, restart, hentikan, bersihkan media, pulihkan setelan, logout owner |

Tiap kategori diakhiri tombol **🏠 Menu utama**. Perpindahan tampilan mengedit pesan menu yang sama, jadi riwayat chat tidak menumpuk. Tombol **🤳 Pakai kamera depan** / **📷 Pakai kamera belakang** hanya memilih lensa untuk foto berikutnya. Tombol yang butuh isian membalas prompt; balas nilainya, atau balas `help` (`bantuan`/`cara`/`?`) untuk keterangan tombol itu.

**Saklar on/off:** setelan biner di menu Komunikasi & Pengawasan berupa satu tombol saklar berlabel keadaan sekarang — mis. `🔔 Notifikasi: NYALA 🟢`. Ketuk sekali untuk membalik (label langsung berubah di tempat) — sama persis dengan mengetik `/notify off`, tanpa mengetik. Yang tersedia sebagai saklar: notifikasi, masking OTP, patroli, mode malam, alert app, pantau app, proteksi, hemat data.

Tombol pada pesan lama tetap berfungsi. Kalau tombol terasa "kedaluwarsa", ketuk lagi — bot mengirim menu baru.

## Tanpa slash juga bisa

Kata sehari-hari (khusus private chat owner): `dimana`, `lokasi`, `posisi` → lokasi; `foto` → foto; `ding`, `bunyi` → bunyi; `kunci` → kunci; `baterai` → baterai; `bantu`, `tolong`, `menu` → menu; `lanjut` → resume; `versi` → versi; `darurat`, `minggu`, `laporan`, `pulang` → pasangannya. Salah ketik dikoreksi otomatis ("Maksudnya /status?").

## Darurat, status & diagnostik

| Perintah | Fungsi |
|----------|--------|
| `/emergency` | Lokasi + foto + baterai + antrean sekaligus (tembus jeda) |
| `/status` | Status monitoring |
| `/brief` | Status + baterai + antrean + izin sekaligus |
| `/battery` | Level baterai |
| `/uptime` | Lama service jalan |
| `/version` | Versi app + HP |
| `/storage` | Sisa penyimpanan |
| `/perms` | Daftar izin ✅/❌ |
| `/log` | Log error terakhir |
| `/ping [camera\|location]` | Cek delay bot |
| `/alive` | Bukti service masih hidup |
| `/checkdead` | Uji pemulihan anti-mati |
| `/recover` | Pemulihan penuh sekarang |

## Foto, layar, lokasi, rekam

| Perintah | Fungsi |
|----------|--------|
| `/photo [depan\|belakang]` | Foto sekarang |
| `/camera depan\|belakang` | Ganti kamera untuk foto berikutnya |
| `/screenshot` | Screenshot layar (butuh izin di Setup) |
| `/location` | Lokasi sekarang + jarak dari laporan terakhir |
| `/record 5-600` | Rekam audio (detik) |
| `/recordvideo 5-167` | Rekam video (detik) |
| `/photointerval 0-60` | Interval foto menit (`0` = manual) |
| `/pause menit` | Jeda foto sementara (1–480) |
| `/patrol on\|off` | Patroli foto + lokasi otomatis |
| `/patrolinterval 5-180` | Interval patroli menit |
| `/night on\|off` | Sunyi 23:00–05:00 (foto+patroli berhenti; SMS/panggilan/notify tetap) |
| `/screentime [1-24]` | Pemakaian layar per aplikasi (jam, bawaan 24) |

## Riwayat & laporan

| Perintah | Fungsi |
|----------|--------|
| `/lastcalls` | 5 panggilan terakhir |
| `/lastsms` | 5 SMS terakhir |
| `/lastnotify` | Notifikasi terakhir |
| `/history nomor` | Call + SMS per nomor (min 7 digit) |
| `/contacts nama` | Cari kontak |
| `/apps [N]` | Daftar aplikasi (5–50, default 30) |
| `/digest` | Ringkasan harian sekarang |
| `/weekly` | Laporan 7 hari |
| `/track` | Jejak lokasi + rute peta |
| `/alertness` | Skor kewaspadaan 0–100 |
| `/lost` | Bunyi + lokasi + foto |

## Pengawasan & geofence

| Perintah | Fungsi |
|----------|--------|
| `/watch kata1,kata2\|status\|off` | Awasi kata di SMS/notifikasi (maks 10) |
| `/watchnumber 0812,...\|status\|off` | Awasi nomor (maks 10, lintas format) |
| `/home lat,lon,radius\|status\|off` | Geofence rumah (radius 50–5000 m) |
| `/school lat,lon,radius\|status\|off` | Geofence sekolah |
| `/curfew HH:MM\|off` | Alert lewat jam malam masih di luar rumah |
| `/pickup [50-5000\|off]` | Kabari sekali saat dekat rumah (butuh `/home`) |
| `/driving on\|off\|status` | Kabar berkendara |
| `/appalert on\|off\|status` | Alert aplikasi dibuka (termasuk tengah malam), dipasang, dihapus |
| `/appwatch on\|off\|status\|daftar\|tambah <app>\|hapus <app>` | Pantau pemakaian aplikasi tertentu |
| `/protect on\|off\|status` | Proteksi tamper: blokir perubahan setelan sensitif HP |
| `/datasaver on\|off\|status` | Tahan foto/video/rekaman sampai Wi-Fi |
| `/heartbeat 1-48\|0` | Kabar "masih hidup" tiap N jam (`0` = mati) |

## Kontrol HP & bot

| Perintah | Fungsi |
|----------|--------|
| `/sms nomor pesan` + `/smsconfirm` | Kirim SMS via HP anak (maks 500 huruf; nomor premium & darurat ditolak) |
| `/ring [5-60]` | Bunyikan HP (detik) |
| `/lock` | Kunci layar |
| `/stop` / `/resume` | Jeda / lanjut monitoring |
| `/notify on\|off\|status` | Teruskan notifikasi |
| `/notify otp on\|off\|status` | Masking angka OTP/bank (default nyala) |
| `/syncinterval 1-1440` | Interval sync menit |
| `/restart` | Restart loop monitoring |
| `/flush` | Kirim antrean sekarang |
| `/clearqueue` | Buang antrean |
| `/help` | Menu tombol interaktif |
| `/login <PIN>` | Login saat owner belum tertaut; PIN dari Setup, lalu chat pengirim menjadi owner + tujuan pemantauan |
| `/logout` | Cabut sesi owner (private chat owner + PIN aktif); perintah owner terkunci sampai `/login <PIN>` lagi |
| `/restore` | Pulihkan token bot, Chat ID, owner, dan interval dari file `.redeyebak` (private chat owner) |
| `/audit` | Catatan audit perintah sensitif terakhir, maks 50 entri (private chat owner) |
| `/cleanup media 30` | Hapus cache foto/video/rekaman lokal lebih lama dari 30 hari |
| `/start <chat ID> <kode>` | Pairing owner (private chat) saat PIN akses kosong; atau buka link pairing dari Setup |

## Pulihkan setelan lewat bot

`/restore` hanya bisa dipakai dari **private chat owner**. Bot memberi alarm saat sesi dimulai, meminta file backup `.redeyebak` (kirim sebagai dokumen, bukan foto/teks), lalu PIN backup. Setelan baru **tidak langsung** dipakai: bot mengecek token baru (`getMe`), Chat ID baru (`getChat`), dan mengirim tes pesan ke chat baru. Kalau lolos, bot memberi **jeda batal 60 detik**; kirim `/restore batal` selama jeda. Saat jatuh tempo token/chat dicek ulang, lalu token, Chat ID, owner ID, interval sync, dan interval foto diganti. Kalau gagal, setelan lama tetap dipakai.

- Buka bot baru dan kirim `/start` sekali dari chat tujuan sebelum restore, supaya bot baru boleh mengirim ke sana.
- Sesi restore berlaku 10 menit; PIN salah maksimal 3 kali.
- Pesan file dan PIN dihapus setelah diproses. File backup berisi token terenkripsi PIN — pakai PIN minimal 8 digit dan jangan disebarkan.
- Setelah berhasil, bot lama mengirim pemberitahuan terakhir ke chat lama (kalau masih bisa), lalu tidak dipakai lagi.
- **Mode ketat (opsional):** nyalakan Setup → **Kode restore ketat**, lalu kirim `/restore <kode 6 digit>`. Kode berputar tiap 10 menit, hanya tampil di Setup, dan kode satu jendela sebelumnya masih diterima. Default mati.
- `/audit` mencatat perintah sensitif dan percobaan yang ditolak; log disimpan maksimal 50 entri.

Perintah bernilai angka (`/photointerval`, `/patrolinterval`, `/pause`, `/syncinterval`, `/record`, `/recordvideo`, `/ring`, `/heartbeat`, `/pickup`) bisa diketik lengkap dengan nilainya, atau ketik perintahnya saja — bot akan meminta nilainya; balas angka dalam 5 menit. Sebagian juga punya tombol prompt di kategori: rekam audio/video di **📷 Media**, jemput di **🗺️ Lokasi & jejak**, bunyi HP di **⚙️ Alat & kontrol**.
