---
title: "Class 4 | Check a weekly sales increase and explain what changed"
description: "Weekly revenue rose 10%, but one product lost sales. Find it, verify the percentage in Excel and write a three-line update."
topic: Practical AI Classes
image: /assets/practical-ai/class-04.jpg
date: 2026-12-28 08:03:00 +0530
video_release: "Scheduled for 6 January 2027 at noon IST in English and 6 PM IST in Hinglish. Each video is private until its release."
videos:
  - label: Watch in English
    url: https://youtu.be/0n3SK34jaf0
  - label: Watch in Hinglish
    url: https://youtu.be/IF33RSY1WtI
---

Your manager sees weekly sales rise by 10% and asks whether every product improved. Before opening an AI assistant, look for the two changes that cancel each other out.

[Download Class 4 practice files (ZIP)](https://ashu1985.github.io/practical-tech-desk/assets/practical-ai/class-04.zip) · Six plain-text files with the input, prompts, worked example and homework.

## Try it yourself

These are two complete weeks of revenue in rupees, 1–7 and 8–14 February 2027. Paste the table at A1. Use the earlier week as the base. Ask about revenue only. The report contains neither unit counts nor costs. All examples are fictional.

| Product | Week 1 | Week 2 |
| --- | --- | --- |
| Chairs | 12000 | 15000 |
| Desks | 10000 | 9000 |
| Lamps | 8000 | 9000 |

## Prompt to try

```text
Analyse [paste sales table] as revenue in INR for two equal weeks. Show each weekly total, Week 2 minus Week 1 by product and overall, and percentage change using Week 1 as the base. Show arithmetic. If the base is zero, report percentage change as undefined. Identify the Week 2 revenue leader. Write three short observations for a manager. Do not infer causes, units sold or profit.
```

## Formulas for the totals and change

```text
A5  Total
B5  =SUM(B2:B4)
C5  =SUM(C2:C4)
D1  Change (INR)
D2  =C2-B2  → fill down through D5

Check: B5 30000 | C5 33000 | D2:D5 3000, -1000, 1000, 3000
E1  Change (%)
E5  =IF(B5=0,"Undefined",D5/B5)
3000 / 30000 = 0.10 → 10%
Wrong base for this question: 3000 / 33000 ≈ 9.09%
```

## Three lines for the manager

```text
Revenue rose from INR 30,000 to INR 33,000, up 10%.
Chairs led Week 2 at INR 15,000, up INR 3,000.
Desks fell INR 1,000 while lamps gained INR 1,000.
```

## Check your work

Format E5 as a percentage once. Dividing the INR 3,000 increase by the new total would give 9.09% and answer a different question. The change in desks offsets the gain in lamps. The data does not establish whether a discount caused any increase.

## Take-home exercise

Compare March and April expenses when one category starts at zero.

```text
Expenses in INR	March	April
Rent	8000	8000
Travel	2000	3000
Training	0	1000
Find the totals, overall change, largest April category and training change.
```

<details markdown="1"><summary>Check your answer</summary>

Expenses rose from INR 10,000 to INR 12,000, a 20% increase. Rent leads at INR 8,000. Training rose INR 1,000 from zero, so its percentage change is undefined.

</details>

## Continue the course

[Class 1](https://ashu1985.github.io/practical-tech-desk/guides/practical-ai-1-customer-email/) · [Class 2](https://ashu1985.github.io/practical-tech-desk/guides/practical-ai-2-meeting-actions/) · [Class 3](https://ashu1985.github.io/practical-tech-desk/guides/practical-ai-3-clean-orders/) · **Class 4** · [Class 5](https://ashu1985.github.io/practical-tech-desk/guides/practical-ai-5-invoice-tests/) · [Class 6](https://ashu1985.github.io/practical-tech-desk/guides/practical-ai-6-receivables-project/)

[English playlist](https://www.youtube.com/playlist?list=PLafBmEHygyh0) · [Hinglish playlist](https://www.youtube.com/playlist?list=PLRaFANhQG4HY)
