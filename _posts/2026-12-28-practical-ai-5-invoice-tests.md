---
title: "Class 5 | Test an overdue invoice formula and add a three-day reminder"
description: "Should an unpaid invoice due today be flagged? Test an AI-generated Excel formula on five invoices and find the one comparison that changes the answer."
topic: Practical AI Classes
image: /assets/practical-ai/class-05.jpg
date: 2026-12-28 08:02:00 +0530
video_release: "Scheduled for 7 January 2027 at noon IST in English and 6 PM IST in Hinglish. Each video is private until its release."
videos:
  - label: Watch in English
    url: https://youtu.be/Hho9vS_wHBg
  - label: Watch in Hinglish
    url: https://youtu.be/m1nwLQrVKqA
---

An unpaid invoice due today still has time left. In this exercise the team follows up only after the due date. Start by predicting what the formula should do, then try to make it fail.

[Download Class 5 practice files (ZIP)](https://ashu1985.github.io/practical-tech-desk/assets/practical-ai/class-05.zip) · Six plain-text files with the input, prompts, worked example and homework.

## Try it yourself

Paste the table at A1 in a blank sheet. Format column B as a date and keep B3 empty. Put Result in D1 and Expected in E1. Before asking AI, write your own prediction in E2:E6. The dates move with the day you practise. All examples are fictional.

| Invoice ID | Due date | Status |
| --- | --- | --- |
| INV-101 | =TODAY()-1 | Paid |
| INV-102 |  | Unpaid |
| INV-103 | =TODAY() | Unpaid |
| INV-104 | =TODAY()-1 | Unpaid |
| INV-105 | =TODAY()+1 | Unpaid |

## Prompt to try

```text
Write an Excel formula for D2 that I can fill down.
B2 holds a valid Excel date without a time, or it is empty.
C2 contains Paid or Unpaid.
Return "Overdue" only for Unpaid invoices with a due date before today.
Otherwise return an empty string. Exclude invoices due today.
Explain each condition in simple words and give five test cases.
```

## Formula for D2

```text
=IF(AND(C2="Unpaid",B2<>"",B2<TODAY()),"Overdue","")
```

## Expected results

```text
D2 → D6  |  Actual vs expected

INV-101    blank      -
INV-102    blank      -
INV-103    blank      -
INV-104    Overdue    Overdue
INV-105    blank      -

G2: =COUNTIF(D2:D6,"Overdue")   → 1
```

## Check your work

Fill D2 down through D6. Only INV-104 should be overdue. Try changing the strict comparison to include today. INV-103 will be flagged a day early. Restore the original rule and repeat all five tests. Use real Excel dates or empty cells for this exercise.

[Review the original four-case Office AI demonstration](https://ashu1985.github.io/practical-tech-desk/guides/test-ai-overdue-invoice-formula/).

## Take-home exercise

Flag unpaid invoices due today or on either of the next two dates.

```text
In F2, flag unpaid invoices due today, tomorrow or the day after.
Use "Due soon" or an empty result. Fill down.
```

<details markdown="1"><summary>Check your answer</summary>

INV-103 and INV-105 qualify. Test two additional unpaid rows at today plus two and today plus three. Only the first qualifies.

```text
=IF(AND(C2="Unpaid",B2<>"",B2>=TODAY(),B2<TODAY()+3),"Due soon","")
```

</details>

## Continue the course

[Class 1](https://ashu1985.github.io/practical-tech-desk/guides/practical-ai-1-customer-email/) · [Class 2](https://ashu1985.github.io/practical-tech-desk/guides/practical-ai-2-meeting-actions/) · [Class 3](https://ashu1985.github.io/practical-tech-desk/guides/practical-ai-3-clean-orders/) · [Class 4](https://ashu1985.github.io/practical-tech-desk/guides/practical-ai-4-weekly-sales/) · **Class 5** · [Class 6](https://ashu1985.github.io/practical-tech-desk/guides/practical-ai-6-receivables-project/)

[English playlist](https://www.youtube.com/playlist?list=PLafBmEHygyh0) · [Hinglish playlist](https://www.youtube.com/playlist?list=PLRaFANhQG4HY)
