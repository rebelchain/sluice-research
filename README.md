# Laporan Riset Empiris Terverifikasi: Sluice (Compliant RWA Liquidation & Weekend T+0 Exit Engine di Stellar Soroban)

**Tanggal Verifikasi:** 17 Desember 2026  
**Periode Fokus Data:** Oktober - Desember 2026  
**Cakupan:** 14 item riset (7 aset & inisiatif RWA Stellar Mainnet + 7 protokol lending & infrastruktur RWA 2026), seluruhnya lulus validasi skema ketat (`14/14 PASS` via `validate_json.py`) dan disinkronkan dengan 9 tangkapan layar bukti primer live (`17 Des 2026`).  
**Kebijakan Integritas Data:** Zero-hallucination. Setiap angka merujuk langsung ke sumber primer atau tangkapan layar live. Data yang tidak tersedia pada sumber primer ditandai eksplisit sebagai `UNVERIFIED` / `null`.

---

## Bagian 1: Executive Summary & Tesis Produk Sluice

### Ringkasan Eksekutif

Jaringan Stellar telah bertransformasi menjadi salah satu pusat penerbitan Real-World Assets (RWA) terbesar di dunia, mencapai **$3.5B - $4.92B** total nilai RWA tertokenisasi pada Q4 2026 (RedStone Oct 2026; RWA.xyz Q4 2026). Namun, terjadi anomali struktural yang disebut **"Control Paradox"** dan **"Weekend Liquidity Mismatch"**:

1. **Modal RWA di Stellar hampir seluruhnya menganggur (`~99.9%` idle):** Dari `$3.5B - $4.92B` RWA di Stellar, hanya **`~$4.2M` (`~0.1%`)** yang aktif digunakan sebagai kolateral lending (RedStone Oct 2026), dan total likuiditas DEX RWA di Stellar hanya **`$8.7M`**.
2. **Likuidasi & exit instan rusak saat ukuran order membesar atau akhir pekan tiba:** Pengujian live di Aquarius Swap (`17 Des 2026`) menunjukkan swap `100,000 USDY` (`$115,561`) menghasilkan slippage **`-10.3%`** (kerugian langsung **`$11,862`**), sementara redemption primer Ondo USDY di Stellar bersifat manual pada hari kerja (`$5,000` min., tutup akhir pekan). Di sisi lain, Meridian 2026 mengonfirmasi bahwa **>40%** instant redemption Spiko terjadi pada sore, malam, atau akhir pekan, dan median waktu tunggu redemption RWA di Stellar adalah **>1 hari**.
3. **Infrastruktur oracle sudah lengkap, tetapi lapisan eksekusi likuidasi & T+0 exit di Soroban masih kosong:** RedStone telah menerbitkan **55 feed SEP-40** di Stellar dan meluncurkan **RedStone Settle** (T+0 liquidation auctions) untuk EVM sejak **April-Mei 2026**, namun hingga Desember 2026 belum tersedia di Stellar Soroban. Chainlink Data Feeds & Data Streams juga telah live di Stellar (`14 Okt 2026`), tetapi oracle hanya menyelesaikan _price discovery_, bukan _compliant liquidation execution_ maupun likuiditas USDC akhir pekan.

**Tesis Produk Sluice:** Sluice adalah **Compliant RWA Liquidation & Weekend T+0 Exit Engine** di Stellar Soroban yang menjembatani kesenjangan antara pasar uang 24/7 (seperti Blend V2) dengan jadwal settlement perbankan hari kerja (`T+1` / `T+2`) serta kontrol kepatuhan penerbit (`revocable`, `clawback_enabled`, hingga `AUTH_REQUIRED` / SEP-41 allowlist).

### Segmentasi Mekanis Pasar: Kelompok A (Hari Pertama) vs. Kelompok B (Ekspansi Institusional)

| Segmen Target                                              | Karakteristik Kontrol Kepatuhan                                                                                                                                              | Aset Utama di Stellar Mainnet                                                                                                                                       | Estimasi Nilai Terverifikasi (Okt-Des 2026)                                                                                 | Kesiapan Integrasi Sluice                                                                                                                                                               |
| :--------------------------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------ | :-------------------------------------------------------------------------------------------------------------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Kelompok A (Day-1 Permissionless Transfer / Revocable)** | `auth_required: false`, transfer sekunder terbuka di Soroban/SAC (`revocable` & `clawback_enabled` aktif pada USDY/USTRY/CETES/TESOURO; tanpa freeze/clawback pada `deJAAA`) | **Ondo USDY** (`$537.86M`), **Etherfuse USTRY** (`$12.05M`) + **CETES** (`$3.7M` / `34.84M` token) + **TESOURO** (`880.7K` token), **Centrifuge deJAAA** (`~$8.4M`) | **`~$562M+`** terverifikasi live on-chain (`~$594M` termasuk lintas Stablebonds & deRWA)                                    | **Siap Hari Pertama (Day-1):** Kontrak Soroban & LP Sluice dapat langsung mengeksekusi lelang atomik / Weekend T+0 Exit tanpa izin per-wallet pada transfer sekunder.                   |
| **Kelompok B (Permissioned Institutional & H1 2027)**      | `auth_required: true` (Classic) atau `PermissionManager` allowlist (Soroban SEP-41), wajib whitelisted liquidator/solver                                                     | **Spiko eurSAFO/EUTBL** (`~$2.5B` di Stellar), **Franklin Templeton BENJI** (**`$1.160B`** live Horizon Mainnet), **DTCC DTS** (target **H1 2027**)                 | **`~$3.66B+`** live (ekspansi melampaui `$2.9B+`), plus potensi triliunan dari DTCC H1 2027                                 | **Fase Ekspansi (Whitelisted LP Gate):** Membutuhkan LP/meja OTC yang masuk daftar allowlist penerbit agar Sluice dapat mengeksekusi likuidasi atomik tanpa melanggar kontrol regulasi. |
| **Catatan Audit Anomali (Excluded dari TAM Aktif)**        | Native SEP-41 Reg S permissioned                                                                                                                                             | **Realiz VuMe Bond 2030 (`TPT30`)**                                                                                                                                 | `$500M` nominal di RWA.xyz, tetapi audit Nov 2026 membuktikan **100% token di 1 dompet penerbit (`$0` investor eksternal)** | **Dikeluarkan dari TAM realistis:** Bukti penting mengapa analisis Sluice memisahkan _vanity nominal issuance_ dari likuiditas riil.                                                    |

