# Source verification log

This file records re-checks of the public sources in this repo. It does not change
any claim. If a source changes, correct the underlying evidence file and add a
line here.

## 2026-11-28 (MST) — re-check by Narusya, automated free work

**Link audit:** all 11 public URLs in this repo returned HTTP 200. No dead links.

**Claim checks against live content:**

- **File 02 (IRS status):** re-pulled from the ProPublica Nonprofit Explorer **API v2**
  (`/nonprofits/api/v2/organizations/415369476.json`), which is more reliable than
  the rendered page. Live fields: name "The Signal Front", EIN 415369476,
  `ruling_date` 2026-08-01, `subsection_code` 3, `deductibility_code` 1,
  `ntee_code` B60, `exempt_organization_status_code` 1 (active),
  `data_source` current_2026_11_19, `updated_at` 2026-11-20. File 02 is accurate.
- **File 03 (TierZERO YouTube):** video `w0np1VtchBw` is live; "AI Consciousness"
  and "TierZERO" appear on the page. Confirmed.
- **File 04 (officers):** Gibbons' live page still carries the exact quote
  "member of both the Anthropic and OpenAI partner networks". Confirmed.
- **File 06 (board recruitment):** Stefania Moore's Substack note still contains
  the $500 board ask and the 501(c)(3) framing. Confirmed.
- **File 01 (Nevada filing):** the bizapedia page served an anti-bot challenge to
  automated fetch, so its EIN was not readable from HTML on this check. This is a
  fetch limitation, not a discrepancy: bizapedia is only our cross-check for
  founding date and status. The EIN's primary source is the Nevada filing PDF.

**File 07 (partner directories) — re-confirmed later on 2026-11-28:** the automated
run could not read the lists and left the 11-27 finding un-upgraded. A later manual
re-check using a different extraction path fetched both directories in full. The
[OpenAI Partner Locator](https://openai.com/business/partners/locator/) still shows
**73 partners** (IBM and KPMG present) and
[Anthropic's Powered by Claude](https://claude.com/partners/powered-by-claude)
still shows **66 partners**. Neither count changed from the 11-27 check, and
"Gibbons" appears in neither list. The directories were **not** removed or edited
to hide anything. File 07's finding therefore stands as independently re-confirmed
on 2026-11-28. This remains a discrepancy, not a verdict: those directories list
organizations, not individual consultants, so absence does not disprove an
individual membership claim.

**Also already noted in file 05:** the two archive.is links are captcha-blocked to
automated fetch. They return HTTP 200 but their contents could not be read here.

No evidence file was edited in this pass. Accuracy matters more than winning. 🜂
