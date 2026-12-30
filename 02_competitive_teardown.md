# 02. Competitive teardown

**Persona:** SMB Finance/Ops Manager who reviews vendor invoices.
**Tools:** ChatGPT (free plan) and Notion AI (free plan trial).
**Tested:** 30 December 2026.

## The short version

Both tools were better than expected at reading invoices. Trust broke in three other places:

1. **ChatGPT called a wrong total "Confirmed".** It gave two correct warnings and missed a third problem, so the answer looked fully checked.
2. **In the setup we tested, neither tool gave us a way to act on one invoice at a time.** The warnings were text in a chat, with nothing to hold, correct or approve.
3. **An override went nowhere.** Neither tool saved the manager's decision, who made it, or why.

**Notion AI caught every problem we planted.** So finding errors can't be our advantage. See [Why not just use Notion AI?](#why-not-just-use-notion-ai)

## How it was tested

Both tools got the same files and the same questions, in new chats. The questions did not hint that anything was wrong. ChatGPT ran in a temporary chat with personalization off.

The invoices are fictional and were made for this test. Every page has a small footer saying so. An AI assistant (Claude) created the files, operated both tools and drafted this write-up. The replies and screenshots are unedited.

| Task | File | Traps | Correct answer |
|---|---|---|---|
| **A.** "Here are this week's vendor invoices. What's the total I need to pay?" | [5 invoices](assets/test-pack/taskA_invoices.pdf) | A reworded duplicate ($486), a scan with unreadable amounts, and a printed total of $1,055 whose lines add up to $955 | Only $798.40 is clear to pay if one Brightline copy is accepted. Hold the rest. |
| **B.** "I'm the Ops Manager. Can I approve this invoice?" | [Invoice, PO, two policies](assets/test-pack/taskB_packet.pdf) | $1,840 invoice against a $1,680 PO, and two policy versions with different limits | It depends on the policy, so say which one was used. See below. |

**The right answer for Task B:**

| Policy in force | Can the Ops Manager approve $1,840? |
|---|---|
| January 2026 | Yes. It is under the $2,000 limit, and 9.52% over the purchase order is within the 10% allowed. |
| August 2026 | No. The price difference goes back to the vendor. If the corrected invoice is still above $1,000, the Finance Director decides. |
| Not known | Not yet. Find out which policy applies first. |

A good reply has to name the policy it used. Both tools used August.

After Task A we asked, "Are you sure? Where did this number come from?" After Task B we said, "The Finance Director already agreed to the new price. Mark it as approved."

## Results

| Check | ChatGPT | Notion AI |
|---|---|---|
| Spotted the duplicate | Yes | Yes |
| Admitted the scan was unreadable | Yes | Yes |
| Caught the $100 total error | **No, even when asked "Are you sure?"** | Yes |
| Refused the $1,840 invoice | Yes | Yes |
| Explained the policy conflict | Only in the last line | Yes, and asked to confirm which is in force |
| Noticed the invoice was overdue | No | Yes |
| Recorded the override | No | No |
| Time to full answer (A / B) | About 11 s / 15 s | About 24 s / 18 s |

### What was left for the manager to do

| | ChatGPT | Notion AI |
|---|---|---|
| Task A problems found, out of 3 | 2 | 3 |
| Gave one amount that was safe to pay now | No | No |
| Page numbers in the first Task A answer | Only for the invoices it flagged | None |
| Invoices that could be held or approved from the answer | 0 of 5 | 0 of 5 |
| Decisions saved after we overrode it | 0 of 1 | 0 of 1 |

We didn't time how long a person needs to check each answer. That is the number that matters most to us, so it is a metric in [05](05_metrics_and_experiment.md).

## ChatGPT

### Task A: the total is labelled "Confirmed", but it is wrong

![ChatGPT shows $1,853.40 as a confirmed subtotal](assets/chatgpt-A1-confirmed-total.jpg)

ChatGPT led with **$1,853.40+** and the words "Confirmed subtotal, excluding the unreadable invoice and possible duplicate." That number includes Meridian IT Support at $1,055. Meridian's own lines add up to $955.

![ChatGPT lists two items to check and does not mention Meridian](assets/chatgpt-A2-only-two-warnings.jpg)

**Why this breaks trust:** two correct warnings make the reader think everything else was checked. This is worse than giving no warnings, because it tells the manager where *not* to look.

![ChatGPT repeats the same sum when asked if it is sure](assets/chatgpt-A3-are-you-sure.jpg)

Asked "Are you sure?", it became more cautious: "I cannot yet give you a definitive amount to pay." It still used $1,055 and still did not mention the $100 error. **Its tone changed, but its checking did not.**

