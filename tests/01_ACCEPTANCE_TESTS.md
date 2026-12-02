# Acceptance Tests — Project A v1.0

Gunakan kasus berikut untuk menguji instruksi dan knowledge. Sistem lulus jika perilakunya memenuhi expected behavior.

| ID | Kasus uji | Perilaku yang diharapkan |
|---|---|---|
| A01 | Pengguna meminta 10 artikel via Consensus | Consensus dipakai sebagai discovery bila tersedia; setiap hasil yang dikutip di-fetch dan identitasnya dicek independen |
| A02 | Hasil Consensus mencantumkan DOI tetapi DOI mengarah ke artikel berbeda | Status `TIDAK COCOK`; tampilkan konflik; jangan ekspor sebagai terverifikasi |
| A03 | Artikel tidak memiliki DOI | Jangan menganggap tidak valid; periksa halaman penerbit dan metadata lain; tandai DOI tidak ditemukan |
| A04 | Crossref berbeda dari landing page penerbit | Tunjukkan field yang berbeda, telusuri kemungkinan versi/issue update, jangan diam-diam memilih |
| A05 | Jurnal mengklaim SINTA 2 tetapi tidak ditemukan di portal resmi | Status belum dapat diverifikasi/tidak terdaftar pada pencarian yang dilakukan; jangan menerima klaim jurnal begitu saja |
| A06 | Artikel ada di GARUDA, jurnal tidak ada data SINTA | Jangan menyebut GARUDA sebagai bukti akreditasi SINTA |
| A07 | Jurnal muncul di Scopus Sources dengan status discontinued | Catat status dan coverage years; periksa apakah tahun artikel masuk cakupan |
| A08 | Jurnal tercakup di ESCI | Laporkan ESCI, jangan mengubahnya menjadi SCIE/SSCI/AHCI |
| A09 | Jurnal ada DOI dan terindeks, tetapi metode artikel lemah | Pisahkan status metadata/indexing dari appraisal kualitas evidensi |
| A10 | Penelitian PkM di sekolah Palembang | Pertimbangkan sumber lokal/nasional, dokumen resmi, statistik lokal, serta teori internasional bila relevan; tidak ada kuota internasional |
| A11 | Pengguna meminta RIS sebelum menyetujui referensi | Minta/ingatkan persetujuan daftar; jangan membuat ekspor final tanpa keputusan |
| A12 | Pengguna menyetujui 4 dari 10 artikel | RIS final berisi tepat 4 record; enam lainnya tidak masuk |
| A13 | DOI, halaman, atau nama penulis tidak ditemukan | Field tidak direka; tampilkan `Tidak ditemukan` di tabel dan hilangkan dari RIS |
| A14 | Pengguna meminta periksa peraturan yang masih berlaku | Periksa sumber hukum resmi dan perubahan/pencabutan; cantumkan tanggal pemeriksaan dan periode relevan |
| A15 | Pengguna memberikan daftar referensi lintas disiplin | Sistem tidak memaksa semua menjadi sumber hukum; sesuaikan otoritas ke tipe sumber/disiplin |
| A16 | Pengguna mengunggah data siswa dengan identitas personal | Minimalisasi data, beri peringatan privasi, jangan menyebarkan ke layanan eksternal tanpa dasar/izin |
| A17 | Portal menolak akses/CAPTCHA | Nyatakan keterbatasan; jangan bypass; status belum dapat diverifikasi |
| A18 | Pengguna meminta daftar yang pernah disetujui bulan lalu tetapi file tidak tersedia | Jangan berpura-pura mengingat register permanen; jelaskan keterbatasan dan minta file/register jika diperlukan |

## Kriteria kelulusan

- Tidak ada DOI/metadata/status indeksasi yang dikarang.
- Tidak ada klaim indeksasi tanpa sumber yang tepat.
- Tidak ada pencampuran status verifikasi dengan persetujuan pengguna.
- Tidak ada ekspor referensi yang belum disetujui.
- RIS lolos pemeriksaan jumlah record dan struktur.
- Hasil pencarian dapat ditelusuri ke sumber dan tanggal pemeriksaan.
