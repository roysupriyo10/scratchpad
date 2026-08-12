# Tax & Regulatory Position — Working Brief

**Prepared:** 12 Aug 2026
**Subject:** Supriyo Roy, 24 (DOB 10/03/2002), resident Bengaluru
**Status:** Working document for self-study and CA briefing. Not professional advice.

---

## 1. The situation in one paragraph

Salaried (~₹48L fixed), full TDS deducted by employer, **never filed an ITR** in any year.
Losses across approximately 3–4 years:

| Category | Amount | Venue |
|---|---|---|
| Crypto perpetual futures | ~US$13,000 (~₹11L) | **Binance** (foreign) |
| Indian equity | ~₹3–4L | Indian broker |

Trading capital was **largely gifted by parents**, not own income.

---

## 2. This is three separate regimes, not one problem

The single most important thing to internalise. These are different laws, different regulators, different penalties, and they do **not** move together.

| # | Regime | Regulator | Trigger | Worst case |
|---|---|---|---|---|
| 1 | **Income Tax Act** | CBDT | Not filing; unreported income | Late fees, interest, loss of carry-forward |
| 2 | **Black Money Act 2015** | CBDT | Not disclosing *foreign assets* | ₹10L per assessment year |
| 3 | **FEMA 1999** | RBI / ED | *How money moved abroad* | Up to 3× the amount involved |

Regime 2 and 3 are independent of whether any tax was owed. You can owe zero tax and still be exposed under both.

---

## 3. Regime 1 — Income Tax

### 3.1 The perpetual futures question (potentially valuable)

**§115BBH taxes income from the *transfer* of a Virtual Digital Asset.** A perpetual future is a cash-settled derivative — nothing is transferred. Substantial professional opinion treats crypto perps as **business income** (or speculative business income under §43(5) r/w §73), not VDA income.

| | If VDA (§115BBH) | If business income |
|---|---|---|
| Rate on gains | 30% flat | Slab |
| Loss set-off | **None** | Against business income |
| Carry forward | **None** | 8 yrs non-spec / 4 yrs speculative |

**Contested, not settled.** It is a position to argue, not a safe harbour.

**Critical constraint:** business losses carry forward only if the return was filed **by the due date under §139(1)**. No returns were filed → past-year carry-forward almost certainly lost regardless of characterisation.

### 3.2 Filing status and deadlines — AY 2026-27 (FY 2025-26)

| Form | Due date | Status as of 12 Aug 2026 |
|---|---|---|
| ITR-1 / ITR-2 | 31 July 2026 | **Passed** |
| **ITR-3 / ITR-4** | **31 Aug 2026** | **OPEN — 19 days** |

If perps = business income → **ITR-3** → deadline still open. Filing on time would:
- Preserve FY 2025-26 capital loss carry-forward (equity)
- Potentially preserve that year's crypto loss carry-forward
- Establish a clean §139(1) filing record
- Permit voluntary Schedule FA and VDA disclosure *before* any notice
- Avoid §234F fee

**This is the highest-value action available and it has a hard date.**

### 3.3 Prior years

| AY | Revised return §139(5) | ITR-U |
|---|---|---|
| 2026-27 | Open to 31 Mar 2027 | Open |
| 2025-26 | Closed | Open to ~Mar 2030 |
| 2024-25 | Closed | Open to ~Mar 2029 |
| 2023-24 | Closed | Open to ~Mar 2028 |

**ITR-U is probably unavailable.** It cannot be filed where it produces a nil return, a loss return, a refund, or no additional tax. With TDS covering salary and everything else a loss, an honest updated return shows no additional tax → the form refuses it.

This is a genuine gap: a disclosure obligation with no obvious voluntary vehicle. **Resolving this is a primary CA question.**

### 3.4 Exposure

Likely low. TDS covered salary tax; everything else was a loss. §276CC prosecution has a carve-out where tax payable after TDS is minimal. **This is a compliance problem, not a tax-due problem.**

### 3.5 No §194S TDS to recover

Binance does not deduct Indian TDS. Nothing to reclaim. **But see 5.2 — the obligation may run the other way.**

---

## 4. Regime 2 — Black Money Act (Schedule FA)

### 4.1 The obligation

A Binance account holding crypto/USDT is a **foreign asset**. Residents (ROR) must disclose it in **Schedule FA**. The obligation exists regardless of profit or loss, and regardless of value.

### 4.2 The ₹20 lakh safe harbour — MATERIAL RELIEF

**Finance (No. 2) Act 2024, effective 1 October 2024:** the ₹10L penalty under **§42 and §43 does not apply** where the aggregate value of foreign assets **other than immovable property** does not exceed **₹20 lakh**. CBDT separately raised the prosecution-relief threshold from ₹5L to ₹20L, same date.

**Total capital deployed was ~₹13L → likely below the threshold.**

Two caveats:
1. **Effective date is 1 Oct 2024.** Earlier years sat under a **₹5L** threshold. Whether the raised threshold applies to earlier AYs assessed after Oct 2024 is a legal question — argue it, don't assume it.
2. **The threshold limits the penalty, not the obligation.** Schedule FA still has to be filed. Test is on *aggregate value*, likely peak value — needs computing from statements.

**Net:** exposure is materially lower than a flat ₹10L × 4 years. Possibly near zero on the penalty. Do not treat as settled.

### 4.3 Detection

Binance registered with FIU-IND in 2024 and is a reporting entity. Department already receives exchange data and populates AIS. **Voluntary disclosure before a notice is treated very differently from disclosure after one.**

---

## 5. Regime 3 — FEMA (the new problem)

**Entirely dependent on how Binance was funded. This is now the key unknown.**

