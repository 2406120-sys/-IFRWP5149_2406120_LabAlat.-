## Deskripsi
Dokumen ini disusun sebagai bentuk evaluasi, verifikasi, dan peninjauan kritis (*review*) terhadap hasil pemodelan **Sequence Diagram** pada Pertemuan 7 (Jobsheet Pertemuan 8). Pemodelan interaksi pada pertemuan ini diturunkan secara langsung dari urutan langkah **Skenario Use Case (Pertemuan 5)** serta **Kandidat Class (Pertemuan 7)** untuk memetakan kolaborasi antarobjek, urutan pengiriman pesan (*message*), pesan balasan (*return message*), masa aktif objek (*activation bar*), serta fragmen interaksi terpadu (*combined fragment* `ref`, `alt`, dan `opt`).

Fokus peninjauan mencakup dua studi kasus:
1. **Studi Kasus Terbimbing & Latihan Lanjutan (LAB):** Peninjauan 3 Sequence Diagram untuk 3 Use Case utama pada Sistem Informasi Peminjaman dan Pengembalian Peralatan Laboratorium Kampus (`LAB-UC03 Ajukan Peminjaman`, `LAB-UC11 Catat Pengembalian Peralatan`, dan `LAB-UC06 Proses Keputusan Peminjaman`), termasuk penyusunan logbook perbaikan pada tugas mandiri `LAB-UC06`.
2. **Tugas Praktik Mandiri (SIA):** Peninjauan Sequence Diagram Sistem Informasi Akademik yang mengintegrasikan alur `SIA-UC08 Input Nilai Mata Kuliah` sampai `SIA-UC09 Lihat KHS` menggunakan 5 *lifeline* (aktor dan objek), pemanggilan method kandidat class (`inputNilai()` dan `publikasikan()`), serta fragmen percabangan `alt`.

Evaluasi ini bertujuan untuk memastikan kepatuhan model terhadap standar **OMG UML 2.5.1**, kesesuaian method dengan kompartemen kandidat class (Indikator 6.3), serta keterlacakan (*traceability*) dari tabel skenario Pertemuan 5 ke pesan interaksi Pertemuan 7.

## Hasil Analisis

| No | Aspek Review | Temuan / Kondisi Model Pertemuan 7 | Perbaikan / Action Item | Kepatuhan Aturan Jobsheet & Notasi UML | Status Review |
|:--:|:---|:---|:---|:---|:--:|
| **1** | **Penamaan Lifeline (Aktor vs Objek)** | Setiap diagram memuat aktor tanpa titik dua dan objek dengan tanda titik dua persis seperti kandidat class (misalnya `:Peminjaman`, `:Peralatan`, `:Pengembalian`). | Memastikan penulisan nama objek tidak menyimpang dari kandidat class dan dokumen keluaran (seperti KHS dan bukti pengajuan) tidak dijadikan lifeline. | Sesuai Aturan OMG UML 2.5.1 & Indikator 6.1. | **VERIFIED** |
| **2** | **Urutan Pesan & Keterlacakan** | Seluruh pesan disusun berurutan dari atas ke bawah mengikuti nomor langkah pada tabel skenario Pertemuan 5. | Memastikan tidak ada pesan balasan atau pesan lanjutan yang mendahului pesan pemicunya, termasuk perbaikan arah panah nomor 8 pada `LAB-UC03`. | Urutan Interaksi Valid. | **VERIFIED** |
| **3** | **Jenis Pesan (Sinkron & Balasan)** | Pesan panggilan digambar dengan garis utuh berpanah penuh; pesan balasan digambar dengan garis putus-putus berpanah terbuka. | Menempatkan pesan balasan tepat pada titik hasil tersedia (seperti status ketersediaan, nomor pengajuan, atau konfirmasi simpan). | Notasi Message & Return Valid. | **VERIFIED** |
| **4** | **Rentang Activation Bar** | Kotak tipis *activation bar* menempel tepat pada *lifeline* penerima panggilan selama proses berlangsung. | Membuka *activation bar* saat pesan masuk diterima dan menutupnya tepat saat pesan balasan dikirimkan kembali. | Sesuai Execution Specification UML. | **VERIFIED** |
| **5** | **Konsistensi Method Kandidat Class** | Setiap pemanggilan fungsi pada objek domain merujuk pada method yang tersedia di kompartemen method kandidat class. | Memastikan `periksaKetersediaan()`, `periksaKondisi()`, `ajukan()`, `prosesKeputusan()`, `catatPengembalian()`, `inputNilai()`, dan `publikasikan()` tertulis tepat. | Sesuai Indikator 6.3. | **VERIFIED** |
| **6** | **Fragmen Interaksi (`ref`, `alt`, `opt`)** | Relasi *include* memakai `ref`, cabang *alternative* memakai `alt` dengan 2 operand ber-*guard* `[...]`, dan *extend* memakai `opt`. | Memperbaiki duplikasi *guard* pada `LAB-UC11` menjadi `[status != Dipinjam]` serta merapikan posisi *guard* dan *extension point* pada `LAB-UC03`. | Pemetaan Fragmen UML 2.5.1 Valid. | **VERIFIED** |
| **7** | **Kelengkapan Berkas & Logbook** | Seluruh diagram diekspor ke pasangan `.drawio` dan `.png` pada folder `04_model_analisis/P07/` disertai logbook perbaikan. | Melengkapi ekspor `.png` pada `LAB-UC06` dan menyusun logbook perbandingan terhadap berkas pembanding lampiran. | Kelengkapan Deliverable Valid. | **VERIFIED** |

