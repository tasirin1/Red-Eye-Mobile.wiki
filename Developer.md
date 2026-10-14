# Untuk Developer

## Build

- JANGAN build lokal pakai SDK. Semua APK dibangun di **GitHub Actions** (`.github/workflows/build.yml`): push/`PR`/`tag` → artifacts `apks` (debug + release).
- Tag `vX.Y.Z` otomatis terbit ke **Releases**. Tanpa keystore rilis, build tag gagal tegas.
- `builder.sh` / `builder.bat` itu LEGACY, jangan dipakai.

## Struktur kode

```
app/src/main/java/com/redeye/parentalmonitor/
  data/         preferensi terenkripsi, antrean offline
  network/      client Telegram API
  receiver/     boot, admin
  repository/   SMS & call log
  service/      monitoring, kamera, forward notifikasi
  ui/           kalkulator samaran, Setup
  utils/        helper
  worker/       tugas WorkManager
```

Gaya: `findViewById`, Material3, tanpa ViewBinding. Komentar inline seperlunya.

## Aturan patch

- Perubahan minimal dan fokus; tanpa `git commit` kecuali alur rilis.
- Ubah perilaku/build/workflow wajib catat di `CHANGELOG.md` (Keep a Changelog).
- Validasi: XML via `xml.dom.minidom`, `tools/verifikasi-path.py` + `scripts/cek-cepat.sh` harus lolos, tanpa secret.
- Tiap bugfix langsung rilis: bump `versionCode`/`versionName` + tag `vX.Y.Z`.

Detail lengkap ada di `AGENTS.md` repo.