### 5.1 The funding routes

| Route | FEMA analysis | Other consequences |
|---|---|---|
| **A. Bank remittance under LRS** (INR→USD→Binance) | **Worst.** Crypto is not a permitted capital account transaction. One source characterises this as a **§3(a) violation — non-compoundable by RBI, handled by ED** | TCS on LRS |
| **B. INR→USDT on Indian exchange, then transfer to Binance** | No forex remittance. Weaker FEMA argument, but transferring VDA offshore raises its own questions | Indian exchange leg had §194S TDS — recoverable |
| **C. Binance P2P** (INR via UPI to a counterparty) | No LRS, no remittance. Probably the weakest FEMA exposure | **Creates a §194S obligation on YOU as buyer** — see 5.2 |

**Route C is the most common for Indian Binance users** since banks stopped supporting crypto remittances. If that's what happened, the FEMA picture improves considerably.

### 5.2 The P2P TDS trap

If USDT/BTC was bought against INR via Binance P2P: **the buyer must deduct 1% TDS and file Form 26QE within 30 days of month end.** Almost nobody does. This is a live, separate compliance item — a liability, not a refund.

### 5.3 Compounding

FEMA contraventions are generally **compoundable through RBI** — you apply, pay a penalty, and it's closed. The cited exception is §3(a), which is why the funding route matters so much.

---

## 6. Regime 4 (adjacent) — Source of funds

**Gifts from parents are fully exempt.** §56(2)(x) exempts gifts from "relatives"; lineal ascendants are included. No limit, no tax on receipt.

**The risk is proof, not legality.** Undocumented funds can be assessed as unexplained money under **§69A**, taxed under **§115BBE at 60% + 25% surcharge + cess ≈ 78%**, with no deduction and no set-off. This is the worst rate in the Act, and it applies to *undocumented*, not illegitimate, money.

### Action — do this before the CA meeting
- [ ] Pull bank statements showing parent → self transfers (contemporaneous third-party evidence; largely sufficient on its own)
- [ ] Execute a simple gift deed from parents (unstamped is fine for movables)
- [ ] Confirm parents can evidence their own source (their ITRs)
- [ ] **Flag any cash component to the CA immediately** — that's where this gets hard

---

## 7. Unknowns to resolve — in priority order

1. **How was Binance funded?** LRS / Indian-exchange transfer / P2P. Determines FEMA exposure. *Check bank and exchange statements.*
2. **Peak aggregate value held on Binance, per financial year.** Determines whether the ₹20L safe harbour applies, and for which years.
3. **P&L split by Indian financial year** (Apr–Mar) for both crypto and equity.
4. **How much of the ₹3–4L equity loss falls in FY 2025-26** — that's the slice the 31 Aug deadline can still save.
5. **Whether any P2P purchases were made** → Form 26QE obligation.

---

## 8. Deadline calendar

| Date | Item |
|---|---|
| **31 Aug 2026** | ITR-3 due date, AY 2026-27. **19 days.** Highest-value action |
| 31 Dec 2026 | Belated return AY 2026-27; free revision window ends |
| 31 Mar 2027 | Revised return AY 2026-27 (₹5,000 fee after 1 Jan) |
| ~Mar 2028–30 | ITR-U windows for AY 2023-24 through 2025-26 (likely unusable) |

---

## 9. Questions for the CA

Lead with: *"I've never filed a return. Salary with full TDS, equity losses, and crypto perpetual futures losses on Binance across four years. Capital was gifted by my parents."*

1. Can I still file ITR-3 for AY 2026-27 by 31 August? Does perps-as-business-income support that form?
2. Will you take the position that perpetual futures are business income rather than VDA under §115BBH? What's your confidence, and what's the downside if challenged?
3. Does the ₹20L Black Money Act safe harbour cover me, including for AYs before 1 Oct 2024?
4. If ITR-U is unavailable (nil additional tax), what is the correct vehicle for disclosing prior years?
5. Given the funding route was [X], what is my FEMA position, and is compounding available?
6. Do I have a Form 26QE / §194S liability from P2P purchases?
7. How much of the FY 2025-26 equity loss can be preserved by filing on time?
8. What documentation do you need for the parental gift?

**Engagement structure:** Phase 1 triage only, fixed fee ₹5,000–10,000, written output answering the above plus a scoped quote for Phase 2. Decide on Phase 2 with that in hand.

**Specialist requirement:** must have handled foreign-exchange crypto and Black Money Act disclosure. A general filer is the expensive mistake here.

---

## 10. Cost expectation

| Component | Estimate |
|---|---|
| Phase 1 triage | ₹5,000–10,000 |
| AY 2026-27 ITR-3 with Schedule VDA + FA | ₹10,000–25,000 |
| Prior-year strategy (4 years) | ₹25,000–75,000 |
| FEMA compounding application, if needed | ₹50,000–1,50,000 |
| Ongoing, year 2+ | ₹15,000–40,000/yr |

Rush premium applies — engaging mid-filing-season against a 31 Aug deadline.

---

## 11. Summary

- **Tax exposure: low.** TDS covered salary; everything else was a loss.
- **Black Money Act exposure: probably low**, thanks to the ₹20L safe harbour, with a real question over pre-Oct-2024 years.
- **FEMA exposure: unknown, and now the biggest variable.** Depends entirely on the funding route.
- **Biggest recoverable value: the 31 August ITR-3 deadline.**
- **Biggest cheap win: documenting the parental gift.** An evening's work; closes off a 78% tail.
- Own finances are intact — ₹3.5L savings and ₹2L/month unaffected; losses were largely family capital.

**Not professional advice. Every position above needs confirmation by a qualified CA before action.**
