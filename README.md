# Which ad channels actually drive Red Bull sales?

A marketing analytics class exercise for **BANA 205: Foundations of Marketing** (UC Irvine, MS in Business Analytics, Fall 2026).

## The business question

Red Bull spends on many channels at once: Twitter, banner ads, Facebook, Instagram, YouTube, TV and e-zines. **Which of them are linked to higher sales, and which are not pulling their weight?**

## Data

108 observations of sales and spend on 7 marketing channels, plus the region (North, East, South, or the remaining region as the baseline).

## What I did

- **Regression 1:** multiple linear regression of sales on spend in all 7 channels.
- **Regression 2:** the same, plus region, to check whether region changes the picture.
- Read the coefficients, p-values and confidence intervals to separate real effects from noise.

## Key findings

- **The model explains about two-thirds of the ups and downs in sales** (R² = 0.68, adjusted R² = 0.66).
- **Clear effects (p < 0.01):** Instagram, Facebook, banner ads and e-zines. Instagram and Facebook give the biggest lift per unit of spend (about 73 extra units of sales each), then banners (about 38) and e-zines (about 21).
- **No clear effect:** Twitter and YouTube (p > 0.7), and TV (p ≈ 0.08).
- **Region doesn't matter.** Adding region adds nothing (all p > 0.4) and slightly lowers adjusted R², so the simpler model is better.
- **Takeaway:** shift budget toward Instagram, Facebook and banner ads, and review spending on Twitter, YouTube and TV.

*These are links seen in past data, not proof of cause and effect.*

## Files

| File | What it is |
|---|---|
| `RedBull_Excel_Regressions-1.xlsx` | The data and both regression outputs |

## Tools

Excel (Data Analysis ToolPak regression)
