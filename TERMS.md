# Syarat & Ketentuan Penggunaan — ZentyMaritime

**Produk:** ZentyMaritime (`v0.1.0-alpha.1`)  
**Cakupan:** Simulasi Riset & Pengujian Laboratorium Kriptografi Pasca-Kuantum (PQC) Maritim

1. **Batas Regulasi & Keselamatan (`LAB_SIMULATION_ONLY`)**
   - ZentyMaritime adalah lingkungan riset, simulasi, dan pengujian interoperabilitas **Post-Quantum Cryptography (PQC)** untuk ekosistem maritim, pelabuhan, chart ECDIS S-100, e-Manifest, dan tautan SATCOM (Inmarsat/VSAT).
   - Perangkat lunak ini **BUKAN** perangkat navigasi operasional kapal dan **BELUM** tersertifikasi menurut **IMO MSC-FAL.1/Circ.3**, **IMO MSC.428(98)**, maupun **IACS UR E26 / E27**.
   - Dilarang keras menghubungkan atau menempatkan keluaran prototipe ini secara langsung ke sistem navigasi aktif jembatan kapal (*live bridge navigation*), kendali mesin utama (*main propulsion PLC*), atau sistem keselamatan maritim tanpa audit dan sertifikasi kelaiklautan resmi.

2. **Lisensi Tier & Transparansi Kriptografi**
   - Mode **Community (Public-Good)** gratis untuk riset publik, pengujian 6 skenario verifikasi manifest, benchmark datalink SATCOM, *Dock-to-Sea Evidence Bundle*, dan verifikasi rantai audit ZentyQuetry.
   - Fitur **PRO** (*Port X.509 CBOM*) dan **ENTERPRISE SOVEREIGN** (*Fleet Dual-Control 2-of-2*) dibuka secara luring melalui tanda tangan **Ed25519** lokal pada file `license.lic`.
   - Jika pustaka native `liboqs` tidak tersedia pada sistem target, mode verifikasi menandainya secara jujur sebagai `REAL_ED25519_PLUS_LAB_PQC_ENVELOPE` (tidak pernah memalsukan tanda tangan ML-DSA asli).