## Penjelasan Hasil Analisis

### 1. Penentuan Peserta Lifeline dan Objek Antarmuka
- **Analisis Teoritis & Aturan:** Lifeline pada Sequence Diagram terbagi menjadi aktor (pihak luar tanpa titik dua) dan objek sistem/domain (diawali titik dua diikuti nama kandidat class). Dokumen keluaran hasil baca tidak boleh dimodelkan sebagai lifeline.
- **Hasil Evaluasi:**
  - Pada kasus **LAB**, diagram memisahkan peran aktor (`Peminjam` pada `LAB-UC03`; `Petugas Laboratorium` pada `LAB-UC06` dan `LAB-UC11`), objek antarmuka (`:Sistem Peminjaman`), serta objek domain (`:Peminjaman`, `:Peralatan`, dan `:Pengembalian`) secara konsisten.
  - Pada kasus **SIA**, diagram menggunakan 5 peserta wajib (`Dosen`, `:Sistem Hasil Studi`, `:Nilai Mata Kuliah`, `Admin Akademik`, dan `Mahasiswa`), sedangkan KHS dan bukti pengajuan ditampilkan sebagai pesan hasil kepada aktor.

### 2. Kesesuaian Pesan Sinkron, Pesan Balasan, dan Activation Bar
- **Analisis Teoritis & Aturan:** Setiap langkah pada kolom *Kegiatan* menjadi pesan dari aktor ke antarmuka, sedangkan langkah pada kolom *Respon sistem* menjadi pesan ke objek domain atau pesan balasan hasil kepada pengirim.
- **Hasil Evaluasi:**
  - Pada `LAB-UC03 Ajukan Peminjaman`, pesan internal pemeriksaan kelengkapan data dimodelkan sebagai pesan ke diri sendiri (*self-message*) pada `:Sistem Peminjaman` sebelum masuk ke percabangan validasi isian.
  - Pada seluruh diagram, pesan balasan putus-putus berpanah terbuka hanya diletakkan saat objek domain mengembalikan nilai/status (seperti daftar pengajuan `Menunggu Keputusan`, hasil pemeriksaan kondisi, dan konfirmasi publikasi nilai).

