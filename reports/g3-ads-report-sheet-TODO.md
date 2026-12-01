# "G3 ads report" Google Sheet — filled 2026-12-01

Sheet: https://docs.google.com/spreadsheets/d/1lsPtEDuzHUSZawggAUc_uhmAE4UyQjNtSQkuIOqRByY/edit
New tabs "G3 Setapak" (sheetId 101) and "G3 Setia Alam" (sheetId 102), copied from "Content Ads Report" format.
Original tab untouched.

- Ads Name | Picture | Enquiry, one row per ad running on 2026-12-01, Total row = SUM formula.
- Enquiry = lifetime messaging conversations started (Meta `results`, date_preset maximum). Data: g3-running-ads-2026-12-01.csv.
- Picture = `=IMAGE(<Meta ad image permalink_url>)` from ads_get_ad_images (permanent public link; no Drive sharing).
  Drive lh3 links did not work: the Drive files are private.
- To refresh: re-pull ACTIVE ads + results with date_preset maximum, rewrite A2:C on both tabs.
