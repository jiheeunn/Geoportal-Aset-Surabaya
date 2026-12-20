# Geoportal Aset Tanah Surabaya

Tugas besar Infrastruktur Informasi Geospasial (CM234971), Departemen Teknik Geomatika ITS. Kelompok 2.

- **Peta web (dapat dibuka siapa saja):** https://geoportal-aset-surabaya.vercel.app/
- **Repositori:** https://github.com/jiheeunn/Geoportal-Aset-Surabaya

Data batas kecamatan dan kelurahan, kepadatan penduduk, aset tanah (sampel), dan fasilitas publik OpenStreetMap disimpan di PostgreSQL/PostGIS, diterbitkan sebagai WMS dan WFS oleh GeoServer, dan ditampilkan di peta web (Leaflet) serta aplikasi Streamlit.

```
PostGIS --+-- api.py (GeoJSON, :8001) --> geoportal_web/docs/index.html (peta web)
          +-- GeoServer (WMS/WFS, :8080) --> layer WMS di peta web, QGIS
          +-- app.py (Streamlit, :8501): filter, radius, analisis, katalog, unduh
```

## Dua cara membuka

| | Peta web publik (Vercel) | Lokal penuh |
|---|---|---|
| Alamat | tautan di atas | http://localhost:8001 dan http://localhost:8501 |
| Sumber data | berkas statis `geoportal_web/docs/data/*.geojson` (hasil ekspor PostGIS) | PostGIS langsung |
| Layer WMS GeoServer, popup WMS | tidak tersedia | tersedia |
| Analisis radius, unduh, katalog | tersedia di peta web | tersedia di Streamlit dan peta web |

## Menjalankan secara lokal

Untuk menjalankan seluruh layanan lokal, siapkan PostgreSQL 16 atau lebih baru dengan PostGIS, GeoServer beserta Java yang sesuai, serta Python 3.10 atau lebih baru.

```
cd geoportal_aset
python -m pip install -r requirements.txt
copy .env.example .env          # lalu isi sandi PostgreSQL dan admin GeoServer
createdb geoportal_aset
psql -d geoportal_aset -c "CREATE EXTENSION postgis;"
```

Pilih salah satu cara berikut untuk mengisi basis data.

```
# A. punya data mentah (folder raw/, tidak ada di repositori)
python 01_load.py
psql -d geoportal_aset -f 02_database.sql
python 05_fasilitas.py
psql -d geoportal_aset -f uji/perbaiki_geometri.sql

# B. punya cadangan aset.dump (tidak ada di repositori)
pg_restore --no-owner --no-privileges -d geoportal_aset aset.dump
```

Jalankan GeoServer melalui `startup.bat`. Setelah muncul pesan `Started Server`, terbitkan layer dengan perintah berikut.

```
python 03_publish.py
python 06_styles.py
python 07_tema_wms.py
psql -d geoportal_aset -f uji/selaraskan_metadata.sql
```

Jalankan kedua perintah berikut di terminal terpisah.

```
python api.py                    # peta web: http://localhost:8001
python -m streamlit run app.py   # aplikasi: http://localhost:8501
```

Popup layer WMS memerlukan filter CORS aktif di `webapps/geoserver/WEB-INF/web.xml` (dua blok), lalu GeoServer di-restart.

## Memperbarui peta web publik

```
cd geoportal_aset
python 04_export.py ../geoportal_web/docs/data
cd ..
git add geoportal_web/docs/data
git commit -m "Perbarui data"
git push
```

Peta publik kelompok tersedia di [Vercel](https://geoportal-aset-surabaya.vercel.app/). Pembaruan situs dilakukan melalui proyek Vercel kelompok. Jika GitHub Pages telah dikonfigurasi, alur kerja `.github/workflows/pages.yml` dapat dijalankan secara manual melalui tab **Actions**.

## Struktur

| Folder | Isi |
|---|---|
| `geoportal_web/docs/` | Peta web statis (`index.html`) dan `data/*.geojson` |
| `geoportal_aset/` | Skrip pemuatan data (01, 02, 05), penerbitan GeoServer (03, 06, 07), `api.py`, aplikasi Streamlit `app.py` |
| `geoportal_aset/uji/` | QA basis data, perbaikan geometri, penyelarasan metadata, pengumpul hasil evaluasi |
| `geoportal_aset/hasil_uji/` | Hasil uji klien Python terhadap WMS/WFS |

## Data dan lisensi

- **Aset tanah** mencakup sampel 472 bidang milik Pemerintah Kota Surabaya yang diunduh dari portal Bhumi (ATR/BPN). Data ini digunakan terbatas untuk keperluan akademik dan tidak dapat dijadikan bukti status hukum bidang tanah. Kolom pribadi (nama pemilik, alamat, NIB, nomor hak) tidak dimuat dan data mentah tidak diunggah.
- **Batas kecamatan dan kelurahan** berasal dari Pemerintah Kota Surabaya. Sumber tidak mencantumkan lisensi sehingga penggunaannya dibatasi untuk keperluan akademik.
- **Kepadatan penduduk** bersumber dari BPS Kota Surabaya.
- **Fasilitas publik dan peta dasar** menggunakan data © OpenStreetMap contributors, ODbL 1.0.

## Anggota

Khaila Bening Amanda Putri (5016231020), Nadhifah Awaliyah R. R (5016231035), Livia Andinata (5016231063), Jihan Kamila (5016231107), Fajar Baskoro (5016231123).
