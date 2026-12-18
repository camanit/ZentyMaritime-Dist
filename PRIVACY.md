# Kebijakan Privasi — ZentyMaritime (Local-First & Air-Gapped)

**Berlaku efektif:** 18 Desember 2026  
**Produk:** ZentyMaritime (`v0.1.0-alpha.1`) — Ekosistem Zenty / CTAR.Tech

1. **Zero Telemetry & Pemrosesan 100% Lokal**
   - ZentyMaritime berjalan sepenuhnya pada host lokal (`127.0.0.1:9557`) dan dirancang untuk lingkungan maritim *air-gapped* atau konektivitas terbatas.
   - Tidak ada data telemetri, daftar inventori sertifikat X.509 (`Port X.509 CBOM`), manifest kapal/ECDIS, log audit Merkle, maupun kunci lisensi yang dikirim ke server cloud eksternal.

2. **Penyimpanan Data Lokal**
   - File simulasi, *Evidence Bundle* (`logs/voyage_evidence_bundle.json`), rantai hash `logs/maritime_audit.jsonl`, dan file lisensi `license.lic` disimpan secara lokal pada direktori kerja pengguna.
   - Identitas node lokal (`ZMAR-NODE-*`) diturunkan secara deterministik hanya dari hash SHA-256 atribut perangkat keras lokal untuk mekanisme *node-binding* lisensi *offline*.

3. **Deteksi Pendamping Lokal**
   - Aplikasi hanya memeriksa ketersediaan port lokal `127.0.0.1:9527` (ZentyQuetry) dan `127.0.0.1:9547` (ZentyRaspy Plug) bila dijalankan di jaringan host/USB-LAN lokal yang sama. Tidak ada koneksi keluar ke internet.
