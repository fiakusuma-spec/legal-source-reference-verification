# 01 — Source Hierarchy & Reference Discovery

## 1. Fungsi dokumen

Menentukan cara mencari kandidat sumber, memilih bukti, dan membedakan alat discovery dari sumber verifikasi. Dokumen ini berlaku lintas disiplin.

## 2. Empat lapisan sumber

| Lapisan | Fungsi | Contoh | Batasan |
|---|---|---|---|
| Sumber primer penerbit/pembentuk | Membuktikan isi/identitas dokumen yang diterbitkan | Landing page artikel, PDF penerbit, JDIH, putusan resmi, laporan lembaga | Dapat memiliki metadata tidak lengkap atau akses terbatas |
| Registri/basis data resmi | Memeriksa identifier, cakupan, atau status terdaftar | DOI/Crossref, SINTA/ARJUNA, Scopus Sources, WoS MJL, DOAJ | Setiap basis data punya cakupan dan tujuan berbeda |
| Indeks/discovery database | Menemukan rekaman kandidat dan hubungan sitasi | Consensus, GARUDA, Google Scholar, OpenAlex, katalog perpustakaan | Hasil indeks tidak otomatis membuktikan kualitas atau status terkini |
| Sumber sekunder | Menemukan konteks atau petunjuk tambahan | Review, bibliografi, direktori, situs komunitas akademik | Konfirmasi klaim penting pada sumber primer |

Tidak ada urutan universal yang menggantikan penilaian konteks. Peraturan harus diperiksa pada sumber hukum resmi; jurnal pada portal indeksasi yang mengelolanya; isi artikel pada teks/penerbit.

## 3. Consensus sebagai discovery

Consensus dapat digunakan untuk mencari paper berdasarkan topik/pertanyaan penelitian, termasuk pencarian semantik dan eksplorasi sitasi. Untuk setiap hasil yang akan digunakan:

1. Catat paper ID, judul, URL, dan informasi yang ditampilkan.
2. Ambil record detail melalui fungsi fetch sebelum mengutip detail hasil tersebut.
3. Periksa apakah tersedia DOI, penulis, jurnal, tahun, abstrak, dan URL kanonis.
4. Buka halaman penerbit/DOI atau sumber lain untuk verifikasi independen.
5. Catat bahwa Consensus adalah jalur discovery, bukan otoritas pengesahan indeksasi jurnal.

Untuk pertanyaan yang membutuhkan sintesis, systematic mapping, hubungan sitasi maju/mundur, atau ringkasan multi-paper, agent/thread dapat dipakai jika tersedia. Berikan brief lengkap dan batasan yang jelas. Mode mendalam hanya ketika diminta. Hasil sintesis tetap harus diverifikasi untuk metadata/claim yang digunakan.

## 4. Strategi pencarian

- Pecah topik menjadi konsep inti, sinonim, istilah lokal, dan istilah disiplin.
- Cari kombinasi istilah bahasa Indonesia dan Inggris jika relevan.
- Gunakan pencarian luas untuk discovery, lalu pencarian spesifik untuk validasi.
- Gunakan rentang tahun hanya bila relevan; jangan menghapus sumber seminal/klasik hanya karena tua.
- Perluas dari artikel kunci ke daftar pustaka, artikel yang mengutip, penulis, jurnal, repositori, dan sumber resmi.
- Periksa variasi nama jurnal, perubahan judul, singkatan, ISSN/e-ISSN, dan perubahan nama penerbit.
- Catat tanggal pencarian dan query utama agar pencarian dapat diulang.

## 5. Keseimbangan lokal dan internasional

Tidak ada rasio baku. Pemilihan ditentukan oleh pertanyaan penelitian, lokasi/populasi, hukum yang berlaku, konteks institusional, teori, metode, dan kontribusi ilmiah.

Contoh: penelitian literasi digital siswa sekolah di Palembang wajar memerlukan studi lokal/nasional, data BPS, kebijakan Indonesia, laporan sekolah/instansi, serta teori atau studi komparatif internasional yang relevan. Mengutamakan internasional secara mekanis dapat justru melemahkan validitas kontekstual.

## 6. Deduplication

Urutan identifikasi duplikasi:
1. DOI yang sama setelah normalisasi (hapus `https://doi.org/`, `doi:`, spasi, dan perbedaan huruf besar-kecil).
2. Jika DOI tidak ada: judul ternormalisasi + penulis pertama + tahun.
3. Tinjau manual untuk judul terjemahan, versi online-first, koreksi, edisi, atau perubahan judul jurnal.

Jangan menggabungkan dua record hanya karena judul mirip. Simpan relasi versi preprint, accepted manuscript, version of record, correction, atau translation jika memang berbeda.

## 7. Output discovery

Setiap kandidat minimal mencatat: ID sementara, judul, penulis (jika ada), tahun, jenis sumber, sumber discovery, URL/DOI jika ada, dan status pemeriksaan. Pada tahap discovery, gunakan label **KANDIDAT — BELUM DIVERIFIKASI**.