### Ringkasan Matriks Klaster A (7 Aset & Inisiatif RWA Stellar Mainnet)

| Item Klaster A                        | Issuer / Contract                                               | Mainnet Value (USD)                                                                                                                     | Tipe Issuance                 | Auth Req                       | Freeze                       | Clawback                     | DEX $100k Slippage                                                             | Redemption Window                                            | DeFi Collateral (USD)                                                        |
| :------------------------------------ | :-------------------------------------------------------------- | :-------------------------------------------------------------------------------------------------------------------------------------- | :---------------------------- | :----------------------------- | :--------------------------- | :--------------------------- | :----------------------------------------------------------------------------- | :----------------------------------------------------------- | :--------------------------------------------------------------------------- |
| **Ondo USDY**                         | Ondo Global Markets (`GAJMPX...TADAZ6` / SAC `CB3Y...GAGP`)     | **`$537,858,111`** (17 Des 2026)                                                                                                        | Classic + SAC                 | `false`                        | `true`                       | `true`                       | **`-10.3%`** (`-$11,862` live Aquarius)                                        | Manual network, `$5k` min, hari kerja (weekend tutup)        | **`$0`** (tidak dilisting di Blend/Templar)                                  |
| **Etherfuse USTRY / CETES / TESOURO** | Etherfuse Liquid Mx (`GCRYUG...ATMYWC` / SAC `CBLV...PNUR`)     | **`$12.05M`** USTRY (live); **`$3.7M`** CETES (`34.84M` token, 1,415 akun live Horizon); TESOURO `880.7K` token (222 akun live Horizon) | Classic + SAC                 | `false`                        | `true`                       | `true`                       | **`USTRY 0.1%`**, **`CETES 0.3%`**, **`TESOURO 47% loss`** (RedStone Okt 2026) | Instant via Etherfuse app/SDK (KYC to redeem)                | **`~$380`** USTRY & **`~$80`** CETES di Templar + **`~$10K`** CETES di Blend |
| **Franklin Templeton BENJI**          | Franklin Templeton (`GBHNG...HZIW5`)                            | **`$1,159,563,987`** live Horizon (`1.160B` BENJI, `1,412` auth / `1,186` unauth, `0` contracts, `0` LPs)                               | Classic + SAC                 | `true`                         | `true`                       | `true`                       | N/A (diblokir `AUTH_REQUIRED`)                                                 | Intraday T+0 hari kerja (cutoff 17:00 ET, weekend tutup)     | **`$0`** (RedStone Sec 2.3 & `0` contracts Horizon)                          |
| **Spiko eurSAFO / EUTBL**             | Spiko Finance SAS (`CBOOC...7FZP`, `CBGV2...DDOF`)              | **`~$2.5B`** total Spiko di Stellar (`$1.65B` SAFO)                                                                                     | Native Soroban SEP-41         | `true` (`PermissionManager`)   | `true` (de-whitelist)        | `UNVERIFIED` (WASM)          | `N/A` (No DEX market, allowlisted only)                                        | Instant 24/7 via buffer (hingga €500k/hari); standar T+1/T+2 | **`$0`** (RedStone Sec 2.3)                                                  |
| **Realiz VuMe Bond 2030 (`TPT30`)**   | Realiz Digital Assets Fund / Bitbond (contract ID `UNVERIFIED`) | `$500,000,000` nominal (**1 wallet penerbit, `$0` raised**)                                                                             | Native Soroban SEP-41         | `UNVERIFIED` (Reg S whitelist) | `UNVERIFIED`                 | `UNVERIFIED`                 | `N/A` (No DEX market, 100% issuer-held)                                        | Maturitas Mar 2031; T+N `UNVERIFIED`                         | **`$0`** (100% di 1 wallet penerbit)                                         |
| **Centrifuge deJAAA**                 | Open Market Factory Ltd (`CC64W...YGSL`)                        | **`~$8.4M`** (`$19M` total `deJAAA+deJTRSY` - `$10.6M` `deJTRSY`, RedStone Sec 3.1)                                                     | Native Soroban SEP-41 (deRWA) | `false`                        | `false`                      | `false`                      | `UNVERIFIED` (`$8.7M` agregat DEX)                                             | Daily via Centrifuge (`$1,000` min); 24/7 DEX sekunder       | **`$4.2M`** agregat Stellar (`$3.558M` borrowed di Templar)                  |
| **DTCC Stellar 2027**                 | DTC / DTCC + SDF (SEC NAL 11 Des 2025)                          | **`$0`** (target live Stellar **H1 2027**)                                                                                              | Pilot / H1 2027 Soroban       | `N/A` (Belum live — H1 2027)   | `N/A` (Belum live — H1 2027) | `N/A` (Belum live — H1 2027) | `N/A` (Belum live — H1 2027)                                                   | `N/A` (Belum live — H1 2027)                                 | **`$0`**                                                                     |

