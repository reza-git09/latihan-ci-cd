# latihan-ci-cd

Pipeline CI lengkap dengan Coverage Gate ≥ 80% (Tugas Standarisasi Coding, Pertemuan 12 – Automasi dan CI/CD).

## Deskripsi Proyek

Proyek Python sederhana (fungsi `tambah` dan `kurang` pada `main.py`) yang dipakai untuk mendemonstrasikan penegakan standar kode secara otomatis: pre-commit hook di lokal, GitHub Actions di server, coverage gate minimal 80%, dan branch protection pada branch `main`.

## Tujuan Pengerjaan

1. Memasang pre-commit hook agar kode tidak standar tidak bisa masuk commit.
2. Membangun pipeline CI di GitHub Actions (lint, format check, test, coverage).
3. Menetapkan quality gate: coverage minimal 80%.
4. Mengaktifkan branch protection agar PR yang gagal tidak bisa di-merge.

## Tools yang Digunakan

| Tool | Fungsi |
|------|--------|
| Python 3.11+ | Bahasa pemrograman |
| Git & GitHub | Version control dan hosting repository |
| VS Code | Editor |
| Ruff | Linter |
| Black | Formatter |
| pytest | Framework pengujian |
| pytest-cov | Pengukur coverage |
| pre-commit | Pengelola Git hook |
| GitHub Actions | CI pipeline |
| Codecov (opsional) | Pelacak coverage |

## Cara Instalasi (Windows PowerShell)

```powershell
git clone https://github.com/reza-git09/latihan-ci-cd.git
cd latihan-ci-cd
python -m venv venv
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt
pre-commit install
```

## Cara Menjalankan Lint

```powershell
ruff check .
```

## Cara Menjalankan Format Check

```powershell
black --check .
```

Untuk memformat otomatis: `black .`

## Cara Menjalankan Test

```powershell
pytest --cov=. --cov-report=term-missing --cov-fail-under=80
```

## Ringkasan Pipeline CI

Workflow ada di `.github/workflows/ci.yml` (nama job: `quality`) dan berjalan pada setiap push ke `main` dan setiap Pull Request ke `main`. Urutan langkahnya:

1. Checkout code
2. Setup Python 3.11
3. Install dependencies
4. Lint dengan Ruff
5. Format check dengan Black
6. Pytest dengan coverage (`--cov-fail-under=80`)
7. Upload coverage ke Codecov

Jika salah satu langkah gagal, pipeline merah dan merge ke `main` diblokir oleh branch protection.

## Coverage Threshold

Threshold coverage adalah **80%**, diatur lewat `--cov-fail-under=80`. Jika coverage di bawah 80%, pytest keluar dengan status gagal sehingga pipeline CI gagal.

## Kesimpulan

Dengan kombinasi pre-commit hook (lapisan lokal), GitHub Actions (lapisan server), coverage gate 80%, dan branch protection, standar kode ditegakkan secara otomatis dan konsisten. Kode yang tidak memenuhi standar tidak dapat masuk ke branch `main`.

## Bukti Quality Gate

- Commit tidak standar ditolak oleh pre-commit hook (Ruff dan Black).
- Pull Request dengan format rusak gagal di CI, lalu lulus setelah diperbaiki.
- Pull Request dengan coverage di bawah 80% gagal di langkah Run Tests with Coverage.
- Push langsung ke branch main ditolak oleh ruleset protect-main.
