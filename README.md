# IRBI 2025 — Risiko Gempabumi & Tsunami
## Klasifikasi Lokasi WRS (Warning Receiver System)

Proyek ini mengklasifikasikan lokasi stasiun WRS berdasarkan paparan risiko gempa bumi dan tsunami pada tingkat kabupaten/kota berdasarkan data Indeks Risiko Bencana Indonesia (IRBI) 2025.

---

# Ketentuan Klasifikasi Lokasi WRS

## 1. Tujuan

Mengklasifikasikan lokasi stasiun WRS (Warning Receiver System) berdasarkan paparan risiko gempa bumi dan tsunami menurut Indeks Risiko Bencana Indonesia (IRBI) 2025 pada tingkat kabupaten/kota.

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

# Buka File .rgis Melalui Web

https://web.rustgis.app/?project=https%3A%2F%2Fraw.githubusercontent.com%2Fftharyanto%2Firbi-2025-risiko-bencana%2Fmain%2FIRBI_2025_Risiko_Bencana.rgis

---

# Referensi

* Badan Nasional Penanggulangan Bencana (BNPB). (2026). Indeks Risiko Bencana Indonesia (IRBI) Tahun 2025 (Vol. 04, No. 04). Jakarta: BNPB. Diakses melalui InaRISK: https://inarisk.bnpb.go.id
* Badan Nasional Penanggulangan Bencana (BNPB). InaRISK Geospatial Services. https://gis.bnpb.go.id
"