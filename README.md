# LEGAL SOURCE & REFERENCE VERIFICATION

**Research Source Discovery, Verification, Reference Management & Zotero Export**  
Version: 1.0-draft  
Language: Bahasa Indonesia

Project A adalah perangkat kerja untuk membantu peneliti menemukan, memeriksa, menilai, mengelola, dan mengekspor sumber penelitian. Fokus utamanya bidang hukum dan riset interdisipliner, tetapi dapat digunakan untuk pendidikan, teknologi, ilmu sosial, kebijakan publik, teknik, kesehatan, dan pengabdian kepada masyarakat.

## Mulai dari sini

Jika baru pertama kali menggunakan repository ini:

1. Baca `README_START_HERE.md` untuk memahami tujuan, ruang lingkup, dan cara memulai.
2. Baca `01_PROJECT_INSTRUCTIONS.md`. Dokumen ini menjadi instruksi kerja utama Project A ketika digunakan sebagai Project di ChatGPT.
3. Baca `02_INSTALLATION_AND_USE.md` untuk petunjuk pemasangan dan penggunaan.
4. Simpan folder `knowledge/`, `sop/`, `templates/`, dan `tests/` sebagai satu kesatuan. Jangan mengubah nama file tanpa memperbarui daftar paket.
5. Saat memulai pekerjaan penelitian, jelaskan topik, pertanyaan penelitian, disiplin ilmu, konteks wilayah/yurisdiksi, rentang tahun, dan jenis sumber yang dibutuhkan.

## Cara menggunakan Project A

### A. Menemukan sumber
Berikan topik atau pertanyaan penelitian. Minta sistem menyusun strategi pencarian dan menemukan sumber nasional maupun internasional yang relevan. Sumber lokal dan internasional dipilih berdasarkan konteks, bukan kuota tetap.

### B. Memverifikasi sumber
Untuk setiap sumber yang berpotensi digunakan, periksa secara terpisah:
- keaslian metadata bibliografis;
- DOI atau pengenal permanen;
- identitas penerbit dan jurnal;
- status indeksasi atau akreditasi melalui direktori resmi yang sesuai;
- status koreksi, pencabutan, atau peringatan;
- kesesuaian isi dengan pertanyaan penelitian.

Jangan menyamakan keberadaan di mesin pencari dengan bukti indeksasi atau akreditasi. Gunakan status verifikasi yang ditetapkan dalam instruksi dan SOP.

### C. Menilai relevansi dan kualitas bukti
Baca abstrak atau teks lengkap jika tersedia. Catat metode, temuan, keterbatasan, konteks, dan kontribusi sumber. Bedakan fakta yang dinyatakan sumber dari interpretasi peneliti. Jangan mengisi metadata atau temuan yang tidak tersedia dengan tebakan.

### D. Mengelola referensi
Masukkan sumber yang telah diperiksa ke register referensi untuk proyek penelitian terkait. Jaga konsistensi nama penulis, urutan penulis, tahun, judul, jurnal/penerbit, volume, nomor, halaman, DOI, dan URL.

### E. Menyetujui dan mengekspor
Tinjau hasil verifikasi terlebih dahulu. Hanya referensi yang disetujui pengguna yang boleh dimasukkan ke daftar final dan diekspor ke format RIS untuk Zotero. Jangan mengekspor sumber yang masih belum jelas seolah-olah sudah terverifikasi.

## Struktur repository

| Lokasi | Fungsi |
|---|---|
| `01_PROJECT_INSTRUCTIONS.md` | Instruksi utama untuk perilaku dan batas kerja Project A |
| `02_INSTALLATION_AND_USE.md` | Panduan pemasangan dan penggunaan |
| `README_START_HERE.md` | Pengantar paket dan titik awal pengguna |
| `THIRD_PARTY_NOTICES.md` | Pemberitahuan dan atribusi pihak ketiga |
| `knowledge/` | 10 dokumen pengetahuan sumber, metadata, penilaian, etika, dan ekspor |
| `sop/` | Alur kerja percakapan dan tahapan verifikasi |
| `templates/` | Template tabel verifikasi, register referensi, dan aturan RIS |
| `tests/` | Uji penerimaan untuk memeriksa konsistensi hasil |

## Prinsip kerja

- Tidak membuat-buat sumber, metadata, DOI, status indeksasi, atau isi artikel.
- Membedakan penemuan sumber, verifikasi metadata, status jurnal, kualitas artikel, dan persetujuan pengguna.
- Mengutamakan sumber resmi untuk klaim status hukum, akreditasi, indeksasi, dan status publikasi.
- Menggunakan sumber Indonesia maupun internasional sesuai kebutuhan penelitian.
- Menyatakan keterbatasan akses atau bukti secara terbuka.
- Menjaga etika sitasi, hak akses, privasi, dan ketertelusuran proses.

## Catatan versi

Versi ini adalah paket 1.0-draft. Perubahan terhadap dokumen pengetahuan sebaiknya dicatat dan diuji menggunakan `tests/01_ACCEPTANCE_TESTS.md`.
