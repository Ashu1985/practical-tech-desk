---
title: Refresh your monthly Excel MIS report and check the total
description: Add the March CSV, refresh the demo workbook, and reconcile the result with two checks you can repeat every month.
topic: Excel MIS
image: /assets/excel-mis.jpg
date: 2026-12-27 12:00:00 +0530
video_release: "The video releases 3 January 2027 at 11:30 AM IST in English and 5:30 PM IST in Hinglish."
videos:
  - label: Watch in English
    url: https://youtu.be/Ob2TZdzoDlc
  - label: Watch in Hinglish
    url: https://youtu.be/L2fTgiU0TDI
---

In the free Excel MIS demo, January and February contain **10 sales rows** totalling **₹90,000**. Adding March should bring the report to **14 rows** and **₹1,30,000**. Check both numbers after every refresh so a successful refresh message does not hide a missing file.

## Add the next month's file

1. Download and extract the bundle demo below. Open `Excel MIS Bundle Demo.xlsx` in desktop Excel and follow the workbook’s **START.HERE** instructions to point the query at the extracted `Monthly` folder.
2. Confirm `2026-01.csv` and `2026-02.csv` are already in `Monthly`. Copy `2026-03.csv` from `Add March` into `Monthly` once.
3. In Excel, choose **Data → Refresh All** and wait for the refresh to finish.

## Reconcile the result

| Check | Before March | After March |
|---|---:|---:|
| Sales rows | 10 | 14 |
| Total sales | ₹90,000 | ₹1,30,000 |

Filter the imported sales table to March and confirm that it adds **four rows** and **₹40,000**. Add that amount to the previous total to check the dashboard. If the total is still ₹90,000, make sure Excel points at the folder where you copied the CSV. If the total is too high, check for a second copy of the same file.

To repeat the exercise, move March’s CSV back out of `Monthly` and refresh again. The report should return to 10 rows and ₹90,000.
