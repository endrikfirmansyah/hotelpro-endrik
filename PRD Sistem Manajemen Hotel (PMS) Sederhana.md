# PRD Sistem Manajemen Hotel (PMS) Sederhana

Dec 14, 2026 · @end

Sistem yang dibangun adalah aplikasi web front office untuk satu hotel 40 kamar: reservasi, penetapan kamar, check-in, folio, night audit, check-out, status kamar housekeeping, dan laporan pendapatan harian.

Dokumen ini sekaligus perintah ke Claude. Setiap aturan bisnis (BR-xx) wajib dipatuhi, setiap skenario uji (UJ-xx) wajib lulus, dan apa pun yang tidak tertulis di sini tidak dibangun. Bila ada hal yang ambigu, Claude bertanya dulu, bukan menebak.

**Konvensi:** semua uang dalam rupiah bilangan bulat; tanggal memakai tanggal bisnis hotel (lihat night audit); "malam" = tanggal menginap, dari tanggal check-in sampai sehari sebelum tanggal check-out.

## 1. Latar belakang

Hotel Arunika (contoh fiktif) adalah hotel bisnis bintang 3 dengan 40 kamar di pusat kota provinsi. Saat ini reservasi dicatat di buku dan Excel, tagihan dihitung manual, dan status kamar disampaikan lewat HT.

| Tipe kamar | Jumlah | Nomor kamar | Kapasitas maks (orang) | Tarif BAR room only per malam |
| --- | --- | --- | --- | --- |
| Standard | 24 | 101–112, 201–212 | 2 | Rp500.000 |
| Deluxe | 12 | 301–312 | 3 | Rp750.000 |
| Suite | 4 | 401–404 | 4 | Rp1.250.000 |

**Jenis tamu:**

- Tamu bisnis dan karyawan perusahaan, umumnya hari kerja, 1–3 malam, membayar sendiri lalu klaim ke kantornya.
- Keluarga dan wisatawan domestik, umumnya akhir pekan dan musim liburan.
- Tamu walk-in yang datang tanpa reservasi.

Semua reservasi masuk lewat telepon, WhatsApp, atau langsung ke meja depan, lalu dimasukkan resepsionis ke sistem.

**Masalah yang ingin diselesaikan:**

- Kamar yang sama terjual ke dua tamu pada malam yang sama, karena buku dan Excel tidak saling terhubung.
- Tagihan sering salah hitung, terutama service 10% dan PBJT 10%, dan koreksi tidak meninggalkan jejak.
- Resepsionis tidak tahu kamar mana yang sudah bersih, sehingga tamu menunggu saat check-in.
- Akuntansi menyusun laporan pendapatan harian secara manual dari kuitansi.

**Tujuan terukur:** nol kamar terpakai ganda, total folio selalu sama dengan hitungan aturan BR-15, dan laporan pendapatan harian tersedia langsung setelah night audit.

## 2. Pengguna dan perannya

Setiap akun punya tepat satu peran. Hak akses diperiksa di server, bukan hanya dengan menyembunyikan tombol: permintaan langsung ke API tanpa hak harus ditolak.

| Peran | Tugas utama di sistem |
| --- | --- |
| Resepsionis | Reservasi, penetapan kamar, check-in, posting biaya, terima pembayaran, check-out, night audit |
| Housekeeping | Melihat papan status kamar dan mengubah kamar Kotor menjadi Bersih |
| Manajer | Semua hak resepsionis, plus data master, tarif, void, refund, Out of Order, akun pengguna |
| Akuntansi | Membaca folio dan laporan, mengekspor CSV; tidak mengubah data transaksi |

**Matriks hak akses** (Ya = boleh, — = ditolak):