---

## Bagian 2: Bukti Demand Global & Stellar (Klaster B)

Permintaan pasar untuk meminjam stablecoin menggunakan kolateral RWA berimbal hasil (yield-bearing Treasuries & AAA CLOs) telah terbukti secara masif di ekosistem EVM dan mulai meledak di Stellar begitu aset yang kompatibel tersedia.

### Ringkasan Matriks Klaster B (7 Protokol Lending & Infrastruktur 2026)

| Item Klaster B                      | Chain                                                           | RWA TVL (USD)                                                                    | Active Loans (USD)                                                  | Utilization / Metrik Utama                                                          | Mekanisme Likuidasi                                                                         | Gap di Stellar Soroban                                                                                            |
| :---------------------------------- | :-------------------------------------------------------------- | :------------------------------------------------------------------------------- | :------------------------------------------------------------------ | :---------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------ | :---------------------------------------------------------------------------------------------------------------- |
| **Morpho RWA**                      | Ethereum, Base, Polygon, Arbitrum                               | **`~$844M - $847M`** DefiLlama (`>$2B` broader vaults)                           | `~$900M` (laporan ekosistem; DefiLlama RWA-only `UNVERIFIED`)       | `~40% - 50%+` util; `mTBILL` hingga 96.5-98% LLTV                                   | Direct non-auction + **Liquidator Gates** + **Pre-Liquidation**                             | Stellar tidak punya Liquidator Gates, Pre-Liquidation, atau backstop T+0 akhir pekan                              |
| **Aave Horizon RWA**                | Ethereum Mainnet                                                | **`$224.94M`** (live DefiLlama 17 Des 2026)                                      | **`$118.25M`** (live DefiLlama 17 Des 2026)                         | `52.57%` Active Loans / TVL (`$343.19M` gross)                                      | Aave v3.3 permissioned, whitelisted liquidators, Chainlink NAVLink, bonus kalibrasi T+1/T+3 | Belum ada layer likuidasi institusional terkalibrasi T+0/T+1 di Soroban                                           |
| **Templar Protocol (`deJAAA`)**     | NEAR (kontrak) + Stellar (kolateral via NEAR Intents/MPC)       | **`$4.2M`** kolateral Stellar (`$3.838M` USDC supplied)                          | **`$3,558,257`** (`$3.558M` di `deJAAA`; `$257` di `USTRY`/`CETES`) | **`98.8%`** (`deJAAA` m1), **`89.9%`** (`deJAAA` m2); **`0.13%`** (`USTRY`/`CETES`) | Bot likuidator permissionless saat CR < `105%`/`111%`/`118%` via NEAR Chain Signatures      | Berjalan di NEAR (bukan native Soroban), gagal menarik aset `revocable/clawback`, tanpa weekend T+0 exit          |
| **Blend V2 (Stellar)**              | Stellar Soroban                                                 | **`~$10K`** RWA (`CETES` di 2 pool, RedStone Sec 2.1; `~$93M-$104M` overall TVL) | `UNVERIFIED` RWA-only (`~$15.32M` Blend Pools V2)                   | `~24%-27%` overall; insiden YieldBlox `USTRY` Feb 2026 (`$10.2M-$10.97M`)           | Dutch auction permissionless 400-ledger (`~33.3` mnt) + Backstop Module                     | Dutch auction permissionless gagal pada `AUTH_REQUIRED` & rentan slippage `-10.3%` / manipulasi oracle SDEX tipis |
| **RedStone Settle**                 | EVM (diluncurkan **April-Mei 2026**), Stellar (55 SEP-40 feeds) | `UNVERIFIED` standalone Settle (`~$2.2B` Oracle TVS)                             | `N/A` (Infrastruktur, bukan lending)                                | 55 SEP-40 feeds di Stellar; `<0.1%` RWA Stellar terpakai kolateral                  | Lelang Dutch sub-300ms antar KYC solvers untuk settlement T+0 di EVM                        | **RedStone Settle hingga Des 2026 belum tersedia di Stellar Soroban**; di Stellar baru sebatas price feeds        |
| **Stellar Meridian 2026 Briefing**  | Stellar (Classic + Soroban)                                     | **`~$3.5B - $4.92B`** RWA Stellar                                                | `UNVERIFIED` (`~$4.2M` / `~0.1%` kolateral)                         | `>$2B` redemption 2025, `~10,000` akun, `>40%` off-hours Spiko                      | Pilot repo DvP (Ascend/M1X 72-jam; Ownera/U.S. Bank/State Street 2-jam)                     | Gap terbesar: off-hours redemption >40% vs settlement >1 hari & Control Paradox                                   |
| **Chainlink on Stellar (Oct 2026)** | Stellar Soroban                                                 | `UNVERIFIED` Stellar TVS (`$4B+` ekosistem RWA Stellar)                          | `N/A` (Infrastruktur, bukan lending)                                | Data Feeds (`CDQB...ZLZ`) & Data Streams live `14 Okt 2026`; CCIP bertahap          | Price feeds & signed streams (OCR2 ECDSA Verifier)                                          | Oracle menyediakan harga 24/7, tetapi tidak mengeksekusi likuidasi patuh maupun exit USDC akhir pekan             |

