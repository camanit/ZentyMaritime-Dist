# Release Notes — ZentyMaritime v0.1.0-alpha.4

**Tanggal Rilis:** 28 Desember 2026  
**Tag:** `v0.1.0-alpha.4`

### Pembaruan di `v0.1.0-alpha.4` (Subsea Zero-Egress, BYODigest Sandbox & `ZentyGlobal v2-rfc17`)
- **Profil `SUBSEA_ZERO_EGRESS` & `PORT_DOCK_SYNC_READ_ONLY`:**
  - Penambahan profil kanal bawah laut pasif (`SUBSEA_ZERO_EGRESS`) di `policy/maritime_policy.json` dan `maritime_probe.py`, lengkap dengan estimator energi *hybrid key wrapping* **AES-256 + ML-KEM-768** (`DESIGN_TARGET`).
  - Pemisahan eksplisit **`Y_conf`** (*local key-sealed envelope*) vs. **`Y_a`** (*compact verification digest* + rantai kontinuitas `window_seq` & `prev_window_digest_sha256`), serta penegakan batas *Zero-Internal-Leakage* (`REJECT_BOUNDARY_LEAK`).
- **Tab UI & API Baru — Subsea Dock-Sync & BYODigest Sandbox (`:9557`):**
  - `GET /api/subsea/sample-digest`, `POST /api/subsea/verify-digest`, dan `GET /api/subsea/nda-boundary` untuk validasi offline *read-only digest* pihak ketiga dan tinjauan batas *mutual NDA*.
- **Integrasi `ZentyGlobal v2-rfc17` & Ekspor Benchmark Reprodusibel:**
  - Penambahan `GET /api/benchmarks/export?fmt=csv|jsonl` (`LAB_BENCHMARK` CSV/JSONL), kontrak `maritime_subsea` di `ZentyGlobal`, dan redaksi otomatis metadata subsea/geospasial pada sinkronisasi opt-in `gplay.ctar.tech`.
- **Jalur Offload `ZentyRaspy` Hardware Plug (`:9547`):**
  - Penambahan `POST /api/raspy/offload-benchmark` dan `POST /api/raspy/offload-verify` untuk offload verifikasi ECDIS S-100 dan benchmark ke `ZentyRaspy` apabila terhubung.
- **Batas Keselamatan (`LAB_SIMULATION_ONLY`):**
  - Tetap merupakan simulasi laboratorium lokal; angka pra-produksi ditandai `DESIGN_TARGET` dan bukan sertifikasi IMO MSC-FAL.1/Circ.3 maupun IACS UR E26/E27.
