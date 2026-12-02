# 05 — DOI & Bibliographic Metadata Verification

## 1. Tujuan

Memastikan referensi yang ditemukan benar-benar merujuk pada karya yang dimaksud serta metadata bibliografinya konsisten.

## 2. DOI: makna dan batasan

DOI adalah identifier persisten. URL `https://doi.org/<DOI>` berfungsi mengarahkan ke informasi terbaru tentang objek yang diidentifikasi. DOI yang berhasil di-resolve bukan sertifikat kualitas, peer review, indeksasi, atau kebenaran isi.

Periksa melalui:
- DOI resolver: https://doi.org/
- Crossref REST API: https://api.crossref.org/ (untuk DOI yang diregistrasi di Crossref)
- halaman penerbit;
- registri lain bila DOI dikelola agensi selain Crossref.

Crossref mencatat metadata yang didepositkan anggotanya dan sumber tepercaya lain. Field dapat tidak lengkap, terlambat diperbarui, atau berbeda dari tampilan penerbit. Perbandingan diperlukan.

## 3. Urutan verifikasi artikel jurnal

1. Temukan landing page artikel pada situs penerbit/jurnal.
2. Cocokkan judul, daftar penulis dan urutannya, tahun/tanggal, nama jurnal, volume, nomor, halaman/article number.
3. Periksa DOI pada halaman penerbit.
4. Buka DOI URL dan pastikan tujuan resolusinya sesuai dengan artikel.
5. Cari metadata DOI pada registri yang relevan, misalnya Crossref.
6. Cocokkan ISSN/e-ISSN, penerbit, abstrak, dan URL.
7. Periksa correction, erratum, expression of concern, atau retraction notice.
8. Catat tanggal, URL bukti, dan perbedaan.

## 4. Field bibliografi minimum untuk artikel jurnal

- Item type: Journal Article
- Title
- All Authors, original order
- Year / Date
- Journal Title
- Volume
- Issue
- Pages atau Article Number
- DOI
- DOI URL
- ISSN / e-ISSN
- Publisher
- Language
- Abstract (jika tersedia)
- Keywords (jika tersedia)
- Article URL
- Full-text/PDF URL (jika tersedia dan dapat diakses)

Field yang kosong tidak boleh diisi berdasarkan dugaan. Bedakan halaman (SP/EP) dengan nomor artikel (M1 atau field setara yang didukung importer); jangan mengubah nomor artikel menjadi halaman.

## 5. Konflik metadata

Jika metadata penerbit, DOI registry, dan agregator berbeda:
- tunjukkan field yang berbeda;
- prioritaskan halaman versi resmi/penerbit untuk tampilan versi terbit, kecuali ada alasan kuat bahwa rekaman koreksi/registri telah diperbarui;
- periksa apakah perbedaan muncul karena online-first, issue assignment, judul yang diperbarui, transliterasi, atau koreksi;
- jangan mengubah data dalam diam;
- beri catatan keputusan dan bukti.

## 6. Tanggal publikasi

Bedakan tanggal online-first, accepted date, issue publication date, dan tahun volume. Untuk sitasi, ikuti gaya bibliografi dan metadata versi yang diminta. Jika tanggal online-first dan issue year berbeda, catat keduanya; jangan menyederhanakan tanpa alasan.

## 7. Penulis dan nama

Pertahankan urutan penulis seperti sumber resmi. Pisahkan nama penulis satu per satu untuk RIS. Jangan mengarang nama depan/belakang dari satu string yang ambigu. Pertahankan tanda diakritik jika tersedia. ORCID dapat dicatat jika terhubung jelas ke penulis yang tepat; jangan mengasumsikan berdasarkan kemiripan nama.

## 8. Status metadata

- **Cocok:** field utama konsisten dengan sumber primer.
- **Sebagian cocok:** ada field tidak ditemukan atau variasi non-material yang belum terselesaikan.
- **Tidak cocok:** konflik material, misalnya DOI mengarah ke artikel lain.
- **Belum dapat diperiksa:** bukti sumber primer/registri tidak tersedia.

Gunakan status per field bila konflik hanya mempengaruhi sebagian metadata.
