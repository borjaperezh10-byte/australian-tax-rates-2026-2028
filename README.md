# Australian tax rates 2026-27 and 2027-28

Australian personal income tax rates and thresholds in one JSON file, [`rates.json`](rates.json). Each block names the Australian Taxation Office (ATO) page it was checked against.

Last checked: 22 December 2026.

## What is covered

| | 2026-27 | 2027-28 |
|---|---|---|
| Resident income tax brackets | Yes (15% second bracket) | Yes (14% second bracket) |
| Foreign resident and working holiday maker brackets | Yes | Not included |
| Low income tax offset (LITO) | Yes | Not included |
| Working Australians tax offset (WATO, up to $250) | Starts in 2027-28 | Yes |
| $1,000 standard deduction for work expenses | Yes | Not included |
| Medicare levy | Yes, with 2025-26 thresholds | Not published |
| Medicare levy surcharge | Yes | Not included |
| HELP/HECS and other study loan repayments | Yes | Not published |
| Super guarantee rate and maximum contribution base | Yes | Not included |

`null` means the figure is not published or not covered here. It never means zero.

## Resident income tax

| Taxable income | 2026-27 | 2027-28 |
|---|---|---|
| $0 to $18,200 | Nil | Nil |
| $18,201 to $45,000 | 15% over $18,200 | 14% over $18,200 |
| $45,001 to $135,000 | $4,020 + 30% over $45,000 | $3,752 + 30% over $45,000 |
| $135,001 to $190,000 | $31,020 + 37% over $135,000 | $30,752 + 37% over $135,000 |
| $190,001 and over | $51,370 + 45% over $190,000 | $51,102 + 45% over $190,000 |

The Medicare levy is not included.

## Usage

```js
import { readFileSync } from 'node:fs';

const rates = JSON.parse(readFileSync('./rates.json', 'utf8'));

function incomeTax(income, year = '2026-27', type = 'resident') {
  const { brackets } = rates.years[year].income_tax[type];
  const b = brackets.find(b => b.to === null || income <= b.to);
  return b.base + b.rate * (income - b.over);
}

incomeTax(80000);            // 14520
incomeTax(80000, '2027-28'); // 14252
```

These amounts are before offsets and the Medicare levy.

## Things that are easy to get wrong

- **Study loan repayments are marginal, except in the top band.** Above $186,050 of repayment income, the repayment is 10% of the whole amount.
- **The 2026-27 study loan threshold is $69,528.** $67,000 was the 2025-26 figure.
- **Medicare levy thresholds for 2026-27 are not out yet.** The file carries the 2025-26 ones, marked `is_estimate_for_this_year: true`.
- **The Medicare levy surcharge is not marginal.** Crossing a tier applies the rate to the whole amount.
- **The 2027-28 base amounts are calculated.** The 14% rate is law, but the ATO has not published the full 2027-28 table.

## Reference and methodology

- Interactive reference and methodology: https://www.auincometax.com/methodology
- Tax brackets explained: https://www.auincometax.com/tax-brackets

## Corrections

Open an issue with a link to the official page that shows the right figure.

## Licence and disclaimer

[CC BY 4.0](LICENSE). Credit "auincometax.com" with a link.

This is an independent project, not affiliated with the ATO. It is general information, not tax advice. Check the ATO before relying on a figure.