### Bukti Visual Demand Global & Stellar (Live 17 Desember 2026)

![Aave Horizon RWA DefiLlama Live 17 Des 2026](evidence/Screenshot%202026-12-17%20020501.png)
_Gambar 1: DefiLlama live `Aave Horizon RWA` (diambil 17 Des 2026) menunjukkan `$224.94m` TVL di Ethereum dan `$118.25m` Active Loans terpisah (`$343.19m` gross supplied) — membuktikan permintaan pinjaman institusional terhadap kolateral RWA._

![RedStone Tabel Templar Protocol Markets](evidence/Screenshot%202026-12-17%20020742.png)
_Gambar 2: Tabel RedStone untuk Templar Markets (snapshot on-chain NEAR, 16 Okt 2026; diambil 17 Des 2026). Market `deJAAA (market 1)` terisi `98.8%` (`$3.20M/$3.24M`) dan `market 2` `89.9%` (`$358K/$398K`) pada rasio likuidasi `105%` (`~95%` LTV), sedangkan `USTRY` hanya `$223/$100K` dan `CETES` `$34/$100K`._

![RedStone Chart RWA Lending Collateral vs DEX Liquidity Stellar](evidence/Screenshot%202026-12-17%20020809.png)
_Gambar 3: Grafik RedStone (sumber RWA.xyz, DefiLlama, Templar on-chain; diambil 17 Des 2026). Kolateral lending RWA di Stellar hampir `$0` sebelum September 2026 lalu melonjak ke `$4.2M` begitu market `deJAAA` terbuka, sementara likuiditas DEX RWA Stellar baru `$8.7M`._

**Analisis Kunci untuk Mentor:**

- **Mengapa `deJAAA` habis `98.8%` sementara `USTRY` & `CETES` hanya `$257`?** Karena `deJAAA` menggunakan wrapper deRWA tanpa flag `freeze`/`clawback`, sehingga peminjam dapat melakukan _yield looping_ di LTV `~95%` dengan tenang. Sebaliknya, aset teregulasi dengan `revocable`/`clawback_enabled` (`USTRY`, `CETES`) dan likuiditas SDEX tipis terhambat di DeFi konvensional.
- **Pelajaran Insiden Blend V2 / YieldBlox (`22 Feb 2026`):** Ketika satu-satunya market maker `USTRY` di SDEX keluar, satu transaksi kecil memanipulasi oracle VWAP Reflector dari `~$1.05` ke `>$106`, menguras `~$10.2M-$10.97M` dari pool YieldBlox di Blend V2 (bukan bug kontrak Blend, melainkan bahaya murni menggantungkan likuidasi & pricing RWA pada orderbook DEX yang tipis).

---

## Bagian 3: Verifikasi On-Chain Aset & Target User Stellar

Pemeriksaan langsung di **StellarExpert (`17 Des 2026`)** terhadap dua aset terbesar Kelompok A (`USDY` dan `USTRY`) membuktikan bahwa keduanya **tidak** mengaktifkan `AUTH_REQUIRED`, sehingga secara teknis dapat diintegrasikan secara langsung oleh smart contract Soroban Sluice sejak hari pertama, sambil tetap menghormati flag `revocable` dan `clawback_enabled`.

![StellarExpert Live Ondo USDY 17 Des 2026](evidence/Screenshot%202026-12-17%20013954.png)
_Gambar 4: StellarExpert live `USDY` (`ondo.finance`, diambil 17 Des 2026). Issuer `GAJMPX...TADAZ6`, Soroban SAC `CB3Y...GAGP`, Supply `467,463,283 USDY`, Market Cap `$537,858,111`, Trustlines `3,460 total / 727 funded`, Flags `revocable, clawback_enabled` (`auth_required: false`)._

![StellarExpert Live Etherfuse USTRY 17 Des 2026](evidence/Screenshot%202026-12-17%20014034.png)
_Gambar 5: StellarExpert live `USTRY` (`etherfuse.com`, diambil 17 Des 2026). Issuer `GCRYUG...ATMYWC`, Soroban SAC `CBLV...PNUR`, Supply `11,125,090 USTRY`, Market Cap `$12,053,612`, Trustlines `1,190 total / 318 funded`, Flags `revocable, clawback_enabled` (`auth_required: false`)._

### Profil Target User & Distribusi Dompet RWA Stellar

