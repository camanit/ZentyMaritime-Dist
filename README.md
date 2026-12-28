# ZentyMaritime-Dist

**ZentyMaritime** adalah lingkungan riset, simulasi, dan verifikasi **Post-Quantum Cryptography (PQC)** berbasis desktop lokal (`127.0.0.1:9557`) untuk ekosistem **Maritim, Pelabuhan, & Kapal Kargo**.

Dirancang agar berjalan *air-gapped* maupun terhubung secara lokal dengan **ZentyQuetry** (`:9527`) dan enclave **ZentyRaspy** (`:9547`).

> **Scope & Safety Boundary (`LAB_SIMULATION_ONLY`)**  
> ZentyMaritime berfokus pada riset manifest pelabuhan, distribusi chart **ECDIS S-100**, firmware kapal berumur panjang (20–30 tahun), benchmark tautan SATCOM (**Inmarsat Fleet L** / **VSAT Ku-Ocean** / **Port Dock Sync**), dan *Evidence Bundle* verifikasi offline antar pelabuhan (**Dock-to-Sea**). Membedakan siaran terbuka **AIS/VHF** dari saluran PKI/tanda tangan. Perangkat ini **BUKAN** perangkat navigasi operasional kapal dan belum tersertifikasi **IMO MSC-FAL.1/Circ.3** atau **IACS UR E26/E27**.

---

## Unduh & Jalankan (Windows x64)

1. Unduh **`ZentyMaritime-v0.1.0-alpha.5-windows-x64.zip`** dari folder [`releases/`](releases/) atau halaman **GitHub Releases**.
2. Ekstrak seluruh isi arsip ke folder lokal.
3. Jalankan **`start-zentymaritime.bat`** atau klik dua kali **`ZentyMaritime.exe`**.

### Verifikasi Integritas File
```powershell
Get-FileHash .\ZentyMaritime.exe -Algorithm SHA256
type .\SHA256SUMS.txt
```

---

## Fitur Utama

- **6 Skenario Verifikasi Manifest Maritim (`FREE`)**: `ALLOW`, `REJECT_INTEGRITY_OR_SIG`, `REJECT_DEPRECATED_POLICY`, `REJECT_KEY_STATE`, `REJECT_ANTI_ROLLBACK` (voyage `seq_no`), dan `QUARANTINE` (`ML-DSA-44`).
- **Ocean Datalink & Burst Loss Lab (`FREE`)**: Simulasi fragmentasi MTU & model Gilbert-Elliott pada `INMARSAT_FLEET_L`, `VSAT_KU_OCEAN`, dan `PORT_DOCK_SYNC` (perbandingan *Full PQC* vs *ML-KEM Session + HMAC*).
- **Dock-to-Sea 30-Day Offline Voyage Bundle (`FREE`)**: Ekspor dan verifikasi *stateless* arsip bukti deterministik antar pelabuhan.
- **Subsea Zero-Egress & BYODigest Sandbox (`FREE`)**: Validasi *read-only* `PORT_DOCK_SYNC_READ_ONLY` (`Y_a` Merkle check & kontinuitas *window*) tanpa akses ke `Y_conf` maupun log akustik mentah, verifikasi kriptografi **FIPS 204 `ML-DSA-65`** atas **RFC 8785 (JCS)**, ekspor benchmark `v2-rfc17` (CSV/JSONL), serta jalur offload `ZentyRaspy`.
- **ZentyQuetry Merkle Audit (`FREE`)**: Rantai hash + *Signed Tree Head (STH)* RFC 6962 berikat `policy_epoch`.
- **Port X.509 CBOM Scanner (`PRO`)**: Pemindaian sertifikat X.509 `.pem/.crt` gerbang pelabuhan & kalkulasi risiko **Mosca (X + Y > Z)**.
- **Fleet Dual-Control (`ENTERPRISE SOVEREIGN`)**: Simulasi persetujuan ganda 2-of-2 (`FLEET_OPS` + `CHIEF_ENGINEER`).

---

## Dokumen Terkait
- [Kebijakan Privasi (Zero Telemetry & Local-First)](PRIVACY.md)
- [Syarat & Ketentuan (Batas Regulasi & Lisensi)](TERMS.md)
- [Catatan Rilis `v0.1.0-alpha.5`](RELEASE_NOTES.md)
