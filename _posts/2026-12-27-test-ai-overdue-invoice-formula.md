---
title: Build an overdue-invoice formula with AI and test it in Excel
description: Give AI a precise rule, then test the formula against paid, blank, due-today, and overdue rows before using it.
topic: Office AI
image: /assets/office-ai.jpg
date: 2026-12-27 11:00:00 +0530
video_release: "The video releases 29 December 2026 at noon IST in English and 6:00 PM IST in Hinglish."
videos:
  - label: Watch in English
    url: https://youtu.be/iuagJUnrBA0
  - label: Watch in Hinglish
    url: https://youtu.be/i6E0mLlXCZ0
---

An invoice due today is still due today. A formula that uses `<=TODAY()` would already flag it as overdue under the rule in this exercise. Ask AI to write the formula, then test that boundary in Excel with fictional invoices.

## Give AI an exact rule

Set up four columns in Excel. Use A for **Invoice ID**, B for **Due date**, C for **Status**, and D for **Result**. Store due dates as Excel dates and use `Paid` or `Unpaid` for status.

> Write an Excel formula for D2. Show “Overdue” only if C2 is Unpaid, B2 has a date, and that date is earlier than today. Otherwise return a blank. Include four test cases.

Try this formula in D2 and fill down through D5.

```excel
=IF(AND(C2="Unpaid",B2<>"",B2<TODAY()),"Overdue","")
```

## Check four cases before using the formula

| Invoice | Due date in B | Status in C | Expected result |
|---|---|---|---|
| INV-101 | `=TODAY()-1` | Paid | Blank |
| INV-102 | Leave empty | Unpaid | Blank |
| INV-103 | `=TODAY()` | Unpaid | Blank |
| INV-104 | `=TODAY()-1` | Unpaid | Overdue |

If the due-today row is flagged, check for `<=` where the rule calls for `<`. If the blank date is flagged, check for the `B2<>""` condition. Run all four cases again after editing the formula.

These inputs are fictional. Use this small table when asking an AI tool for help, and apply the checked formula in your own workbook.
