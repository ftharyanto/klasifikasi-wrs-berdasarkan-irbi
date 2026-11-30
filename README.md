# IRBI 2025 — Risiko Gempabumi & Tsunami
## Klasifikasi Lokasi WRS (Weather Radar System)

Proyek ini mengolah data Indeks Risiko Bencana Indonesia (IRBI) 2025 menjadi layer spasial dan mengklasifikasikan lokasi stasiun WRS berdasarkan paparan risiko gempa bumi dan tsunami pada tingkat kabupaten/kota.

---

# Referensi / Data Source

## 1. Data Indeks Risiko Bencana (Atribut / Tabular)

- **Nama Dataset:** Indeks Risiko Bencana Indonesia (IRBI) Tahun 2025
- **Penerbit:** Badan Nasional Penanggulangan Bencana (BNPB)
- **Platform:** InaRISK — Sistem Informasi Penanggulangan Bencana Nasional
- **Tahun Data:** 2025 (diterbitkan Januari 2026, Vol. 04 No. 04)
- **Cakupan:** 514 Kabupaten/Kota di seluruh Indonesia
- **Portal resmi:** https://inarisk.bnpb.go.id
- **Buku IRBI 2025:** https://inarisk.bnpb.go.id/IRBI-2025/
- **Format data asli:** NDJSON (Newline-Delimited JSON) — Streaming
- **Tanggal akses:** 29 November 2026

Catatan sumber: URL API tidak dicantumkan di README ini. Untuk data resmi, pembaruan, syarat penggunaan, dan unduhan resmi, silakan merujuk ke portal resmi BNPB/InaRISK.

### Komponen Indeks

- Bahaya / Hazard (H): bobot 40%
- Kerentanan / Vulnerability (V): bobot 30%
- Kapasitas / Capacity (C): bobot 30%

### Kolom yang digunakan

- `pcode`: Kode wilayah kabupaten/kota (4 digit BPS)
- `tahun`: Tahun penilaian (2025)
- `gempabumi`: Skor indeks risiko gempabumi per kabupaten/kota
- `tsunami`: Skor indeks risiko tsunami per kabupaten/kota
- `fix_values`: Total skor IRBI (semua ancaman)
- `status`: Kelas risiko IRBI total (Rendah / Sedang / Tinggi)

### Ambang Klasifikasi Risiko

Berlaku tahun >= 2025, per jenis ancaman:

- Rendah: skor < 5.33
- Sedang: skor 5.33 s/d 12.00
- Tinggi: skor > 12.00

Sumber logika klasifikasi aplikasi InaRISK. Untuk versi resmi dan terbaru, cek portal BNPB/InaRISK.

---

## 2. Data Batas Administrasi / Geometri (Spasial)

- **Nama Dataset:** Batas Administrasi Kabupaten/Kota Indonesia (Simplified)
- **Penerbit:** Badan Nasional Penanggulangan Bencana (BNPB)
- **Platform:** InaRISK
- **Jumlah Fitur:** 514 polygon kabupaten/kota
- **Tanggal akses:** 29 November 2026
- **Format sumber:** GeoJSON / TopoJSON
- **Proyeksi output:** EPSG:4326 — WGS 84 Geografis (derajat desimal)

### Konversi Proyeksi

- Sumber dalam proyeksi Web Mercator / EPSG:3857 (meter)
- Output dalam EPSG:4326 — WGS 84 Geografis (derajat desimal)
- Konversi mercator-to-WGS84 standar, dengan `R = 6378137 m`
- Formula: `lon = degrees(x / R)`, `lat = degrees(2*atan(exp(y/R)) - π/2)`

---

## 3. Data Referensi Nama Wilayah

- **Provinsi:** 38 provinsi (`id_provinsi`, `nama_provinsi`)
- **Kabupaten/Kota:** 514 kabupaten/kota (`id_kabupaten`, `nama_kabupaten`)
- Sumber: Badan Nasional Penanggulangan Bencana (BNPB) / InaRISK

---

## 4. Layanan GIS Tambahan (BNPB)

- **Layanan:** ArcGIS REST Services — BNPB GIS Server
- **Penyedia:** Badan Nasional Penanggulangan Bencana (BNPB)
- **Web:** https://gis.bnpb.go.id/server/rest/services/
- **Versi server:** ArcGIS Server 11.4

Layer relevan yang dapat dirujuk melalui portal resmi BNPB:

- `inarisk/layer_risiko_gempabumi`
- `inarisk/layer_bahaya_gempabumi`
- `inarisk/layer_risiko_tsunami`
- `inarisk/layer_bahaya_tsunami`
- `inarisk/INDEKS_BAHAYA_GEMPABUMI`
- `inarisk/INDEKS_BAHAYA_TSUNAMI`
- `inarisk/global_tsunami_modelling`
- `layer_risiko_gempabumi/MapServer`

