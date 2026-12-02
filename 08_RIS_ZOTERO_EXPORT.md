# 08 — RIS, Zotero & Bibliographic Export

## 1. Prinsip

RIS adalah format teks pertukaran metadata bibliografi yang dapat diimpor Zotero. RIS **bukan** alat verifikasi dan bukan bukti kualitas. Buat RIS hanya dari daftar yang telah disetujui pengguna.

Zotero mendukung impor beberapa format standar, termasuk RIS. Pada antarmuka Zotero Desktop, jalur umum adalah **File → Import… → A file** lalu pilih file `.ris`. Nama menu dapat berbeda mengikuti versi/platform.

## 2. Kebijakan ekspor

- Satu sumber = satu record.
- Hanya status persetujuan `DISETUJUI` masuk file final.
- Urutan dan ejaan penulis mengikuti sumber resmi.
- Tiap penulis dibuat sebagai baris `AU  -` terpisah.
- Field yang tidak diketahui dihilangkan. Jangan menulis `Tidak ditemukan` pada record RIS.
- Simpan ID internal referensi di register, bukan di field bibliografi yang tidak sesuai.
- Gunakan UTF-8 dan newline konsisten.
- Akhiri setiap record dengan `ER  -`.
- Pisahkan record dengan satu baris kosong jika diperlukan.
- Jangan menambahkan field RIS yang tidak dikenali tanpa uji impor.

## 3. Field umum artikel jurnal

| Field RIS | Makna | Catatan |
|---|---|---|
| `TY  - JOUR` | Jenis artikel jurnal | Awal record |
| `AU  -` | Penulis | Ulangi satu baris per penulis, urutan asli |
| `TI  -` | Judul artikel | Judul lengkap |
| `T2  -` | Nama jurnal | Gunakan satu nama konsisten |
| `PY  -` | Tahun | Tahun bibliografi; cek online-first jika berbeda |
| `DA  -` | Tanggal | Jika tanggal lengkap tersedia |
| `VL  -` | Volume | Jangan dibuat-buat |
| `IS  -` | Issue/nomor | Jangan dibuat-buat |
| `SP  -` / `EP  -` | Halaman awal/akhir | Hanya jika benar-benar halaman |
| `DO  -` | DOI | DOI mentah tanpa `https://doi.org/` |
| `UR  -` | URL | Utamakan DOI URL atau landing page stabil |
| `SN  -` | ISSN/ISBN | Untuk jurnal, ISSN/e-ISSN sesuai konteks |
| `PB  -` | Penerbit | Jika tersedia |
| `AB  -` | Abstrak | Jika tersedia dan boleh digunakan |
| `KW  -` | Kata kunci | Ulangi untuk tiap kata/frasa jika cocok |
| `LA  -` | Bahasa | Jika tersedia |
| `ER  -` | Akhir record | Wajib |

Nomor artikel bukan halaman. Jangan memasukkan article number ke SP/EP seolah-olah page range; gunakan field yang didukung importer atau pertahankan dalam catatan/metadata tambahan.

## 4. Contoh artikel jurnal

```ris
TY  - JOUR
AU  - NamaBelakang, NamaDepan
AU  - NamaBelakangKedua, NamaDepanKedua
TI  - Contoh Judul Artikel
T2  - Nama Jurnal
PY  - 2025
VL  - 10
IS  - 2
SP  - 100
EP  - 115
DO  - 10.xxxx/xxxxx
UR  - https://doi.org/10.xxxx/xxxxx
SN  - 1234-5678
PB  - Nama Penerbit
AB  - Abstrak jika tersedia
KW  - Kata Kunci Satu
KW  - Kata Kunci Dua
LA  - English
ER  -
```

Contoh tersebut fiktif dan hanya menunjukkan struktur. Jangan mengekspor data fiktif sebagai referensi nyata.

## 5. Jenis sumber selain artikel

Pilih jenis RIS sesuai tipe bibliografi yang didukung dan dikenali Zotero, misalnya `BOOK`, `CHAP`, `CONF`, `THES`, `RPRT`, `CASE`, atau `STAT`. Pemetaan harus konservatif:
- buku → `BOOK`;
- bab buku → `CHAP`;
- prosiding/paper konferensi → `CONF` atau `CPAPER` sesuai struktur yang diperlukan;
- tesis/disertasi → `THES`;
- laporan institusi/PkM → `RPRT`;
- putusan pengadilan → `CASE` bila importer mengenalinya;
- peraturan/statute → `STAT` bila importer mengenalinya.

Uji record jenis non-jurnal pada salinan/test library sebelum batch besar. Jika Zotero mengimpor ke item type yang kurang tepat, perbaiki pemetaan atau berikan file bibliografi konservatif dan petunjuk koreksi.

## 6. Cek mutu file sebelum diberikan

- Jumlah `TY` sama dengan jumlah `ER`.
- Setiap record punya judul (`TI`) dan jenis (`TY`).
- Tidak ada field metadata rekaan.
- Semua penulis yang tersedia muncul dalam urutan benar.
- DOI tidak tertukar antarartikel dan dapat di-resolve bila dicantumkan.
- URL tidak rusak/terpotong.
- Tidak ada duplikasi DOI atau duplikasi jelas.
- Karakter UTF-8 (nama/diakritik) terbaca.
- Jumlah record sesuai jumlah referensi yang disetujui.

## 7. TXT

TXT berguna untuk arsip daftar pustaka, ringkasan verifikasi, atau daftar kutipan. TXT bukan format impor Zotero yang direkomendasikan. Untuk kebutuhan impor, gunakan RIS atau format standar lain yang didukung Zotero.