### 3. Kebenaran Fragmen Interaksi (`ref`, `alt`, dan `opt`)
- **Analisis Teoritis & Aturan:** Combined fragment digunakan untuk memodelkan alur rujukan (*include*), percabangan kondisi (*alternative*), dan perilaku opsional (*extend*) sesuai kaidah OMG UML 2.5.1.
- **Hasil Evaluasi:**
  - **Fragmen `ref`:** Digunakan pada `LAB-UC03` untuk merujuk `Periksa Ketersediaan (LAB-UC04)` dan pada `LAB-UC11` untuk merujuk `Periksa Kondisi Peralatan (LAB-UC12)` tanpa menyalin ulang langkah internal use case rujukan.
  - **Fragmen `alt`:** Menerapkan dua operand dengan *guard* dalam kurung siku `[...]` yang saling meniadakan, seperti `[petugas menyetujui]` dan `[petugas menolak]` pada `LAB-UC06`, kondisi peralatan `[kondisi == Baik]` dan `[kondisi == Rusak Ringan atau Rusak Berat]` pada `LAB-UC11`, serta validasi rentang nilai dan status publikasi semester pada `SIA`.
  - **Fragmen `opt`:** Digunakan pada `LAB-UC03` dengan *condition* `[mahasiswa memilih cetak]` dan *extension point* `Bukti pengajuan tersedia` untuk memodelkan relasi *extend* `LAB-UC05 Cetak Bukti Pengajuan`.

### 4. Keterlacakan Method terhadap Kandidat Class
- **Analisis Teoritis & Aturan:** Nama method yang dipanggil pada label pesan wajib terdefinisi pada kompartemen method class tujuan di diagram kandidat class Pertemuan 7.
- **Hasil Evaluasi:**
  - Seluruh panggilan operasional pada objek domain telah terverifikasi: `periksaKetersediaan()` dan `periksaKondisi()` pada `:Peralatan`; `ajukan()` dan `prosesKeputusan()` pada `:Peminjaman`; `catatPengembalian()` pada `:Pengembalian`; serta `inputNilai()` dan `publikasikan()` pada `:Nilai Mata Kuliah`.

## Tabel Keterlacakan Sequence Diagram (Traceability Matrix)

| Nama Berkas Sequence | Use Case Utama / Skenario Acuan | Peserta Lifeline (Aktor & Objek) | Elemen Spesifik (`ref` / `alt` / `opt` / Method) | Status |
|:---|:---|:---|:---|:--:|
| **P07_2406120_LAB_sequence_peminjaman_v01** | LAB-UC03 Ajukan Peminjaman (Tabel 5.1) | `Peminjam`, `:Sistem Peminjaman`, `:Peminjaman`, `:Peralatan` | `ref` `LAB-UC04`, `alt` Ketersediaan & Isian, `opt` `LAB-UC05`, method `periksaKetersediaan()`, `ajukan()`. | **MATCHED** |
| **P07_2406120_LAB_sequence_pengembalian_v01** | LAB-UC11 Catat Pengembalian Peralatan (Tabel 5.12 & 5.13) | `Petugas Laboratorium`, `:Sistem Peminjaman`, `:Pengembalian`, `:Peminjaman`, `:Peralatan` | `ref` `LAB-UC12`, `alt` Status Dipinjam & Kondisi Rusak, method `periksaKondisi()`, `catatPengembalian()`. | **MATCHED** |
| **P07_2406120_LAB_sequence_keputusan_v01** | LAB-UC06 Proses Keputusan Peminjaman (Tabel 5.10) | `Petugas Laboratorium`, `:Sistem Peminjaman`, `:Peminjaman` | `alt` Validasi Status Pengajuan, `alt` Keputusan (`[petugas menyetujui]` / `[petugas menolak]`), method `prosesKeputusan()`. | **MATCHED** |
| **P07_2406120_SIA_sequence_v01** | SIA-UC08 (Input Nilai) s.d. SIA-UC09 (Lihat KHS) | `Dosen`, `:Sistem Hasil Studi`, `:Nilai Mata Kuliah`, `Admin Akademik`, `Mahasiswa` | `alt` Rentang Nilai Sah, Pengesahan & Publikasi, `alt` Status Publikasi Semester, method `inputNilai()`, `publikasikan()`. | **MATCHED** |

