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
- Added off-chain mock KYC records stored in `localStorage` (`vajas_kyc_records_v8`) with `legalName`, `entityType`, `registrationId` (`DEMO-XXXX`), `taxId` (`DEMO-XXXX`), and `city`, plus the notice `"Demo only. Do not enter real ID numbers."`
- Added on-chain **`KYC_VERIFY`** and **`KYC_REJECT`** block types signed exclusively by `kyc_officer` (`R12`), storing only the `kycPartyId`, SHA-256 hash of the off-chain KYC record, and buyer credit rating (`A`, `B`, or `C`).
- Added ledger rule **`R9`**: acting parties (`seller`, target `buyer`, `lender`) must have `KYC_VERIFY` as their latest on-chain KYC block before issuing, accepting, financing, or paying.
- Seeded all acting parties as Verified **except `buyer_c` (QuickBazaar)**, which starts **`Pending`**.
- Updated the **Access Matrix**, party cards, and top session bar to display KYC status badges (`Pending`, `Verified`, `Rejected`) and `"Record matches on-chain hash: Yes / No"`.

### Feature 2: Buyer-Chosen Lender & Competing Lender Risk Pricing
- Added three buyer accounts, each with its own ECDSA key pair, Genesis registry entry, and KYC record:
  - `buyer` — **Metro Retail** (Rating **A**, `0%` spread)
  - `buyer_b` — **Urban Mart** (Rating **B**, `+3%` spread)
  - `buyer_c` — **QuickBazaar** (Rating **C**, `+6%` spread, seeded `Pending`)
- Added competing early-payment base rates (`LENDER_BASE_RATES`): **Buyer Direct Cash (`buyer_self`) = `8.5%` p.a.** (Dynamic Discounting), **Lender A = `9.5%` p.a.**, and **Lender B = `11.0%` p.a.** (each paired with buyer credit spread `A +0%`, `B +3%`, `C +6%`).
- Separated **Acceptance (`ACCEPT`)**, **Optional Seller Early-Pay Request (`SELLER_REQUEST_DISCOUNT` — `R15`)**, **Buyer Lender / Direct Cash Offer (`REQUEST_FINANCE` — `R13`)**, and **Seller Discount Consent (`SELLER_APPROVE_DISCOUNT` / `SELLER_DECLINE_DISCOUNT` — `R14`)** into distinct signed on-chain steps:
  1. `ACCEPT` purely confirms the invoice (`ACCEPTED`) — the buyer can pay full face value directly on maturity (`SETTLE`).
  2. **`R15` — Seller Early-Pay Nudge (`SELLER_REQUEST_DISCOUNT`):** Once accepted, the seller can click **Request Early Discounted Payment** (`SELLER_REQUESTED_DISCOUNT`) to ask the buyer for an early cash offer.
  3. **`R13` — Buyer Early-Pay Offer (`REQUEST_FINANCE`):** From either `ACCEPTED` or `SELLER_REQUESTED_DISCOUNT`, the buyer chooses **`Lender A`**, **`Lender B`**, OR **`Buyer Direct Cash (Dynamic)`** (`buyer_self`), creating `FINANCE_REQUESTED`.
  4. **`R14` — Seller Discount Consent (`SELLER_APPROVE_DISCOUNT` / `SELLER_DECLINE_DISCOUNT`):** Seller approves (`DISCOUNT_APPROVED`) or declines (`DISCOUNT_DECLINED`) the exact discounted rupee payout.
  5. **Settlement (`FINANCE` vs `SETTLE_DISCOUNTED`):** External lenders disburse on `FINANCE` (`R13`/`R14`), whereas approved Buyer Direct Cash settles early in 1 step via `SETTLE_DISCOUNTED` (direct transfer from Buyer to Seller at the `8.5%` base dynamic-discount price, conserving total balances and locking external lenders out via `R13`).
- `FINANCE` and `SETTLE_DISCOUNTED` lock `baseRate`, `spread`, `effectiveRate`, and discounted `amount`; ledger rule **`R11`** verifies all formulas.

