# Perintah Telegram

Semua perintah owner — kirim dari akun yang sudah pairing (lihat [[Instalasi]]). Rincian sensitif (`/home`, `/school`, `/jampulang`, `/watch`, `/watchnomor` status) hanya dijawab via **private chat**.

## Tanpa slash juga bisa

Kata sehari-hari (khusus private chat owner): `dimana`, `lokasi`, `posisi` → lokasi; `foto` → foto; `ding`, `bunyi` → bunyi; `kunci` → kunci; `baterai` → baterai; `bantu`, `tolong`, `menu` → bantuan; `lanjut` → resume; `versi` → versi; `darurat`, `minggu`, `laporan`, `pulang` → pasangannya. Salah ketik dikoreksi otomatis ("Maksudnya /status?").

## Darurat & status

| Perintah | Fungsi |
|----------|--------|
| `/darurat` | Lokasi + foto + baterai + antrean sekaligus (tembus jeda) |
| `/status` | Status monitoring |
| `/ringkas` | Status + baterai + antrean + izin sekaligus |
| `/battery` | Level baterai |
| `/uptime` | Lama service jalan |
| `/version` | Versi app + HP |
| `/storage` | Sisa penyimpanan |
| `/perms` | Daftar izin ✅/❌ |
| `/log` | Log error terakhir |
| `/ping [camera\|location]` | Cek delay bot |

## Foto, lokasi, rekam

| Perintah | Fungsi |
|----------|--------|
| `/photo [depan\|belakang]` | Foto sekarang |
| `/camera depan\|belakang` | Ganti kamera |
| `/screenshot` | Screenshot layar (butuh izin sekali di Setup) |
| `/location` | Lokasi sekarang + jarak dari laporan terakhir |
| `/record 5-600` | Rekam audio (detik) |
| `/recordvideo 5-180` | Rekam video (detik) |
| `/photointerval 0-60` | Interval foto menit (`0` = manual) |
| `/pause menit` | Jeda foto sementara (1–480) |
| `/patrol on\|off` | Patroli foto + lokasi otomatis |
| `/patrolinterval 5-180` | Interval patroli menit |
| `/night on\|off` | Sunyi 23:00–05:00 (foto+patrol berhenti) |

## Riwayat

| Perintah | Fungsi |
|----------|--------|
| `/lastcalls` | 5 panggilan terakhir |
| `/lastsms` | 5 SMS terakhir |
| `/lastnotif` | Notifikasi terakhir |
| `/history nomor` | Call + SMS per nomor (min 7 digit) |
| `/contacts nama` | Cari kontak |
| `/apps [N]` | Daftar aplikasi (5–50, default 30) |
| `/digest` | Ringkasan harian sekarang |
| `/minggu` | Laporan 7 hari |
| `/jejak` | Jejak lokasi + rute peta |
| `/waspada` | Skor kewaspadaan 0-100 |
| `/hilang` | Bunyi + lokasi + foto |
| `/jemput` | Kabari saat dekat rumah |

## Kontrol HP

| Perintah | Fungsi |
|----------|--------|
| `/sms nomor pesan` + `/smsconfirm` | Kirim SMS via HP anak (maks 500 huruf; nomor premium & darurat ditolak) |
| `/ring [5-60]` | Bunyikan HP (detik) |
| `/lock` | Kunci layar |
| `/stop` / `/resume` | Jeda / lanjut monitoring |
| `/notif on\|off\|status` | Teruskan notifikasi |
| `/syncinterval 1-1440` | Interval sync menit |
| `/restart` | Restart loop monitoring |
| `/flush` | Kirim antrean sekarang |
| `/clearqueue` | Buang antrean |
| `/help` | Daftar perintah |
