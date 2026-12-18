# VAJAS Changes: KYC, Risk-Based Rates, QR Invoice Passport & Signed Document

**Group Members:**
- FT272072 — ABDUR ROUF ITOO
- FT271020 — SRI SAYE MAGESH N
- FT271027 — A B VIGNESHVARAN
- FT272033 — K AJAY KRISHNAA
- FT271025 — JASMIN JARIWALA

---

## 1. What Was Added

### Feature 1: KYC Compliance for Every Party (Mock Data Only)
- Added **`kyc_officer` (Compliance Officer)** demo account with its own SHA-256 password hash, ECDSA P-256 key pair, and entry in the Genesis party registry.
- Added mock off-chain KYC records stored in `localStorage` (`vajas_kyc_records_v3`) with `legalName`, `entityType`, `registrationId` (`DEMO-XXXX`), `taxId` (`DEMO-XXXX`), and `city`, plus the notice `"Demo only. Do not enter real ID numbers."`
- Added on-chain **`KYC_VERIFY`** and **`KYC_REJECT`** block types signed exclusively by `kyc_officer` (`R12`), storing only the `kycPartyId`, SHA-256 hash of the off-chain KYC record, and buyer credit rating (`A`, `B`, or `C`).
- Added ledger rule **`R9`**: acting parties (`seller`, target `buyer`, `lender`) must have `KYC_VERIFY` as their latest on-chain KYC block before issuing, accepting, financing, or paying.
- Seeded all acting parties as Verified **except `buyer_c` (QuickBazaar)**, which starts **`Pending`**.
- Updated the **Access Matrix**, party cards, and top session bar to display KYC status badges (`Pending`, `Verified`, `Rejected`) and `"Record matches on-chain hash: Yes / No"`.

### Feature 2: Buyer-Chosen Lender & Competing Lender Risk Pricing
- Added three buyer accounts, each with its own ECDSA key pair, Genesis registry entry, and KYC record:
  - `buyer` — **Metro Retail** (Rating **A**, `0%` spread)
  - `buyer_b` — **Urban Mart** (Rating **B**, `+3%` spread)
  - `buyer_c` — **QuickBazaar** (Rating **C**, `+6%` spread, seeded `Pending`)
- Added competing lender base rates (`LENDER_BASE_RATES`): **Lender A = `9.5%` p.a.** vs **Lender B = `11.0%` p.a.** (paired with buyer credit spread `A +0%`, `B +3%`, `C +6%`).
- Separated **Acceptance (`ACCEPT`)** and **Financing Request (`REQUEST_FINANCE`)** into two distinct buyer-signed on-chain steps:
  1. `ACCEPT` purely confirms the invoice (`ACCEPTED`) — the buyer can simply pay the seller directly on maturity without involving a lender.
  2. `REQUEST_FINANCE` (optional) lets the buyer separately compare Lender A vs Lender B and pick **`nominatedLenderId`** (`lender_a` or `lender_b`), transitioning the invoice to `FINANCE_REQUESTED` (`nominatedLenderId` carried in compact `#verify=` QR passports).
- Added ledger rule **`R13`**: `FINANCE` is blocked unless the buyer submitted a separate `REQUEST_FINANCE` block AND the signing lender matches `inv.nominatedLenderId` (non-nominated lenders or plain `ACCEPTED` invoices without a finance request are rejected and logged).
- `FINANCE` blocks lock `baseRate`, `spread`, `effectiveRate`, and `amount` (advance); ledger rule **`R11`** verifies both the lender's base rate and the buyer rating spread.

### Feature 3: Invoice Passport with QR & Offline Verify View
- Derived a unique Passport ID (`VJS-XXXX-XXXX-XXXX`, first 12 uppercase hex chars of invoice fingerprint) shown on every invoice card.
- Added a **Passport & QR** view per invoice displaying the Passport ID, fingerprint, invoice details, buyer rating and effective rate, current holder, status, KYC status of each party, signed event trail, chain head hash, and an embedded QR code.
- Vendored **`qrcode-generator` v1.4.4** (**MIT License**, Copyright (c) 2009 Kazuhiko Arase) locally at `./qrcode.js` with zero external CDN scripts.
- Encodes compact base64url JSON inside `<site URL>#verify=<payload>` (with raw 64-byte `r||s` ECDSA signatures and raw uncompressed P-256 public keys) at QR Error Correction `M` (or `L`, falling back to a hash-only QR payload with on-screen notice if capacity is exceeded).
- Added a **Verify Invoice Passport** view (opens automatically from `#verify=` URLs or via the **Verify passport** button) that recomputes the fingerprint, checks every ECDSA P-256 signature, compares against the local browser chain if present (`yes`, `no`, or `not available`), and reports **`Passport authentic`**, **`Passport altered`**, or **`Cannot fully verify here`**.

