# Release Notes — ZentyMaritime v0.1.0-alpha.2

**Tanggal Rilis:** 18 Desember 2026  
**Tag:** `v0.1.0-alpha.2`

### Pembaruan di `v0.1.0-alpha.2` (Terhubung ke `ZentyGlobal` ↔ `gplay.ctar.tech`)
- **Indikator & Panel `ZentyGlobal: GPlay Ready`:**
  - Header kini menampilkan lencana **`ZentyGlobal: GPlay Ready`** sebagai penanda keterhubungan ke inti bersama `zenty_global`.
  - Tab **ZentyQuetry Audit** kini menyertakan kontrol **CTAR.Tech GPlay PQC DataBank Sync (Opt-In via ZentyGlobal)** (`POST /api/gplay/sync` & `/api/gplay/patterns`) dengan mode default **Air-Gapped Active** (antre lokal di `logs/gplay_outbox.jsonl`) serta opsi *pull* rekomendasi PQC maritim dari `gplay.ctar.tech`.
- **Seluruh Fitur `v0.1.0-alpha.1` Tetap Hadir:**
  - Verifikasi 6 skenario maritim (`ECDIS S-100`, `cargo e-Manifest`, `AIS PKI Gateway`, `Port Berth Sync`, voyage `seq_no` anti-rollback, karantina `ML-DSA-44`).
  - Simulasi Gilbert-Elliott *burst loss* pada `INMARSAT_FLEET_L`, `VSAT_KU_OCEAN`, dan `PORT_DOCK_SYNC`.
  - *Dock-to-Sea 30-Day Offline Voyage Evidence Bundle* + audit Merkle RFC 6962 & STH, deteksi **ZentyQuetry** (`:9527`) dan **ZentyRaspy Plug** (`:9547`), serta lisensi Ed25519 luring (`PRO` & `ENTERPRISE SOVEREIGN`).
