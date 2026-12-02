# SA ID Test Generator & Validator

Synthetic South African ID-format numbers for testing — generate and validate entirely in the browser.

**Live:** https://qiniso208.github.io/sa-id-toolkit/

## What it does

- **Generate** — builds 13-digit ID-format numbers for a chosen DOB, gender sequence, and citizenship indicator, with a valid Luhn check digit.
- **Validate** — checks structure, date of birth, citizenship indicator, register index, and Luhn checksum of any 13-digit number.
- **Decode** — surfaces DOB, gender, citizenship, and serial sequence from a valid number.

No build step. No dependencies. No network calls after load. Everything runs client-side.

## Format reference

A South African ID number is 13 digits, laid out as:

| Positions | Field |
|-----------|-------|
| 1–6 | Date of birth, `YYMMDD` |
| 7–10 | Gender sequence — `0000–4999` female, `5000–9999` male |
| 11 | Citizenship — `0` SA citizen, `1` permanent resident |
| 12 | Register index — almost always `8`, occasionally `9` in older records |
| 13 | Luhn mod-10 check digit |

The two-digit year is resolved to the last 100 years (a `YY` less than or equal to the current year decodes as `20YY`, otherwise `19YY`). The tool refuses future dates.

## Test data only

Generated numbers are synthetic and not issued or verified by Home Affairs. South African IDs have no reserved test range, so a generated number may coincidentally match a real person's. Never use them for identity checks, applications, financial services, or impersonation. This tool validates **format and checksum only** — it cannot confirm identity or official registration.

## Programmatic access

The core functions are exposed on `window.SAID` for console/harness testing:

```js
SAID.buildId('1990-06-15', 'M', '0');   // → 13-digit string
SAID.validate('8001015009087');          // → { valid, checks, decoded }
SAID.luhnValid('8001015009087');         // → true
SAID.luhnDigit('900615500008');          // → '7'