| Aksi | Resepsionis | Housekeeping | Manajer | Akuntansi |
| --- | --- | --- | --- | --- |
| Lihat ketersediaan dan daftar reservasi | Ya | — | Ya | Ya |
| Buat, ubah, konfirmasi reservasi | Ya | — | Ya | — |
| Batalkan reservasi | Ya | — | Ya | — |
| Tetapkan kamar fisik, check-in, check-out | Ya | — | Ya | — |
| Posting biaya tambahan, terima pembayaran | Ya | — | Ya | — |
| Void posting, catat refund | — | — | Ya | — |
| Jalankan night audit | Ya | — | Ya | — |
| Lihat papan status kamar | Ya | Ya | Ya | — |
| Ubah status kamar Kotor → Bersih | — | Ya | Ya | — |
| Set atau lepas Out of Order | — | — | Ya | — |
| Kelola tipe kamar, kamar, rate plan, tarif, persentase service dan PBJT | — | — | Ya | — |
| Lihat folio semua tamu | Ya | — | Ya | Ya |
| Laporan pendapatan harian dan ekspor CSV | — | — | Ya | Ya |
| Kelola akun pengguna | — | — | Ya | — |

Setiap perubahan data dicatat di log audit: siapa, kapan, objek apa, nilai sebelum dan sesudah.

## 3. Alur bisnis utama

Satu reservasi melewati status Tentatif → Terkonfirmasi → Check-in → Check-out, atau berakhir di Batal atau No-show.

1. **Cek ketersediaan.** Resepsionis memasukkan tanggal check-in dan check-out. Sistem menampilkan jumlah kamar tersedia per tipe untuk setiap malam, beserta tarif tiap rate plan.
2. **Buat reservasi (status Tentatif).** Resepsionis memilih atau mengisi data tamu, tipe kamar, rate plan, jumlah tamu, dan tanggal. Sistem membuat kode reservasi dan satu baris Malam Reservasi per malam, dengan harga disalin dari tabel tarif.
3. **Konfirmasi (Tentatif → Terkonfirmasi).** Dilakukan setelah tamu memberi garansi, misalnya bukti transfer deposit atau persetujuan via WhatsApp, dicatat sebagai teks. Tamu walk-in dibuatkan reservasi lalu langsung dikonfirmasi.
4. **Tetapkan kamar fisik.** Boleh kapan saja sebelum check-in. Sistem hanya menawarkan kamar dengan tipe yang sama, tidak Out of Order, dan kosong pada semua malam reservasi.
5. **Check-in (Terkonfirmasi → Check-in).** Hanya pada tanggal kedatangan, dengan kamar berstatus Bersih. Sistem membuka folio. Deposit yang sudah diterima dicatat sebagai posting Pembayaran.
6. **Selama menginap.** Resepsionis memposting biaya tambahan (laundry, minibar, makanan diantar ke kamar). Sistem menambahkan service dan PBJT secara otomatis.
7. **Night audit (sekali per tanggal bisnis).** Untuk tanggal bisnis D, sistem: (a) memposting kamar, service, dan PBJT malam D ke folio setiap reservasi berstatus Check-in; (b) mengubah reservasi Terkonfirmasi dengan tanggal kedatangan D yang belum check-in menjadi No-show; (c) membuat laporan pendapatan harian D; (d) memajukan tanggal bisnis menjadi D + 1.
8. **Check-out (Check-in → Check-out).** Pada tanggal check-out, resepsionis menampilkan folio dan menerima pelunasan. Sistem menolak check-out bila saldo folio bukan 0. Setelah check-out, kamar otomatis berstatus Kotor.
9. **Housekeeping.** Petugas membersihkan kamar dan mengubah statusnya Kotor → Bersih. Kamar siap ditetapkan untuk tamu berikutnya.
10. **Pembatalan.** Sebelum check-in, resepsionis dapat membatalkan reservasi dengan alasan wajib. Ketersediaan malam-malam itu kembali.
11. **Pemeriksaan akuntansi.** Akuntansi membaca laporan pendapatan harian dan mengekspornya ke CSV.

&#91;embedded content: Diagram status reservasi · 6 status, 5 aksi\]

Setiap panah adalah satu aksi yang boleh; aksi lain ditolak (BR-09 sampai BR-14). No-show hanya dibuat oleh night audit, bukan dipilih manual.

## 4. Data yang dikelola

Sembilan objek inti, ditambah Pengguna, Pengaturan, dan Log Audit. Semua nilai uang disimpan sebagai bilangan bulat rupiah.

