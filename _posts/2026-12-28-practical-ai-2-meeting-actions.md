---
title: "Class 2 | Turn six meeting notes into a reliable action tracker"
description: "Who agreed to book the courier? Separate decisions from questions and trace each task, owner and deadline to the original meeting notes."
topic: Practical AI Classes
image: /assets/practical-ai/class-02.jpg
date: 2026-12-28 08:05:00 +0530
video_release: "Scheduled for 31 December 2026 at noon IST in English and 6 PM IST in Hinglish. Each video is private until its release."
videos:
  - label: Watch in English
    url: https://youtu.be/wedm6BBQ_Ag
  - label: Watch in Hinglish
    url: https://youtu.be/5zZqknNXPTk
---

Priya asked whether the courier could collect on Friday. By the end of the meeting, did she own the booking? Use the numbered notes to decide. A name near an action can be misleading.

[Download Class 2 practice files (ZIP)](https://ashu1985.github.io/practical-tech-desk/assets/practical-ai/class-02.zip) · Six plain-text files with the input, prompts, worked example and homework.

## Try it yourself

Label each item as a decision, an action or an open question. Treat a suggestion awaiting approval as an open question. Keep the numbers as references when you paste the notes into the prompt. All examples are fictional.

```text
BrightDesk dispatch review | 8 February 2027
1. Agreed: use the blue packing label for the trial shipment.
2. Ravi to count chairs by 9 February 2027.
3. Priya asked whether the courier can collect on Friday.
4. Send the packing list to the warehouse by 10 February 2027. Owner still needed.
5. Meera will photograph the packed boxes. No deadline agreed.
6. Suggested: switch all shipments to blue labels. No decision yet.
```

## Prompt to try

```text
Use only these numbered notes: [paste meeting notes]
Write a one-sentence recap, then separate confirmed decisions, open questions and actions. Keep proposals unapproved.
Make an action table with Task | Owner | Deadline | Source line. Use “Not specified” for missing fields. Do not infer ownership from who spoke. Cite the source line for decisions and questions too.
```

## Meeting summary

```text
Recap: The team chose a label for the trial shipment and identified three dispatch tasks.
Decision [1]: Use blue labels for the trial shipment only.
Open [3]: Can the courier collect on Friday?
Open [6]: Should all shipments use blue labels?
```

## Action tracker

| Task | Owner | Deadline | Source |
| --- | --- | --- | --- |
| Count chairs | Ravi | 9 Feb 2027 | 2 |
| Send packing list to warehouse | Not specified | 10 Feb 2027 | 4 |
| Photograph packed boxes | Meera | Not specified | 5 |

## Check your work

Account for all six lines exactly once across the three categories. Only Ravi has both an owner and a deadline for his task. The packing list needs an owner and Meera’s photos need a date. Ask the team who can send the list by 10 February. Ask Meera when she can share the photos.

## Take-home exercise

Prepare minutes for a price-list meeting and request the missing owner and date.

```text
1. Agreed: keep the current price list for March.
2. Sana will share the PDF by 2 March 2027.
3. Check the website price list. No owner or deadline agreed.
4. Vikram asked if printed copies are needed.
Task: Prepare minutes and a two-sentence follow-up email.
```

<details markdown="1"><summary>Check your answer</summary>

One decision, two actions and one open question. Ask for both an owner and a date for the website check. Vikram has not agreed to print anything.

</details>

## Continue the course

[Class 1](https://ashu1985.github.io/practical-tech-desk/guides/practical-ai-1-customer-email/) · **Class 2** · [Class 3](https://ashu1985.github.io/practical-tech-desk/guides/practical-ai-3-clean-orders/) · [Class 4](https://ashu1985.github.io/practical-tech-desk/guides/practical-ai-4-weekly-sales/) · [Class 5](https://ashu1985.github.io/practical-tech-desk/guides/practical-ai-5-invoice-tests/) · [Class 6](https://ashu1985.github.io/practical-tech-desk/guides/practical-ai-6-receivables-project/)

[English playlist](https://www.youtube.com/playlist?list=PLafBmEHygyh0) · [Hinglish playlist](https://www.youtube.com/playlist?list=PLRaFANhQG4HY)
