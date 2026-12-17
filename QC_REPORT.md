# QC / QA Report — Banthia Consultancy Onboarding Email Generator

**File reviewed:** `index.html` (uploaded as "1. Email Generator - Final.html", 1.06 MB, 1,865 lines)
**Review date:** 17 Dec 2026
**Method:** full code review + automated browser test (Chrome, headless) + scripted test of all 203 scheme products through the benefit parser.

**Overall verdict (v2, 17 Dec 2026): all 6 critical issues FIXED and re-tested.** 9 major and 10 minor issues remain open — fix M1 (logo) and M2 (placeholder email) before wider use.

---

## Summary

| Severity | Count | Meaning |
|---|---|---|
| 🔴 Critical | 6 → **0 open** | Wrong or missing content can reach the client — ✅ all fixed in v2 |
| 🟠 Major | 9 | Wrong data / broken feature, workaround exists |
| 🟡 Minor | 10 | Typos, cosmetics, performance |

---

## 🔴 Critical — ✅ all fixed in v2

| # | Issue | Where | Evidence / Impact | Fix |
|---|---|---|---|---|
| C1 | **Escalation Contact never appears in the Email** | `generateEmail()` | Fields are filled in the form but only used in the WhatsApp message. Test: escalation name entered → not in email HTML. | Add an "Escalation Contact" block to the email template. |
| C2 | **WhatsApp message always says "MANTRA Technical Textile Certificate is required"** | `copyWhatsAppMessage()` line ~1779 | Hard-coded for every client, including non-textile schemes (Solar, IT/ITeS, Logistics…). Also hard-codes the "lower of appraisal vs actual" line, which duplicates the checklist note if ticked. | Remove both hard-coded lines; let the checklist drive them. |
| C3 | **Benefits from a previous scheme stay after changing the scheme** | `loadProducts()` | Test: picked ATMANIRBHAR LITS, ticked a product → switched to ATMANIRBHAR MEGA → "SGST Reimbursement 100%" from LITS still listed and would be sent. | In `loadProducts`, remove `[data-synced]` rows before rebuilding. |
| C4 | **Benefit values lost / wrong for many products** | `parseProduct()` | 15 groups of products collapse into identical rows and 19 lose their percentage with value "—". Examples: all 3 *ATMANIRBHAR MSME 22 – SGST* products become "VAT/CST/GST Reimbursement = —" (100/90/80% lost); all *MSP-2023* capital products (25–55%) show "—"; *GILP-2015 Capital 25%* shows "—"; *IT/ITeS EPF 100%* and *75%* both show "—"; EFCI caps (e.g. 8% vs 7.5% EFCI) dropped. | Fix regexes (percent before/after keyword, SGST before VAT), keep cap text. Staff must check every benefit row until fixed. |
| C5 | **Stray `'` and `^` symbols printed in client email** | Scheme dropdown values | Email reads e.g. "ATMANIRBHAR MEGA - 2022**'**", "CLCS - Capital **^**", "Daman Policy - Interest **'**". These are internal markers from the source sheet. | Strip `'` and `^` when building the email (or clean the option list). |
| C6 | **Text with `&` or `<` is cut off / breaks layout** | All inputs → `innerHTML` | Test: firm name "A&B <Textiles>" rendered as just "A&B". Any input is injected as raw HTML (incl. links: `href` accepts `javascript:`). | Escape user input (`&`→`&amp;`, `<`→`&lt;`, `"`→`&quot;`) before inserting; allow only `http(s)` links. |

## 🟠 Major

