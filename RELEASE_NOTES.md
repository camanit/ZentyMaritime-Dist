# Release Notes — ZentyMaritime v0.1.0-alpha.1

**Tanggal Rilis:** 18 Desember 2026  
**Tag:** `v0.1.0-alpha.1`

### Ringkasan Rilis Perdana (Alpha 1)
- Aplikasi desktop lokal mandiri **`ZentyMaritime.exe`** (port `127.0.0.1:9557`) dengan arsitektur inti bersama `zenty_global`.
- Verifikasi manifest maritim & pelabuhan 6 skenario (`ECDIS S-100`, `cargo e-Manifest`, `AIS PKI Gateway`, `Port Berth Sync`, anti-rollback pelayaran, dan karantina `ML-DSA-44`).
- Benchmark tautan satelit laut & pelabuhan (`INMARSAT_FLEET_L`, `VSAT_KU_OCEAN`, `PORT_DOCK_SYNC`) beserta model Gilbert-Elliott *burst loss* (*ML-KEM Session + HMAC* vs *Full PQC*).
- *Dock-to-Sea Offline Voyage Evidence Bundle* + audit Merkle RFC 6962 & STH.
- Deteksi otomatis pendamping **ZentyQuetry** (`:9527`) dan **ZentyRaspy Plug** (`:9547`).
- Mekanisme lisensi **Community (Public-Good)** gratis serta verifikasi lisensi **Ed25519** luring untuk tier **PRO** & **ENTERPRISE SOVEREIGN** (`tools/license-keys/private_key.pem` tidak pernah disertakan dalam rilis publik).
