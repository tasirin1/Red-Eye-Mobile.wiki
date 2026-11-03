# Untuk Developer

## Build

- JANGAN build lokal pakai SDK. Semua APK dibangun di **GitHub Actions** (`.github/workflows/build.yml`): push/`PR` ke `main`, push tag `v*`, atau manual **Run workflow** → artifacts `apks` berisi `redeye-debug.apk` + `redeye-release.apk`.
- Tag `vX.Y.Z` otomatis terbit ke **Releases** dengan nama `redeye-vX.Y.Z-debug.apk` / `redeye-vX.Y.Z-release.apk`. Build hanya gagal tegas bila berkas keystore ada tapi password/alias tidak diisi; tanpa keystore, build tetap jalan (varian release memakai debug key).
- Secret opsional: `SYNC_INTERVAL` (menit, default 5), `ANDROID_KEYSTORE_BASE64`, `KEYSTORE_PASSWORD`, `KEY_ALIAS`, `KEY_PASSWORD`. Tanpa secret pun build tetap jalan; varian release memakai debug key.
- Run yang tersalip dibatalkan otomatis (`concurrency`), kecuali push tag rilis.
- Perubahan docs-only (`*.md`, `LICENSE`) dilewati CI lewat `paths-ignore` — cukup commit + push, tanpa bump/tag.
- `builder.sh` / `builder.bat` itu LEGACY, sudah dihentikan; jangan dipakai atau diaktifkan ulang.

## Struktur kode

```
app/src/main/java/com/redeye/parentalmonitor/
  data/         preferensi terenkripsi, antrean offline
  network/      client Telegram API
  receiver/     boot, admin
  repository/   SMS & call log
  service/      monitoring, kamera, forward notifikasi
  ui/           kalkulator samaran, Setup
  utils/        helper, parser callback menu
  worker/       tugas WorkManager
```

Gaya: `findViewById`, Material3, tanpa ViewBinding. Komentar inline seperlunya.

## Aturan patch

- Perubahan minimal dan fokus; jangan refactor atau perbaiki bug unrelated tanpa diminta.
- Ubah perilaku/build/workflow wajib catat di `CHANGELOG.md` (Keep a Changelog, seksi `[Unreleased]`).
- Validasi: XML via `xml.dom.minidom`, `python3 tools/verifikasi-path.py` + `bash scripts/cek-cepat.sh` harus lolos, dan `grep -rn "BOT_TOKEN\|CHAT_ID"` tanpa token asli.
- Tiap bugfix langsung rilis: bump `versionCode`/`versionName`, pindahkan `[Unreleased]` ke versi baru, commit, lalu push tag `vX.Y.Z`. Pengecualian: selama maraton perbaikan, semua perbaikan dikumpulkan dan dirilis sebagai SATU versi di akhir maraton. Penomoran patch tidak mencapai 1000 — sesudah `1.6.999` lanjut `1.7.0`.
- Jangan commit secret. Kredensial bot hanya dari input manual `SetupActivity`.

## Wiki

Wiki adalah repo git terpisah: `https://github.com/tasirin1/Red-Eye-Mobile.wiki.git`. Edit lewat web GitHub, atau clone repo `.wiki.git` lalu push seperti biasa. Jaga agar halaman [[Instalasi]], [[Perintah]], dan [[FAQ]] tetap cocok dengan `README.md` dan kode terbaru.

Detail lengkap ada di `AGENTS.md` repo.
