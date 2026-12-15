# Contributing Guide

## 1. Branch Convention

Penamaan branch menggunakan format:

`<type>/<short-description>`

| Type      | Kegunaan                  | Contoh                 |
| --------- | ------------------------- | ---------------------- |
| feature/  | Menambahkan fitur baru    | feature/user-login     |
| fix/      | Memperbaiki bug           | fix/login-error        |
| hotfix/   | Perbaikan darurat         | hotfix/payment-down    |
| refactor/ | Memperbaiki struktur kode | refactor/order-service |
| docs/     | Memperbarui dokumentasi   | docs/api-reference     |
| test/     | Menambahkan pengujian     | test/checkout-flow     |
| chore/    | Pemeliharaan proyek       | chore/update-deps      |

Aturan penamaan:

- Menggunakan huruf kecil.
- Menggunakan tanda hubung (-), bukan spasi.
- Menyertakan nomor tiket jika tersedia.
- Panjang maksimal 50 karakter.

## 2. Commit Convention

Format commit message:

`<type>(<scope>): <subject>`

Jenis commit:

- feat: Menambahkan fitur baru.
- fix: Memperbaiki bug.
- docs: Memperbarui dokumentasi.
- style: Mengubah format kode.
- refactor: Memperbaiki struktur kode.
- perf: Meningkatkan performa.
- test: Menambahkan pengujian.
- build: Mengubah sistem build.
- ci: Mengubah konfigurasi CI.
- chore: Pemeliharaan proyek.
- revert: Membatalkan commit sebelumnya.

Contoh:

- feat(auth): add user login
- fix(cart): correct total price
- docs(readme): update installation guide

Aturan commit:

- Subject menggunakan huruf kecil.
- Menggunakan kalimat perintah.
- Tidak menggunakan tanda titik di akhir subject.
- Panjang subject maksimal 50 karakter.
- Body dipisahkan dengan satu baris kosong.
- Menyertakan referensi issue jika tersedia.

## 3. Pull Request

Setiap perubahan kode harus melalui Pull Request (PR).

Aturan Pull Request:

- Judul PR mengikuti format commit message.
- Ukuran PR kurang dari 400 baris perubahan.
- Wajib mendapatkan persetujuan minimal satu reviewer.
- PR harus lolos pemeriksaan CI.
- Penggabungan menggunakan Squash Merge.

## 4. Code Review

Code Review dilakukan untuk memeriksa kualitas kode sebelum digabungkan.

Label komentar:

- blocking: Perubahan wajib diperbaiki.
- nit: Saran perbaikan kecil dan opsional.
- question: Pertanyaan untuk klarifikasi.
- praise: Apresiasi terhadap kode yang baik.

## 5. Workflow

Alur kerja Git:

1. Mengambil perubahan terbaru dari branch main.
2. Membuat branch baru sesuai pekerjaan.
3. Mengerjakan perubahan dan membuat commit.
4. Mengirim branch ke repository GitHub.
5. Membuat Pull Request.
6. Menunggu pemeriksaan dan persetujuan reviewer.
7. Menggabungkan perubahan menggunakan Squash Merge.
8. Menghapus branch yang sudah selesai digunakan.

## 6. Hal yang Dilarang

- Melakukan push langsung ke branch main.
- Menggunakan commit message yang tidak jelas seperti wip, test, atau asdf.
- Mengunggah file .env, node_modules, dan informasi rahasia.
- Melakukan rebase pada branch yang sudah digunakan orang lain.
