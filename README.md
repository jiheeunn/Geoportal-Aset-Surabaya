# Surabaya Spatial | Geoportal Aset Tanah Kota Surabaya

**[Buka geoportal di Vercel](https://geoportal-aset-surabaya.vercel.app/)** · [Lihat data GeoJSON](geoportal_web/docs/data/) · [Lihat hasil uji layanan](geoportal_aset/hasil_uji/hasil_uji.txt)

Tugas Besar Infrastruktur Informasi Geospasial (CM234971)  
Kelompok 2 · Departemen Teknik Geomatika · Institut Teknologi Sepuluh Nopember

Geoportal ini menyajikan sampel aset tanah di Kota Surabaya bersama batas administrasi, kepadatan penduduk, dan lokasi fasilitas publik. Pengguna dapat memilih kecamatan untuk melihat sebaran aset, membandingkan kepadatan penduduk antarkecamatan, serta mencari fasilitas di sekitar titik pilihan. Hasil penyaringan aset dapat diunduh dalam format GeoJSON atau CSV.

## Data yang tersedia

| Berkas | Jumlah fitur | Isi dan sumber |
| --- | ---: | --- |
| [aset.geojson](geoportal_web/docs/data/aset.geojson) | 472 | Sampel aset tanah tahun 2023 dari portal BHUMI ATR/BPN |
| [kecamatan.geojson](geoportal_web/docs/data/kecamatan.geojson) | 31 | Batas kecamatan dari Pemerintah Kota Surabaya, kepadatan penduduk tahun 2024 dari BPS Kota Surabaya, dan ringkasan aset |
| [kelurahan.geojson](geoportal_web/docs/data/kelurahan.geojson) | 153 | Batas kelurahan dari Pemerintah Kota Surabaya |
| [fasilitas.geojson](geoportal_web/docs/data/fasilitas.geojson) | 7.234 | Titik fasilitas publik dari OpenStreetMap |

**Batas penggunaan data.** Jumlah aset per kecamatan hanya mencakup 472 fitur dalam sampel. Data ini digunakan untuk kepentingan akademik dan tidak dapat dijadikan bukti status hukum bidang tanah. Data aset yang dibagikan tidak memuat nama pemilik, alamat, NIB, atau nomor hak. Kelompok menggunakan data batas administrasi untuk keperluan akademik karena sumbernya tidak mencantumkan lisensi. Data fasilitas publik © [kontributor OpenStreetMap](https://www.openstreetmap.org/copyright), ODbL 1.0.

## Menjalankan peta dari berkas di repositori

Versi web membaca empat berkas GeoJSON di atas. Untuk membukanya di komputer sendiri, unduh dan ekstrak repositori, lalu buka terminal di folder yang memuat `geoportal_web` dan `geoportal_aset`. Jalankan perintah berikut dengan Python 3.

```sh
python -m http.server 8000 --bind 127.0.0.1 --directory geoportal_web/docs
```

Buka [peta lokal](http://127.0.0.1:8000/) di peramban. Gunakan koneksi internet untuk memuat pustaka JavaScript dan peta dasar. Tekan **Ctrl+C** di terminal untuk menghentikan server.

Port `8000` digunakan di sini agar [halaman peta](geoportal_web/docs/index.html) membaca GeoJSON secara langsung. Port `8001` pada komputer lokal mengaktifkan mode API yang memerlukan PostGIS.

## Menjalankan layanan lokal dengan PostGIS dan GeoServer

Bagian ini diperlukan untuk mengakses basis data secara langsung, menjalankan aplikasi Streamlit, atau menguji WMS dan WFS. **Data mentah dalam folder `raw/` dan cadangan `aset.dump` tidak disertakan di repositori ini.** Gunakan salah satu sumber tersebut untuk menyiapkan basis data lengkap. Peta pada bagian sebelumnya dapat dijalankan tanpa keduanya.

<details>
<summary>Panduan konfigurasi dan pengujian layanan lokal</summary>

### 1. Siapkan lingkungan

Gunakan Python 3.10 atau lebih baru, PostgreSQL dengan PostGIS, dan GeoServer. Contoh berikut menggunakan Command Prompt Windows dan akun PostgreSQL `postgres`. Sesuaikan akun dan port dengan instalasi setempat.

```bat
cd geoportal_aset
python -m pip install -r requirements.txt
copy .env.example .env
```

Isi pengaturan koneksi PostgreSQL dan GeoServer di `.env`. Simpan berkas tersebut di komputer lokal. Jangan mengunggah kata sandi ke repositori.

Siapkan basis data baru untuk proyek ini.

```bat
createdb -U postgres geoportal_aset
psql -U postgres -d geoportal_aset -c "CREATE EXTENSION IF NOT EXISTS postgis"
```

### 2. Isi basis data

Pilih salah satu cara berikut. Gunakan basis data khusus proyek karena skrip pemuatan dapat mengganti tabel yang sudah ada.

**Dari data mentah.** Letakkan data aset, batas administrasi, dan kepadatan penduduk di `geoportal_aset/raw/` sesuai struktur yang dibaca [01_load.py](geoportal_aset/01_load.py). Skrip fasilitas membaca `fasilitas.geojson` dari folder data web.

```bat
python 01_load.py
psql -U postgres -d geoportal_aset -f 02_database.sql
python 05_fasilitas.py
psql -U postgres -d geoportal_aset -f uji/perbaiki_geometri.sql
```

**Dari cadangan.** Jika memiliki cadangan kelompok, letakkan `aset.dump` di folder kerja atau sesuaikan lokasinya pada perintah berikut.

```bat
pg_restore -U postgres --no-owner --no-privileges -d geoportal_aset aset.dump
```

### 3. Terbitkan dan periksa layanan

Jalankan GeoServer. Konfigurasi bawaan proyek menggunakan alamat `http://localhost:8080/geoserver` dan ruang kerja `sby`. Untuk instalasi baru, jalankan perintah berikut dari folder `geoportal_aset`.

```bat
python 03_publish.py
python 06_styles.py
python 07_tema_wms.py
psql -U postgres -d geoportal_aset -f uji/selaraskan_metadata.sql
python uji_layanan.py
```

Di QGIS, gunakan [alamat WMS](http://localhost:8080/geoserver/sby/wms) atau [alamat WFS](http://localhost:8080/geoserver/sby/wfs) pada komputer yang menjalankan GeoServer. Untuk menampilkan informasi objek WMS dari peta web, izinkan permintaan lintas asal (CORS) dari alamat peta lokal pada GeoServer.

### 4. Buka aplikasi lokal

Dari folder `geoportal_aset`, jalankan tiap perintah di terminal terpisah.

| Aplikasi | Perintah | Alamat |
| --- | --- | --- |
| Peta Leaflet dengan API PostGIS | `python api.py` | [localhost:8001](http://localhost:8001/) |
| Streamlit | `python -m streamlit run app.py` | [localhost:8501](http://localhost:8501/) |

### 5. Perbarui data peta

Dari folder `geoportal_aset`, ekspor kembali data aset, kecamatan, dan kelurahan setelah memperbarui PostGIS.

```bat
python 04_export.py ../geoportal_web/docs/data
```

Berkas fasilitas diperbarui secara terpisah. Skrip [unduh_fasilitas.py](geoportal_web/unduh_fasilitas.py) menulis ke folder `data/` di direktori kerja. Jalankan dari `geoportal_web/docs/` jika ingin memperbarui berkas fasilitas pada peta. Periksa hasilnya sebelum menerbitkan ulang situs.

</details>

## Anggota Kelompok 2

| Nama | NRP |
| --- | --- |
| Khaila Bening Amanda Putri | 5016231020 |
| Nadhifah Awaliyah R. R | 5016231035 |
| Livia Andinata | 5016231063 |
| Jihan Kamila | 5016231107 |
| Fajar Baskoro | 5016231123 |
