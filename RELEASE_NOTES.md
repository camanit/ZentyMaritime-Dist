# Release Notes — ZentyMaritime v0.1.0-alpha.5

**Tanggal Rilis:** 28 Desember 2026  
**Tag:** `v0.1.0-alpha.5`

### Pembaruan di `v0.1.0-alpha.5` (FIPS 204 ML-DSA-65 + RFC 8785 JCS Verification & Outer-Envelope Clarity)
- **Verifikasi Kriptografi Nyata FIPS 204 `ML-DSA-65` over RFC 8785 (JCS):**
  - Dukungan bawaan verifikasi tanda tangan **FIPS 204 `ML-DSA-65`** (*1952-byte raw public key* / *3309-byte signature*, empty context) atas kanonisasi JSON **RFC 8785 (JCS)** di `maritime_service/subsea_digest.py` dan `/api/subsea/verify-digest` (memakai `liboqs` bila tersedia atau *pure-Python* `dilithium-py`).
  - Penambahan kolom opsional **ML-DSA-65 Public Key Base64** di tab **Subsea Dock-Sync** (`frontend/index.html`) untuk verifikasi kriptografi *outer-envelope* secara luring.
- **Kejelasan Field Audit & Normalisasi Multi-Versi:**
  - Output verifikasi kini menampilkan eksplisit **`merkle_hash_alg`** (algoritma root Merkle jendela, mis. `SHA3-256`) vs. **`envelope_canonical_sha256`** (hash SHA-256 kanonik atas *outer-envelope JSON*), serta mempertahankan **`source_unit_id`** di samping `window_id` sintetis (tetap menjaga `digest_alg` & `digest_sha256` demi kompatibilitas).
- **Sinkronisasi Lintas Ekosistem `ZentyGlobal` & `ZentyQuetry v2.5.0-rfc.2`:**
  - Terintegrasi penuh dengan `ZentyGlobal` (`v2-rfc17` + *Dual-Horizon* `Y_conf` vs. `Y_a` + `maritime_subsea`).

### Termasuk Dari `v0.1.0-alpha.4`
- Profil `SUBSEA_ZERO_EGRESS` & `PORT_DOCK_SYNC_READ_ONLY`, estimator energi *AES-256 + ML-KEM-768* (`DESIGN_TARGET`), ekspor CSV/JSONL `v2-rfc17`, jalur offload `ZentyRaspy` (`:9547`), serta batas keselamatan **`LAB_SIMULATION_ONLY`** (bukan sertifikasi IMO MSC-FAL.1/Circ.3 maupun IACS UR E26/E27).
