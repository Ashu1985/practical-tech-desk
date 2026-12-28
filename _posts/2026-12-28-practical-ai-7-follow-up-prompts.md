---
title: "Class 7 | Use follow-up prompts to catch mistakes in an AI draft"
description: "Can a draft pass a number check and still mislead a customer? Improve a dispatch update with follow-up prompts, then check the quantities in Python."
topic: Practical AI Classes
image: /assets/practical-ai/class-07.jpg
date: 2026-12-28 10:06:00 +0530
video_release: "Scheduled for 12 January 2027 at noon IST in English and 6 PM IST in Hinglish. Each video is private until its release."
videos:
  - label: Watch in English
    url: https://youtu.be/Qhcr8HVqdQQ
  - label: Watch in Hinglish
    url: https://youtu.be/KGbQArizbiQ
---

**Level 2 · Lesson 1 of 6**

“We packed 42 kits” and “We shipped 42 kits” both pass a check for the number 42. Only one is supported by the dispatch note. In this exercise you’ll use Python to check quantities and a second reading to check the promise.

[Download Class 7 practice files (ZIP)](https://ashu1985.github.io/practical-tech-desk/assets/practical-ai/class-07.zip) · Includes Python code, fictional inputs, prompts, homework and a separate solution.

## Try the office task

Open a fresh chat. Write a three-sentence update for the packing team, then save the first draft. Underline what Riya promised to check and when. Calculate the number of unfinished kits independently.

```text
BrightDesk Supplies | Starter kits | 8 March 2027
Target 48 kits. Packed 42. Remaining kits need labels.
Riya will check label availability by 3 PM IST today.
No dispatch date has been confirmed.

First request: Summarise these notes for the packing team in three sentences.
```

## Ask AI for a first pass

Compare [draft] with [source notes]. Flag unsupported claims. After my review, rewrite for [reader] in [length] without changing facts or promising dates.

## Run the Python check

Extract the ZIP and open `class07.py` in IDLE. Use Python 3.10 or newer and press F5. You can also copy the code below into a new file. The sample inputs are built in. No API key or extra packages are required.

```python
# Python 1
target = 48
packed = 42
remaining = target - packed
print("Kits awaiting labels:", remaining)

# Python 2
draft = "42 of 48 kits shipped. 8 need labels."
for number in (target, packed, remaining):
    print(number, str(number) in draft.split())
```

### Expected output

```text
Kits awaiting labels: 6
48 True
42 True
6 False
```

## Verify the result

The draft deliberately reports eight remaining kits. Replace 8 with 6 and run again. Every number now passes, but “shipped” still has no source. This simple test looks for digit strings separated by spaces. Punctuation or a number written as a word can also change its result.

### Rewrite for the manager

```text
Rewrite for [reader] who needs [decision or next step].
Keep [verified facts]. Use [length and format].
Preserve uncertainty. Add no commitments.

Example for the operations manager
42 of 48 kits are packed. Six need labels.
Riya will check availability by 3 PM IST on 8 March 2027.
Dispatch timing is unconfirmed.

Test A   42 of 48 kits shipped. 6 need labels.
Test B   42 of 48 kits packed. 6 need labels.

Both give 48 True, 42 True, 6 True.
Which verb has support in the dispatch note?
```

## Take-home exercise

```text
10 March 2027 | Training kits
Target 75. Packed 63. Rest waiting for inserts.
Dev will check stock by 11 AM IST. Dispatch not confirmed.
Task: Write five short lines for the manager. Change the Python inputs.
Rename the print label to Kits awaiting inserts. Use digits in the draft.
```

<details markdown="1"><summary>Check your answer</summary>

10 March 2027 | Training kits<br>
63 of 75 kits are packed.<br>
12 kits need inserts.<br>
Dev will check stock by 11 AM IST on 10 March.<br>
Dispatch remains unconfirmed.

</details>

## Continue Level 2

**Class 7** · [Class 8](https://ashu1985.github.io/practical-tech-desk/guides/practical-ai-8-compare-quotes/) · [Class 9](https://ashu1985.github.io/practical-tech-desk/guides/practical-ai-9-payment-reconciliation/) · [Class 10](https://ashu1985.github.io/practical-tech-desk/guides/practical-ai-10-debug-excel/) · [Class 11](https://ashu1985.github.io/practical-tech-desk/guides/practical-ai-11-management-report/) · [Class 12](https://ashu1985.github.io/practical-tech-desk/guides/practical-ai-12-monthly-review/)

[English playlist](https://www.youtube.com/playlist?list=PLH7XcH0Jke3E) · [Hinglish playlist](https://www.youtube.com/playlist?list=PLIsN_8AkrNMk) · [Start Level 1](https://ashu1985.github.io/practical-tech-desk/guides/practical-ai-1-customer-email/)
