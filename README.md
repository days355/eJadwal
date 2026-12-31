# eJadwal v3

## Included
- Bangla/English interface.
- Gregorian and Hijri calendar selection.
- Arabic Hijri month names.
- Automatic Hijri month length using a tabular calculated calendar; user can select 29 or 30 days.
- Gregorian month length automatically follows the selected year/month.
- Monthly tracking is stored separately in the browser.
- Fixed, read-only Share Link / Share Code snapshot for one selected month.
- PWA icons for adding eJadwal to the phone home screen.
- Corrected deed label: “বিভিন্ন কাজের মাসনুন দোয়া”.

## Important limitations
This is a static GitHub Pages app. Share links contain a read-only snapshot of the selected month's data in the URL. Anyone who receives the link can view that snapshot. It does not require Gmail or verification, but it also cannot revoke an already-created link, sync live changes, support shared comments, or provide cross-device user accounts. Those features require a backend/database and hosting configuration. Hijri dates use a tabular calculation and can differ from Bangladesh moon sighting by one day.

## Deploy
Upload all files in this folder to the root of the existing `eJadwal` GitHub repository, replacing the previous files, then commit to `main`. GitHub Pages Actions should deploy automatically.