### Feature 3: Indian GST Tax Invoice, E-Way Bill (`R16`), Buyer Exposure Cap (`R17`), Disputes & Counter-Offers
- **GST & E-Way Bill (`R16`):** Seller issues tax invoices with Goods/HSN description (`invItemDescInput`), Taxable Value, GST Slab (`0%`, `5%`, `12%`, `18%` via `invGstSelect`), CGST+SGST live preview (`#gstSummaryBanner`), computed due date (`computeDueDateIso`), and E-Way Bill Number (`invEwayBillInput`). Rule **`R16`** verifies GST arithmetic (`taxableValue + gstAmount === amount`) and enforces an E-Way Bill number whenever total invoice value exceeds `₹50,000`. All GST/HSN/EWB fields are hashed into `computeInvoiceFingerprint` and checked offline by the QR Passport verifier.
- **Buyer Financed Exposure Cap (`R17`):** Enforces active financed exposure limits per buyer credit rating via `BUYER_CREDIT_LIMITS` (`A: ₹8,00,000`, `B: ₹5,00,000`, `C: ₹2,50,000`) during `FINANCE`, displaying live `used / limit` on every Buyer card.
- **Buyer Trade Dispute (`DISPUTE`):** Allows the invoice's buyer to raise a signed `DISPUTE` block on an `ISSUED` invoice (`DISPUTED` status), freezing `ACCEPT`, `REQUEST_FINANCE`, `FINANCE`, and `SETTLE`.
- **Counter-Offer Loop & Strict Settlement Gate:** When a seller declines a financing offer (`DISCOUNT_DECLINED`), the buyer can counter-offer another lender or Buyer Direct Cash. Rule **`R2`** also blocks premature `SETTLE` while an invoice is `ISSUED` or `DISPUTED`, and rate tampering (`Change rate`) works across `FINANCE`, `SELLER_APPROVE_DISCOUNT`, and `SETTLE_DISCOUNTED` blocks.
- **Vayra-Inspired `#f4f7fb` Theme & Minimal SVG Logo:** Updated light & dark-cards themes to `#f4f7fb` studio canvas, pill buttons, and a crisp geometric `V` SVG mark. Storage keys were bumped to `_v8` (`vajas_chain_v8`).

### Feature 4: Invoice Passport with QR & Offline Verify View
- Derived a unique Passport ID (`VJS-XXXX-XXXX-XXXX`, first 12 uppercase hex chars of invoice fingerprint) shown on every invoice card.
- Added a **Passport & QR** view per invoice displaying the Passport ID, fingerprint, invoice details, buyer rating and effective rate, current holder, status, KYC status of each party, signed event trail, chain head hash, and an embedded QR code.
- Vendored **`qrcode-generator` v1.4.4** (**MIT License**, Copyright (c) 2009 Kazuhiko Arase) locally at `./qrcode.js` with zero external CDN scripts.
- Encodes compact base64url JSON inside `<site URL>#verify=<payload>` (with raw 64-byte `r||s` ECDSA signatures and raw uncompressed P-256 public keys) at QR Error Correction `M` (or `L`, falling back to a hash-only QR payload with on-screen notice if capacity is exceeded).
- Added a **Verify Invoice Passport** view (opens automatically from `#verify=` URLs or via the **Verify passport** button) that recomputes the fingerprint, checks every ECDSA P-256 signature, compares against the local browser chain if present (`yes`, `no`, or `not available`), and reports **`Passport authentic`**, **`Passport altered`**, or **`Cannot fully verify here`**.

### Feature 5: Signed Invoice Document (JSON & Print / PDF)
- Added **Download signed invoice (JSON)** and **Print / save as PDF** (`window.print()` with `@media print` stylesheet hiding app chrome) on every invoice slip.
- Printed document shows GST Tax Invoice details (Goods/HSN, Taxable Value + GST, E-Way Bill No., Due Date), party KYC statuses and buyer ratings, rate breakdown, ordered signature trail (`Issued`, `Accepted`/`Disputed`, `Financed`, `Paid`) with **`Pending`** placeholders and **`IN PROGRESS`** status when incomplete, and the Passport QR.
- Exported JSON files verify directly inside the **Verify passport** view.

---

## 2. Where Each Rule & Feature Lives in `index.html`

