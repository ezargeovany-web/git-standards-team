# Contributing Guide

## 📌 Branch Convention

Format penamaan branch: `<type>/<short-description>`

| Type | Kegunaan | Contoh |
|---|---|---|
| feature/ | Fitur baru | feature/123-user-login |
| fix/ | Bug fix | fix/cart-total |
| hotfix/ | Darurat production | hotfix/payment-down |
| refactor/ | Refactor kode | refactor/order-service |
| docs/ | Dokumentasi | docs/api-reference |
| test/ | Pengujian | test/checkout-flow |
| chore/ | Maintenance | chore/update-deps |

### Aturan Branch

- Gunakan huruf kecil.
- Gunakan hyphen (-), bukan spasi.
- Sertakan nomor tiket apabila tersedia.
- Maksimal 50 karakter.

### Contoh Benar dan Salah

Benar:
- feature/123-user-login
- fix/cart-total

Salah:
- Feature/User Login
- fix_cart

## 📝 Commit Convention

Format: `type(scope): subject`

### Type

- feat: Menambahkan fitur baru.
- fix: Memperbaiki bug.
- docs: Memperbarui dokumentasi.
- style: Memperbaiki format kode.
- refactor: Menyederhanakan struktur kode.
- perf: Meningkatkan performa.
- test: Menambahkan pengujian.
- build: Mengatur sistem build.
- ci: Mengatur proses CI/CD.
- chore: Melakukan maintenance.
- revert: Mengembalikan perubahan.

### Contoh Commit

```text
feat(auth): add JWT refresh token
fix(cart): correct total when discount applied
docs(readme): update installation steps
```

### Aturan Commit

- Subject menggunakan lowercase dan imperative mood.
- Tidak menggunakan titik pada akhir subject.
- Maksimal 50 karakter untuk subject.
- Body dipisahkan dengan satu baris kosong.
- Gunakan referensi issue seperti `Closes #123`.

Contoh salah:

```text
update file
wip
fix bug
```

## 🔀 Pull Request

- Judul PR menggunakan format commit message.
- Ukuran PR kurang dari 400 baris.
- Wajib mendapatkan minimal satu approval reviewer.
- Wajib lolos CI.
- Menggunakan Squash Merge.

## 👀 Code Review

Gunakan label berikut ketika memberikan komentar:

- `blocking:` — harus diperbaiki.
- `nit:` — saran kecil dan opsional.
- `question:` — membutuhkan klarifikasi.
- `praise:` — memberikan apresiasi.

## ⚙️ Workflow

1. Jalankan `git checkout main` dan `git pull`.
2. Buat branch baru sesuai kebutuhan.
3. Kerjakan perubahan dan buat commit atomik.
4. Push branch ke GitHub.
5. Buat Pull Request.
6. Tunggu review dan hasil CI.
7. Lakukan Squash Merge.
8. Hapus branch yang sudah selesai.

## 🚫 Yang Dilarang

- Push langsung ke branch main.
- Menggunakan commit message tidak jelas seperti wip, test, dan asdf.
- Melakukan commit file .env, node_modules, atau credentials.
- Melakukan rebase pada branch yang sudah di-push dan digunakan anggota lain.

## 🛠️ Teknologi Proyek

Dokumentasi ini dapat diterapkan pada proyek Website Batik yang menggunakan Laravel, PHP, MySQL, dan Flutter untuk aplikasi mobile.

Seluruh anggota kelompok wajib mengikuti standar ini agar riwayat perubahan kode tetap rapi dan mudah dipahami.