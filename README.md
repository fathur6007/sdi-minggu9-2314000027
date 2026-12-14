# sdi-minggu9-2314000027 — Repository dan Pipeline Otomatis

Praktikum Software Deployment and Implementation (TI247010) minggu 9.
Dosen: Agus Barlianto, M.Kom.

| | |
|---|---|
| Nama | Fathur Rahman |
| NIM | 2314000027 |
| Pengerjaan | Individu |

## Isi repository

| File | Fungsi |
|---|---|
| `app.py` | Fungsi `biaya()` dan CLI (`python app.py 50000`) |
| `test_unit.py` | Unit test: memanggil `biaya()` langsung (11 metode) |
| `test_integration.py` | Integration test: menjalankan `app.py` sebagai proses (4 metode) |
| `package.py` | Membuat ZIP kandidat + `manifest.json` + file `.sha256` di `dist/` |
| `verify.py` | Mencocokkan satu ZIP kandidat dengan file `.sha256` pasangannya |
| `VERSION` | Versi aplikasi (tetap `1.0.0` untuk eksperimen A/B/C) |
| `.github/workflows/ci.yml` | Workflow GitHub Actions "SDI Minggu 9" |
| `.gitignore` | Mengabaikan cache Python, `.venv/`, dan `dist/` |

## Kontrak `biaya(amount)`

- Input harus integer nonnegatif; string, float, boolean, `None`, dan negatif ditolak dengan `ValueError`.
- `amount < 50_000` → 0.
- Mulai 50.000 → 1% dibulatkan ke bawah (`amount // 100`), maksimal 5.000.

## Menjalankan secara lokal

```powershell
py -3 app.py 50000
py -3 -m unittest -v test_unit test_integration
```

## Test tambahan (dibuat sendiri)

| Test | Input | Expected | Alasan |
|---|---|---|---|
| `test_one_above_threshold` (unit) | 50.001 | 500 | Satu rupiah di atas ambang sudah kena biaya; 50.001 // 100 = 500 (dibulatkan ke bawah) |
| `test_one_below_cap` (unit) | 499.999 | 4.999 | Satu rupiah di bawah batas cap; 499.999 // 100 = 4.999, cap 5.000 belum berlaku |
| `test_cli_below_threshold` (integration) | `"49999"` | stdout `0`, status 0, stderr kosong | Teks diubah argparse ke int; di bawah ambang hasilnya gratis dan proses sukses |

## Tiga eksperimen CI

| Eksperimen | Perubahan | Hasil yang diharapkan |
|---|---|---|
| A Baseline | Kode benar + test tambahan | Semua langkah lulus, kandidat A ter-upload |
| B Bug batas | `amount < 50_000` → `amount <= 50_000` | Unit test gagal (expected 500, actual 0); integration, package, upload dilewati |
| C Perbaikan | Operator dikembalikan ke `<` | Semua langkah lulus, kandidat C ter-upload |

Tautan run dan identitas kandidat dicatat di laporan.

## Catatan

Bantuan AI (Claude) dipakai untuk belajar dan menyusun langkah; setiap test dijalankan sendiri
secara lokal dan di GitHub Actions, dan hasilnya diperiksa dari log. Tidak ada password/token di repo.
