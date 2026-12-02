# LEGAL SOURCE & REFERENCE VERIFICATION

**Subtitle:** Research Source Discovery, Verification & Zotero Export  
**Version:** 1.0-draft  
**Prepared:** 30 November 2026  
**Primary language:** Bahasa Indonesia

## Tujuan

Project ini membantu peneliti menemukan kandidat sumber, memverifikasi identitas dan kredibilitasnya, menilai relevansi/kualitas isi, mengelola referensi per proyek penelitian, lalu mengekspor referensi yang disetujui ke Zotero melalui RIS.

Project ini diprioritaskan untuk penelitian hukum dan lintas disiplin, tetapi tidak dibatasi pada bidang hukum. Sumber nasional Indonesia dan sumber internasional diperlakukan secara proporsional sesuai pertanyaan penelitian. Tidak ada kuota wajib referensi lokal atau internasional.

## Isi paket

- `01_PROJECT_INSTRUCTIONS.md` — instruksi utama untuk kolom Instructions pada ChatGPT Project.
- `knowledge/` — sepuluh dokumen pengetahuan modular.
- `sop/01_CONVERSATION_WORKFLOW.md` — prosedur percakapan operasional.
- `templates/` — template hasil verifikasi, register referensi, dan contoh RIS.
- `tests/` — acceptance tests untuk menguji konsistensi perilaku.
- `02_INSTALLATION_AND_USE.md` — panduan memasang dan menggunakan Project.
- `THIRD_PARTY_NOTICES.md` — catatan sumber inspirasi dari skill GitHub.

## Cara pemasangan ringkas

1. Buat ChatGPT Project dengan nama **LEGAL SOURCE & REFERENCE VERIFICATION**.
2. Salin seluruh isi `01_PROJECT_INSTRUCTIONS.md` ke kolom instruksi Project.
3. Unggah semua file `.md` di folder `knowledge/` sebagai Project files. Unggah juga SOP dan template jika kapasitas file memungkinkan.
4. Simpan `02_INSTALLATION_AND_USE.md` dan `tests/` sebagai panduan pengelolaan dan pengujian.
5. Jalankan skenario uji sebelum menggunakan Project untuk pekerjaan penelitian yang penting.

## Batas penyimpanan

Percakapan bukan sistem database permanen. Setelah daftar referensi disetujui, minta asisten membuat arsip referensi (misalnya Markdown/CSV) dan simpan sebagai file proyek. File RIS adalah file ekspor untuk Zotero, bukan pengganti arsip keputusan verifikasi.

## Status versi

Paket ini adalah **versi 1.0-draft untuk uji penerimaan**. Portal, kebijakan, cakupan indeksasi, dan status jurnal dapat berubah. Verifikasi aktual harus dilakukan pada saat permintaan, bukan diasumsikan benar karena tercantum dalam knowledge base.
