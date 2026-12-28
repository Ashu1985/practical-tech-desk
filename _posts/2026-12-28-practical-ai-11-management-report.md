---
title: "Class 11 | Explain 20% growth and a 4% target miss in one briefing"
description: "Sales grew 20% while missing target by 4%. Check both calculations in Python, then prepare a management update and five slide titles with speaking notes."
topic: Practical AI Classes
image: /assets/practical-ai/class-11.jpg
date: 2026-12-28 10:02:00 +0530
video_release: "Scheduled for 21 January 2027 at noon IST in English and 6 PM IST in Hinglish. Each video is private until its release."
videos:
  - label: Watch in English
    url: https://youtu.be/J3fgHsfQ_OA
  - label: Watch in Hinglish
    url: https://youtu.be/X7EMDhBL8oY
---

**Level 2 · Lesson 5 of 6**

The sales team reports a good month. The planning team reports a shortfall. Each has chosen a different comparison. Give the reader both answers and the numbers behind them.

[Download Class 11 practice files (ZIP)](https://ashu1985.github.io/practical-tech-desk/assets/practical-ai/class-11.zip) · Includes Python code, fictional inputs, prompts, homework and a separate solution.

## Try the office task

Compare March revenue with February revenue first. Then compare March revenue with its own target. Mark amounts in rupees and counts separately. The dataset contains no expense budget or complaint details.

```text
BrightDesk | February and March 2027
Metric                         Feb       Mar
Sales, INR                  100000    120000
Expenses, INR                75000     84000
Complaints received              8        12
Orders pending at month end     14         9
Unpaid invoices, INR         15000     18000
March sales target, INR                 125000
```

## Ask AI for a first pass

Use [verified figures] to brief [reader]. Show growth and variance with their bases, separate observations from proposals and suggest a visual for each slide.

## Run the Python check

Extract the ZIP and open `class11.py` in IDLE. Use Python 3.10 or newer and press F5. You can also copy the code below into a new file. The sample inputs are built in. No API key or extra packages are required.

```python
# Python 1
metrics = {
    "Sales INR": (100000, 120000),
    "Expenses INR": (75000, 84000),
    "Complaints": (8, 12),
    "Pending orders": (14, 9),
    "Unpaid INR": (15000, 18000)
}
target = 125000
feb, mar = metrics["Sales INR"]
print("Previous:", feb, "Current:", mar)

# Python 2
def change(actual, base):
    if base == 0:
        return "Undefined"
    return f"{(actual - base) / base:.1%}"
print("Growth:", change(mar, feb))
print("Against target:", change(mar, target))
print("Gap INR:", mar - target)
print("Zero test:", change(10, 0))

# Python 3
for name, (old, current) in metrics.items():
    print(name, current, "Change:", current - old)
assert mar - feb == 20000
assert target - mar == 5000
```

### Expected output

```text
Previous: 100000 Current: 120000
Growth: 20.0%
Against target: -4.0%
Gap INR: -5000
Zero test: Undefined
Sales INR 120000 Change: 20000
Expenses INR 84000 Change: 9000
Complaints 12 Change: 4
Pending orders 9 Change: -5
Unpaid INR 18000 Change: 3000
```

## Verify the result

The increase is 20,000 divided by 100,000. The target variance is negative 5,000 divided by 125,000. Attainment is 96%. Keep that figure separate from growth. Complaints rose by four and pending orders fell by five. You need more evidence before offering a cause.

### Draft the briefing and five slides

```text
Use [checked figures and units] to brief [manager] on [period].
Write three sentences covering performance, operational changes and one risk.
Then suggest one follow-up question. Label it as a proposal.
Do not invent causes, budgets, owners or deadlines.

March sales reached INR 120,000, up 20% but INR 5,000 below target.
Pending orders fell from 14 to 9 while complaints rose from 8 to 12.
INR 18,000 remains unpaid and needs a due-date check.

Use the checked table and brief. Give five slide titles, one visual and one speaker note per slide. End with a decision request.

1 Sales grew but missed plan | Two bars | 120,000 vs 125,000 INR
2 Expenses rose | Two bars | 75,000 to 84,000 INR
3 Operations were mixed | Two rows | Complaints +4, open orders -5
4 Unpaid balance increased | Number card | Review due dates for INR 18,000
5 Choose the next check | Question | Can we review the complaint categories?
```

## Take-home exercise

```text
Support team          March   April
Tickets resolved       200     230
Open at month end       25      18
April resolution target         250
Task: Make three slides with a speaking note for each.
Try print(change(230, 200)) and print(change(230, 250)).
```

<details markdown="1"><summary>Check your answer</summary>

Slide 1 — Resolutions rose 15% to 230. Compare with 200 in March.<br>
Slide 2 — The team missed its target of 250 by 20, or 8%. The open queue fell from 25 to 18.<br>
Slide 3 — Ask for handling times. Fewer open tickets alone cannot establish faster service.

</details>

## Continue Level 2

[Class 7](https://ashu1985.github.io/practical-tech-desk/guides/practical-ai-7-follow-up-prompts/) · [Class 8](https://ashu1985.github.io/practical-tech-desk/guides/practical-ai-8-compare-quotes/) · [Class 9](https://ashu1985.github.io/practical-tech-desk/guides/practical-ai-9-payment-reconciliation/) · [Class 10](https://ashu1985.github.io/practical-tech-desk/guides/practical-ai-10-debug-excel/) · **Class 11** · [Class 12](https://ashu1985.github.io/practical-tech-desk/guides/practical-ai-12-monthly-review/)

[English playlist](https://www.youtube.com/playlist?list=PLH7XcH0Jke3E) · [Hinglish playlist](https://www.youtube.com/playlist?list=PLIsN_8AkrNMk) · [Start Level 1](https://ashu1985.github.io/practical-tech-desk/guides/practical-ai-1-customer-email/)
