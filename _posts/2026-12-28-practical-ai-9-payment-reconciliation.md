---
title: "Class 9 | Reconcile equal invoice and payment totals with four exceptions"
description: "Both reports total INR 26,000, yet four invoice IDs need review. Match split receipts, catch duplicates and cross-check the results in Excel."
topic: Practical AI Classes
image: /assets/practical-ai/class-09.jpg
date: 2026-12-28 10:04:00 +0530
video_release: "Scheduled for 16 January 2027 at noon IST in English and 6 PM IST in Hinglish. Each video is private until its release."
videos:
  - label: Watch in English
    url: https://youtu.be/o5GrV3K76d0
  - label: Watch in Hinglish
    url: https://youtu.be/ROhQlN2z3ME
---

**Level 2 · Lesson 3 of 6**

If you approve this reconciliation on the strength of the grand total, four exceptions will slip through. The first clue is a different number of rows in the two reports. One bill has two genuine payments.

[Download Class 9 practice files (ZIP)](https://ashu1985.github.io/practical-tech-desk/assets/practical-ai/class-09.zip) · Includes Python code, fictional inputs, prompts, homework and a separate solution.

## Try the office task

Use one record per invoice on the left and one per receipt on the right. In Excel paste the invoice file at A1 and the receipt file at G1, including the headers. Negative differences mean short payments in this exercise.

```text
A Invoice   B INR       G Receipt   H Invoice   I INR
INV-101     5000        R1          INV-101     5000
INV-102     8000        R2          INV-102     7500
INV-103     3000        R3          INV-104     6500
INV-104     6000        R4          INV-105     1500
INV-105     4000        R5          INV-105     2500
                        R6          INV-106     3000
```

## Ask AI for a first pass

Reconcile [bills] and [receipts] in both directions by invoice ID. Flag duplicate references and combine genuine instalments. Show received minus billed.

## Run the Python check

Extract the ZIP and open `class09.py` in IDLE. Use Python 3.10 or newer and press F5. You can also copy the code below into a new file. The sample inputs are built in. No API key or extra packages are required.

```python
# Python 1
invoices = [("INV-101", 5000), ("INV-102", 8000),
            ("INV-103", 3000), ("INV-104", 6000),
            ("INV-105", 4000)]
receipts = [("R1", "INV-101", 5000), ("R2", "INV-102", 7500),
            ("R3", "INV-104", 6500), ("R4", "INV-105", 1500),
            ("R5", "INV-105", 2500), ("R6", "INV-106", 3000)]
print(len(invoices), len(receipts))

# Python 2
billed, paid, seen = {}, {}, set()
for inv, amount in invoices:
    if inv in billed:
        raise ValueError("Repeated invoice " + inv)
    billed[inv] = amount
for ref, inv, amount in receipts:
    if ref in seen:
        raise ValueError("Repeated receipt " + ref)
    seen.add(ref)
    paid[inv] = paid.get(inv, 0) + amount
print(paid["INV-105"])

# Python 3
for inv in sorted(billed.keys() | paid.keys()):
    gap = paid.get(inv, 0) - billed.get(inv, 0)
    if inv not in billed:
        label = "No invoice"
    elif inv not in paid:
        label = "No payment"
    elif gap == 0:
        label = "Matched"
    else:
        label = "Short" if gap < 0 else "Excess"
    print(inv, label, gap)
```

### Expected output

```text
5 6
4000
INV-101 Matched 0
INV-102 Short -500
INV-103 No payment -3000
INV-104 Excess 500
INV-105 Matched 0
INV-106 No invoice 3000
```

## Verify the result

R4 and R5 add to INR 4,000 for INV-105. The INR 500 shortfall and excess cancel. The two unmatched INR 3,000 amounts cancel too. Ask for remittance evidence before allocating R6. To test the guard, temporarily rename R5 to R4 in a copy. The program should stop with a repeated-receipt error.

### Cross-check both lists in Excel

```text
C2  =SUMIF($H$2:$H$7,A2,$I$2:$I$7)
D2  =C2-B2
E2  =COUNTIF($H$2:$H$7,A2)
J2  =COUNTIF($A$2:$A$6,H2)
K2  =COUNTIF($G$2:$G$7,G2)
Optional L2  =XLOOKUP(H2,$A$2:$A$6,$B$2:$B$6,"No invoice")
```

Fill C2:E2 down through row 6 and J2:K2 through row 7. Column D shows the difference, J flags missing invoices with a zero and K should show one for each receipt.

## Take-home exercise

```text
Test: change R5 to R4. Expect ValueError. Restore R5.

Homework in a fresh copy
invoices = [("P1", 900), ("P2", 600), ("P3", 500)]
receipts = [("A", "P1", 400), ("B", "P1", 500),
            ("C", "P2", 550), ("D", "P4", 550)]
Replace Python 1. Remove the INV-105 print in Python 2.
```

<details markdown="1"><summary>Check your answer</summary>

Both totals are INR 2,000. P1 matches after two instalments. P2 is short by INR 50. No payment is recorded for P3. P4 has INR 550 without an invoice. Keep the last two items separate.

</details>

## Continue Level 2

[Class 7](https://ashu1985.github.io/practical-tech-desk/guides/practical-ai-7-follow-up-prompts/) · [Class 8](https://ashu1985.github.io/practical-tech-desk/guides/practical-ai-8-compare-quotes/) · **Class 9** · [Class 10](https://ashu1985.github.io/practical-tech-desk/guides/practical-ai-10-debug-excel/) · [Class 11](https://ashu1985.github.io/practical-tech-desk/guides/practical-ai-11-management-report/) · [Class 12](https://ashu1985.github.io/practical-tech-desk/guides/practical-ai-12-monthly-review/)

[English playlist](https://www.youtube.com/playlist?list=PLH7XcH0Jke3E) · [Hinglish playlist](https://www.youtube.com/playlist?list=PLIsN_8AkrNMk) · [Start Level 1](https://ashu1985.github.io/practical-tech-desk/guides/practical-ai-1-customer-email/)
