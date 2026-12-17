# Exercise bike app memberships, 13 plans

Monthly and yearly fees, free trials, profiles per membership and what each plan covers on a bike, for 13 plans from JRNY, iFIT, Echelon, Peloton, Zwift and Concept2, from each company's own U.S. page, with two calculated columns by Home Gym Plate.

- **Rows:** 13.
- **Columns:** App and plan, Company, Monthly plan (USD a month), Yearly plan (USD a year), 12 months on the monthly plan (USD, our calculation: monthly x 12), Yearly plan saves (USD, our calculation: monthly x 12 minus yearly), Free trial, as published, Profiles or user accounts per membership, What it covers on a bike, Page the row comes from.
- `data.csv`: one row per table row. Each column that has a source is followed by a `<column> source` column with the page it was read on.
- `data.json`: the same rows with the column list, source pages, license and notes.

Notes:
- Every row names the page it came from (source); a cell from a different page carries <column>_src.
- Pages read 15 December 2026. jrny.com, ifit.com, echelonfit.com and concept2.com were saved by script; onepeloton.com and zwift.com fees, and the NordicTrack 10 Recumbent Bike page, were read in a browser because the fees load by script.
- twelve_months_monthly_usd = monthly_usd x 12. annual_saving_usd = monthly_usd x 12 - annual_usd. Both rounded to the cent. Our calculation, not a figure the companies print.
- iFIT shows a struck-through yearly figure (239.88 for Go, 468 for Pro) next to the yearly fee it charges; annual_usd holds the charged fee.
- Zwift fees are before tax, as Zwift prints them. Other companies do not say whether tax is added.
- Not covered: sale prices of bikes, bundles, promotions, regional pricing outside the U.S., and apps not listed here (for example Kinomap or Apple Fitness+).
- Echelon's EX-5s-22 page also offers a 2-year Premier plan at 699.99, not a column here.

Source and latest version: https://homegymplate.com/exercise-bikes/exercise-bike-app-memberships-compared/

As of 2026-12-15. License: CC BY 4.0. Credit Home Gym Plate and link to the page.

Cite as: Home Gym Plate. Exercise bike app memberships, 13 plans. https://homegymplate.com/exercise-bikes/exercise-bike-app-memberships-compared/. Retrieved 2026-12-17.

Embed the live table:

```html
<iframe src="https://homegymplate.com/exercise-bikes/exercise-bike-app-memberships-compared/embed/" width="100%" height="640" loading="lazy" title="Exercise bike app memberships, 13 plans, Home Gym Plate"></iframe>
```