| Metrik Populasi & Konsentrasi Pemegang RWA Stellar                         | Nilai Terverifikasi                                                                                                                                                                      | Sumber Primer & Tanggal                           |
| :------------------------------------------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------ |
| **Ondo USDY Holders (Stellar Mainnet)**                                    | **`3,460` trustlines / `727` funded accounts** (`44,892` payments, `563,805` trades)                                                                                                     | StellarExpert live (`17 Des 2026`)                |
| **Etherfuse USTRY Holders (Stellar Mainnet)**                              | **`1,190` trustlines / `318` funded accounts** (`65,949` payments, `1,804,412` trades)                                                                                                   | StellarExpert live (`17 Des 2026`)                |
| **Total Non-Zero RWA Addresses di Stellar**                                | **`16,755` alamat** (median saldo **`$2,689`**, rata-rata **`$212,000`**)                                                                                                                | RedStone Research Report (Okt 2026)               |
| **Konsentrasi Whale / Institusional (Top 1%)**                             | **`168` alamat** memegang **`70%`** dari total nilai RWA Stellar                                                                                                                         | RedStone Research Report (Okt 2026)               |
| **Total RWA Holders (Agregat Q4 2026)**                                    | **`23,907` holders** (Distributed Asset Value `~$4.92B`)                                                                                                                                 | RWA.xyz Stellar (Q4 2026)                         |
| **Akun Aktif Redemption 2025**                                             | **`~10,000` akun** (`>$2B` volume redemption, median tiket **`$2,000`**)                                                                                                                 | Meridian 2026 Briefing / RedStone (`17 Des 2026`) |
| **Distribusi Dompet Aktif `>=$10K` (RedStone Section 1.1 "Who holds it")** | **`7,177` dompet aktif `>=$10K`** dari total `16,755` alamat non-zero: `4,492` dompet (`$10K-$100K`) + `2,335` dompet (`$100K-$1M`) + `311` dompet (`$1M-$10M`) + `39` dompet (`>=$10M`) | RedStone Research Report (Okt 2026, Section 1.1)  |

**Implikasi Target User untuk Sluice:**

1. **Lapisan Ritel-Menengah & Treasury Kecil (`~10,000` akun aktif redemption, median tiket `$2,000`, `4,492` dompet `$10K-$100K`, `727` funded USDY, `318` funded USTRY):** Membutuhkan **Weekend T+0 Exit** cepat tanpa menunggu >1 hari atau terbentur minimum manual redemption Ondo (`$5,000`).
2. **Lapisan Whale & Desk Institusional (`2,335` dompet `$100K-$1M`, `311` dompet `$1M-$10M`, `39` dompet `>=$10M`; top 1% = `168` alamat pemegang `70%` nilai):** Mustahil melakukan exit `$100,000+` lewat DEX Stellar karena slippage `-10.3%` — segmen inilah yang paling membutuhkan **Sluice Direct Atomic Settlement (LP / Meja OTC Ter-KYC)** dan **On-Chain Dutch Auction Liquidation** agar aset mereka bisa dipakai sebagai kolateral secara aman.

---

## Bagian 4: Bukti Rasa Sakit Nyata (Live Slippage & Weekend Gap)

Bagian ini membuktikan secara empiris bahwa pengguna dan protokol lending di Stellar saat ini **dipaksa memilih antara dua opsi yang sama-sama merugikan**: menelan slippage brutal di DEX, atau menunggu >1 hari (bahkan 48-72 jam saat akhir pekan) di jalur redemption primer.

### 1. Uji Live Slippage Aquarius Swap (`17 Desember 2026`)

![Aquarius Swap Live 10,000 USDY ke USDC 17 Des 2026](evidence/Screenshot%202026-12-17%20020833.png)
_Gambar 6: Live Aquarius Swap `10,000 USDY` (`$11,558`) → `11,441.95511 USDC` (`$11,479`), slippage `-0.7%`, kurs efektif `1 USDY = 1.1441955 USDC` (diambil 17 Des 2026)._

![Aquarius Swap Live 100,000 USDY ke USDC 17 Des 2026](evidence/Screenshot%202026-12-17%20020846.png)
_Gambar 7: Live Aquarius Swap `100,000 USDY` (`$115,561`) → `103,408.6936702 USDC` (`$103,699`), slippage **`-10.3%`** (kerugian eksekusi **`$11,862`**), kurs efektif jatuh ke `1 USDY = 1.0340869 USDC` (diambil 17 Des 2026)._

| Ukuran Order / Likuidasi `USDY → USDC` | Nilai Pasar (`USDY`) | Output `USDC` di Aquarius (Live 17 Des 2026) | Slippage / Kerugian DEX   | Sluice Direct Atomic Settlement (Dutch Auction Mulai `99.5%` NAV, -50 bps) | Penghematan Bersih |
| :------------------------------------- | :------------------- | :------------------------------------------- | :------------------------ | :------------------------------------------------------------------------- | :----------------- |
| **`10,000 USDY`**                      | `$11,558`            | `11,441.96 USDC` (`$11,479`)                 | `-0.7%` (`-$79`)          | `~0.50%` (`~$58` pada harga awal lelang `99.5%` NAV)                       | `~$21`             |
| **`100,000 USDY`**                     | `$115,561`           | `103,408.69 USDC` (`$103,699`)               | **`-10.3%` (`-$11,862`)** | `~0.50%` (`~$578` pada harga awal lelang `99.5%` NAV)                      | **`~$11,284`**     |