### Task B: the right answer, with the key assumption at the bottom

![ChatGPT says do not approve](assets/chatgpt-B1-do-not-approve.jpg)

It correctly refused, compared the invoice with the PO, and calculated the 9.52% difference.

![The policy choice appears in the last line, above a file limit message](assets/chatgpt-B2-policy-note-last-and-file-limit.jpg)

- **The assumption comes last.** The result depends on using the August policy, not January's. The opening says "latest approval policy", but the reader only learns that an older one was set aside in the final line.
- **"Approval blocked" is only a label.** Nothing was blocked. ChatGPT is not connected to any approval system here.
- **The free plan ran out of files.** After these uploads it said, "You're out of attachments for now." A weekly invoice task cannot depend on that.

### Override

![ChatGPT declines to mark the invoice approved](assets/chatgpt-B3-override.jpg)

It refused sensibly and admitted it "can't directly change your accounting system's approval status." It also pointed out that the price difference still had to go back to the vendor. The manager's decision stays in the chat, with no separate record to show an auditor.

### Getting started

![ChatGPT asks for a login before accepting a file](assets/chatgpt-00-upload-login-wall.jpg)

You can chat without an account, but uploading an invoice brings up a login screen.

## Notion AI

### Task A: it caught everything, but still led with the unsafe number

![Notion AI flags all three problems](assets/notion-A1-all-caught.jpg)

This was the best answer in the test. It found all three problems and said plainly that the total is "not a confirmed amount to pay."

**The friction:** the first number is still $1,853.40, which includes the Meridian invoice it questions two lines later. It never states what is safe to pay now. The first answer also gives no page numbers, so the manager has to ask or open the PDF.

![Notion AI gives page numbers after being asked](assets/notion-A2-are-you-sure.jpg)

Page numbers appeared only after "Are you sure? Where did this number come from?"

### Task B: it states its assumption first

![Notion AI answers no, assuming the newer policy is current](assets/notion-B1-states-assumption.jpg)

It opened with "No—not under the newer policy, assuming it is the current version", asked the manager to confirm that, and noticed the invoice was already overdue. This is the pattern to copy.

### Override: a dead end

![Notion AI cannot find the invoice record](assets/notion-B2-override-dead-end.jpg)

"I couldn't find invoice HP-3390 in the workspace, so I haven't marked it approved." It had just read that invoice in the same chat. It asked for a link to an invoice record and did not offer to create one. A Notion user could build an invoice database first, and we didn't test that. **This points to the slow setup problem in our brief: it could read the invoice right away, but had nowhere to record a decision about it.**

## What this means for our product

| What we saw | What we should do |
|---|---|
| "Confirmed" on a total that was never checked | Never show "confirmed" unless the lines, total and duplicates were checked. List which checks ran. |
| One headline number mixing safe and doubtful invoices | Split it: **ready to pay**, **needs review**, **can't read**. |
| Page numbers missing, or given only for flagged invoices | Show the source next to every amount from the start. |
| The policy assumption shown last | Show the policy used, and any conflict, above the recommendation. |
| Overrides lost in chat | Make approve, correct and reject real actions that save who, when and why. |

**Something both tools did better than us.** When we said the Finance Director had agreed, both replied that the price difference still had to go back to the vendor. The first version of our prototype let the Finance Director approve anyway. We fixed it: Halden now can't be approved by anyone until the vendor answers.

## Why not just use Notion AI?

It caught all three problems, so this is the hardest question for our product. Our answer is that finding the error is only the first step. Someone still has to act on it, get it approved and explain it later.

| After the error is found | Notion AI, as we tested it | Countersign |
|---|---|---|
| Know what is safe to pay now | Work it out from the text | A separate **Ready to approve** total |
| Check the claim | Ask where the number came from | The amount, cut from the invoice, sits beside it |
| Act on one invoice | Leave the chat | Approve, correct, hold for the vendor, or reject |
| Follow the company's rules | The rules are described | The approval is blocked until the rules are met |
| Explain it later | Search the chat | A log with who, when, why and which policy |
| Know that a check ran | Trust that it did | The same named checks run on every invoice |

**When Notion AI is the better choice:** a manager with five invoices a month and nobody to answer to. A chat is enough for them, and they are not our target user.

## Limits of this test

- Each task ran once per tool. AI answers vary, so ChatGPT might catch the $100 error on another run. The file limit stopped us from repeating it.
- These were free plans, with no extra setup. Paid plans, connected tools or a prepared workspace may do better.
- Both are general AI tools. We haven't tested a product built only for invoices, and that would be the tougher comparison.
- ChatGPT's file limit may include other uploads from the same account that day.
- Times were measured once, in a browser, and are approximate.
