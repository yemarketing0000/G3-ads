# Fill "G3 ads report" Google Sheet (pending)

Sheet: https://docs.google.com/spreadsheets/d/1lsPtEDuzHUSZawggAUc_uhmAE4UyQjNtSQkuIOqRByY/edit
Tab "Content Ads Report", columns: Ads Name | Picture | Enquiry (A1:C21 holds other rows: Pic 1, Personal Pic/Vid, COP Pic/Vid).

Data: `g3-running-ads-2026-12-01.csv` — every ad with effective_status ACTIVE on 2026-12-01, Enquiry = lifetime
messaging conversations started (Messenger + WhatsApp), date_preset maximum.

Blocked on:
1. Google Sheets connector not connected (needs claude.ai connector + new session).
2. User to choose: add below existing rows / new tab per account / replace rows.
3. Picture: `=IMAGE("https://lh3.googleusercontent.com/d/<drive_id>")` only renders if the Drive file is public.
   Checked 2026-12-01: Coating Pic 1 and Nov Pic 1 Drive files are PRIVATE (owner only). Need user OK to share
   the 20 files as anyone-with-link, or user does it.
4. 12 older ads (pic 12, Pic 9/10/16, SA Pic 1/2/4/5, Chinese pic 1/2, Malay Pic 1/2) have no Drive file matched yet.
   Meta image_hash = MD5 of the uploaded file, so match by downloading Drive candidates and comparing md5.
