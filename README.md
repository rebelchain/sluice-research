# Sluice Research: Primary Market Evidence Pack

24/7 Instant RWA Exit (`T+0` in 5 seconds) & Compliant SAC Clawback Safety Lock on Stellar Soroban (Protocol 30)

[Versi Bahasa Indonesia](README.id.md) · **Product Repository:** [rebelchain/sluice](https://github.com/rebelchain/sluice) · **Live Demo:** [sluice-fawn.vercel.app](https://sluice-fawn.vercel.app) · **Zero-Wallet Judge Tour:** [sluice-fawn.vercel.app/judge](https://sluice-fawn.vercel.app/judge)

- **Verification Date:** Dec 17, 2026 (focus period: Oct-Dec 2026)
- **Scope:** `14 verified items` (7 Stellar Mainnet RWA assets/initiatives + 7 RWA lending & infrastructure protocols), `14/14 PASS` schema validation, `9 live screenshots` in [`evidence/`](evidence/), and `30 primary sources`
- **Zero-Hallucination Policy:** Every number cites a primary source or live Dec 17, 2026 screenshot. Any field not publicly disclosed in primary sources is explicitly marked `UNVERIFIED` / `null`.

---

## Executive summary and product thesis

Stellar has become one of the largest real-world asset (RWA) issuance networks globally, reaching **$3.5B-$4.92B** in tokenized RWA value in Q4 2026 (RedStone Oct 2026; RWA.xyz Q4 2026). Yet primary on-chain inspection reveals a structural market failure driven by two forces: the **Control Paradox** and the **24/7 Liquidity Mismatch**.

1. **Stellar RWA capital is ~99.9% idle:** Out of `$3.5B-$4.92B` in Stellar RWAs, only **`~$4.2M` (`~0.1%`)** is actively used as lending collateral (RedStone Oct 2026), and aggregate Stellar RWA DEX liquidity is only **`$8.7M`**.
2. **Instant exits break every day on thin AMMs, peaking on evenings and weekends:** A live Aquarius Swap test on Dec 17, 2026 shows swapping `100,000 USDY` (`$115,561`) incurs **`-10.3%` price impact** (an immediate **`-$11,862`** execution loss), while primary Ondo USDY redemption on Stellar is manual on business days (`$5,000` minimum, closed on weekends). Meridian 2026 institutional briefing data confirms that **>40%** of Spiko instant redemptions occur during evenings or weekends, and median RWA redemption wait time on Stellar exceeds **1 day (`>1 day`)**.
3. **Oracles are live on Stellar, but compliant 24/7 exit execution is missing:** RedStone operates **55 SEP-40 feeds** on Stellar and launched **RedStone Settle** (T+0 liquidation auctions) on EVM in April-May 2026, but Settle is not available on Stellar Soroban as of Dec 2026. Chainlink Data Feeds and Data Streams went live on Stellar on Oct 14, 2026, solving price discovery without providing compliant exit execution or weekend USDC liquidity.

**Product thesis:** [Sluice](https://github.com/rebelchain/sluice) is a **24/7 Instant RWA Exit (`T+0` in 5 seconds)** and **SAC Clawback Safety Lock** built on Stellar Soroban Protocol 30. It replaces `-10.3%` thin-AMM slippage with a Just-In-Time Dutch Auction (`0.5% -> 8.0%` discount floor, `$0` parked USDC), anchors quotes to dual external oracles (Reflector + Chainlink), and enforces a 2-layer balance-diff circuit breaker for regulated Stellar assets (`revocable`, `clawback_enabled`).

### Key primary evidence (captured live Dec 17, 2026)

![Aquarius Swap Live 100,000 USDY to USDC Dec 17 2026](evidence/Screenshot%202026-12-17%20020846.png)
*Figure 1: Live Aquarius Swap quote (`100,000 USDY` / `$115,561` -> `103,408.6936702 USDC` / `$103,699`), recording **`-10.3%` price impact** (**`-$11,862`** execution loss) at an effective rate of `1 USDY = 1.0340869 USDC` (Dec 17, 2026).*

![Meridian 2026 Briefing Spiko and RedStone Redemptions](evidence/Screenshot%202026-12-17%20020945.png)
*Figure 2: Official Meridian 2026 Briefing quote (Dec 17, 2026) confirming **>40%** of Spiko instant redemptions occur on evenings or weekends (Paul-Adrien Hyppolite, `23:06`) and Stellar recorded **>$2B** in RWA redemptions across nearly `10,000` accounts in 2025 (Marcin Kazmierczak, RedStone, `3:56` & `10:03`).*

---

## Market segmentation: Group A (Day-1) vs. Group B (institutional allowlist)

| Target Segment | Compliance Control Profile | Key Stellar Mainnet Assets | Verified Value (Oct-Dec 2026) | Sluice Integration Readiness |
| :--- | :--- | :--- | :--- | :--- |
| **Group A (Day-1 Permissionless Transfer / Revocable)** | `auth_required: false`; open secondary transfers on Soroban/SAC (`revocable` & `clawback_enabled` active on USDY/USTRY/CETES/TESOURO; no freeze/clawback on `deJAAA`) | **Ondo USDY** (`$537.86M`), **Etherfuse USTRY** (`$12.05M`) + **CETES** (`$3.7M` / `34.84M` tokens) + **TESOURO** (`880.7K` tokens), **Centrifuge deJAAA** (`~$8.4M`) | **`~$562M+`** verified live on-chain (`~$594M` including broader Stablebonds & deRWA) | **Day-1 Ready:** Soroban contracts and Sluice LPs execute atomic Dutch Auctions / 24/7 instant exits without per-wallet issuer authorization on secondary transfers. |
| **Group B (Permissioned Institutional & H1 2027)** | `auth_required: true` (Classic) or `PermissionManager` allowlist (Soroban SEP-41); requires whitelisted liquidators/solvers | **Spiko eurSAFO/EUTBL** (`~$2.5B` on Stellar), **Franklin Templeton BENJI** (**`$1.160B`** live Horizon Mainnet), **DTCC DTS** (target **H1 2027**) | **`~$3.66B+`** live (expanding beyond `$2.9B+`), plus multi-trillion DTCC H1 2027 pipeline | **Expansion Phase (Whitelisted LP Gate):** Requires allowlisted institutional LPs/OTC desks onboarded with the issuer to settle atomically within regulatory controls. |
| **Anomaly Audit Note (Excluded from Active TAM)** | Native SEP-41 Reg S permissioned | **Realiz VuMe Bond 2030 (`TPT30`)** | `$500M` nominal on RWA.xyz, but Nov 2026 audit proved **100% of tokens sit in 1 issuer wallet (`$0` external investors)** | **Excluded from realistic TAM:** Demonstrates strict separation of vanity nominal issuance from real addressable liquidity. |

---

## Cluster A: 7 Stellar Mainnet RWA assets and initiatives

| Cluster A Asset | Issuer / Contract | Mainnet Value (USD) | Issuance Type | Auth Req | Freeze | Clawback | DEX $100k Slippage | Redemption Window | DeFi Collateral (USD) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Ondo USDY** | Ondo Global Markets (`GAJMPX...TADAZ6` / SAC `CB3Y...GAGP`) | **`$537,858,111`** (Dec 17, 2026) | Classic + SAC | `false` | `true` | `true` | **`-10.3%`** (`-$11,862` live Aquarius) | Manual network, `$5k` min, business days (closed weekends) | **`$0`** (not listed on Blend/Templar) |
| **Etherfuse USTRY / CETES / TESOURO** | Etherfuse Liquid Mx (`GCRYUG...ATMYWC` / SAC `CBLV...PNUR`) | **`$12.05M`** USTRY (live); **`$3.7M`** CETES (`34.84M` tokens, `1,415` accounts live Horizon); TESOURO `880.7K` tokens (`222` accounts live Horizon) | Classic + SAC | `false` | `true` | `true` | **`USTRY 0.1%`**, **`CETES 0.3%`**, **`TESOURO 47% loss`** (RedStone Oct 2026) | Instant via Etherfuse app/SDK (KYC to redeem) | **`~$380`** USTRY & **`~$80`** CETES on Templar + **`~$10K`** CETES on Blend |
| **Franklin Templeton BENJI** | Franklin Templeton (`GBHNG...HZIW5`) | **`$1,159,563,987`** live Horizon (`1.160B` BENJI, `1,412` auth / `1,186` unauth, `0` contracts, `0` LPs) | Classic + SAC | `true` | `true` | `true` | `N/A` (blocked by `AUTH_REQUIRED`) | Intraday T+0 business days (17:00 ET cutoff, closed weekends) | **`$0`** (RedStone Sec 2.3 & `0` contracts Horizon) |
| **Spiko eurSAFO / EUTBL** | Spiko Finance SAS (`CBOOC...7FZP`, `CBGV2...DDOF`) | **`~$2.5B`** total Spiko on Stellar (`$1.65B` SAFO) | Native Soroban SEP-41 | `true` (`PermissionManager`) | `true` (de-whitelist) | `UNVERIFIED` (WASM) | `N/A` (no DEX market, allowlisted only) | Instant 24/7 via buffer (up to €500k/day); standard T+1/T+2 | **`$0`** (RedStone Sec 2.3) |
| **Realiz VuMe Bond 2030 (`TPT30`)** | Realiz Digital Assets Fund / Bitbond (contract ID `UNVERIFIED`) | `$500,000,000` nominal (**1 issuer wallet, `$0` raised**) | Native Soroban SEP-41 | `UNVERIFIED` (Reg S whitelist) | `UNVERIFIED` | `UNVERIFIED` | `N/A` (no DEX market, 100% issuer-held) | Maturity Mar 2031; T+N `UNVERIFIED` | **`$0`** (100% in 1 issuer wallet) |
| **Centrifuge deJAAA** | Open Market Factory Ltd (`CC64W...YGSL`) | **`~$8.4M`** (`$19M` total `deJAAA+deJTRSY` - `$10.6M` `deJTRSY`, RedStone Sec 3.1) | Native Soroban SEP-41 (deRWA) | `false` | `false` | `false` | `UNVERIFIED` (`$8.7M` aggregate DEX) | Daily via Centrifuge (`$1,000` min); 24/7 secondary DEX | **`$4.2M`** Stellar aggregate (`$3.558M` borrowed on Templar) |
| **DTCC Stellar 2027** | DTC / DTCC + SDF (SEC NAL Dec 11, 2025) | **`$0`** (target live Stellar **H1 2027**) | Pilot / H1 2027 Soroban | `N/A` (not live yet, H1 2027) | `N/A` (not live yet, H1 2027) | `N/A` (not live yet, H1 2027) | `N/A` (not live yet, H1 2027) | `N/A` (not live yet, H1 2027) | **`$0`** |

---

## Cluster B: 7 global and Stellar RWA lending and infrastructure protocols (2026)

| Cluster B Protocol | Chain | RWA TVL (USD) | Active Loans (USD) | Utilization / Key Metrics | Liquidation Mechanism | Structural Gap on Stellar Soroban |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Morpho RWA** | Ethereum, Base, Polygon, Arbitrum | **`~$844M-$847M`** DefiLlama (`>$2B` broader vaults) | `~$900M` (ecosystem report; DefiLlama RWA-only `UNVERIFIED`) | `~40%-50%+` util; `mTBILL` up to `96.5-98%` LLTV | Direct non-auction + **Liquidator Gates** + **Pre-Liquidation** | Stellar lacks Liquidator Gates, Pre-Liquidation, and 24/7 T+0 backstops |
| **Aave Horizon RWA** | Ethereum Mainnet | **`$224.94M`** (live DefiLlama Dec 17, 2026) | **`$118.25M`** (live DefiLlama Dec 17, 2026) | `52.57%` Active Loans / TVL (`$343.19M` gross) | Aave v3.3 permissioned, whitelisted liquidators, Chainlink NAVLink, T+1/T+3 calibrated bonus | No institutional T+0/T+1 calibrated liquidation layer on Soroban |
| **Templar Protocol (`deJAAA`)** | NEAR (contracts) + Stellar (collateral via NEAR Intents/MPC) | **`$4.2M`** Stellar collateral (`$3.838M` USDC supplied) | **`$3,558,257`** (`$3.558M` in `deJAAA`; `$257` in `USTRY`/`CETES`) | **`98.8%`** (`deJAAA` m1), **`89.9%`** (`deJAAA` m2); **`0.13%`** (`USTRY`/`CETES`) | Permissionless liquidator bots at CR < `105%`/`111%`/`118%` via NEAR Chain Signatures | Runs on NEAR (not native Soroban), failed to attract `revocable/clawback` assets, no 24/7 T+0 exit |
| **Blend V2 (Stellar)** | Stellar Soroban | **`~$10K`** RWA (`CETES` across 2 pools, RedStone Sec 2.1; `~$93M-$104M` overall TVL) | `UNVERIFIED` RWA-only (`~$15.32M` Blend Pools V2) | `~24%-27%` overall; YieldBlox `USTRY` incident Feb 2026 (`$10.2M-$10.97M`) | 400-ledger (`~33.3` min) permissionless Dutch auction + Backstop Module | Permissionless auctions fail on `AUTH_REQUIRED` and remain exposed to `-10.3%` slippage / thin SDEX oracle manipulation |
| **RedStone Settle** | EVM (launched **Apr-May 2026**), Stellar (`55` SEP-40 feeds) | `UNVERIFIED` standalone Settle (`~$2.2B` Oracle TVS) | `N/A` (infrastructure, not lending) | `55` SEP-40 feeds on Stellar; `<0.1%` Stellar RWA used as collateral | Sub-300ms Dutch auctions among KYC solvers for T+0 EVM settlement | **RedStone Settle is not available on Stellar Soroban as of Dec 2026**; Stellar has price feeds only |
| **Stellar Meridian 2026 Briefing** | Stellar (Classic + Soroban) | **`~$3.5B-$4.92B`** Stellar RWA | `UNVERIFIED` (`~$4.2M` / `~0.1%` collateral) | `>$2B` 2025 redemptions, `~10,000` accounts, `>40%` off-hours Spiko | DvP repo pilots (Ascend/M1X 72-hr; Ownera/U.S. Bank/State Street 2-hr) | Primary gap: `>40%` off-hours redemptions vs. `>1 day` median settlement and the Control Paradox |
| **Chainlink on Stellar (Oct 2026)** | Stellar Soroban | `UNVERIFIED` Stellar TVS (`$4B+` Stellar RWA ecosystem) | `N/A` (infrastructure, not lending) | Data Feeds (`CDQB...ZLZ`) & Data Streams live Oct 14, 2026; phased CCIP | Price feeds & signed streams (OCR2 ECDSA Verifier) | Oracles deliver 24/7 pricing, not compliant liquidation execution or instant USDC exits |

### Visual proof of global and Stellar RWA demand (Dec 17, 2026)

![Aave Horizon RWA DefiLlama Live Dec 17 2026](evidence/Screenshot%202026-12-17%20020501.png)
*Figure 3: Live DefiLlama `Aave Horizon RWA` snapshot (Dec 17, 2026) showing `$224.94m` Ethereum TVL and `$118.25m` separate Active Loans (`$343.19m` gross supplied), proving institutional borrowing demand against RWA collateral.*

![RedStone Table Templar Protocol Markets](evidence/Screenshot%202026-12-17%20020742.png)
*Figure 4: RedStone table of Templar Markets (NEAR on-chain snapshot Oct 16, 2026; captured Dec 17, 2026). `deJAAA (market 1)` is `98.8%` utilized (`$3.20M/$3.24M`) and `market 2` is `89.9%` (`$358K/$398K`) at `105%` liquidation ratio (`~95%` LTV), while `USTRY` sits at `$223/$100K` and `CETES` at `$34/$100K`.*

![RedStone Chart Stellar RWA Lending Collateral vs DEX Liquidity](evidence/Screenshot%202026-12-17%20020809.png)
*Figure 5: RedStone chart (RWA.xyz, DefiLlama, Templar on-chain; captured Dec 17, 2026). Stellar RWA lending collateral hovered near `$0` until Sept 2026 before jumping to `$4.2M` once `deJAAA` opened, while total Stellar RWA DEX liquidity remains `$8.7M`.*

**Key analytical takeaways:**

- **Why `deJAAA` hit `98.8%` utilization while `USTRY` & `CETES` stayed at `$257`:** `deJAAA` uses a deRWA wrapper without `freeze`/`clawback` flags, allowing borrowers to loop yield at `~95%` LTV. Regulated assets with `revocable`/`clawback_enabled` flags (`USTRY`, `CETES`) and thin SDEX liquidity remain stranded in conventional DeFi.
- **Lesson from the Blend V2 / YieldBlox incident (Feb 22, 2026):** When the sole `USTRY` market maker exited SDEX, a single small trade manipulated the Reflector VWAP oracle from `~$1.05` to `>$106`, draining `~$10.2M-$10.97M` from the YieldBlox pool on Blend V2. The root cause was pricing RWA collateral from a single thin DEX orderbook.

---

## On-chain asset flag verification and target user distribution

Direct StellarExpert inspection (Dec 17, 2026) of the two largest Group A assets (`USDY` and `USTRY`) confirms neither enables `AUTH_REQUIRED`, making them directly integrable into Sluice Soroban contracts on Day 1 while requiring explicit handling of `revocable` and `clawback_enabled` flags.

![StellarExpert Live Ondo USDY Dec 17 2026](evidence/Screenshot%202026-12-17%20013954.png)
*Figure 6: Live StellarExpert `USDY` (`ondo.finance`, Dec 17, 2026). Issuer `GAJMPX...TADAZ6`, Soroban SAC `CB3Y...GAGP`, Supply `467,463,283 USDY`, Market Cap `$537,858,111`, Trustlines `3,460 total / 727 funded`, Flags `revocable, clawback_enabled` (`auth_required: false`).*

![StellarExpert Live Etherfuse USTRY Dec 17 2026](evidence/Screenshot%202026-12-17%20014034.png)
*Figure 7: Live StellarExpert `USTRY` (`etherfuse.com`, Dec 17, 2026). Issuer `GCRYUG...ATMYWC`, Soroban SAC `CBLV...PNUR`, Supply `11,125,090 USTRY`, Market Cap `$12,053,612`, Trustlines `1,190 total / 318 funded`, Flags `revocable, clawback_enabled` (`auth_required: false`).*

### Stellar RWA holder and wallet concentration

| Population and Concentration Metric | Verified Value | Primary Source and Date |
| :--- | :--- | :--- |
| **Ondo USDY Holders (Stellar Mainnet)** | **`3,460` trustlines / `727` funded accounts** (`44,892` payments, `563,805` trades) | StellarExpert live (Dec 17, 2026) |
| **Etherfuse USTRY Holders (Stellar Mainnet)** | **`1,190` trustlines / `318` funded accounts** (`65,949` payments, `1,804,412` trades) | StellarExpert live (Dec 17, 2026) |
| **Total Non-Zero RWA Addresses on Stellar** | **`16,755` addresses** (median balance **`$2,689`**, average **`$212,000`**) | RedStone Research Report (Oct 2026) |
| **Whale / Institutional Concentration (Top 1%)** | **`168` addresses** hold **`70%`** of total Stellar RWA value | RedStone Research Report (Oct 2026) |
| **Total RWA Holders (Q4 2026 Aggregate)** | **`23,907` holders** (Distributed Asset Value `~$4.92B`) | RWA.xyz Stellar (Q4 2026) |
| **Active 2025 Redemption Accounts** | **`~10,000` accounts** (`>$2B` redemption volume, median ticket **`$2,000`**) | Meridian 2026 Briefing / RedStone (Dec 17, 2026) |
| **Active Wallets `>=$10K` (RedStone Sec 1.1)** | **`7,177` active wallets `>=$10K`** out of `16,755`: `4,492` (`$10K-$100K`) + `2,335` (`$100K-$1M`) + `311` (`$1M-$10M`) + `39` (`>=$10M`) | RedStone Research Report (Oct 2026, Sec 1.1) |

---

## Live slippage benchmarks and redemption wait-time evidence

![Aquarius Swap Live 10,000 USDY to USDC Dec 17 2026](evidence/Screenshot%202026-12-17%20020833.png)
*Figure 8: Live Aquarius Swap `10,000 USDY` (`$11,558`) -> `11,441.95511 USDC` (`$11,479`), slippage `-0.7%`, effective rate `1 USDY = 1.1441955 USDC` (Dec 17, 2026).*

![Meridian 2026 Briefing Redemption Median Wait Time](evidence/Screenshot%202026-12-17%20021043.png)
*Figure 9: Official Meridian 2026 Briefing quote (Dec 17, 2026): median RWA redemption wait time on Stellar exceeds **1 day (`>1 day`)** across nearly `10,000` accounts at a **`$2,000`** median ticket.*

| Order / Liquidation Size (`USDY -> USDC`) | Market Value (`USDY`) | Aquarius Output (Live Dec 17, 2026) | DEX Slippage Loss | Sluice Direct Atomic Settlement (Dutch Auction `0.50%` start, `9950 bps`) | Net Savings |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`10,000 USDY`** | `$11,558` | `11,441.96 USDC` (`$11,479`) | `-0.7%` (`-$79`) | `~0.50%` (`~$58` at `99.5%` NAV start quote) | `~$21` |
| **`100,000 USDY`** | `$115,561` | `103,408.69 USDC` (`$103,699`) | **`-10.3%` (`-$11,862`)** | `~0.50%` (`~$578` at `99.5%` NAV start quote) | **`~$11,284`** |

> **Impact on lending protocols (Blend V2):** If a `$100,000` loan backed by `USDY` at `90%` LTV liquidates on Saturday, dumping `USDY` into Aquarius suffers `-10.3%` slippage, immediately exceeding the `10%` collateral buffer and creating bad debt against the Blend V2 Backstop Module.

---

## Schema validation and transparent `UNVERIFIED` inventory

All 14 structured research records passed strict schema validation:

- **Cluster A (`fields-cluster-a.yaml`):** `7/7 PASS` (`100.0%` coverage across 16 fields)
- **Cluster B (`fields-cluster-b.yaml`):** `7/7 PASS` (`100.0%` coverage across 13 fields)
- **Master Schema (`fields.yaml`):** `14/14 PASS`

**Remaining `UNVERIFIED` fields (12 fields across 14 records, reduced from 33 after live Horizon Mainnet API and RedStone Oct 2026 verification):**

- **0 `UNVERIFIED` fields (6 records 100% complete):** `ondo_usdy.json`, `etherfuse_ustry_cetes_tesouro.json`, `franklin_templeton_benji.json`, `dtcc_stellar_2027.json`, `aave_horizon_rwa.json`, `templar_protocol_dejaaa.json`.
- **Not publicly disclosed in primary sources (8 records, 12 fields):**
  - `realiz_vume_bond_2030.json` (5): `issuer` (contract ID `C...` unpublished), `auth_required`, `freeze_enabled`, `clawback_enabled`, `redemption_window` (`dex_100k_slippage` = `N/A`, `defi_collateral_used_usd` = `$0`).
  - `spiko_eursafo_eutbl.json` (1): `clawback_enabled` (WASM bytecode not directly inspected).
  - `centrifuge_dejaaa.json` (1): `dex_100k_slippage` (no live `$100k` `deJAAA`-only swap quote).
  - `morpho_rwa.json` (1): `active_loans_usd` (RWA-only from ecosystem report, not isolated in DefiLlama).
  - `blend_v2_stellar.json` (1): `active_loans_usd` (RWA-only active loan subtotal not isolated in DefiLlama).
  - `redstone_settle.json` (1): `rwa_tvl_usd` (standalone EVM Settle volume not publicly disclosed).
  - `stellar_meridian_2026_institutional_briefing.json` (1): `active_loans_usd` (aggregate Soroban RWA loans not disclosed in briefing).
  - `chainlink_on_stellar_oct_2026.json` (1): `rwa_tvl_usd` (Stellar-only TVS not isolated).

---

## Primary sources (30 clickable references)

### Cluster A: Stellar Mainnet RWAs and issuers

1. StellarExpert Ondo USDY: https://stellar.expert/explorer/public/asset/USDY-GAJMPX5NBOG6TQFPQGRABJEEB2YE7RFRLUKJDZAZGAD5GFX4J7TADAZ6
2. Ondo Finance Documentation: https://docs.ondo.finance
3. StellarExpert Etherfuse USTRY: https://stellar.expert/explorer/public/asset/USTRY-GCRYUGD5NVARGXT56XEZI5CIFCQETYHAPQQTHO2O3IQZTHDH4LATMYWC
4. Etherfuse Documentation: https://docs.etherfuse.com/
5. Franklin Templeton FOBXX / BENJI: https://www.franklintempleton.com/FOBXX
6. RWA.xyz BENJI & FOBXX: https://app.rwa.xyz/assets/BENJI · https://app.rwa.xyz/assets/FOBXX
7. StellarExpert BENJI: https://stellar.expert/explorer/public/asset/BENJI
8. Stellar Press Release (Spiko SAFO): https://stellar.org/press/safo-becomes-the-worlds-largest-tokenized-fund-seven-months-after-launch
9. Spiko Documentation & Contracts: https://docs.spiko.io · https://github.com/spiko-tech/contracts
10. StellarExpert Spiko EUTBL Contract: https://stellar.expert/explorer/public/contract/CBGV2QFQBBGEQRUKUMCPO3SZOHDDYO6SCP5CH6TW7EALKVHCXTMWDDOF
11. RWA.xyz Realiz VuMe Bond 2030 (`TPT30`): https://app.rwa.xyz/assets/TPT30
12. Centrifuge & RedStone Stellar RWA Report: https://blog.redstone.finance/blog/from-issuance-to-markets-pricing-rwas-on-stellar · https://centrifuge.io
13. DTCC Press Release (DTC Tokenization Service on Stellar, May 27, 2026): https://www.dtcc.com/news/2026/may/27/dtcs-tokenization-service-to-connect-with-stellar-public-blockchain
14. Stellar Press Release (DTC Tokenization Service): https://stellar.org/press-releases/dtcs-tokenization-service-to-connect-with-the-stellar-public-blockchain
15. SEC Division of Trading and Markets No-Action Letter (Dec 11, 2025): https://www.sec.gov/files/tm/no-action/dtc-nal-121125.pdf

### Cluster B: Global RWA lending demand and 2026 infrastructure

16. DefiLlama RWA Dashboard: https://defillama.com/rwa
17. DefiLlama Morpho Blue & Docs: https://defillama.com/protocol/morpho-blue · https://docs.morpho.org/ · https://github.com/morpho-org/pre-liquidation
18. DefiLlama Aave Horizon RWA: https://defillama.com/protocol/aave-horizon-rwa
19. Aave Labs Blog (Aave Horizon): https://aave.com/blog/aave-horizon-launches · https://aave.com/blog/how-aave-horizon-is-built-to-support-institutions
20. Templar Protocol: https://www.templarfi.org · https://docs.templarfi.org
21. DefiLlama Blend Pools V2 & Docs: https://defillama.com/protocol/blend-pools-v2 · https://docs.blend.capital/ · https://github.com/blend-capital/blend-contracts-v2
22. RedStone Settle Launch Blog (Apr 28, 2026): https://blog.redstone.finance/2026/04/28/redstone-settle-bringing-instant-settlement-to-real-world-assets-liquidations/
23. RedStone Stellar RWA Research Report (Oct 2026): https://www.redstone.finance/research/next-phase-rwa-stellar-2026
24. DefiLlama RedStone Oracles: https://defillama.com/oracles/RedStone
25. Chainlink Data Feeds on Stellar Docs & CCIP: https://docs.chain.link/data-feeds/stellar/using-data-feeds · https://docs.chain.link/ccip
26. Stellar Blog (Chainlink Data Feeds & Data Streams on Stellar, Oct 2026): https://stellar.org/blog/developers/ways-to-read-chainlink-prices-on-stellar-data-feeds-and-data-streams
27. RWA.xyz Stellar Network Dashboard: https://app.rwa.xyz/networks/stellar
28. Stellar Meridian 2026 Institutional Briefing: https://stellar.org/blog/foundation-news/meridian-2026-institutional-briefing
29. Stellar Horizon Mainnet API Live (`BENJI`, Dec 17, 2026): https://horizon.stellar.org/assets?asset_code=BENJI&asset_issuer=GBHNGLLIE3KWGKCHIKMHJ5HVZHYIK7WTBE4QF5PLAKL4CJGSEU7HZIW5
30. Stellar Horizon Mainnet API Live (`CETES` & `TESOURO`, Dec 17, 2026): https://horizon.stellar.org/assets?asset_code=CETES&asset_issuer=GCRYUGD5NVARGXT56XEZI5CIFCQETYHAPQQTHO2O3IQZTHDH4LATMYWC · https://horizon.stellar.org/assets?asset_code=TESOURO&asset_issuer=GCRYUGD5NVARGXT56XEZI5CIFCQETYHAPQQTHO2O3IQZTHDH4LATMYWC

### Live screenshot evidence index (`evidence/`, Dec 17, 2026)

- [`evidence/Screenshot 2026-12-17 013954.png`](evidence/Screenshot%202026-12-17%20013954.png): StellarExpert `USDY` (`$537.86M`, `revocable, clawback_enabled`)
- [`evidence/Screenshot 2026-12-17 014034.png`](evidence/Screenshot%202026-12-17%20014034.png): StellarExpert `USTRY` (`$12.05M`, `revocable, clawback_enabled`)
- [`evidence/Screenshot 2026-12-17 020501.png`](evidence/Screenshot%202026-12-17%20020501.png): DefiLlama `Aave Horizon RWA` (`$224.94M` TVL / `$118.25M` Active Loans)
- [`evidence/Screenshot 2026-12-17 020742.png`](evidence/Screenshot%202026-12-17%20020742.png): RedStone table `Templar Markets` (`98.8%` `deJAAA` utilization)
- [`evidence/Screenshot 2026-12-17 020809.png`](evidence/Screenshot%202026-12-17%20020809.png): RedStone chart `Stellar RWA Lending Collateral ($4.2M) vs DEX Liquidity ($8.7M)`
- [`evidence/Screenshot 2026-12-17 020833.png`](evidence/Screenshot%202026-12-17%20020833.png): Aquarius Swap `10,000 USDY -> USDC` (`-0.7%` slippage)
- [`evidence/Screenshot 2026-12-17 020846.png`](evidence/Screenshot%202026-12-17%20020846.png): Aquarius Swap `100,000 USDY -> USDC` (`-10.3%` slippage / `-$11,862` loss)
- [`evidence/Screenshot 2026-12-17 020945.png`](evidence/Screenshot%202026-12-17%20020945.png): Meridian 2026 Briefing (Spiko `>40%` off-hours & Stellar `>$2B` redemptions)
- [`evidence/Screenshot 2026-12-17 021043.png`](evidence/Screenshot%202026-12-17%20021043.png): Meridian 2026 Briefing (`>1 day` median redemption wait & `$2,000` median ticket)