---

## 5. Output Shapefile

### File 1: `irbi_2025_risiko_gempabumi.shp`

- Deskripsi: Peta risiko gempabumi tingkat kabupaten/kota seluruh Indonesia berdasarkan IRBI 2025
- Jumlah: 514 fitur (polygon)
- Proyeksi: EPSG:4326 — WGS 84
- Atribut:
  - `PCODE` (C,10): Kode BPS kabupaten/kota
  - `ID_PROV` (C,4): Kode BPS provinsi
  - `PROVINSI` (C,60): Nama provinsi
  - `KAB_KOTA` (C,80): Nama kabupaten/kota
  - `TAHUN` (N,4): Tahun penilaian (2025)
  - `SKOR_GEMPA` (N,10,2): Skor indeks risiko gempabumi
  - `KELAS_GMP` (C,20): Kelas risiko gempabumi (RENDAH/SEDANG/TINGGI)
  - `IRBI_TOTAL` (N,12,4): Total skor IRBI semua ancaman
  - `KELAS_IRBI` (C,20): Kelas risiko IRBI total (Rendah/Sedang/Tinggi)
- Statistik distribusi kelas:
  - TINGGI: 90 kabupaten/kota
  - SEDANG: 156 kabupaten/kota
  - RENDAH: 268 kabupaten/kota

### File 2: `irbi_2025_risiko_tsunami.shp`

- Deskripsi: Peta risiko tsunami tingkat kabupaten/kota seluruh Indonesia berdasarkan IRBI 2025
- Jumlah: 514 fitur (polygon)
- Proyeksi: EPSG:4326 — WGS 84
- Atribut:
  - `PCODE` (C,10): Kode BPS kabupaten/kota
  - `ID_PROV` (C,4): Kode BPS provinsi
  - `PROVINSI` (C,60): Nama provinsi
  - `KAB_KOTA` (C,80): Nama kabupaten/kota
  - `TAHUN` (N,4): Tahun penilaian (2025)
  - `SKOR_TSUN` (N,10,2): Skor indeks risiko tsunami (NULL = tidak berpotensi)
  - `KELAS_TSUN` (C,20): Kelas risiko tsunami (RENDAH/SEDANG/TINGGI/TIDAK BERPOTENSI)
  - `IRBI_TOTAL` (N,12,4): Total skor IRBI semua ancaman
  - `KELAS_IRBI` (C,20): Kelas risiko IRBI total (Rendah/Sedang/Tinggi)
- Statistik distribusi kelas:
  - TINGGI: 165 kabupaten/kota
  - SEDANG: 55 kabupaten/kota
  - RENDAH: 53 kabupaten/kota
  - TIDAK BERPOTENSI: 241 kabupaten/kota (wilayah non-pesisir, nilai NULL)

---

## 6. Sitasi / Cara Mengutip

Untuk publikasi atau laporan, disarankan menggunakan sitasi berikut:

> Badan Nasional Penanggulangan Bencana (BNPB). (2026). Indeks Risiko Bencana Indonesia (IRBI) Tahun 2025 (Vol. 04, No. 04). Jakarta: BNPB. Diakses melalui InaRISK: https://inarisk.bnpb.go.id

Data spasial batas administrasi kabupaten/kota bersumber dari:

> Badan Nasional Penanggulangan Bencana (BNPB). InaRISK Geospatial Services. https://gis.bnpb.go.id

Catatan: Data ini diproses dari portal publik BNPB/InaRISK. Untuk data resmi dan pembaruan terkini, selalu merujuk ke portal resmi https://inarisk.bnpb.go.id.

---

# Ketentuan Klasifikasi Lokasi WRS

## 1. Tujuan

Mengklasifikasikan lokasi stasiun WRS (Weather Radar System) berdasarkan paparan risiko gempa bumi dan tsunami menurut Indeks Risiko Bencana Indonesia (IRBI) 2025 pada tingkat kabupaten/kota.

## 2. Data Sumber

- Layer titik: Metadata WRS (`metadata_wrs.shp`), 500 lokasi WRS.
- Layer poligon: IRBI 2025 - Risiko Gempabumi (`irbi_2025_risiko_gempabumi.shp`).
- Layer poligon: IRBI 2025 - Risiko Tsunami (`irbi_2025_risiko_tsunami.shp`).

## 3. Definisi "Berisiko"