### Feature 4: Signed Invoice Document (JSON & Print / PDF)
- Added **Download signed invoice (JSON)** and **Print / save as PDF** (`window.print()` with `@media print` stylesheet hiding app chrome) on every invoice slip.
- Printed document shows invoice details, party KYC statuses and buyer ratings, rate breakdown, ordered signature trail (`Issued`, `Accepted`, `Financed`, `Paid`) with **`Pending`** placeholders and **`IN PROGRESS`** status when incomplete, and the Passport QR.
- Exported JSON files verify directly inside the **Verify passport** view.

---

## 2. Where Each Rule & Feature Lives in `index.html`

| Rule / Feature | Location in `index.html` | Details |
|---|---|---|
| Demo Accounts & SHA-256 Hashes | `DEMO_ACCOUNTS` (line 1909), `authenticate` (line 2299) | 8 accounts; compares `await sha256(password)` against stored hash |
| Permission Table (`R8`, `R12`) | `ROLE_PERMISSIONS`, `ACCESS_MATRIX_ROWS` (`index.html`) | Enforces action permissions per role (`ISSUE`, `ACCEPT`, `REQUEST_FINANCE`, `FINANCE`, `SETTLE`, `KYC_VERIFY`, `KYC_REJECT`) |
| ECDSA P-256 Keygen & Signing | `generatePartyKeyPairs` (line 2159), `signActionPayload` (line 2224), `verifySignatureWithJwk` / `verifySignatureWithRaw` | Web Crypto P-256 keys (JWK for chain/storage + raw uncompressed base64url for QR) |
| Auth & Signature Verification (`a`–`c`) | `verifyBlockAuthAndSignature` (line 2358) | Verifies (a) registry membership, (b) `R8`/`R12` role, (c) ECDSA signature |
| Ledger Replay | `replayLedger` (line 2391) | Replays balances, KYC status/ratings, and invoice event trails solely from blocks |
| Business Rules (`R1`–`R6`, `R9`–`R13`) | `evaluateBlockBusinessRules` (`index.html`) | Enforces unique invoice (`R1`), accepted gate (`R2`), single finance (`R3`), balances (`R4`), holder pay (`R5`), closed settled (`R6`), KYC verified (`R9`), own buyer (`R10`), lender base + buyer spread (`R11`), buyer-nominated lender (`R13`) |
| Full Chain Validation | `validateChain` (line 2665) | Checks SHA-256 PoW `00`, `prevHash`, Genesis registry, `verifyBlockAuthAndSignature`, and `evaluateBlockBusinessRules` |
| Proposal Engine (`R7` + all rules) | `proposeSignedAction` (line 2735) | Refuses writes on broken chain (`R7`), checks auth/signatures and rules before mining |
| Passport QR & Verifier | `buildPassportObject` (line 2929), `buildCompactQrPayload` (line 2987), `verifyPassportInput` (line 3062) | Generates `#verify=` QR / JSON and verifies fingerprint, P-256 signatures, and local chain match |
| Print Document & JSON Export | `populatePrintDocument` (line 3757), `downloadSignedInvoiceJson` (line 4340) | Formats 1-page `@media print` document and downloadable JSON |
| Demo Tamper & Attack Tools | `handleForgeryAttempt` (line 4220), `handleWrongRoleAttempt` (line 4249), `handleTamper` (line 4282), `handleTamperRate` (line 4297), `handleRemineFrom` (line 4312) | Forgery, wrong-role, amount/rate tamper, and hash-only re-mine |

---

## 3. Vendored QR Library
- **Library:** `qrcode-generator` (QR Code Generator for JavaScript)
- **Version:** `1.4.4`
- **License:** MIT License (`Copyright (c) 2009 Kazuhiko Arase`)
- **Local file:** `./qrcode.js` (loaded offline via `<script src="./qrcode.js"></script>`)

---

## 4. Demo Credentials (All 8 Accounts)

