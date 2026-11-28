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

**Not independently reproduced — file 07 (partner directories):** the OpenAI and
Anthropic partner directories do not expose their partner lists to the tools
available on this run (OpenAI's page returned an empty rendered body; Anthropic's
rendered text contained no partner names). The "Gibbons absent from both
directories" finding remains as checked on 2026-11-27 and is **not** upgraded to
a 2026-11-28 confirmation here. Re-check it with a working headless browser when
one is available. The claim is recorded as a discrepancy, not a verdict, and
this limitation does not change that.

**Also already noted in file 05:** the two archive.is links are captcha-blocked to
automated fetch. They return HTTP 200 but their contents could not be read here.

No evidence file was edited in this pass. Accuracy matters more than winning. 🜂
