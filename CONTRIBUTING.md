# Contributing Guide

Panduan ini menetapkan standar penggunaan Git untuk menjaga konsistensi kode, keterlacakan riwayat perubahan, serta kelancaran kolaborasi tim pengembangan.

## 1. Branch Convention
Format penamaan branch: `<type>/<short-description>`

| Type | Kegunaan | Contoh |
| :--- | :--- | :--- |
| `feature/` | Pengembangan fitur baru | `feature/123-user-login` |
| `fix/` | Perbaikan bug | `fix/cart-total` |
| `hotfix/` | Perbaikan darurat di production | `hotfix/payment-down` |
| `refactor/` | Perbaikan struktur kode tanpa ubah fitur | `refactor/order-service` |
| `docs/` | Perubahan dokumentasi | `docs/api-reference` |
| `test/` | Penambahan atau perbaikan pengujian | `test/checkout-flow` |
| `chore/` | Tugas rutin & maintenance dependensi | `chore/update-deps` |

**Aturan Penulisan Branch:**
- Gunakan huruf kecil semua (*lowercase*).
- Gunakan tanda penghubung (`-`), bukan spasi atau underscore (`_`).
- Sertakan nomor tiket/isu apabila tersedia.
- Panjang deskripsi maksimal 50 karakter.

## 2. Commit Convention
Format pesan commit mengikuti **Conventional Commits**: `<type>(<scope>): <subject>`

- **Type yang diizinkan:** `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`, `revert`.
- **Contoh Benar:**
  - `feat(auth): add JWT refresh token`
  - `fix(cart): correct total when discount applied`
  - `docs(readme): update installation steps`
- **Contoh Salah (Dilarang):** `update`, `fix bug`, `wip`, `asdf`, `benerin kode`.

**Aturan Penulisan Commit:**
- Subject diawali huruf kecil, menggunakan *imperative mood* (`add`, bukan `added`), dan tanpa tanda titik di akhir.
- Panjang baris subject maksimal 50 karakter.
- Body (opsional) dipisah 1 baris kosong dengan maksimal 72 karakter per baris.
- Referensikan nomor isu pada footer (contoh: `Closes #123`).

## 3. Pull Request (PR)
- Judul PR mengikuti format commit message: `<type>(<scope>): <subject>`.
- Ukuran perubahan idealnya `< 400` baris per PR agar mudah ditinjau.
- Wajib mendapatkan minimal 1 *approval* dari *reviewer* dan lolos seluruh pengecekan CI.
- Penggabungan ke branch utama menggunakan metode **Squash and merge**.

## 4. Code Review
Gunakan label awalan berikut saat memberikan komentar ulasan kode:
- `blocking:` Masalah kritis yang wajib diperbaiki sebelum PR di-merge.
- `nit:` Saran perbaikan kecil yang bersifat opsional.
- `question:` Pertanyaan untuk meminta klarifikasi logika kode.
- `praise:` Apresiasi terhadap implementasi kode yang baik.

## 5. Workflow Standar
1. `git checkout main && git pull origin main`
2. `git checkout -b feature/xxx`
3. Kerjakan perubahan dengan commit kecil dan atomik.
4. `git push -u origin feature/xxx`
5. Buat Pull Request di GitHub menggunakan template yang tersedia.
6. Tunggu hasil *code review* dan status CI.
7. Lakukan *Squash merge* setelah disetujui.
8. Hapus branch fitur yang sudah selesai.

## 6. Hal yang Dilarang
- Melakukan `git push` langsung ke branch `main`.
- Menggunakan pesan commit tidak jelas (`wip`, `test`, `asdf`).
- Melakukan commit file `.env`, folder `node_modules/`, maupun kredensial sensitif.
- Melakukan `git rebase` pada branch publik yang sudah di-push dan dipakai anggota tim lain.