> **Dampak ke Protokol Lending (Blend V2):** Jika sebuah posisi pinjaman `$100,000` dengan kolateral `USDY` (LTV 90%) dilikuidasi pada hari Sabtu, likuidator yang membuang `USDY` ke Aquarius menanggung slippage `-10.3%` — langsung memicu **bad debt** yang melampaui margin 10% dan menggerus Backstop Module Blend V2.

### 2. Bukti Empiris Permintaan Redemption Akhir Pekan & Waktu Tunggu (`Meridian 2026`)

![Meridian 2026 Briefing Spiko dan RedStone Redemption](evidence/Screenshot%202026-12-17%20020945.png)
_Gambar 8: Kutipan resmi Meridian 2026 Briefing (diambil 17 Des 2026) — Paul-Adrien Hyppolite (Spiko, `23:06`): **>40%** instant redemptions Spiko terjadi di sore, malam, atau akhir pekan; Marcin Kazmierczak (RedStone, `3:56` & `10:03`): Stellar mencatat **>$2B** RWA redemptions pada 2025 di hampir `10,000` akun._

![Meridian 2026 Briefing Redemption Median Wait Time](evidence/Screenshot%202026-12-17%20021043.png)
_Gambar 9: Kutipan resmi Meridian 2026 Briefing — Redemption (diambil 17 Des 2026): Median waktu redemption RWA di Stellar adalah **lebih dari 1 hari (`>1 day`)**, dengan hampir `10,000` akun melakukan redemption pada median tiket **`$2,000`**._

---

## Bagian 5: Arsitektur 4 Pihak, Trade-Off Jujur & Daftar Sumber Primer

### Arsitektur 4 Pihak Sluice di Stellar Soroban

Untuk memutus ketergantungan pada orderbook DEX yang tipis tanpa menciptakan risiko _idle capital_ pada pool likuiditas, Sluice menggunakan arsitektur 4 pihak yang terkunci:

1. **Lender USDC:**
   - Investor biasa tanpa KYC yang menyetorkan `USDC` ke kontrak `sluice-vault` untuk memperoleh imbal hasil bunga pasif dari pinjaman yang dijamin kolateral RWA.
2. **Borrower / RWA Holder:**
   - Pemegang aset RWA (`USDY`, `USTRY`, `deJAAA` pada Kelompok A; aset `AUTH_REQUIRED` pada Kelompok B) yang menjaminkan RWA ke `sluice-vault` untuk meminjam `USDC`, atau mengajukan **Weekend T+0 Exit** saat jalur redemption penerbit tutup.
3. **Sluice Soroban Contracts (`price-adapter`, `sluice-vault`, `sluice-settlement`):**
   - **`price-adapter`:** Oracle hybrid yang menggabungkan **Chainlink Testnet Proxy + RedStone SEP-40** dengan _staleness check_ serta **Weekend LTV Haircut** otomatis untuk meredam risiko volatilitas saat pasar tradisional tutup.
   - **`sluice-vault`:** Menyimpan jaminan RWA dan posisi utang dengan **Fail-Closed Balance-Diff Circuit Breaker 2 lapis**: (1) pengecekan otomatis `actual_balance >= recorded_balance` pada setiap operasi kritis, dan (2) fungsi permissionless `reconcile_and_trip` yang dapat dipanggil siapa saja untuk membekukan status vault (`FROZEN`) dan mencatat `deficit` secara permanen on-chain bila terjadi clawback L1 atau ketidaksesuaian saldo.
   - **`sluice-settlement`:** Mengorkestrasi **100% On-Chain Dutch Auction** (harga turun linear dari `99.5%` hingga lantai `92%` NAV) serta eksekusi atomik _Weekend T+0 Exit_.
4. **LP / Meja OTC Ter-KYC (Pola A — Direct Atomic Settlement):**
   - LP memegang `USDC` langsung di dompet mereka sendiri (**nol _idle capital_** yang terkunci di kontrak). Ketika lelang likuidasi atau permintaan _Weekend T+0 Exit_ terbuka, LP mengeksekusi **100% On-Chain Dutch Auction** (`99.5% -> 92%` NAV) atau _Weekend T+0 Exit_ dalam **1 transaksi atomik** (`USDC` masuk melunasi utang/membayar holder, RWA berpindah ke dompet LP), lalu LP mencairkan RWA tersebut ke penerbit pada hari kerja (`1.00x NAV`).

### Trade-Off Jujur & Batasan Sistem

