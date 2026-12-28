---
title: "Class 8 | Find the full price difference between two supplier quotes"
description: "A buyer spotted a price rise of INR 3,000. Compare both quotes in Python to find the freight charge and a missing assembly term."
topic: Practical AI Classes
image: /assets/practical-ai/class-08.jpg
date: 2026-12-28 10:05:00 +0530
video_release: "Scheduled for 14 January 2027 at noon IST in English and 6 PM IST in Hinglish. Each video is private until its release."
videos:
  - label: Watch in English
    url: https://youtu.be/RNGqdLpVHVs
  - label: Watch in Hinglish
    url: https://youtu.be/SBErzomzaPg
---

**Level 2 · Lesson 2 of 6**

The price of a chair rises by INR 150. On an order of 20 chairs, that explains INR 3,000 of the increase. A freight charge changes the decision, and one service has disappeared from the wording.

[Download Class 8 practice files (ZIP)](https://ashu1985.github.io/practical-tech-desk/assets/practical-ai/class-08.zip) · Includes Python code, fictional inputs, prompts, homework and a separate solution.

## Try the office task

Label the earlier quotation A and the revision B. Use the same quantity, currency and units for both. Record included freight as zero extra cost. A missing assembly clause has no confirmed price.

```text
BrightDesk purchase | 20 chairs | Quote A | 3 March 2027
A1  Unit price INR 1,200
A2  Delivery in 7 days from order
A3  Warranty 24 months
A4  Transport included in price
A5  Payment due 30 days from invoice
A6  Assembly included

BrightDesk purchase | 20 chairs | Quote B | 7 March 2027
B1  Unit price INR 1,350
B2  Delivery in 12 days from order
B3  Warranty 12 months
B4  Transport INR 2,000 extra per order
B5  Payment due 15 days from invoice
```

## Ask AI for a first pass

Compare [quotes A and B] for [quantity]. Cite both sources, calculate known costs and separate missing terms from changed prices.

## Run the Python check

Extract the ZIP and open `class08.py` in IDLE. Use Python 3.10 or newer and press F5. You can also copy the code below into a new file. The sample inputs are built in. No API key or extra packages are required.

```python
# Python 1
qty = 20
old = {"unit": 1200, "days": 7, "warranty": 24,
       "transport": 0, "payment": 30, "assembly": "included"}
new = {"unit": 1350, "days": 12, "warranty": 12,
       "transport": 2000, "payment": 15}
print(old["warranty"], new["warranty"])

# Python 2
fields = old.keys() | new.keys()
for field in sorted(fields):
    before = old.get(field, "Not stated")
    after = new.get(field, "Not stated")
    if before != after:
        print(field, before, "->", after)

# Python 3
a = qty * old["unit"] + old["transport"]
b = qty * new["unit"] + new["transport"]
print("A:", a, "B:", b, "Increase:", b - a)
assert b - a == qty * (1350 - 1200) + 2000
```

### Expected output

```text
24 12
assembly included -> Not stated
days 7 -> 12
payment 30 -> 15
transport 0 -> 2000
unit 1200 -> 1350
warranty 24 -> 12
A: 24000 B: 29000 Increase: 5000
```

## Verify the result

The revised subtotal is INR 29,000 against INR 24,000. The INR 2,000 freight charge applies once to the whole order. Delivery takes five extra days, warranty coverage drops by twelve months and payment is due fifteen days sooner. Ask the supplier whether assembly is included before treating the subtotal as final.

### Summarise the revision

```text
Known increase: INR 5,000 for 20 chairs, including transport.
Delivery takes 5 days longer. Warranty falls by 12 months.
Payment is due 15 days sooner.
Please confirm whether assembly is included and quote any extra charge.
```

## Take-home exercise

```text
Old: {"approval": "Manager", "days": 5, "receipt": "Required"}
New: {"approval": "Manager", "days": 3, "tracking": "Portal"}
The days field means the deadline for submitting expenses.
Task: Identify one change, one addition and one missing rule.
```

<details markdown="1"><summary>Check your answer</summary>

Manager approval is unchanged. The deadline drops from five days to three. Portal tracking is new. Ask whether receipts are still required. Nothing in the revision authorises discarding them.

</details>

## Continue Level 2

[Class 7](https://ashu1985.github.io/practical-tech-desk/guides/practical-ai-7-follow-up-prompts/) · **Class 8** · [Class 9](https://ashu1985.github.io/practical-tech-desk/guides/practical-ai-9-payment-reconciliation/) · [Class 10](https://ashu1985.github.io/practical-tech-desk/guides/practical-ai-10-debug-excel/) · [Class 11](https://ashu1985.github.io/practical-tech-desk/guides/practical-ai-11-management-report/) · [Class 12](https://ashu1985.github.io/practical-tech-desk/guides/practical-ai-12-monthly-review/)

[English playlist](https://www.youtube.com/playlist?list=PLH7XcH0Jke3E) · [Hinglish playlist](https://www.youtube.com/playlist?list=PLIsN_8AkrNMk) · [Start Level 1](https://ashu1985.github.io/practical-tech-desk/guides/practical-ai-1-customer-email/)