| Account ID | Party / Role | Password | Seeded KYC & Rating |
|---|---|---|---|
| `seller` | Sharma Textiles (Seller) | `seller123` | Verified |
| `buyer` | Metro Retail (Buyer) | `buyer123` | Verified · Rating **A** (`+0%`) |
| `buyer_b` | Urban Mart (Buyer) | `urban123` | Verified · Rating **B** (`+3%`) |
| `buyer_c` | QuickBazaar (Buyer) | `quick123` | **Pending** · Rating **C** (`+6%`) |
| `lender_a` | Lender A (Financier) | `lenderA123` | Verified |
| `lender_b` | Lender B (Financier) | `lenderB123` | Verified |
| `kyc_officer` | Compliance Officer | `kyc123` | Signing Officer |
| `auditor` | External Auditor (Read-only) | `auditor123` | Read-only (no keypair) |

---

## 5. 6-Minute Live Demo Script

1. **0:00–1:00 — Login & KYC Gate (`seller` → `kyc_officer`)**
   - Log in as **`seller`** (`seller123`). Try issuing an invoice for **QuickBazaar (Rating C · KYC Pending)** → rejected by **`R9`** (`QuickBazaar is not KYC verified`).
   - Show the non-officer KYC panel (`Only the Compliance Officer can verify or reject KYC`) and click **Force Verify** → rejected by ledger **`R12`**.
   - Quick switch to **`kyc_officer`** (`kyc123`), inspect QuickBazaar's mock `DEMO-XXXX` record (`Record matches on-chain hash`), and click **Verify KYC** (Rating **C**).
2. **1:00–2:15 — Invoice Creation & Competing Lender Offers (`seller`)**
   - Quick switch to **`seller`**. Compare offers for `₹2,00,000`, `60-day` on **Urban Mart (Rating B, `+3%`)**: Lender A (`9.5% + 3% = 12.5%` → `₹1,95,890`) vs Lender B (`11% + 3% = 14%` → `₹1,95,397`). Issue `INV-103` to **Urban Mart (Rating B)**.
   - Click **Forgery attempt** to demonstrate Seller impersonating Buyer fails ECDSA signature check.
3. **2:15–3:30 — Separate Acceptance & Financing Request (`buyer`, `buyer_b`)**
   - Quick switch to **`buyer` (Metro Retail)** and show Metro Retail cannot accept or request finance on Urban Mart's `INV-103` (`R10`).
   - Quick switch to **`buyer_b` (Urban Mart)** and click **Accept as Urban Mart** (`ACCEPT` — pure debt acceptance, no lender locked yet).
   - Point out **Pay** is already active (direct settlement option), OR pick **Lender A (12.5% eff.)** and click **Request Finance (Optional)** (`REQUEST_FINANCE`).
4. **3:30–4:30 — Nominated Lender Enforcement & Disbursement (`lender_b`, `lender_a`)**
   - Quick switch to **`lender_b`** and try financing `INV-103` → rejected under **`R13`** (*Urban Mart requested financing from Lender A — Lender B is not authorized*) and logged to **Rejected-Attempts Log**.
   - Quick switch to **`lender_a`**, finance `INV-103` (`₹1,95,890`), then try clicking Finance a second time → rejected under **`R3`** (double financing blocked).
5. **4:30–5:30 — Passport QR on Second Phone & Signed Invoice (`auditor` + Phone)**
   - Quick switch to **`auditor`**. Click **Passport & QR** on `INV-103` and scan/open the `#verify=` QR on a second phone (or paste downloaded JSON into **Verify passport**) → shows **`Passport authentic`** with signatures verified and **`matches this browser's chain: not available`** on the second device.
   - Click **Print / save as PDF** to preview the 1-page signed invoice document.
6. **5:30–6:00 — Tamper, Re-mine & Reset (`auditor` / Demo)**
   - Click **Change rate** or **Change amount** on Block 4 (`FINANCE`), show **Broken** + **Untrusted** blocks, click **Re-mine** (hashes fix, signature & `R11` remain invalid), and click **Reset demo**.

---

## 6. Known Limitations
- **Single-browser simulation:** State lives in `localStorage` and `sessionStorage` with no backend server or peer-to-peer consensus.
- **Simulated KYC & mock IDs:** KYC records (`DEMO-XXXX`) are mock browser data; real production deployments require verified government/GST/PAN/CKYC integrations.
- **Keys & demo credentials stored locally:** All ECDSA P-256 private JWKs sit in one browser's `localStorage`, and demo password hashes/hints live in client-side source for examiner testing.
- **QR verifies signatures, not live ownership:** Scanning a Passport QR offline proves the invoice fingerprint and historical ECDSA signatures are authentic, but checking whether an invoice was later settled or updated requires a shared live network.