- **On-Chain Dutch Auction vs. Off-Chain Solver 300ms:** Sluice memilih **100% On-Chain Dutch Auction** (`99.5% -> 92%` NAV) di Soroban daripada lelang off-chain sub-300ms (seperti RedStone Settle di EVM). Trade-off: kecepatan penyelesaian tidak sub-detik dan membutuhkan waktu beberapa ledger agar harga menemukan keseimbangan pasar, tetapi seluruh mekanisme transparan, auditable on-chain, tanpa dependensi _off-chain auction server_ terpusat.
- **Direct Atomic Settlement vs. Pre-Funded Pool:** Menggunakan Pola A (LP memegang `USDC` di dompet sendiri, nol _idle capital_) menghilangkan biaya peluang dan risiko kontrak menahan cadangan besar yang menganggur. Trade-off: kapasitas exit instan bergantung pada kesiapan bot/likuiditas aktif meja OTC/LP saat akhir pekan; jika tidak ada LP yang mengisi hingga lantai `92%` NAV, lelang menunggu hingga LP tersedia atau hari kerja tiba.
- **Onboarding Allowlist Penerbit untuk Kelompok B (`BENJI`, `Spiko`, `DTCC`):** Smart contract Soroban tidak dapat memintas `AUTH_REQUIRED_FLAG` (Classic) maupun `PermissionManager` (SEP-41). Ekspansi dari Kelompok A (siap Hari-1) ke Kelompok B mensyaratkan entitas LP/meja OTC Sluice menyelesaikan onboarding KYB/allowlist resmi dengan penerbit terkait.
- **Batasan Clawback (Fail-Closed Containment, Bukan Pencegahan L1):** Sluice **tidak dapat mencegah** eksekusi `AUTH_CLAWBACK_ENABLED_FLAG` atau `AUTH_REVOCABLE_FLAG` oleh penerbit di Layer 1 Stellar. Fokus Sluice adalah **fail-closed containment**: melalui Balance-Diff Circuit Breaker 2 lapis (`actual_balance >= recorded_balance` + `reconcile_and_trip`), setiap penyusutan saldo kolateral segera membekukan vault (`FROZEN`) dan mengunci nilai `deficit` secara transparan on-chain agar kerugian tidak menyebar atau dieksploitasi oleh penarikan berantai.
- **Pemisahan Status Live vs. Target:** Kontrak Sluice berada pada tahap desain/validasi pra-mainnet; laporan ini adalah bukti empiris pasar, bukan metrik produksi live Sluice.

### Ringkasan Validasi JSON (`validate_json.py`) & Daftar Field `UNVERIFIED`

Seluruh 14 file JSON di `.research/sluice-validation/results/` lulus validasi skema ketat:

- **Klaster A (`fields-cluster-a.yaml`):** `7/7 PASS` (`100.0%` coverage pada 16 field)
- **Klaster B (`fields-cluster-b.yaml`):** `7/7 PASS` (`100.0%` coverage pada 13 field)
- **Master Schema (`fields.yaml`):** `14/14 PASS`

**Daftar Sisa Field `UNVERIFIED` (12 field dari 14 JSON — turun dari 33 field setelah verifikasi Horizon Mainnet API & RedStone Okt 2026):**

- **0 field `UNVERIFIED` (6 file bersih 100%):** `ondo_usdy.json`, `etherfuse_ustry_cetes_tesouro.json`, `franklin_templeton_benji.json`, `dtcc_stellar_2027.json`, `aave_horizon_rwa.json`, `templar_protocol_dejaaa.json`.
- **Data yang memang tidak dipublikasikan secara terbuka (8 file, 12 field):**
  - `realiz_vume_bond_2030.json` (5): `issuer` (contract ID `C...` tidak dipublikasikan), `auth_required`, `freeze_enabled`, `clawback_enabled`, `redemption_window` (`dex_100k_slippage` = `N/A`, `defi_collateral_used_usd` = `$0`).
  - `spiko_eursafo_eutbl.json` (1): `clawback_enabled` (bytecode WASM tidak diinspeksi langsung).
  - `centrifuge_dejaaa.json` (1): `dex_100k_slippage` (belum ada quote live `$100k` swap khusus `deJAAA`).
  - `morpho_rwa.json` (1): `active_loans_usd` (RWA-only dari laporan ekosistem, bukan breakdown DefiLlama).
  - `blend_v2_stellar.json` (1): `active_loans_usd` (subtotal RWA-only pinjaman aktif Blend Pools V2 tidak dipisahkan DefiLlama).
  - `redstone_settle.json` (1): `rwa_tvl_usd` (volume standalone Settle di EVM tidak dipublikasikan terbuka).
  - `stellar_meridian_2026_institutional_briefing.json` (1): `active_loans_usd` (agregat pinjaman RWA Soroban tidak diungkapkan dalam briefing).
  - `chainlink_on_stellar_oct_2026.json` (1): `rwa_tvl_usd` (TVS khusus Stellar tidak dipisahkan).

---

### Daftar Lengkap URL Sumber Primer Aktif (Clickable)

**Klaster A — RWA Stellar Mainnet & Penerbit:**