| Rule / Feature | Location in `index.html` | Details |
|---|---|---|
| Demo Accounts & SHA-256 Hashes | `DEMO_ACCOUNTS` (line 1975), `authenticate` (line 2409) | 8 accounts; compares `await sha256(password)` against stored hash |
| Permission Table (`R8`, `R12`) | `ROLE_PERMISSIONS` (line 2108), `ACCESS_MATRIX_ROWS` (`index.html`) | Enforces action permissions per role (`ISSUE`, `ACCEPT`, `DISPUTE`, `SELLER_REQUEST_DISCOUNT`, `REQUEST_FINANCE`, `SELLER_APPROVE_DISCOUNT`, `SELLER_DECLINE_DISCOUNT`, `FINANCE`, `SETTLE_DISCOUNTED`, `SETTLE`, `KYC_VERIFY`, `KYC_REJECT`) |
| ECDSA P-256 Keygen & Signing | `generatePartyKeyPairs` (line 2239), `signActionPayload` (line 2318), `verifySignatureWithJwk` / `verifySignatureWithRaw` | Web Crypto P-256 keys (JWK for chain/storage + raw uncompressed base64url for QR) |
| Auth & Signature Verification (`a`–`c`) | `verifyBlockAuthAndSignature` (line 2452) | Verifies (a) registry membership, (b) `R8`/`R12` role, (c) ECDSA signature |
| Ledger Replay | `replayLedger` (line 2485) | Replays balances, KYC status/ratings, financed buyer exposure (`R17`), and invoice event trails solely from blocks |
| Business Rules (`R1`–`R6`, `R9`–`R17`) | `evaluateBlockBusinessRules` (line 2854), `BUYER_CREDIT_LIMITS` (line 1933) | Enforces `R1`–`R6`, `R9`–`R15`, `DISPUTE`, `R16` (GST math + E-Way Bill > ₹50,000), and `R17` (buyer financed exposure limit by rating) |
| Full Chain Validation | `validateChain` (line 3112) | Checks SHA-256 PoW `00`, `prevHash`, Genesis registry, `verifyBlockAuthAndSignature`, and `evaluateBlockBusinessRules` |
| Proposal Engine (`R7` + all rules) | `proposeSignedAction` (line 3182) | Refuses writes on broken chain (`R7`), checks auth/signatures and rules before mining |
| Passport QR & Verifier | `buildPassportObject` (line 3423), `buildCompactQrPayload` (line 3490), `verifyPassportInput` (line 3572) | Generates `#verify=` QR / JSON and verifies fingerprint (with GST/EWB), P-256 signatures, and local chain match |
| Print Document & JSON Export | `populatePrintDocument` (line 4476), `downloadSignedInvoiceJson` (line 5287) | Formats 1-page `@media print` GST Tax Invoice document and downloadable JSON |
| Demo Tamper, Dispute & Attack Tools | `handleDispute` (line 4867), `handleForgeryAttempt` (line 5166), `handleTamper` (line 5229), `handleTamperRate` (line 5244), `handleRemineFrom` (line 5259) | Dispute freeze, forgery, wrong-role, amount/rate tamper, and hash-only re-mine |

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
2. **1:00–2:15 — GST Tax Invoice, E-Way Bill (`R16`) & Competing Lender Offers (`seller`)**
   - Quick switch to **`seller`**. Show live **GST breakup** (`₹2,00,000 + 12% GST = ₹2,24,000 Total`), clear the E-Way Bill field (`> ₹50,000`) to show **`R16`** blocking it, then restore `EWB-3310-9481-2026`.
   - Compare offers for **Urban Mart (Rating B, `+3%`)**: Lender A (`12.5%`) vs Lender B (`14%`) vs Buyer Direct Cash (`11.5%`). Issue `INV-103` to **Urban Mart (Rating B)**.
   - Click **Forgery attempt** to demonstrate Seller impersonating Buyer fails ECDSA signature check.
3. **2:15–3:30 — Separate Acceptance/Dispute, Seller Early-Pay Request & Counter-Offer (`buyer`, `buyer_b`, `seller`)**
   - Quick switch to **`buyer` (Metro Retail)** and show Metro Retail cannot accept or dispute Urban Mart's `INV-103` (`R10`).
   - Quick switch to **`buyer_b` (Urban Mart)** — note **Raise Dispute** option on `ISSUED` invoices — and click **Accept as Urban Mart** (`ACCEPT` — pure debt acceptance).
   - Quick switch to **`seller`** and click **Request Early Discounted Payment** (`SELLER_REQUEST_DISCOUNT` — `R15`), then back to **`buyer_b`** to offer **Lender B**, let Seller **Decline Discount**, and show Buyer can **Counter-Offer** with **Lender A** or **Buyer Direct Cash**!
4. **3:30–4:45 — Seller Discount Consent (`seller`) + Financing / Exposure Cap (`R17`) / Dynamic Discounting**
   - Quick switch to **`lender_a`** first if desired to show **`R14`** rejection (*Sharma Textiles has not accepted the discounted payout yet*).
   - Quick switch to **`seller`** and click **Accept Early Payout** (`SELLER_APPROVE_DISCOUNT`).
   - If Lender A was picked: try **`lender_b`** → rejected under **`R13`**; then **`lender_a`** finances (retrying → **`R3`**; exceeding Urban Mart's `₹5,00,000` cap → **`R17`**). If **Buyer Direct Cash** was picked: **`buyer_b`** clicks **Pay Early Discounted** (`SETTLE_DISCOUNTED`), saving cash directly with zero lender!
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
