---
title: "Class 10 | Fix an Excel formula that leaves out the last sale"
description: "An Excel formula returns 500 when the correct total is 700. Trace the missing row and test your repair with Python."
topic: Practical AI Classes
image: /assets/practical-ai/class-10.jpg
date: 2026-12-28 10:03:00 +0530
video_release: "Scheduled for 19 January 2027 at noon IST in English and 6 PM IST in Hinglish. Each video is private until its release."
videos:
  - label: Watch in English
    url: https://youtu.be/l0px2m0N6HY
  - label: Watch in Hinglish
    url: https://youtu.be/pK_Ncl-mseI
---

**Level 2 · Lesson 4 of 6**

The most expensive mistake in this sheet might be the number 500. It looks plausible. Excel has done exactly what the formula requested, but the formula stops one row early.

[Download Class 10 practice files (ZIP)](https://ashu1985.github.io/practical-tech-desk/assets/practical-ai/class-10.zip) · Includes Python code, fictional inputs, prompts, homework and a separate solution.

## Try the office task

Paste the sales grid at A1 in a blank sheet. Put the example formula in F3. Add the West rows by hand before asking for a correction. Keep a copy of the original formula so you can compare its behaviour.

```text
A ID   B Region   C Sales   D Units
P1     West       500       5
P2     East       300       0
P3     West       200       2

F3  =SUMIF(B2:B3,"West",C2:C3)
Expected West revenue = ?
```

## Ask AI for a first pass

Trace [formula] in [range]. I expected [value] because [rule] but got [result]. Explain the smallest correction and give a test that would fail before the fix.

## Run the Python check

Extract the ZIP and open `class10.py` in IDLE. Use Python 3.10 or newer and press F5. You can also copy the code below into a new file. The sample inputs are built in. No API key or extra packages are required.

```python
# Python 1
rows = [("P1", "West", 500, 5), ("P2", "East", 300, 0),
        ("P3", "West", 200, 2)]
def revenue(data, region):
    total = 0
    for item, area, sales, units in data:
        if area == region:
            total += sales
    return total
print(revenue(rows, "West"))

# Python 2
lookup = {item: sales for item, area, sales, units in rows}
print(lookup.get("P9", "Review ID"))
def per_unit(sales, units):
    if units == 0:
        return "Review units"
    return sales / units
print(per_unit(500, 5), per_unit(300, 0))

# Python 3
assert revenue(rows, "West") == 700
assert revenue(rows, "East") == 300
assert revenue(rows, "North") == 0
assert lookup.get("P9", "Review ID") == "Review ID"
assert per_unit(500, 5) == 100
assert per_unit(300, 0) == "Review units"
print("Six checks passed")
```

### Expected output

```text
700
Review ID
100.0 Review units
Six checks passed
```

## Verify the result

Extend both SUMIF ranges through row 4. Change the last West sale to 210 in a copy. The corrected result moves to 710, while the original stays at 500. Restore 200. A missing product and a known zero require different responses.

### Test the spreadsheet fixes

```text
Excel F2  =XLOOKUP("P9",A2:A4,C2:C4)
Expected: #N/A
After checking the source:
=XLOOKUP("P9",A2:A4,C2:C4,"Review ID")

Known test: P1 returns 500
Missing test: P9 returns Review ID

F4  =C3/D3                 → #DIV/0!
F4  =IF(D3=0,"Review units",C3/D3)

H2  two units
H3  =C4/H2                 → #VALUE!
Check the original units in D4, then use =C4/D4 → 100
```

Use `=SUMIF(B2:B4,"West",C2:C4)` in F3. The XLOOKUP example requires an Excel version that supports that function.

## Take-home exercise

```text
A. East sales: =SUMIF(B2:B4,"East",D2:D4)
B. P3 sales:   =XLOOKUP("P3",A2:A3,C2:C3)
C. P2 average: =IFERROR(C3/D3,0)
```

<details markdown="1"><summary>Check your answer</summary>

A. =SUMIF(B2:B4,"East",C2:C4) returns 300.<br>
B. =XLOOKUP("P3",A2:A4,C2:C4,"Review ID") returns 200.<br>
C. =IF(D3=0,"Review units",C3/D3) returns Review units.<br>
Also test a valid denominator, such as 500 divided by 5.

</details>

## Continue Level 2

[Class 7](https://ashu1985.github.io/practical-tech-desk/guides/practical-ai-7-follow-up-prompts/) · [Class 8](https://ashu1985.github.io/practical-tech-desk/guides/practical-ai-8-compare-quotes/) · [Class 9](https://ashu1985.github.io/practical-tech-desk/guides/practical-ai-9-payment-reconciliation/) · **Class 10** · [Class 11](https://ashu1985.github.io/practical-tech-desk/guides/practical-ai-11-management-report/) · [Class 12](https://ashu1985.github.io/practical-tech-desk/guides/practical-ai-12-monthly-review/)

[English playlist](https://www.youtube.com/playlist?list=PLH7XcH0Jke3E) · [Hinglish playlist](https://www.youtube.com/playlist?list=PLIsN_8AkrNMk) · [Start Level 1](https://ashu1985.github.io/practical-tech-desk/guides/practical-ai-1-customer-email/)
