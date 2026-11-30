## 1. LAB-UC03 Ajukan Peminjaman (Tabel 5.1) -> P07_2406126_LAB_sequence_peminjaman_v01
Peserta: Peminjam, :Sistem Peminjaman, :Peminjaman, :Peralatan. Berkas tahap: tahap/..._tahap1_v01 dan ..._tahap2_v01.

| Langkah skenario | Pesan | Pengirim ke penerima | Tahap |
|---|---|---|---|
| 1 | 1. memilih peralatan yang akan dipinjam | Peminjam ke :Sistem Peminjaman | 1 |
| 2 (include LAB-UC04) | 2. periksaKetersediaan() di dalam fragmen ref Periksa Ketersediaan (LAB-UC04) | :Sistem Peminjaman ke :Peralatan | 1, ref di tahap 2, balasan "status tersedia" di tahap 3 |
| 7, 8 | alt [peralatan tersedia] kosong / [peralatan tidak tersedia] menampilkan pesan peralatan tidak tersedia | :Sistem Peminjaman ke Peminjam | 2 |
| 3 | 3. mengisi tanggal pinjam, tanggal rencana kembali, dan keperluan peminjaman | Peminjam ke :Sistem Peminjaman | 1 |
| 4 | 4. memeriksa kelengkapan isian (pesan ke diri sendiri) | :Sistem Peminjaman | 1 |
| 4 lanjutan, 9, 10 | alt [isian lengkap] 5. menampilkan ringkasan pengajuan / [isian tidak lengkap] menampilkan pesan isian belum lengkap | :Sistem Peminjaman ke Peminjam | 1 dan 2 |
| 5 | 6. mengirim pengajuan | Peminjam ke :Sistem Peminjaman | 1 |
| 6 | 7. ajukan(): menyimpan pengajuan dengan status Menunggu Keputusan; balasan nomor pengajuan | :Sistem Peminjaman ke :Peminjaman | 1, balasan tahap 3 |
| 6 lanjutan | 8. menampilkan nomor pengajuan | :Sistem Peminjaman ke Peminjam | 1 |
| 11, 12 (extend LAB-UC05) | opt [mahasiswa memilih cetak], extension point Bukti pengajuan tersedia: 9. memilih cetak bukti pengajuan, 10. menampilkan bukti pengajuan dengan nomor pengajuan | Peminjam ke sistem, sistem ke Peminjam | 3 |

## 2. LAB-UC11 Catat Pengembalian Peralatan (Tabel 5.12 dan 5.13) -> P07_2406126_LAB_sequence_pengembalian_v01
Peserta: Petugas Laboratorium, :Sistem Peminjaman, :Pengembalian, :Peminjaman, :Peralatan.

| Langkah skenario | Pesan |
|---|---|
| 1 | 1. memilih peminjaman yang akan dikembalikan |
| 2 | 2. menampilkan data peminjaman terpilih dan statusnya |
| 3 | 3. mengonfirmasi alat yang kembali dan jumlahnya |
| 4 | 4. menampung konfirmasi petugas (pesan ke diri sendiri) |
| 15, 16 | alt [jumlah alat sesuai] kosong / [jumlah alat tidak sesuai] meminta petugas memeriksa kembali isian |
| 5 | 5. memeriksa status peminjaman harus Dipinjam (ke diri sendiri) |
| 11, 12 | alt [status Dipinjam] kosong / [status bukan Dipinjam] menolak pencatatan dan menampilkan status saat ini |
| 6 (include LAB-UC12) | fragmen ref Periksa Kondisi Peralatan (LAB-UC12): 6. periksaKondisi() ke :Peralatan, balasan nilai kondisi |
| 13, 14 | alt [kondisi Baik] kosong / [kondisi Rusak Ringan atau Rusak Berat] menandai kondisi pada data peralatan; pengembalian tetap dicatat tanpa denda |
| 7 | 7. menyimpan pencatatan pengembalian |
| 8 | 8. catatPengembalian() ke :Pengembalian, lalu 9. mengubah status peminjaman menjadi Selesai ke :Peminjaman |
| 9, 10 | 10. menampilkan ringkasan pengembalian (langkah 9 "melihat konfirmasi" bersifat pasif, digabung dengan pesan 10) |

## 3. LAB-UC06 Proses Keputusan Peminjaman (Tabel 5.10) -> P07_2406126_LAB_sequence_keputusan_v01
Peserta: Petugas Laboratorium, :Sistem Peminjaman, :Peminjaman.