## Logbook Perbaikan Mandiri (`LAB-UC06 Proses Keputusan Peminjaman`)

| No | Bagian / Elemen Diagram | Kondisi Awal (Gambar Mandiri) | Acuan Berkas Pembanding & Checklist C.4 | Tindakan Perbaikan yang Dilakukan |
|:--:|:---|:---|:---|:---|
| **1** | **Lifeline & Nama Objek** | Menggunakan peserta `Petugas Laboratorium`, `:Sistem Peminjaman`, dan `:Peminjaman`. | Sesuai baris aktor Tabel 5.10 dan kandidat class Pertemuan 7 dengan tanda titik dua. | Mempertahankan penamaan lifeline dan memastikan tidak ada lifeline tambahan di luar kandidat class. |
| **2** | **Pengambilan Daftar Pengajuan** | Mengambil daftar pengajuan dari `:Peminjaman` untuk ditampilkan ke petugas. | Label pesan harus menyebut status secara eksplisit (`Menunggu Keputusan`). | Menegaskan keterangan status `Menunggu Keputusan` pada pesan pengambilan dan penampilan daftar. |
| **3** | **Fragmen `alt` Validasi Status** | Hanya memodelkan alur normal saat pengajuan ditemukan. | Wajib memuat operand alternatif `[pengajuan tidak ditemukan / status sudah berubah]`. | Menambahkan fragmen `alt` dengan dua operand ber-*guard* saling lepas sebelum input keputusan. |
| **4** | **Fragmen `alt` Keputusan & Method** | Mengubah status pengajuan menjadi disetujui atau ditolak. | Operand `[petugas menyetujui]` dan `[petugas menolak]` wajib memanggil `prosesKeputusan()`. | Melengkapi kedua operand dengan pemanggilan `prosesKeputusan()` dan perubahan status eksplisit (`Disetujui` / `Ditolak`). |
| **5** | **Activation Bar & Pesan Balasan** | Beberapa pesan konfirmasi belum memiliki panah balasan putus-putus dari `:Peminjaman`. | Pesan balasan digambar garis putus-putus berpanah terbuka saat hasil tersedia. | Menambahkan panah balasan putus-putus dan menyesuaikan panjang *activation bar* pada `:Peminjaman`. |

## Kesimpulan
Berdasarkan hasil pengujian, verifikasi, dan peninjauan komprehensif terhadap seluruh artefak Sequence Diagram Pertemuan 7:

1. **Kepatuhan Spesifikasi Notasi UML 2.5.1:** Seluruh unsur interaksi (*lifeline*, *activation bar*, pesan sinkron, pesan balasan putus-putus berpanah terbuka, serta fragmen `ref`, `alt`, dan `opt`) telah diterapkan sesuai kaidah OMG UML 2.5.1 dan checklist penilaian Bagian C.4.
2. **Konsistensi terhadap Kandidat Class & Skenario:** Seluruh objek dan pemanggilan method pada ketiga Sequence Diagram LAB dan satu Sequence Diagram SIA selaras dengan kompartemen kandidat class Pertemuan 7 serta urutan langkah tabel skenario Pertemuan 5.
3. **Kesiapan Unggah Deliverable:** Seluruh berkas `.drawio` beserta ekspor `.png` pada folder `04_model_analisis/P07/LAB` dan `04_model_analisis/P07/SIA`, metadata artefak `P07_metadata_artefak_v01.md`, serta logbook perbaikan mandiri telah diverifikasi dan siap diunggah ke LMS.