# 04. Usability testing and iteration

**One of two testers has tried the prototype.** Tester 1 was my brother. He tried the prototype himself and found that entering `7,90` produced **$790.00**. This was an informal test with a family member. The three [research interviews](01_user_research.md) were separate.

The screenshots below come from automated checks in Chrome with the [guide hidden](https://aryansingh173173-lab.github.io/countersign/prototype/?guide=off) at 390 × 844 pixels. These checks reproduced the amount issue and uncovered a separate problem with Undo.

## 1. Tester 1 found that a comma could change the amount

**Browser reproduction** — Enter `7,90` as the total on Kestrel's unreadable invoice.

**Before** — The parser removed every comma. It saved $790.00 and offered to approve that amount. If the reviewer meant $7.90, the recorded amount was 100 times too high.

**Change** — Check the placement of commas before removing them. Keep the typed value on screen and ask for a decimal point for cents. Leave the invoice out of the totals until the amount is valid.

**Automated retest** — `7,90` stayed in the field with a correction prompt. The form also rejected zero, a negative value, malformed thousands separators and more than two decimal places. It accepted `$1,234.50`.

| Before | After |
|---|---|
| ![The app offers to approve 790 dollars after the ambiguous entry](assets/amount-mobile-before.png) | ![The original entry stays visible with instructions to use a decimal point](assets/amount-mobile-after.png) |

## 2. A mobile browser check found that Undo was out of view

**Task** — Approve Northgate Courier for $312.40, open the decision log and undo the approval.

**Before** — Undo was in the last column of a wide table. Its left edge was 904 pixels from the left of a 390-pixel screen. The reviewer had to scroll sideways to find it.

**Change** — The log now shows the last decision, invoice number, vendor and amount above the table. The reviewer can see which decision the button will undo.

**Automated retest** — The button spans pixels 33 to 357 on the same screen. Clicking it restored the previous state and left the reversal in the log.

| Before | After |
|---|---|
| ![The log table extends beyond the right edge and Undo is off screen](assets/log-mobile-before.png) | ![The Northgate approval and Undo last decision appear above the checks](assets/log-mobile-after.png) |

## Next session

Can a second tester find and reverse an approval unaided? When an amount is ambiguous, do they check the source before resubmitting it?
