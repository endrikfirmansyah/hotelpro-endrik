# HotelPro

Sistem Manajemen Hotel (PMS) sederhana di atas **Odoo 18 Community**, dijalankan
dengan Docker Compose. Modul custom diletakkan di `addons/` dan dipasang ke
container lewat bind mount, sehingga kode di laptop langsung terbaca Odoo tanpa
perlu membangun ulang image.

Rancangan fungsionalnya ada di `PRD Sistem Manajemen Hotel (PMS) Sederhana.md`,
dan aturan teknis yang mengikat pengerjaan ada di `CLAUDE.md`.

## Cara menjalankan Odoo

Seluruh layanan dijalankan dari folder proyek ini. Tidak ada Odoo maupun
PostgreSQL yang dipasang langsung di Windows — dua-duanya hidup di container.

```bash
cd C:/tct-global/hotelpro

docker compose up -d
```

Perintah itu menyalakan dua layanan yang didefinisikan di `docker-compose.yml`:

| Layanan | Image | Keterangan |
|---|---|---|
| `db` | `postgres:16` | basis data, hanya terbuka di jaringan internal Docker (port 5432 tidak dipublikasikan ke Windows) |
| `odoo` | `odoo:18.0` | server Odoo, dipublikasikan ke `localhost:8069` |

Setelah container naik, buka **http://localhost:8069** di browser. Pada kunjungan
pertama Odoo menampilkan layar pembuatan database. Database yang dipakai proyek
ini bernama `hotel`.

Perintah lain yang dipakai sehari-hari:

```bash
docker compose ps                  # melihat status kedua container
docker compose logs -f odoo        # mengikuti log Odoo, dipakai saat modul error
docker compose restart odoo        # memuat ulang Odoo sesudah mengubah kode Python
docker compose down                # mematikan container, data tetap aman di volume
```

Mengubah file Python di `addons/` tidak otomatis terbaca Odoo; perlu
`docker compose restart odoo`, lalu modulnya di-*upgrade* dari menu Apps. File
XML view terbaca ulang saat modul di-upgrade.

Data tidak ikut terhapus ketika container dimatikan, karena disimpan di volume
bernama `db-data` (isi PostgreSQL) dan `odoo-data` (filestore Odoo). Volume itu
hanya hilang kalau dihapus dengan sengaja:

```bash
docker compose down -v             # HATI-HATI: ikut menghapus database hotel
```

## Spesifikasi laptop

| | |
|---|---|
| Sistem operasi | Windows 11 Home Single Language 64-bit, build 26200 |
| RAM terpasang | 32 GB |
| Prosesor | Intel Core Ultra 7 258V |
| Docker | Docker Engine 29.10.1, Docker Compose v5.8.1 |
| Mesin Docker | Docker Desktop di atas WSL2 (kernel 6.18.58.1-microsoft-standard-WSL2), 8 CPU, 15,38 GB memori |
| Versi Odoo | 18.0-20261203 (dari image `odoo:18.0`) |

Yang perlu diperhatikan: Odoo tidak berjalan langsung di Windows, melainkan di
dalam WSL2. Jadi yang membatasi bukan RAM 32 GB milik laptop, melainkan jatah
memori WSL2 yang saat ini 15,38 GB. Angka itu yang relevan kalau suatu saat Odoo
terasa berat atau container mati sendiri.

## Kendala dan cara mengatasinya

### 1. Peringatan font saat Odoo start

Setiap kali container Odoo dinyalakan, baris ini selalu muncul di log:

```
Warn: Can't find .pfb for face 'Courier'
```

Peringatan ini datang dari `wkhtmltopdf` di dalam image Odoo, yang tidak
menemukan font Courier bawaan. Sifatnya hanya peringatan: Odoo tetap jalan dan
HTTP service tetap naik di port 8069 beberapa milidetik sesudahnya. Tidak ada
yang perlu diperbaiki, dan pesannya sengaja tidak dibungkam supaya log tetap apa
adanya. Baru perlu ditangani kalau nanti ada laporan PDF yang fontnya kacau,
caranya dengan memasang paket font ke dalam image lewat `Dockerfile` sendiri.

### 2. Odoo gagal menghubungi layanan VIES setiap hari

Di log muncul error yang berulang setiap hari pada jam cron:

```
ERROR hotel odoo.addons.base_vat.models.res_partner: Error while contacting IAP VIES
urllib3.exceptions.NameResolutionError: Failed to resolve 'vies.api.odoo.com'
  ([Errno -5] No address associated with hostname)
```

Penyebabnya modul `base_vat` bawaan Odoo menjalankan cron yang memvalidasi nomor
pajak perusahaan Eropa ke server `vies.api.odoo.com`, sementara container tidak
bisa menjangkau alamat itu. Untuk hotel di Indonesia, validasi VAT Eropa memang
tidak terpakai sama sekali, jadi errornya tidak mengganggu operasional dan
dibiarkan dulu — ia hanya membuat log jadi ramai.

Kalau nanti lognya perlu bersih, tiga cara yang bisa dipilih, dari yang paling
ringan: menonaktifkan cron *VAT VIES check* lewat menu Settings → Technical →
Scheduled Actions, meng-uninstall modul `base_vat` kalau memang tidak dipakai,
atau memberi container akses DNS keluar bila validasi itu suatu saat dibutuhkan.

### 3. Folder `addons/` kosong tidak ikut ter-clone

`docker-compose.yml` memasang `./addons` ke `/mnt/extra-addons` di dalam
container. Git tidak melacak folder kosong, jadi pada clone baru folder
`addons/` bisa saja tidak ada. Kalau itu terjadi, Docker akan membuatnya sendiri
saat `docker compose up`, dan Odoo tetap naik — hanya saja path extra-addons
menunjuk ke folder kosong sehingga modul custom tidak muncul di daftar Apps.

Pastikan foldernya ada sebelum menyalakan container:

```bash
mkdir -p addons
```

### 4. Perubahan kode tidak langsung terlihat

Sempat membingungkan di awal: file Python yang sudah diubah tidak berpengaruh
apa-apa di browser. Penyebabnya Odoo memuat modul ke memori saat start, bukan
membacanya ulang tiap request. Jadi urutannya harus:

```bash
docker compose restart odoo
```

lalu modulnya di-upgrade dari menu Apps supaya perubahan model dan view ikut
diterapkan ke database.
