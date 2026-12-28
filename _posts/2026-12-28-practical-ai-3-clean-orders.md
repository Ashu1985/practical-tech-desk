---
title: "Class 3 | Clean eight order records for Excel without losing a row"
description: "Eight messages contain seven order IDs. Build an Excel table, preserve empty cells and find the repeated order before counting it."
topic: Practical AI Classes
image: /assets/practical-ai/class-03.jpg
date: 2026-12-28 08:04:00 +0530
video_release: "Scheduled for 2 January 2027 at noon IST in English and 6 PM IST in Hinglish. Each video is private until its release."
videos:
  - label: Watch in English
    url: https://youtu.be/KdSXAXHhOUY
  - label: Watch in Hinglish
    url: https://youtu.be/1PhMdmftmD8
---

Eight messages mention seven order IDs. Deleting the repeated ID straight away could remove a real shipment. Make one row per message first. Decide what counts as a unique order only when dispatch confirms it.

[Download Class 3 practice files (ZIP)](https://ashu1985.github.io/practical-tech-desk/assets/practical-ai/class-03.zip) · Six plain-text files with the input, prompts, worked example and homework.

## Try it yourself

Paste the eight lines into a sheet called Source. On a second sheet called Review, format column D as Text so the date strings stay visible as written. Paste the assistant’s tab-separated result at A1. If it lands in one column, split on tabs and keep consecutive tabs separate. All examples are fictional.

```text
1. BD-201 / Pine / 12 Feb 2027 / Chair / 4
2. Oak ordered 3 Lamps on 2027-02-13; ID BD-202
3. BD-203 | Cedar | 03/04/2027 | Desk | 1
4. BD-204 | Maple | 2027-02-14 | Lamp | 2
5. Birch, BD-205, Chair, 15 February 2027, qty missing
6. BD-204 | Maple | 2027-02-14 | Lamp | 2
7. BD-206 / Elm / 16 Feb 2027 / Desk / 2
8. Ash: 5 Chairs, 17 Feb 2027, BD-207
```

## Prompt to try

```text
Structure [paste numbered records] as tab-separated text in a plain code block, with one header and one row per source line in original order.
Columns: Source | Order ID | Customer | Order date | Product | Quantity | Review
Use singular product names. Convert only clear dates to YYYY-MM-DD. Leave uncertain dates and missing quantities empty between tabs. Explain gaps in Review and preserve the ambiguous text there. Flag both sides of possible duplicates with line numbers. Never delete, guess or total. Use OK if clear.
```

## Review sheet before dispatch confirms the duplicate

| Source | Order ID | Customer | Order date | Product | Quantity | Review |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | BD-201 | Pine | 2027-02-12 | Chair | 4 | OK |
| 2 | BD-202 | Oak | 2027-02-13 | Lamp | 3 | OK |
| 3 | BD-203 | Cedar |  | Desk | 1 | Confirm 03/04/2027 |
| 4 | BD-204 | Maple | 2027-02-14 | Lamp | 2 | Compare line 6 |
| 5 | BD-205 | Birch | 2027-02-15 | Chair |  | Missing quantity |
| 6 | BD-204 | Maple | 2027-02-14 | Lamp | 2 | Compare line 4 |
| 7 | BD-206 | Elm | 2027-02-16 | Desk | 2 | OK |
| 8 | BD-207 | Ash | 2027-02-17 | Chair | 5 | OK |

## Four checks in Excel

```text
=COUNTA(B2:B9)           → 8
=COUNTIF(B2:B9,"BD-204") → 2
=COUNTBLANK(F2:F9)       → 1
=COUNTIF(G2:G9,"OK")     → 4
```

## Check your work

Check that the source numbers run from 1 to 8 once each. Cedar’s date could mean 3 April or 4 March. Birch’s unknown quantity is different from zero. Dispatch now confirms that line 6 repeats line 4. Mark line 6 as excluded and keep both originals. A note alone will not remove a row from an Excel sum.

## Take-home exercise

Review four inventory lines without merging stock from different shelves.

```text
Stock count | product, location, units
1. Tape / Shelf A / 8
2. Tape / Shelf B / 8
3. Boxes / Shelf A / unknown
4. Tape / Shelf A / 8
Task: Add Source and Review columns. Preserve each location.
```

<details markdown="1"><summary>Check your answer</summary>

Keep four rows. Compare 1 with 4, preserve the separate shelf on line 2 and leave the box count on line 3 empty.

</details>

## Continue the course

[Class 1](https://ashu1985.github.io/practical-tech-desk/guides/practical-ai-1-customer-email/) · [Class 2](https://ashu1985.github.io/practical-tech-desk/guides/practical-ai-2-meeting-actions/) · **Class 3** · [Class 4](https://ashu1985.github.io/practical-tech-desk/guides/practical-ai-4-weekly-sales/) · [Class 5](https://ashu1985.github.io/practical-tech-desk/guides/practical-ai-5-invoice-tests/) · [Class 6](https://ashu1985.github.io/practical-tech-desk/guides/practical-ai-6-receivables-project/)

[English playlist](https://www.youtube.com/playlist?list=PLafBmEHygyh0) · [Hinglish playlist](https://www.youtube.com/playlist?list=PLRaFANhQG4HY)