| Objek | Field penting | Catatan |
| --- | --- | --- |
| Tipe Kamar | kode, nama, kapasitas\_maks, aktif | Contoh: STD, DLX, STE |
| Kamar | nomor, lantai, tipe\_kamar\_id, status\_hk, aktif | status\_hk: Bersih, Kotor, Out of Order |
| Rate Plan | kode, nama, tipe\_kamar\_id, termasuk\_sarapan, aktif | Contoh: BAR-RO (room only), BAR-BB (dengan sarapan, sudah termasuk harga) |
| Tarif | rate\_plan\_id, tanggal, harga\_per\_malam | Satu baris per rate plan per tanggal; unik pada pasangan itu |
| Tamu | nama, jenis\_identitas, no\_identitas, telepon, email, perusahaan | Perusahaan hanya teks informasi |
| Reservasi | kode, tamu\_id, tipe\_kamar\_id, rate\_plan\_id, kamar\_id, tgl\_checkin, tgl\_checkout, jumlah\_tamu, status, catatan\_garansi, alasan\_batal | kamar\_id kosong sampai kamar fisik ditetapkan |
| Malam Reservasi | reservasi\_id, tanggal, harga, sudah\_diposting | Satu baris per malam; harga dikunci saat dibuat |
| Folio | reservasi\_id, dibuka\_pada, ditutup\_pada | Satu folio per reservasi, dibuka saat check-in |
| Posting Folio | folio\_id, tanggal\_bisnis, jenis, keterangan, jumlah, metode\_bayar, induk\_id, void\_dari\_id, dibuat\_oleh | jenis: KAMAR, BIAYA\_LAIN, SERVICE, PBJT, PEMBAYARAN, REFUND, VOID |
| Pengaturan | persen\_service, persen\_pbjt, tanggal\_bisnis | Nilai awal 10, 10, dan tanggal mulai operasi |
| Pengguna | username, nama, peran, aktif | Peran: Resepsionis, Housekeeping, Manajer, Akuntansi |
| Log Audit | waktu, pengguna\_id, objek, objek\_id, aksi, nilai\_lama, nilai\_baru | Hanya ditambah, tidak pernah diubah |

**Saldo folio** = (KAMAR + BIAYA\_LAIN + SERVICE + PBJT − VOID) − PEMBAYARAN + REFUND. Semua jumlah disimpan positif; jenis posting menentukan tandanya.

Posting SERVICE dan PBJT menunjuk ke posting KAMAR atau BIAYA\_LAIN asalnya lewat induk\_id. metode\_bayar hanya diisi untuk PEMBAYARAN dan REFUND: Tunai, Transfer, Kartu Debit, Kartu Kredit, QRIS.

&#91;embedded content: Diagram relasi data · 9 objek inti\]

Tipe kamar punya banyak kamar dan banyak rate plan. Reservasi menunjuk satu tipe kamar, satu rate plan, satu tamu, dan setelah ditetapkan satu kamar fisik; satu reservasi punya banyak malam dan satu folio.

## 5. Aturan bisnis

Setiap aturan bisa dibuktikan benar atau salah dengan satu percobaan. Pelanggaran ditolak dengan pesan yang menyebut nomor aturannya. "Reservasi aktif" berarti berstatus Tentatif, Terkonfirmasi, atau Check-in.

**Ketersediaan dan kamar**

- **BR-01** Satu kamar fisik tidak boleh ditetapkan ke dua reservasi aktif yang memiliki malam yang sama. Reservasi yang check-out tanggal 20 dan reservasi yang check-in tanggal 20 tidak bentrok.
- **BR-02** Pada setiap malam, jumlah reservasi aktif untuk satu tipe kamar tidak boleh melebihi jumlah kamar aktif tipe itu yang tidak Out of Order.
- **BR-03** Tanggal check-out harus setelah tanggal check-in; lama menginap 1 sampai 30 malam.
- **BR-04** Jumlah tamu tidak boleh melebihi kapasitas\_maks tipe kamar.
- **BR-05** Rate plan harus milik tipe kamar reservasi dan memiliki tarif untuk setiap malam. Bila satu malam tidak bertarif, reservasi tidak tersimpan dan pesan menyebut tanggalnya.
- **BR-06** Harga setiap Malam Reservasi disalin dari tarif saat reservasi dibuat. Perubahan tarif sesudahnya tidak mengubah reservasi yang sudah ada.
- **BR-07** Kamar yang ditetapkan harus bertipe sama dengan tipe kamar reservasi dan tidak Out of Order.
- **BR-08** Mengubah tanggal reservasi Tentatif atau Terkonfirmasi diizinkan, dengan syarat lolos BR-01 sampai BR-05 lagi. Harga semua malam dihitung ulang dari tarif saat itu.

