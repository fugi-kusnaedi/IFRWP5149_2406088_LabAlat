# Laporan Singkat Pertemuan 8 - Class Diagram Desain

| Identitas | Isi |
|---|---|
| Nama | Fugi Kusnaedi / 2406088 |
| Sumber | Jobsheet Pertemuan 8, Tabel 8.2 - 8.5, dan checklist Bagian C.4 |
| Logbook terkait | `00_administrasi/P08_2406088_logbook_v01.md` |

## A. Produk yang dihasilkan

| Berkas | Isi |
|---|---|
| `04_model_analisis/P08/LAB/P08_2406088_LAB_class_v01.drawio` + `.png` | Package LabAlat berisi Peralatan, Peminjaman, Pengembalian, dua enumeration, association, dan composition |
| `04_model_analisis/P08/SIA/P08_2406088_SIA_class_v01.drawio` + `.png` | Package Akademik berisi Mahasiswa dan Nilai Mata Kuliah, enumeration StatusPublikasi, dan association 1 ke 0..* |

## B. Ringkasan keputusan desain

| Unsur | LAB | SIA |
|---|---|---|
| Visibility | Atribut `-`, method `+` pada seluruh class | Atribut `-`, method `+` pada kedua class |
| Tipe | `boolean`, `Date`, `String`, enumeration `KondisiPeralatan` dan `StatusPeminjaman` | `int`, `String`, enumeration `StatusPublikasi` |
| Relasi | Association Peminjaman - Peralatan (`1` - `0..*`), composition Peminjaman - Pengembalian (`1` - `0..1`) | Association Nilai Mata Kuliah - Mahasiswa (`0..*` - `1`) |
| Package | `LabAlat` | `Akademik` |
| Tata letak | Mengikuti Gambar 8.2: Pengembalian di bawah Peminjaman, composition vertikal, catatan dan enumeration di dalam package, legenda di bawah package | Gaya sama dengan LAB; jobsheet tidak memberi contoh SIA |
| Responsibility | Satu baris per class | Satu baris per class |
| Negatif | Tidak ada aggregation dan generalization class | KHS bukan class; Kalender Akademik keputusan terbuka |

## C. Temuan dan perbaikan

| No | Temuan | Perbaikan | Alasan |
|---|---|---|---|
| 1 | `nomorPengajuan` belum ada pada kandidat class P07 | Ditambahkan pada Peminjaman sebagai penambahan tahap desain | Tabel 5.1 langkah 6 dan Tabel 8.3 |
| 2 | Nilai status/kondisi berpotensi String bebas | Dibuat enumeration dengan nilai tetap dokumen | Tabel 8.2 |
| 3 | Sequence P07 memakai `Disetujui`, Tabel 8.2 menetapkan `Dipinjam` sebagai salah satu dari empat nilai | Enumeration mengikuti Tabel 8.2; perbedaan dicatat pada logbook | Checklist butir 2 |
| 4 | Aturan pengembalian dan responsibility belum tertulis | Ditambahkan baris aturan pada Peminjaman dan catatan responsibility tiap class | Langkah 2 dan checklist butir 9 |
| 5 | Alasan relasi/multiplisitas belum ada | Ditambahkan catatan association, composition, dan uji daur hidup | Checklist butir 5 dan 6 |

## D. Pemeriksaan checklist C.4

Sepuluh butir checklist diperiksa untuk kedua diagram dan dinyatakan terpenuhi:

1. Class tertelusur ke skenario dan sequence dengan nama sama persis.
2. Atribut hanya dari dokumen; status Peminjaman empat nilai, kondisi Peralatan tiga nilai.
3. Method sama dengan label pesan sequence P07.
4. Atribut private, method public.
5. Association dan composition benar jenis serta arah, alasan composition tertulis.
6. Multiplisitas setiap ujung terisi beserta alasan.
7. Tidak ada generalization class.
8. Bukti Pengajuan, Laporan Peminjaman, dan KHS bukan kotak class.
9. Package LabAlat/Akademik dan responsibility tiap class ada.
10. Nama berkas P08 dan ekspor PNG lengkap.

## E. Status berkas

| Berkas | Status |
|---|---|
| `04_model_analisis/P08/LAB/P08_2406088_LAB_class_v01.drawio` + `.png` | OK |
| `04_model_analisis/P08/SIA/P08_2406088_SIA_class_v01.drawio` + `.png` | OK |
| `00_administrasi/P08_2406088_logbook_v01.md` | OK |
| `06_laporan/P08_2406088_laporan_singkat_v01.md` | OK |

Catatan: berkas pembanding Lampiran tidak tersedia, sehingga pemeriksaan dilakukan terhadap Tabel 8.2 - 8.5 dan checklist Bagian C.4.

## F. Catatan tinjauan jobsheet Pertemuan 8 (15-12-2026)

Setelah jobsheet `1796171606Jobsheet Praktikum Pertemuan 8 (2).pdf` diperoleh, v01 LAB dan SIA diperiksa terhadap Tabel 8.2, 8.3, 8.4, 8.5, 9.5, Langkah 1-6, dan checklist C.4.

| Kelas | Keputusan |
|---|---|
| LAB v01 | Sesuai: tiga class, atribut 3/2/2, method 5/2/1, status empat nilai, kondisi tiga nilai, association 1 - 0..*, composition 1 - 0..1, tanpa aggregation dan tanpa generalization class, package LabAlat, responsibility, nama berkas dan PNG lengkap |
| SIA v01 | Sesuai Tabel 9.5: dua class, atribut dan method sesuai, association 1 - 0..*, package Akademik, responsibility, KHS bukan class, Kalender Akademik terbuka |
| Usulan v02 | Tidak dipakai: penambahan atribut identitas, data pengajuan, dan nilai `Disetujui` bertentangan dengan Tabel 8.3, Tabel 8.2, dan checklist butir 2. Disimpan di luar folder unggahan untuk referensi |

Kesimpulan: artefak pengumpulan sudah sesuai dengan instruksi jobsheet; revisi tambahan tidak diperlukan dan tidak dikumpulkan.
