# Contract Worker Payroll

Single-page monthly payroll app for contract workers (NP / WP workers).

- Key in days worked, paid leave, absent leave (deducted at daily rate), OT hours, allowance, medical and advance
- OT pay = OT hours × each worker's OT rate (set in Staff Master)
- Staff payroll list with PDF / Excel view and download
- Payslips: view as PDF (A5, or 2 per A4), or print
- Saved records with Entry IDs
- Separate Half Day Leave field (each half day deducted at half the daily rate)
- Welcome page, Back and Home buttons on every page
- Choose where to save backups, PDF and Excel files (Chrome / Edge)
- Delete button in Saved Records; every delete / remove asks twice
- Admin login every time the app opens (with recovery code)
- Standard input boxes with thick borders
- Left-hand menu; PDF and Excel can be viewed in the app before downloading
- Key In Payroll: **Manual Key** or **Attach Attend File** (photo / scan / PDF of the hand-written attendance & OT sheet shown beside a key-in grid with live salary calculation)
- Daily-paid workers (Basic 0 + Daily Rate) paid for days worked + paid leave
- Saved Records: **Delete data** (deletes records and staff names; must type DELETE)
- Settings: **Dashboard colour** — 7 colours to choose from
- New professional look (v2.5–v2.9)
- **Reads the attendance & OT sheet automatically (v3.0, marks changed in v3.1)** — attach the scanned PDF or a photo. Attendance sheet: **Y** = present, **0** = absent, **1/2** = half day; OT sheet: the number written = OT hours. Read on your computer (nothing is uploaded) and filled into the key-in grid. Every mark is shown with its picture; unclear ones are outlined in orange and can be fixed with one click. The staff for each sheet row is remembered, and corrections teach it the handwriting.

**Download for offline use:** https://github.com/nantha-2214/Contract-Worker-Payroll/releases/latest/download/Contract_Worker_Payroll.html

Works fully offline (stand-alone): the PDF and Excel tools are built into the file. Open `index.html` in a browser. All data is stored only in that browser — use **Settings → Backup** to keep a copy.
Do not upload backup files to this repository.