**Status reservasi**

- **BR-09** Konfirmasi hanya dari Tentatif.
- **BR-10** Check-in hanya dari Terkonfirmasi, hanya bila tanggal bisnis sama dengan tanggal check-in, kamar sudah ditetapkan, dan kamar berstatus Bersih.
- **BR-11** Check-out hanya dari Check-in, hanya bila tanggal bisnis sama dengan tanggal check-out, dan hanya bila saldo folio tepat 0.
- **BR-12** Batal hanya dari Tentatif atau Terkonfirmasi, dan alasan wajib diisi.
- **BR-13** No-show hanya diberikan oleh night audit, untuk reservasi Terkonfirmasi yang tanggal check-in-nya sama dengan tanggal audit. Tidak ada biaya yang diposting otomatis.
- **BR-14** Reservasi berstatus Check-out, Batal, atau No-show tidak dapat diubah dan tidak dapat berpindah status lagi.

**Tagihan dan folio**

- **BR-15** Untuk setiap posting KAMAR atau BIAYA\_LAIN senilai D: SERVICE = 10% × D dan PBJT = 10% × (D + SERVICE). Setiap baris dibulatkan ke rupiah terdekat, setengah ke atas. Persentase diambil dari Pengaturan saat posting dibuat.
- **BR-16** Night audit untuk satu tanggal bisnis hanya boleh berjalan sekali. Ia memposting tepat satu baris KAMAR, satu SERVICE, dan satu PBJT per reservasi Check-in untuk malam itu, lalu menandai Malam Reservasi sudah\_diposting.
- **BR-17** Posting tidak pernah dihapus atau diedit. Koreksi dilakukan Manajer dengan posting VOID yang menunjuk posting asal, dengan alasan wajib. Void pada KAMAR atau BIAYA\_LAIN otomatis juga mem-void SERVICE dan PBJT turunannya.
- **BR-18** Posting PEMBAYARAN membutuhkan metode bayar dan jumlah lebih dari 0. REFUND hanya oleh Manajer.
- **BR-19** Folio reservasi yang sudah Check-out tidak menerima posting baru.

**Status kamar**

- **BR-20** Saat check-out, status kamar otomatis menjadi Kotor.
- **BR-21** Housekeeping hanya boleh mengubah Kotor → Bersih. Hanya Manajer yang boleh menyetel atau melepas Out of Order.
- **BR-22** Kamar yang sedang ditempati reservasi Check-in tidak boleh disetel Out of Order.

## 6. Contoh angka

Tiga contoh di bawah adalah jawaban yang benar. Hasil sistem harus sama persis sampai rupiah terakhir.

```latex
\text{Tagihan per baris} = D + \underbrace{10\% \times D}_{\text{service}} + \underbrace{10\% \times (D + \text{service})}_{\text{PBJT}} = 1{,}21 \times D
```

### Contoh 1: 2 malam Standard × Rp500.000

Tamu menginap 2 malam di Standard, rate plan BAR-RO, Rp500.000 per malam. Night audit memposting tiga baris per malam.

| Malam | KAMAR | SERVICE 10% | PBJT 10% × (kamar + service) | Subtotal |
| --- | --- | --- | --- | --- |
| Malam 1 | Rp500.000 | Rp50.000 | Rp55.000 | Rp605.000 |
| Malam 2 | Rp500.000 | Rp50.000 | Rp55.000 | Rp605.000 |
| **Total** | **Rp1.000.000** | **Rp100.000** | **Rp110.000** | **Rp1.210.000** |

Total yang harus ditagih: **Rp1.210.000**.

### Contoh 2: tarif berbeda per malam, biaya tambahan, dan deposit

Tamu Deluxe, BAR-RO, check-in Jumat 18 Desember 2026, check-out Senin 21 Desember 2026 (3 malam). Tamu membayar deposit Rp1.000.000 saat check-in dan memakai laundry Rp60.000 pada 19 Desember.