- Berisiko gempa = lokasi berada di dalam poligon risiko gempabumi IRBI 2025 atau dalam toleransi 7 km dari poligon tersebut (kelas RENDAH, SEDANG, atau TINGGI).
- Berisiko tsunami = lokasi berada di dalam poligon risiko tsunami IRBI 2025 atau dalam toleransi 7 km dari poligon tersebut, dengan kelas selain "TIDAK BERPOTENSI".
- Toleransi 7 km digunakan untuk mengatasi poligon kabupaten/kota yang disederhanakan, sehingga titik yang berada sedikit di luar poligon (misalnya pulau kecil/pesisir) tetap mendapat kelas risiko kabupaten terdekat.
- Tidak berisiko = lokasi tidak berada dalam toleransi tersebut dari poligon risiko yang relevan.

## 4. Ketentuan Klasifikasi

Setiap lokasi WRS diberi satu kelas:

- **P1** = Berisiko gempa DAN tsunami (lokasi berada di area yang berisiko gempa bumi dan tsunami).
- **P2** = Berisiko gempa SAJA atau tsunami SAJA (lokasi berada di area yang berisiko salah satu dari gempa bumi atau tsunami).
- **P3** = Tidak berisiko (lokasi tidak berada di area yang berisiko gempa bumi maupun tsunami).

## 5. Metode

- Dilakukan Spatial Join (Within a distance) antara titik WRS dengan poligon risiko gempabumi (toleransi 7 km) dan tsunami (toleransi 7 km).
- Atribut kelas risiko gempa (`gmp_KELAS_GMP`) dan tsunami (`tsu_KELAS_TSUN`) digabungkan ke titik WRS.
- Field `RISK_CLASS` dihitung menggunakan ekspresi:
  - P1 jika gempa ada dan tsunami bukan "TIDAK BERPOTENSI"
  - P2 jika hanya salah satu yang berisiko
  - P3 jika tidak ada yang berisiko

## 6. Hasil Klasifikasi (500 lokasi WRS)

- P1: 364 lokasi
- P2: 136 lokasi
- P3: 0 lokasi

## 7. Output

- Layer analisis: `WRS_Risk` (di proyek `IRBI_2025_Risiko_Bencana.rgis`).
- Shapefile: `wrs_risk_class.shp` (EPSG:4326, 500 fitur).
- Symbology: Unique Values berdasarkan `RISK_CLASS` (P1 merah, P2 oranye).

Tanggal: 29 November 2026

---

# Cara Membuka File `.rgis` Melalui Web

File proyek RustGIS bernama `IRBI_2025_Risiko_Bencana.rgis`. Anda bisa membukanya melalui **RustGIS Web App**.

## Cara 1: Buka manual di web

1. Buka https://web.rustgis.app/
2. Klik **Open**.
3. Pilih file `IRBI_2025_Risiko_Bencana.rgis`.
4. Atau drag-and-drop file `.rgis` ke halaman web RustGIS.
5. Peta akan tampil beserta layer, simbologi, basemap, dan tampilan yang sudah disimpan.

## Cara 2: Buka langsung dengan URL `?project=`

RustGIS Web mendukung link langsung:

```
https://web.rustgis.app/?project=<URL-file-rgis-yang-di-encode>
```

Contoh file raw GitHub di repository ini:

```
https://raw.githubusercontent.com/ftharyanto/irbi-2025-risiko-bencana/main/IRBI_2025_Risiko_Bencana.rgis
```

Link web siap pakai:

```
https://web.rustgis.app/?project=https%3A%2F%2Fraw.githubusercontent.com%2Fftharyanto%2Firbi-2025-risiko-bencana%2Fmain%2FIRBI_2025_Risiko_Bencana.rgis
```

## Catatan penting

- File `.rgis` menyimpan proyek, layer vektor yang dimuat utuh, simbologi, dan tampilan.
- Basemap dan data web tetap perlu koneksi internet.
- Host file `.rgis` di server/static hosting yang mendukung **CORS** agar RustGIS Web bisa mengunduhnya. GitHub raw file dapat digunakan.
- Untuk kerja offline, unduh `.rgis` lalu buka lewat web app atau aplikasi desktop RustGIS.
- Jika file `.rgis` menautkan raster/data eksternal, pastikan data tersebut juga dapat diakses publik. Untuk paket lengkap dengan raster, gunakan `.rgispkg`.

---

# Lisensi / Kebijakan Penggunaan

- Data sumber diberikan oleh Badan Nasional Penanggulangan Bencana (BNPB).
- Kode/kelas risiko berasal dari Indeks Risiko Bencana Indonesia (IRBI) 2025.
- Keterbukaan endpoint publik tidak otomatis berarti lisensi terbuka bebas syarat. Periksa kebijakan BNPB/InaRISK dan sertakan atribusi sebelum redistribusi atau penggunaan komersial.
"