1. StellarExpert Ondo USDY: https://stellar.expert/explorer/public/asset/USDY-GAJMPX5NBOG6TQFPQGRABJEEB2YE7RFRLUKJDZAZGAD5GFX4J7TADAZ6
2. Ondo Finance Documentation: https://docs.ondo.finance
3. StellarExpert Etherfuse USTRY: https://stellar.expert/explorer/public/asset/USTRY-GCRYUGD5NVARGXT56XEZI5CIFCQETYHAPQQTHO2O3IQZTHDH4LATMYWC
4. Etherfuse Documentation: https://docs.etherfuse.com/
5. Franklin Templeton FOBXX / BENJI: https://www.franklintempleton.com/FOBXX
6. RWA.xyz BENJI & FOBXX: https://app.rwa.xyz/assets/BENJI · https://app.rwa.xyz/assets/FOBXX
7. StellarExpert BENJI: https://stellar.expert/explorer/public/asset/BENJI
8. Stellar Press Release — Spiko SAFO: https://stellar.org/press/safo-becomes-the-worlds-largest-tokenized-fund-seven-months-after-launch
9. Spiko Documentation & Contracts: https://docs.spiko.io · https://github.com/spiko-tech/contracts
10. StellarExpert Spiko EUTBL Contract: https://stellar.expert/explorer/public/contract/CBGV2QFQBBGEQRUKUMCPO3SZOHDDYO6SCP5CH6TW7EALKVHCXTMWDDOF
11. RWA.xyz Realiz VuMe Bond 2030 (`TPT30`): https://app.rwa.xyz/assets/TPT30
12. Centrifuge & RedStone Stellar RWA Report: https://blog.redstone.finance/blog/from-issuance-to-markets-pricing-rwas-on-stellar · https://centrifuge.io
13. DTCC Press Release — DTC Tokenization Service on Stellar (May 27, 2026): https://www.dtcc.com/news/2026/may/27/dtcs-tokenization-service-to-connect-with-stellar-public-blockchain
14. Stellar Press Release — DTC Tokenization Service: https://stellar.org/press-releases/dtcs-tokenization-service-to-connect-with-the-stellar-public-blockchain
15. SEC Division of Trading and Markets No-Action Letter (Dec 11, 2025): https://www.sec.gov/files/tm/no-action/dtc-nal-121125.pdf

**Klaster B — RWA Lending Demand & Infrastruktur 2026:**

16. DefiLlama RWA Dashboard: https://defillama.com/rwa
17. DefiLlama Morpho Blue & Docs: https://defillama.com/protocol/morpho-blue · https://docs.morpho.org/ · https://github.com/morpho-org/pre-liquidation
18. DefiLlama Aave Horizon RWA: https://defillama.com/protocol/aave-horizon-rwa
19. Aave Labs Blog — Aave Horizon: https://aave.com/blog/aave-horizon-launches · https://aave.com/blog/how-aave-horizon-is-built-to-support-institutions
20. Templar Protocol: https://www.templarfi.org · https://docs.templarfi.org
21. DefiLlama Blend Pools V2 & Blend Docs: https://defillama.com/protocol/blend-pools-v2 · https://docs.blend.capital/ · https://github.com/blend-capital/blend-contracts-v2
22. RedStone Settle Launch Blog (Apr 28, 2026): https://blog.redstone.finance/2026/04/28/redstone-settle-bringing-instant-settlement-to-real-world-assets-liquidations/
23. RedStone Stellar RWA Research Report (Oct 2026): https://www.redstone.finance/research/next-phase-rwa-stellar-2026
24. DefiLlama RedStone Oracles: https://defillama.com/oracles/RedStone
25. Chainlink Data Feeds on Stellar Docs & CCIP: https://docs.chain.link/data-feeds/stellar/using-data-feeds · https://docs.chain.link/ccip
26. Stellar Blog — Chainlink Data Feeds & Data Streams on Stellar (Oct 2026): https://stellar.org/blog/developers/ways-to-read-chainlink-prices-on-stellar-data-feeds-and-data-streams
27. RWA.xyz Stellar Network Dashboard: https://app.rwa.xyz/networks/stellar
28. Stellar Meridian 2026 Institutional Briefing (Primary): https://stellar.org/blog/foundation-news/meridian-2026-institutional-briefing
29. Stellar Horizon Mainnet API Live (`BENJI`, `17 Des 2026`): https://horizon.stellar.org/assets?asset_code=BENJI&asset_issuer=GBHNGLLIE3KWGKCHIKMHJ5HVZHYIK7WTBE4QF5PLAKL4CJGSEU7HZIW5
30. Stellar Horizon Mainnet API Live (`CETES` & `TESOURO`, `17 Des 2026`): https://horizon.stellar.org/assets?asset_code=CETES&asset_issuer=GCRYUGD5NVARGXT56XEZI5CIFCQETYHAPQQTHO2O3IQZTHDH4LATMYWC · https://horizon.stellar.org/assets?asset_code=TESOURO&asset_issuer=GCRYUGD5NVARGXT56XEZI5CIFCQETYHAPQQTHO2O3IQZTHDH4LATMYWC

**Bukti Primer Tangkapan Layar Live (`17 Desember 2026`, terlampir di `.research/sluice-validation/evidence/`):**

- `Screenshot 2026-12-17 013954.png` (StellarExpert `USDY`)
- `Screenshot 2026-12-17 014034.png` (StellarExpert `USTRY`)
- `Screenshot 2026-12-17 020501.png` (DefiLlama `Aave Horizon RWA`)
- `Screenshot 2026-12-17 020742.png` (RedStone Table `Templar Markets`)
- `Screenshot 2026-12-17 020809.png` (RedStone Chart `Stellar RWA Lending Collateral vs DEX Liquidity`)
- `Screenshot 2026-12-17 020833.png` (Aquarius Swap `10,000 USDY → USDC`, `-0.7%`)
- `Screenshot 2026-12-17 020846.png` (Aquarius Swap `100,000 USDY → USDC`, `-10.3%`)
- `Screenshot 2026-12-17 020945.png` (Meridian 2026 Briefing — Spiko `>40%` off-hours & Stellar `>$2B` redemptions)
- `Screenshot 2026-12-17 021043.png` (Meridian 2026 Briefing — Redemption `>1 day` median & `$2,000` median ticket)