| Tanggal bisnis | Keterangan | Dasar (D) | SERVICE | PBJT | Subtotal |
| --- | --- | --- | --- | --- | --- |
| 18 Des | Kamar malam 18 Des | Rp750.000 | Rp75.000 | Rp82.500 | Rp907.500 |
| 19 Des | Kamar malam 19 Des (tarif Sabtu) | Rp850.000 | Rp85.000 | Rp93.500 | Rp1.028.500 |
| 19 Des | Laundry | Rp60.000 | Rp6.000 | Rp6.600 | Rp72.600 |
| 20 Des | Kamar malam 20 Des | Rp750.000 | Rp75.000 | Rp82.500 | Rp907.500 |
|  | **Total tagihan** | **Rp2.410.000** | **Rp241.000** | **Rp265.100** | **Rp2.916.100** |

- Total tagihan: Rp2.916.100.
- Pembayaran deposit (18 Des, Transfer): Rp1.000.000.
- Saldo saat check-out 21 Des: Rp2.916.100 − Rp1.000.000 = **Rp1.916.100**. Check-out baru diizinkan setelah pelunasan tepat Rp1.916.100.

### Contoh 3: pembulatan

Tarif Rp333.333 untuk satu malam. SERVICE = 33.333,3 → Rp33.333. PBJT = 10% × 366.666 = 36.666,6 → Rp36.667. Subtotal malam itu **Rp403.333**.

## 7. Di luar cakupan

Hal-hal berikut sengaja tidak dibangun di versi ini. Claude tidak menambahkannya, termasuk tombol, menu, atau tabel kosong untuk persiapannya.

- Booking engine online, channel manager, dan integrasi OTA (Traveloka, Booking.com, dan sejenisnya).
- Payment gateway atau EDC; pembayaran hanya dicatat, tidak diproses.
- Piutang perusahaan (city ledger), tagihan ke kantor, dan invoice korporat.
- Jurnal akuntansi, buku besar, dan integrasi software akuntansi atau e-Faktur.
- POS restoran atau bar; biaya F&B hanya diposting manual sebagai BIAYA\_LAIN.
- Reservasi grup, blok kamar, split folio, dan satu folio untuk beberapa kamar.
- Perpanjangan menginap, check-out lebih awal, upgrade, dan pindah kamar saat menginap.
- Overbooking yang disengaja, denda pembatalan otomatis, dan biaya no-show otomatis.
- Kedaluwarsa otomatis reservasi Tentatif.
- Extra bed, harga anak, paket, diskon, dan voucher.
- Tarif harian dinamis atau aturan harga otomatis; tarif diisi manual per tanggal oleh Manajer.
- Multi-properti, multi-mata uang, dan multi-bahasa.
- Notifikasi email, SMS, atau WhatsApp.
- Aplikasi mobile dan integrasi kunci kartu kamar.
- Laporan selain tiga ini: ketersediaan per tipe per malam, kedatangan dan keberangkatan harian, pendapatan harian.

## 8. Kriteria selesai

Pekerjaan selesai bila 20 skenario di bawah lulus sebagai tes otomatis dan bisa diulang dengan data awal yang sama. Data awal: 40 kamar dan tarif sesuai bagian 1, semua kamar Bersih, tanggal bisnis 18 Desember 2026, tarif Deluxe BAR-RO 19 Desember = Rp850.000, tanggal lain sesuai tarif dasar.