| Langkah skenario | Pesan |
|---|---|
| 1 | 1. membuka daftar pengajuan yang berstatus Menunggu Keputusan |
| 2, 7, 8 | 2. mengambil daftar pengajuan (ke :Peminjaman, balasan daftar); alt [pengajuan ditemukan...] 3. menampilkan daftar / [tidak ditemukan atau status sudah berubah] menampilkan pesan tidak dapat diproses |
| 3 | 4. memilih pengajuan dan menetapkan keputusan |
| 4, 5, 6 | alt [petugas menyetujui] 5. prosesKeputusan() status Disetujui, 6. konfirmasi persetujuan / [petugas menolak] prosesKeputusan() status Ditolak, konfirmasi penolakan |

## 4. SIA-UC08 dan SIA-UC09 (skenario P5 milik Anda + Tabel 7.3) -> P07_2406126_SIA_sequence_v01
Peserta: Dosen, :Sistem Hasil Studi, :Nilai Mata Kuliah, Admin Akademik, Mahasiswa. KHS tidak digambar sebagai lifeline.

| Sumber | Pesan |
|---|---|
| UC08 langkah 1-5 | 1 sampai 5: membuka fungsi, daftar mata kuliah diampu, memilih mata kuliah, daftar mahasiswa beserta isian nilai, mengisi nilai |
| UC08 langkah 6, 11, 12 | 6. memeriksa rentang nilai ke :Nilai Mata Kuliah; alt [dalam rentang sah] kosong / [di luar rentang sah] menolak nilai dan tidak menyimpan |
| UC08 langkah 7, 8 | 7. menyimpan nilai; 8. inputNilai() status Belum Dipublikasikan; 9. konfirmasi penyimpanan |
| Tabel 7.3 (bukan dari P5) | 10. memeriksa dan mengesahkan nilai (Admin Akademik); 11. publikasikan() status Dipublikasikan; 12. mengirim pemberitahuan hasil studi ke Mahasiswa |
| UC09 langkah 1-4, 5, 6 | 13 sampai 16: membuka fungsi, daftar semester, memilih semester, mengambil nilai semester; alt [sudah dipublikasikan] 17. menampilkan KHS (mata kuliah, nilai, indeks prestasi) / [belum dipublikasikan] menampilkan pesan nilai belum tersedia |

## 5. Hal yang WAJIB Anda periksa sendiri
1. Method dari kompartemen class. Berkas kandidat class Pertemuan 7 (perangkat pendamping) tidak ada pada berkas yang Anda kirim. Method yang saya pakai hanya yang disebut jobsheet: periksaKetersediaan() dan periksaKondisi() pada Peralatan; ajukan() dan prosesKeputusan() pada Peminjaman; catatPengembalian() pada Pengembalian; inputNilai() dan publikasikan() pada Nilai Mata Kuliah. Pesan berikut ditulis sebagai frasa kerja TANPA tanda kurung karena nama method-nya tidak saya ketahui: "mengambil daftar pengajuan" (ke :Peminjaman), "mengubah status peminjaman menjadi Selesai" (ke :Peminjaman), "menandai kondisi ... pada data peralatan" (ke :Peralatan), "memeriksa rentang nilai" dan "mengambil nilai semester" (ke :Nilai Mata Kuliah). Cocokkan dengan kompartemen method di diagram class Anda, lalu ganti dengan nama method sebenarnya (pelanggaran Indikator 6.3 bila method tidak ada).
2. Activity SIA Pertemuan 6 tidak ada pada berkas yang tersedia bagi saya. Bagian pengesahan dan publikasi (pesan 10 sampai 12) saya ambil dari Tabel 7.3 jobsheet; sesuaikan dengan activity P6 milik Anda.
3. Cabang alternatif UC08 "dosen bukan pengampu" (langkah 9/10) dan "penyimpanan gagal" (13/14) tidak digambar karena Tabel 7.3 hanya mewajibkan dua fragmen alt (nilai di luar rentang dan semester belum dipublikasikan), dan daftar mata kuliah sudah hanya berisi mata kuliah yang diampu. Tambahkan bila asisten mengharapkannya.
4. Berkas .drawio belum saya buka di aplikasi draw.io; tata letak dihitung dari koordinat. Buka, rapikan bila ada teks yang menumpuk, lalu ekspor ulang PNG dengan versi yang sama.
5. Berkas pembanding pada paket Lampiran tidak tersedia, jadi perbandingan LAB-UC11 dan LAB-UC06 dengan berkas pembanding belum dilakukan.
