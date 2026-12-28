---
title: "Class 6 | Build a receivables report and draft a payment reminder"
description: "Work through ten fictional invoices, reconcile the outstanding balance and draft a reminder that includes only one customer’s details."
topic: Practical AI Classes
image: /assets/practical-ai/class-06.jpg
date: 2026-12-28 08:01:00 +0530
video_release: "Scheduled for 9 January 2027 at noon IST in English and 6 PM IST in Hinglish. Each video is private until its release."
videos:
  - label: Watch in English
    url: https://youtu.be/aGzJAvbkQG8
  - label: Watch in Hinglish
    url: https://youtu.be/spqgZnSYHiM
---

Pine and Maple both have unpaid invoices. On 15 February, only one of them is late. Your assignment is to explain the whole balance to a manager and write to Pine using only the information Pine needs.

[Download Class 6 practice files (ZIP)](https://ashu1985.github.io/practical-tech-desk/assets/practical-ai/class-06.zip) · Six plain-text files with the input, prompts, worked example and homework.

## Try it yourself

Enter =DATE(2027,2,15) in H2. Paste the register at A1 and format H2 and C2:C11 as dates. Leave C7 empty. Each amount is either fully paid or fully unpaid. Use the fixed report date so the result stays reproducible on a different day. All examples are fictional.

| ID | Customer | Due date | Status | INR |
| --- | --- | --- | --- | --- |
| INV-301 | Pine | =$H$2-4 | Unpaid | 1200 |
| INV-302 | Oak | =$H$2-3 | Paid | 2400 |
| INV-303 | Maple | =$H$2 | Unpaid | 800 |
| INV-304 | Ash | =$H$2+2 | Unpaid | 600 |
| INV-305 | Cedar | =$H$2-1 | Unpaid | 2300 |
| INV-306 | Elm |  | Unpaid | 400 |
| INV-307 | Birch | =$H$2-5 | Paid | 700 |
| INV-308 | Reed | =$H$2-2 | Unpaid | 1500 |
| INV-309 | Lake | =$H$2 | Unpaid | 1100 |
| INV-310 | Hill | =$H$2+3 | Unpaid | 900 |

## Prompt to try

```text
Help me prepare [report] as of [date] using [column map].
Stage 1: Flag data issues. Suggest a formula and tests. Stop for review.
Stage 2: After I supply checked results, draft [manager update].
Stage 3: Draft [customer email] from that customer's facts only.
Never guess missing details. Keep all outputs as drafts.

Here: C = due date, D = status, F2 = result, H2 = report date.
Paid stays Paid. For Unpaid, missing dates need Review.
Earlier dates are Overdue. Equal dates are Due today. Later dates are Future.
```

## Formula for F2, filled down to F11

```text
=IF(D2="Paid","Paid",IF(OR(D2<>"Unpaid",NOT(ISNUMBER(C2))),"Review",IF(C2<$H$2,"Overdue",IF(C2=$H$2,"Due today","Future"))))
```

## Count and sum the overdue invoices

```text
H4  =COUNTIF(F2:F11,"Overdue")
H5  =SUMIF(F2:F11,"Overdue",E2:E11)

Pine   INV-301   1,200
Cedar  INV-305   2,300
Reed   INV-308   1,500

3 invoices | INR 5,000
```

## Reconcile the register

```text
Group           Rows     INR
Paid               2    3100
Overdue            3    5000
Due today          2    1900
Future             2    1500
Review             1     400

=SUM(E2:E11)                         → 11900
=SUMIF(D2:D11,"Unpaid",E2:E11)       → 8800
```

## Manager update

```text
As of 15 February 2027, INR 8,800 remains unpaid.
Three invoices totalling INR 5,000 are confirmed overdue.
Please confirm the due date for Elm invoice INV-306, INR 400,
before classifying it as overdue or current.
```

## Customer draft

```text
Subject: Payment status for invoice INV-301
Dear Pine team,
Could you please confirm the payment status of invoice INV-301 for
INR 1,200, due on 11 February 2027? If you have already paid,
please share the payment reference so we can check our records.
Thank you,
BrightDesk Accounts
```

## Check your work

Confirm that the five categories account for ten invoices and INR 11,900. Of the INR 8,800 unpaid, only INR 5,000 is confirmed overdue. Elm’s INR 400 has no date. Keep it under review. Check that the customer draft mentions only Pine and makes no threat or new commitment.

## Take-home exercise

Repeat the report for five new invoices and draft a reminder for Cloud only.

```text
Practice report | 20 March 2027 | INR
ID   Customer    Due date      Status    INR
401  Cloud       18 Mar 2027   Unpaid    300
402  Stone       20 Mar 2027   Unpaid    450
403  Moss        15 Mar 2027   Paid      900
404  Sky         [blank]       Unpaid    150
405  Field       19 Mar 2027   Unpaid    700
Draft a reminder for Cloud only.
```

<details markdown="1"><summary>Check your answer</summary>

Two overdue invoices total INR 1,000. Total unpaid is INR 1,600 including INR 150 for review. Draft a reminder for Cloud only, invoice 401 for INR 300 due 18 March 2027.

</details>

## Continue the course

[Class 1](https://ashu1985.github.io/practical-tech-desk/guides/practical-ai-1-customer-email/) · [Class 2](https://ashu1985.github.io/practical-tech-desk/guides/practical-ai-2-meeting-actions/) · [Class 3](https://ashu1985.github.io/practical-tech-desk/guides/practical-ai-3-clean-orders/) · [Class 4](https://ashu1985.github.io/practical-tech-desk/guides/practical-ai-4-weekly-sales/) · [Class 5](https://ashu1985.github.io/practical-tech-desk/guides/practical-ai-5-invoice-tests/) · **Class 6**

[English playlist](https://www.youtube.com/playlist?list=PLafBmEHygyh0) · [Hinglish playlist](https://www.youtube.com/playlist?list=PLRaFANhQG4HY)