| ID | Skenario dan langkah | Hasil yang diharapkan | Aturan |
| --- | --- | --- | --- |
| UJ-01 | Cek ketersediaan Standard 18–21 Des tanpa reservasi apa pun | 24 kamar tersedia pada setiap malam 18, 19, 20 Des | BR-02 |
| UJ-02 | R1 Standard 18–20 Des ditetapkan ke kamar 101. R2 19–21 Des mencoba kamar 101. R3 20–22 Des mencoba kamar 101 | R2 ditolak dengan pesan BR-01; R3 diterima | BR-01 |
| UJ-03 | Buat 4 reservasi Suite Terkonfirmasi untuk 18–19 Des, lalu reservasi Suite ke-5 untuk tanggal sama. Batalkan satu, ulangi reservasi ke-5 | Reservasi ke-5 pertama ditolak; setelah pembatalan diterima | BR-02, BR-12 |
| UJ-04 | Manajer menyetel kamar 401 Out of Order, lalu cek ketersediaan Suite dan coba tetapkan 401 | Suite tersedia 3; kamar 401 tidak ditawarkan dan penetapan langsung ditolak | BR-02, BR-07 |
| UJ-05 | Buat reservasi Standard untuk 3 tamu | Ditolak dengan pesan BR-04 | BR-04 |
| UJ-06 | Hapus tarif Standard BAR-RO 25 Des, lalu buat reservasi Standard 24–26 Des | Ditolak; pesan menyebut tanggal 25 Des | BR-05 |
| UJ-07 | Buat reservasi Standard 22–23 Des (harga Rp500.000). Manajer mengubah tarif 22 Des menjadi Rp550.000. Buat reservasi baru 22–23 Des | Reservasi lama tetap Rp500.000; reservasi baru Rp550.000 | BR-06 |
| UJ-08 | Coba check-in reservasi Terkonfirmasi 19–20 Des pada tanggal bisnis 18 Des; lalu reservasi 18 Des tanpa kamar; lalu dengan kamar Kotor | Ketiganya ditolak dengan pesan BR-10 | BR-10 |
| UJ-09 | Jalankan Contoh 1: Standard 18–20 Des, check-in, night audit 18 dan 19 Des | Folio berisi 6 posting persis seperti tabel Contoh 1; total tagihan Rp1.210.000 | BR-15, BR-16 |
| UJ-10 | Jalankan Contoh 2 lengkap sampai sebelum pelunasan | Total tagihan Rp2.916.100; saldo Rp1.916.100 | BR-15 |
| UJ-11 | Lanjutan UJ-10: coba check-out, lalu bayar Rp1.916.100 Tunai dan check-out | Check-out pertama ditolak (BR-11); kedua berhasil; kamar menjadi Kotor | BR-11, BR-20 |
| UJ-12 | Jalankan night audit tanggal bisnis yang sudah diaudit | Ditolak; jumlah posting folio tidak berubah | BR-16 |
| UJ-13 | Reservasi Terkonfirmasi check-in 18 Des tidak datang; jalankan night audit 18 Des | Status menjadi No-show; tidak ada posting; ketersediaan malam 19 Des dan seterusnya kembali | BR-13 |
| UJ-14 | Coba: Tentatif → Check-in, Check-in → Batal, Check-out → Check-in, Batal → Terkonfirmasi, No-show → Check-in | Kelimanya ditolak; status tidak berubah | BR-09 s.d. BR-14 |
| UJ-15 | Contoh 2: Resepsionis mencoba void laundry; Manajer mem-void laundry dengan alasan | Resepsionis ditolak; setelah void Manajer saldo turun Rp72.600 dan posting asal tetap terlihat | BR-17 |
| UJ-16 | Contoh 3: posting kamar Rp333.333 | SERVICE Rp33.333, PBJT Rp36.667, subtotal Rp403.333 | BR-15 |
| UJ-17 | Dengan sesi Housekeeping, panggil API buat reservasi dan API folio; dengan sesi Akuntansi, panggil API buat reservasi; dengan sesi Resepsionis, panggil API ubah tarif | Semua ditolak dengan status 403, walau dipanggil langsung tanpa antarmuka | Bagian 2 |
| UJ-18 | Housekeeping mengubah kamar Kotor → Bersih, lalu mencoba Bersih → Kotor dan Bersih → Out of Order | Perubahan pertama berhasil; dua lainnya ditolak | BR-21 |
| UJ-19 | Manajer mencoba menyetel Out of Order kamar yang sedang ditempati | Ditolak dengan pesan BR-22 | BR-22 |
| UJ-20 | Setelah night audit 18 Des pada Contoh 2, buka laporan pendapatan harian 18 Des dan ekspor CSV | KAMAR Rp750.000, SERVICE Rp75.000, PBJT Rp82.500, PEMBAYARAN Transfer Rp1.000.000; isi CSV sama dengan layar | Bagian 3 langkah 7 |
