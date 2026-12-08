# Chef schedule

`chef_schedule.csv` is exported from the **Daily Schedule** tab of
`Morse_YearTwo_Budget_3-2_Two-Chef_Revision.xlsx` (uploaded Dec 8, 2026).
**It is the source of truth for every scheduled notification.**

- A chef is scheduled on a date when `esmy_on` / `coleman_on` is 1.
- Their planned hours for that day are in `esmy_hours` / `coleman_hours`: 4 standard, or 5 on
  approved milestone days (`five_hour_day` = Yes).
- Rows with 0 for both chefs are teacher-led days, breaks or no-school days: send nothing.

If the spreadsheet changes, re-upload it and re-export this file.
