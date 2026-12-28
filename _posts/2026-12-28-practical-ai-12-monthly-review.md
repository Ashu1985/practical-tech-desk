---
title: "Class 12 | Monthly review project: trace an unpaid balance to its invoices"
description: "Reconcile six receipts against five invoices and explain why only INR 6,000 of INR 18,000 unpaid is overdue. Finish with a management brief and an internal email."
topic: Practical AI Classes
image: /assets/practical-ai/class-12.jpg
date: 2026-12-28 10:01:00 +0530
video_release: "Scheduled for 23 January 2027 at noon IST in English and 6 PM IST in Hinglish. Each video is private until its release."
videos:
  - label: Watch in English
    url: https://youtu.be/aoFVpECThz8
  - label: Watch in Hinglish
    url: https://youtu.be/y6frU9kZi-M
---

**Level 2 · Lesson 6 of 6**

The manager wants to chase INR 18,000. By the end of this project you’ll have a smaller follow-up list, a checked monthly briefing and a separate question about a proposed purchase.

[Download Class 12 practice files (ZIP)](https://ashu1985.github.io/practical-tech-desk/assets/practical-ai/class-12.zip) · Includes Python code, fictional inputs, prompts, homework and a separate solution.

## Try the office task

Use 31 March 2027 as a fixed reporting date. The five invoices make up all March sales. All six receipts relate to those bills and were recorded by the cutoff. There are no refunds or opening balances. Keep the quote out of recorded expenses.

```text
Inputs: February sales | March sales | Invoice register
Payment report | Revised quotation with old terms | Meeting notes

Deliverables
1. Checked sales and invoice exceptions
2. Supplier cost comparison and open question
3. Management brief and slide outline
4. Internal submission email

Quote A: 20 chairs at INR 1,200. Freight and assembly included.
Quote B: 20 chairs at INR 1,350 plus INR 2,000 freight per order.
Assembly not mentioned in B. Purchase still under review.
Minutes: Riya will check Cedar’s receipt references by 1 April 2027.
Dev asked if assembly is included. No owner assigned to contact supplier.

Known increase = 20 × (1350 - 1200) + 2000 = INR 5000

February sales INR 100,000. March sales INR 120,000. Target INR 125,000.
See the invoice and receipt files for the individual records.
```

### March invoices

```text
ID	Customer	Billed	Due
M01	Pine	24000	2027-03-15
M02	Oak	20000	2027-03-25
 M03 	Cedar	36000	2027-03-28
M04	Maple	18000	2027-03-31
M05	Ash	22000	2027-04-05
```

### March receipts

```text
Ref	ID	Received
R1	M01	24000
R2	M02	20000
R3	M03	18000
R4	M03	12000
R5	M04	6000
R6	M05	22000
```

## Ask AI for a first pass

Review [sources] at [cutoff]. Check matching keys and exceptions first. Wait for checked totals before writing a briefing and internal email.

## Run the Python check

Extract the ZIP and open `class12.py` in IDLE. Use Python 3.10 or newer and press F5. You can also copy the code below into a new file. The sample inputs are built in. No API key or extra packages are required.

```python
# Python 1
from datetime import date
cutoff = date(2027, 3, 31)
feb = {"sales": 100000}
mar = {"sales": 120000, "target": 125000}
sales = mar["sales"]
growth = (sales - feb["sales"]) / feb["sales"]
variance = sales - mar["target"]
print(f"Growth {growth:.1%}, gap INR {variance:,}")

# Python 2
source = [("M01", "Pine", 24000, "2027-03-15"),
          ("M02", "Oak", 20000, "2027-03-25"),
          (" M03 ", "Cedar", 36000, "2027-03-28"),
          ("M04", "Maple", 18000, "2027-03-31"),
          ("M05", "Ash", 22000, "2027-04-05")]
bills = {}
for raw, name, amount, due in source:
    key = raw.strip()
    if not key or key in bills:
        raise ValueError("Check invoice ID: " + raw)
    bills[key] = (name, amount, date.fromisoformat(due))

# Python 3
receipts = [("R1","M01",24000), ("R2","M02",20000),
            ("R3","M03",18000), ("R4","M03",12000),
            ("R5","M04",6000), ("R6","M05",22000)]
seen, paid = set(), {}
for ref, key, cash in receipts:
    if ref in seen or key not in bills or cash <= 0:
        raise ValueError("Check receipt " + ref)
    seen.add(ref)
    paid[key] = paid.get(key, 0) + cash
print("Cedar received:", paid["M03"])

# Python 4
outstanding = overdue = 0
for key, (name, amount, due) in bills.items():
    balance = amount - paid.get(key, 0)
    if balance < 0:
        raise ValueError("Check excess payment " + key)
    outstanding += balance
    if balance > 0:
        label = "Due today" if due == cutoff else "Future"
        if due < cutoff:
            overdue += balance
            label = "Overdue"
        print(key, name, balance, label)

# Python 5
billed = sum(row[2] for row in source)
received = sum(row[2] for row in receipts)
assert billed == sales
assert billed - received == outstanding
assert (outstanding, overdue) == (18000, 6000)
print(billed, received, outstanding, overdue)
```

### Expected output

```text
Growth 20.0%, gap INR -5,000
Cedar received: 30000
M03 Cedar 6000 Overdue
M04 Maple 12000 Due today
120000 102000 18000 6000
```

## Verify the result

The register totals INR 120,000. The receipts total INR 102,000. Cedar has paid INR 30,000 of INR 36,000. Maple has paid INR 6,000 of INR 18,000. Only Cedar is late. In Excel, test a due date equal to the report date and confirm that it stays outside the overdue total.

### Prepare the management review

```text
A2  Cedar    B2  =DATE(2027,3,28)    C2  6000
A3  Maple    B3  =DATE(2027,3,31)    C3  12000
E1  =DATE(2027,3,31)

Old D2: =IF(B2<=$E$1,C2,0)
Fix D2: =IF(B2<$E$1,C2,0)
Fill D2 down to D3. Check =SUM(D2:D3) returns 6000.

March sales grew 20% to INR 120,000, INR 5,000 below target.
INR 18,000 is open. Cedar owes INR 6,000 overdue. Maple owes INR 12,000 today.
The quote adds INR 5,000 in known costs. Assembly needs confirmation.

Five slides and speaking cues
1 Performance | Compare growth with the target gap.
2 Receipts | Trace INR 102,000 to six receipts.
3 Open balances | Separate Cedar from Maple.
4 Supplier | Explain the separate freight charge.
5 Decisions | Confirm the assembly enquiry owner.

Subject: March review | Please assign the supplier enquiry

Hi team,
March sales were INR 120,000, INR 5,000 below target.
Of INR 18,000 unpaid, only Cedar’s INR 6,000 is overdue.
Riya will check the receipt references by 1 April 2027.
Who can confirm the assembly terms with the supplier?

Thanks,
BrightDesk Operations
```

Keep the internal email as a practice draft. The INR 5,000 sales shortfall and the INR 5,000 increase in the quote describe two different things.

## Take-home exercise

```text
April 2027 | Review on 30 April | March sales 120000 | Target 140000
A1 Pine   80000 due 25 April. Received 50000 and 25000.
A2 Maple  52000 due 30 April. Received 45000.
Quote: 10 desks at 2000 each delivered vs 2100 each plus 500 total freight.
Minutes: Dev will verify Pine by 2 May. No supplier enquiry owner.
Use new receipt IDs. Remove the Cedar print in Python 3.
Calculate sales from A1 and A2. Replace the last assertion after your attempt.
Rebuild all four deliverables.
```

<details markdown="1"><summary>Check your answer</summary>

April sales reached INR 132,000, up 10% and INR 8,000 below plan. Receipts total INR 120,000. Pine is INR 5,000 overdue and Maple owes INR 7,000 today. The quote rises by INR 1,500 including freight.<br>
<br>
Five slides — sales versus plan, cash received, open balances, quote change, enquiry owner.<br>
<br>
Subject: April review | Supplier follow-up<br>
Hi team,<br>
Only Pine’s INR 5,000 is late. Dev will verify it by 2 May. Who can take the supplier enquiry on the INR 1,500 increase?<br>
Thanks,<br>
BrightDesk Operations

</details>

## Continue Level 2

[Class 7](https://ashu1985.github.io/practical-tech-desk/guides/practical-ai-7-follow-up-prompts/) · [Class 8](https://ashu1985.github.io/practical-tech-desk/guides/practical-ai-8-compare-quotes/) · [Class 9](https://ashu1985.github.io/practical-tech-desk/guides/practical-ai-9-payment-reconciliation/) · [Class 10](https://ashu1985.github.io/practical-tech-desk/guides/practical-ai-10-debug-excel/) · [Class 11](https://ashu1985.github.io/practical-tech-desk/guides/practical-ai-11-management-report/) · **Class 12**

[English playlist](https://www.youtube.com/playlist?list=PLH7XcH0Jke3E) · [Hinglish playlist](https://www.youtube.com/playlist?list=PLIsN_8AkrNMk) · [Start Level 1](https://ashu1985.github.io/practical-tech-desk/guides/practical-ai-1-customer-email/)
