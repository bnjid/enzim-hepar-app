# Praktikum 1 — Enzim Hepar

Website pembelajaran interaktif untuk Praktikum Biokimia Biomedik 4, Fakultas Kedokteran Universitas Surabaya.

## Fitur
- Video YouTube dengan YouTube IFrame Player API.
- Materi dan kuis terkunci sampai event video `ENDED` diterima.
- Materi ALT, AST, dan ALP.
- Kuis 10 soal dengan timer 5, 10, atau 15 menit.
- Skor otomatis dan pembahasan jawaban.
- Google tag / Google Analytics 4: `G-XSN0M1W9R8`.
- Open Graph dan Twitter large-image metadata serta thumbnail 1200 × 630.

## Deployment
GitHub Pages: https://bnjid.github.io/enzim-hepar-app/

File utama: `index.html`. Thumbnail sosial: `thumbnail.svg`. Favicon: `favicon.svg`.

## Catatan
Penguncian video berjalan di sisi browser dan menggunakan event pemutar YouTube; bukan mekanisme pengawasan ujian atau autentikasi server-side. Status penyelesaian disimpan di localStorage browser.
