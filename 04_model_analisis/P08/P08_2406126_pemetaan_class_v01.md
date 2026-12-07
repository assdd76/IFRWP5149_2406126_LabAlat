Pemetaan class diagram desain (Pertemuan 8)

## LAB (package LabAlat) -> P08_2406126_LAB_class_v01
| Class | Atribut | Method | Jejak |
|---|---|---|---|
| Peralatan | - ketersediaan: boolean; - kondisi: KondisiPeralatan; - keadaan: boolean | + tambah(): void; + ubah(): void; + hapus(): void; + periksaKetersediaan(): boolean; + periksaKondisi(): KondisiPeralatan | Tabel 7.2 P7; sequence P7 |
| Peminjaman | - nomorPengajuan: String (penambahan tahap desain, Tabel 5.1 langkah 6); - status: StatusPeminjaman | + ajukan(): void; + prosesKeputusan(): void; aturan: pengembalian hanya bila status Dipinjam, berakhir Selesai | Tabel 7.2 P7; Tabel 5.1; sequence peminjaman dan keputusan |
| Pengembalian | - tanggalKembali: Date; - kondisiSaatKembali: KondisiPeralatan | + catatPengembalian(): void | Tabel 7.2 P7; sequence pengembalian |
Enumeration: StatusPeminjaman (Menunggu Keputusan, Ditolak, Dipinjam, Selesai); KondisiPeralatan (Baik, Rusak Ringan, Rusak Berat).

| Relasi | Jenis | Multiplisitas | Alasan |
|---|---|---|---|
| Peminjaman ke Peralatan | Association "merujuk peralatan yang dipinjam" | 1 di ujung Peralatan, 0..* di ujung Peminjaman | Satu pengajuan menyebut satu peralatan (Tabel 5.1 langkah 1, 2, 6); satu peralatan bisa dipinjam berkali-kali sepanjang waktu |
| Peminjaman ke Pengembalian | Composition "mencatat pengembalian dari" | 1 di ujung Peminjaman, 0..1 di ujung Pengembalian | Uji daur hidup: Pengembalian tidak bermakna tanpa Peminjaman; paling banyak satu per peminjaman |
Aggregation dan generalization class tidak ada pada LAB (alasan ada di catatan diagram).

## SIA (package Akademik) -> P08_2406126_SIA_class_v01
| Class | Atribut | Method |
|---|---|---|
| Mahasiswa | - nim: String; - nama: String; - programStudi: String | + tambah(): void; + ubah(): void; + hapus(): void |
| Nilai Mata Kuliah | - nilai: int; - statusPublikasi: StatusPublikasi | + inputNilai(nilai: int): void; + publikasikan(): void |
Enumeration StatusPublikasi: Belum Terpublikasi, Terpublikasi. Association "nilai milik mahasiswa": 1 di ujung Mahasiswa, 0..* di ujung Nilai Mata Kuliah. KHS bukan class; Kalender Akademik keputusan terbuka.

## Hal yang WAJIB Anda periksa sendiri
1. Multiplisitas LAB (1 dan 0..*, 1 dan 0..1) adalah angka CONTOH dari jobsheet. Langkah 3 dan checklist meminta konsisten dengan keputusan multiplisitas Pertemuan 7 MILIK ANDA. Berkas P7 class Anda tidak saya punya; bila keputusan Anda berbeda dan beralasan, ubah angka serta catatan alasannya.
2. Atribut Mahasiswa (nim, nama, programStudi) saya ambil dari skenario SIA-UC11 langkah 3 tulisan Anda di Pertemuan 5, karena jobsheet menyatakan rincian tidak disebut dokumen P4. Sesuaikan bila skenario Anda berbeda.
3. Method pada P7 yang tadinya tanpa tanda kurung (mengambil daftar pengajuan, mengubah status menjadi Selesai, dst.) tidak muncul sebagai method di class diagram ini, sesuai daftar method jobsheet. Pastikan sequence P7 Anda memakai hanya method yang ada di sini.
4. Berkas .drawio belum saya buka di aplikasi draw.io; rapikan bila ada teks menumpuk lalu ekspor ulang PNG dengan versi sama.
5. Berkas pembanding Lampiran tidak tersedia; perbandingan tahap 1, 2, 3 belum dilakukan.
