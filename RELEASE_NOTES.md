# Release Notes — ZentyMaritime v0.1.0-alpha.3

**Tanggal Rilis:** 18 Desember 2026  
**Tag:** `v0.1.0-alpha.3`

### Pembaruan di `v0.1.0-alpha.3` (Private Tenant `X-API-KEY` untuk `gplay.ctar.tech`)
- **Dukungan Private Tenant `X-API-KEY` (`gplay.ctar.tech`):**
  - Pengguna publik kini dapat mendaftar di **`https://gplay.ctar.tech`** untuk memperoleh **`X-API-KEY`** pribadi mereka sendiri (terisolasi per *tenant*) dan memasukkannya pada tab **ZentyQuetry Audit** untuk Opt-In Sync & tarik rekomendasi AI maritim (`/api/gplay/sync` dan `/api/gplay/patterns`).
  - Mode *default* tetap **100% Air-Gap / Gratis tanpa API Key**, dan pengiriman Opt-In tidak pernah membawa kunci privat, sertifikat mentah, maupun tanda tangan mentah.
- **Seluruh Fitur `v0.1.0-alpha.1` & `alpha.2` Tetap Hadir:**
  - Verifikasi 6 skenario maritim (`ECDIS S-100`, `cargo e-Manifest`, `AIS PKI Gateway`, `Port Berth Sync`, voyage `seq_no` anti-rollback, karantina `ML-DSA-44`).
  - Simulasi Gilbert-Elliott *burst loss* pada `INMARSAT_FLEET_L`, `VSAT_KU_OCEAN`, dan `PORT_DOCK_SYNC`.
  - *Dock-to-Sea 30-Day Offline Voyage Evidence Bundle* + audit Merkle RFC 6962 & STH, deteksi **ZentyQuetry** (`:9527`) dan **ZentyRaspy Plug** (`:9547`), serta lisensi Ed25519 luring.
