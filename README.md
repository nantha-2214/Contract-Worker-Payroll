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
- **Key In and Settings (v3.3–v3.9)** — Key In Payroll has Basic Salary (kept in Staff Master) and OT Rate (blank = the Default OT Rate in Settings, RM 10/hour). Payroll settings (now at the top of Settings): Payroll Month as a drop-down, Working Days / Month, Paid Public Holidays this month (paid, not counted as absent) and Default OT Rate. Days Worked and the leave lists follow the days in the payroll month. The "Medical" deduction is now called "Others". Workers on the attendance sheet who are not in Staff Master yet are added as new staff.
- **OT Mode (v4.0)** — each staff has an OT Mode: **Manual** (OT rate keyed in) or **Auto** (1.5 × hourly rate; hourly rate = daily rate ÷ 8). Set it in Staff Master, Key In Payroll or the attendance sheet; shown on the payroll list and payslips. The Default OT Rate in Settings is removed.
- **Reads the attendance & OT sheet automatically (v3.0, marks changed in v3.2)** — attach the typed PDF, a scanned PDF or a photo. Attendance sheet: **AT** = present, **AB** / **ABS** = absent, **1/2** = half day; OT sheet: the number = OT hours. Read on your computer (nothing is uploaded) and filled into the key-in grid. Typed (computer-made) PDFs are read from their text exactly; workers are matched to Staff Master by name, and names not in Staff Master yet are added as new staff (set their salary in Staff Master). Unclear marks are outlined in orange and can be fixed with one click.

**Download for offline use:** https://github.com/nantha-2214/Contract-Worker-Payroll/releases/latest/download/Contract_Worker_Payroll.html

Works fully offline (stand-alone): the PDF and Excel tools are built into the file. Open `index.html` in a browser. All data is stored only in that browser — use **Settings → Backup** to keep a copy.
Do not upload backup files to this repository.
