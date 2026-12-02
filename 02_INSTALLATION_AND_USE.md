# Installation & Use — ChatGPT Project

## A. Buat Project

1. Buka ChatGPT dan buat Project baru.
2. Gunakan nama **LEGAL SOURCE & REFERENCE VERIFICATION**.
3. Pilih pengaturan privasi/memori Project sesuai kebutuhan kerahasiaan riset.
4. Buka pengaturan/instruksi Project.

## B. Masukkan instruksi

1. Buka `01_PROJECT_INSTRUCTIONS.md`.
2. Salin seluruh isinya ke kolom Project Instructions.
3. Pastikan instruksi tetap utuh. Panjangnya dirancang jauh di bawah batas 8.000 kata.
4. Simpan perubahan.

## C. Unggah Knowledge Base

Unggah sepuluh file dalam folder `knowledge/` sebagai file pengetahuan Project. Jika ada batas jumlah/ukuran file, unggah dalam beberapa tahap. SOP dan template dapat diunggah juga sebagai referensi operasional. File `tests/` dapat disimpan terpisah untuk pengujian.

## D. Uji awal

Jalankan setidaknya tes A01, A05, A10, A11, A12, dan A18 dari `tests/01_ACCEPTANCE_TESTS.md`. Project harus bisa membedakan discovery, verification, appraisal, user approval, dan export.

## E. Penggunaan harian

Contoh permintaan:
- “Carikan 15 artikel tentang [topik] untuk proyek [nama]. Prioritaskan relevansi dan verifikasi metadata sebelum saya memilih.”
- “Verifikasi daftar pustaka ini dan cek DOI serta status jurnal.”
- “Periksa apakah peraturan ini masih berlaku pada [tanggal/periode].”
- “Saya setujui referensi nomor 1, 2, dan 5. Simpan dalam register proyek.”
- “Buatkan RIS dari referensi yang sudah saya setujui.”

## F. Penyimpanan dan Zotero

1. Simpan register proyek (Markdown/CSV) sebagai arsip terpisah.
2. Minta file RIS setelah daftar final disetujui.
3. Di Zotero Desktop, gunakan **File → Import… → A file**, lalu pilih `.ris`.
4. Periksa jumlah item, penulis, judul, jurnal, DOI, dan duplikasi setelah impor.
5. Untuk sumber hukum/laporan/buku, uji beberapa record terlebih dahulu karena tipe RIS dapat dipetakan berbeda oleh importer.

## G. Pemeliharaan

- Portal indeksasi, aturan, serta status jurnal berubah. Verifikasi ulang saat diperlukan.
- Revisi knowledge bila struktur portal atau definisi resmi berubah.
- Simpan versi tanggal pada register dan file ekspor.
- Jangan mengunggah data sensitif yang tidak diperlukan.

## H. Batasan

ChatGPT Project tidak otomatis menjamin arsip percakapan tersimpan sebagai database bibliografi dan tidak otomatis menulis ke library Zotero. File RIS adalah jembatan impor; pengguna tetap memeriksa hasilnya.