| # | Issue | Impact | Fix |
|---|---|---|---|
| M1 | **Logo is embedded as `data:` image in the email** | Gmail, Outlook and many clients block `data:` URI images → recipients see a broken image (header + signature). | Host the logo on the website and use an `https://` URL. |
| M2 | **A placeholder email is generated on page load** | `onload` calls `generateEmail()`, so "Copy Email" works immediately and can copy an email full of `[Firm Name]`, `[Mobile]`, `[Bank]`. | Don't generate on load; block copy (email + WhatsApp) while any `[...]` placeholder remains. |
| M3 | **"Other" scheme option missing** | Code supports a manual scheme name (`s1-name-other`) but no dropdown has an "Other" option → can't enter an unlisted scheme. | Add `<option>Other</option>` to all 3 scheme dropdowns. |
| M4 | **Production status defaults to "Already Started" and says "1st sale invoice already received"** | The sentence is auto-asserted for every past-production client, even if no sale has happened. | Add a separate "1st sale invoice received? Yes/No" field. |
| M5 | **CRM data to verify** | Ujwal Jain and Prachi Jariwala have the **same mobile** (+91 9265681120). Nitin Patel and Mahesh Purohit have **no mobile** → email shows "[Mobile]". Email IDs differ from names: `denish.bardolivala` (name Bardoliwala), `jenis.rana` (name Jenish). | HR/IT to confirm and correct the CRM table. |
| M6 | **WhatsApp formatting uses Markdown** | `**bold**` and `[email](mailto:…)` show as literal symbols in WhatsApp (WhatsApp uses `*bold*`; links are auto-detected). | Use single `*` and plain email addresses. |
| M7 | **Empty "Key Contacts" section** | If no contacts are filled, the heading prints with an empty table. Same for "Upload Link" row. | Hide empty sections/rows. |
| M8 | **Outdated bank list** | "Dena Bank" merged into Bank of Baroda (2019). Verify Gramin bank names after the 2025 RRB amalgamation. | Update bank list. |
| M9 | **No required-field validation** | Firm, Bank, Loan, CRM, Scheme, Kit link/password can all be blank. Loan amount / sanction date are free text (format inconsistent with the production date picker). | Validate before Generate; use a date picker for sanction date. |

## 🟡 Minor

| # | Issue |
|---|---|
| m1 | Duplicate checklist note: "Ensure, Separate books of accounts will be maintained…" appears twice; "same premises sub-meter" and "50% of existing P&M" are each covered by 2–3 overlapping notes. |
| m2 | Typos in client-facing text: "Emplyooement", "Reimbusement", "as per **you** confirmation", "will be same **mention** in", "Sub meter **must required**", "GTP **50** Quality Certification". |
| m3 | The same 470 KB logo PNG is embedded twice (CSS + splash) → file is 1 MB; a third copy (13 KB) is used in the email. Reuse one, compress. |
| m4 | 4.2-second splash animation on every load slows daily use. Add "skip" or show once per session. |
| m5 | Product checkbox stays ticked after removing its benefit row with ✕; next tick re-adds it. |
| m6 | Power Tariff always "Rs. 1" for non-VG products (e.g. "ESDM / ITeS – Power Tariff" has no Rs. 1 stated). |
| m7 | No email subject line is generated. |
| m8 | Unused CSS (`#loading`, `.loader`, `.preview-body`). |
| m9 | Labels not linked to inputs (`for=`) — accessibility. |
| m10 | `ClipboardItem` HTML copy is not supported in older Firefox; fallback is only an alert. |

---

## ✅ v2 fix verification (17 Dec 2026)

| # | Status | What changed | Re-test result |
|---|---|---|---|
| C1 | ✅ Fixed | New "📢 Escalation Contact" section in email (name, mobile, mailto email); shown only when a name is entered | Escalation appears in email; still in WhatsApp |
| C2 | ✅ Fixed | Removed hard-coded MANTRA and "lower of appraisal" lines from WhatsApp; notes now come only from checklist/custom notes | Neither line appears unless selected |
| C3 | ✅ Fixed | Changing a scheme clears the previous scheme's product-synced benefit rows (manual rows kept) | Benefits list empties on scheme switch |
| C4 | ✅ Fixed | Parser rewritten: % before/after keyword, SGST handled before VAT/GST, years / EFCI cap / Lac-Cr cap / Capital Goods kept in value, VG category code (MSME, MSME-STS, LARGE-GS…) in name | 203 products: 0 lost percentages, 0 identical rows (was 19 and 15) |
| C5 | ✅ Fixed | `'` and `^` stripped from scheme names in email and WhatsApp (dropdown values unchanged) | "ATMANIRBHAR MEGA - 2022" shown clean |
| C6 | ✅ Fixed | All user input HTML-escaped; links clickable only if http(s), `www.` gets https:// | `A&B <Textiles> "Unit-2"` shown intact; `javascript:` link not clickable |

## ✅ Passed

- Page loads with no JavaScript errors.
- CRM auto-fill works for all 26 CRMs.
- Product checkboxes populate benefits; up to 3 schemes render correctly.
- Notes checklist + custom notes appear numbered in the email.
- Production date formats as `DD-Month-YYYY`; past/future wording switches correctly.
- Layout responsive at 900 px and 600 px breakpoints.
- "Copy Email" copies rich HTML for pasting into Zoho.

## Recommended fix order

1. ~~C1–C6~~ ✅ done in v2
2. M2 placeholder block
3. M1 logo hosting, M5 CRM data check
4. Remaining major/minor items

> ⚠ **Privacy note:** this repository is **public**. `index.html` contains the names, mobile numbers and emails of 26 staff members. Consider making the repository private (GitHub → Settings → General → Change visibility).
