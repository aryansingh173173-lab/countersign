# 05. Metrics and experiment

**What we need to prove:** people keep using the product past Week 3 because they know which invoices to check, and the ones we call safe really are safe.

**About the numbers:** the only baseline we have is from the brief: 68% of beta users stop by Week 3, so 32% stay. Every other baseline has to be measured. The targets are our starting proposals, not results.

## 1. Metrics

| | Metric | How it's counted | Baseline | Target and window |
|---|---|---|---|---|
| **North Star** | **Sound decisions per active company per week** | Real invoices with a final decision (approved or rejected), minus any undone or found wrong within 14 days, divided by companies that decided on at least one that week. Each invoice counts once, however many times it was corrected. | None yet, because there are no active companies. Set from the first 2 weeks of Assisted Review. | 25% above that baseline by week 8 of Assisted Review |
| **Activation** | **First real decision within 24 hours** | New companies that decide on at least one of their own invoices within 24 hours of signing up, divided by all new companies. Sample invoices don't count. | Not known. Measure it for the first 2 weeks. | 60% of companies that sign up in the first 4 weeks |
| **Retention** | **Still active in Week 3** | Companies that decide on at least one real invoice in days 15 to 21, divided by all that signed up | **32%** (from the brief) | **50%** of companies that sign up in the first 4 weeks |
| **Guardrail 1** | **Silent error rate** | "Ready to approve" invoices that have a wrong amount, a missed duplicate or a broken rule, divided by all "Ready to approve" invoices a person checked | Not known. Measure it in Shadow Mode. | Below 1%, measured over 4 weeks |
| **Guardrail 2** | **Override rate** | Flags the manager disagreed with, divided by all flags they decided on. One problem on one invoice is one flag, counted by the final answer. Tracked for each check. | Not known. Set from the first 2 weeks of Assisted Review. | Below 20% each week. If a check stays above 30% for 2 weeks, we fix it before adding anything new. |

### Three supporting numbers

| | How it's counted | Baseline | Target and window |
|---|---|---|---|
| **Review time per invoice** | Median active minutes from opening an invoice to its final decision. Idle time and time waiting for a vendor don't count. | Each company's own time, measured during Shadow Mode | **30% lower** within 4 weeks of Assisted Review |
| **Time to first result** | Median time from sign-up to the first sorted queue | Not known. Measure it for the first 2 weeks. | Under 2 minutes, in the first session |
| **Ready coverage** | "Ready to approve" invoices divided by all invoices | Measured in Shadow Mode | At least 50% within 4 weeks, without breaking Guardrail 1 |

**Review time tests our main bet.** We say people check less when they can see what was checked. If retention rises but review time doesn't fall, people stayed for some other reason.

### How we measure review time

The baseline and the test have to measure the same work in the same way. So in **both** stages, managers open their invoices in Countersign. During Shadow Mode they see only the document and the decision buttons, without our checks.

| Case | What we count |
|---|---|
| Tab left open | The clock stops after 60 seconds without a click, scroll or key press |
| Waiting for a vendor or the Finance Director | Not counted |
| Switching between invoices | Time goes to the invoice on screen |
| Coming back later | The visits are added together |
| Checking on paper or in another app | We can't see it. Once a week we time 5 invoices per company by asking the manager to talk us through them, and compare. |

This means Shadow Mode asks a little of managers: they record decisions in a new place. If that is too much for a company, we use timed sessions only and don't mix its numbers with the others.

### Why these

- **North Star:** it only goes up if people use the product *and* their decisions hold up. Counting uploads would reward activity. Counting approvals would reward rubber-stamping. We divide by active companies so that signing up more of them can't hide weak use. We report the total beside it, because the average could rise just by losing small customers. The cost is that each week's number is final only 14 days later.
- **Activation:** the brief says value comes too slowly. Trying our samples shows interest, but deciding on a real invoice shows value.
- **Retention:** it uses all sign-ups, not only active ones, so we can compare it with the 68%. **The 32% is provisional.** The brief doesn't say whether it counted people or companies, or what "stopped using" meant, so we'd confirm both before comparing.
- **Silent error rate:** this is the mistake that ends trust. In [our test](02_competitive_teardown.md), ChatGPT called a total "Confirmed" when it included an invoice that was $100 out.
- **Override rate:** too many false alarms and people go back to checking everything. P2 told us a tool's usefulness becomes questionable when checking it takes almost as much work as doing the task.

**The two guardrails pull against each other.** We could reach zero silent errors by flagging everything, but the override rate would climb. We could make overrides disappear by flagging nothing, but silent errors would climb. We always read them together.

**A very low override rate isn't automatically good.** If managers agree with every flag within a few seconds, they may have stopped reading. We'd look at decision time before celebrating.

## 2. Ship-or-kill rule: Shadow Mode to Assisted Review

**Shadow Mode:** the product checks real invoices in the background. The manager decides as usual and doesn't see its results.
**Assisted Review:** the manager sees the sorted queue. A person still approves every invoice.

> **Ship only if there is at most 1 silent error in the first 500 "Ready to approve" invoices, within 4 weeks of Shadow Mode starting.**

| Result | What we do |
|---|---|
| 0 or 1 silent errors in 500 | **Ship** Assisted Review |
| 2 or more, or fewer than 500 invoices after 4 weeks | **Don't ship.** Stay in Shadow Mode, fix the cause, and run one more test: at most 1 silent error in 700 new invoices, within 6 weeks |
| The second test fails too | **Kill** this version. The "Ready to approve" group is our core promise, so without it there is no product to launch. |

### Why 1 in 500

- With 1 error in 500, we can be about 95% confident that the true rate is below 1%.
- A product that is really wrong 1% of the time would pass by luck only about 4% of the time. One that is wrong 0.2% of the time would pass about 74% of the time.
- **What it costs us:** a good product could fail its first test. We accept that because the brief says one confident mistake can make a team give up. That's also why we allow a second test.
- **Why the second test is harder:** a second try is a second chance to pass by luck. Repeating the same test would raise the chance of a 1%-wrong product getting through from 4% to about 8%. With 700 invoices it stays below 5%. They must be new invoices, because we'd have fixed the product using the first 500.
- These figures treat each invoice as independent. Invoices from one company resemble each other, so the real certainty is a little lower. The limit per company below reduces that.

### Can we get 500 in 4 weeks?

These are planning guesses. The first week of Shadow Mode will show if they hold.

| | Guess | What it means |
|---|---|---|
| Invoices per company | 80 a month | |
| Share marked "Ready" | 50% | 500 Ready invoices need about 1,000 in total |
| Companies needed | 13 | We'd recruit **15**, to allow for dropouts |
| Checking time | 4 minutes per invoice | About 33 hours, or 8 hours a week for one reviewer |

If fewer than 125 Ready invoices arrive in week 1, we add companies straight away. We don't lower the number.

### How we find errors the product missed

1. A reviewer checks all 500 "Ready" invoices against the original documents, without seeing the product's results.
2. We compare the reviewer's answer, the manager's real decision and the product's result.
3. If any two disagree, a second person decides.

This is slow, manual work, and it's the main cost of the test. We don't use the manager's decision alone, because managers miss things too. P1 told us they don't check every entry when in a hurry.

The 500 must come from at least 10 companies, with no company supplying more than 100. Otherwise one tidy vendor list could make us look better than we are.

## 3. Full staged rollout

*Stretch item. Each stage has to earn the next one.*

| | 1. Shadow Mode | 2. Assisted Review | 3. Selective Auto-Approve |
|---|---|---|---|
| **What happens** | The product checks in the background and the manager doesn't see it | The manager sees the queue and decides on every invoice | After a pilot, a narrow group of invoices is approved without a click. Everything else stays in stage 2. |
| **Hypothesis** | The invoices we call "Ready" really are safe | Seeing the evidence cuts review time by 30% and keeps people past Week 3 | For small, routine invoices, removing the click saves time without letting errors through |
| **Sample** | 500 Ready invoices from at least 10 companies | 50 companies | 4,750 eligible invoices in a qualification pilot, every one checked by a person |
| **Window** | 4 weeks | 8 weeks | About 4 months at 50 companies |
| **Move on if** | At most 1 silent error | Review time is down 30%, at least 21 of the first 47 companies are active in Week 3, and silent errors stay below 1% | At most 1 silent error |
| **Go back if** | Not applicable | 2 silent errors among any 500 audited Ready invoices, or overrides above 30% for 2 weeks | One serious error, meaning a wrong amount, a duplicate or a broken rule, pauses it at once |
| **Never included** | Real decisions | Approvals without a person | See the list below |

### Where the sample sizes come from

- **500 invoices:** with 1 error, we can be about 95% confident that the true rate is below 1%.
- **47 companies:** if retention is still 32%, 21 or more of 47 would stay by luck less than 5% of the time. If it has really reached 50%, we'd see 21 or more about 81% of the time. We recruit 50 to allow for dropouts.
- **Why 21 of 47, when the target is 50%?** The three numbers do different jobs:

| Number | Job |
|---|---|
| 32% | The provisional baseline from the brief |
| 21 of 47, or 44.7% | The lowest result that is unlikely to be luck if retention is still 32%. It lets us move on. |
| 50% | The result we want |

  If we land between 44.7% and 50%, we move on but haven't reached the goal, so retention stays the main thing to fix.
- **Review time:** about 24 companies, as a **provisional estimate**. We compare each company with itself, before and after, looking for a 30% drop, with a 5% chance of a false alarm (one-sided) and an 80% chance of spotting a real drop. The weak point is how much companies vary. We assume a standard deviation of 0.7 on a log scale, which means most companies' change falls between half and double the typical one. If it is 0.9, we'd need about 40. We'd replace the guess with real data from Shadow Mode, and 50 companies covers both cases.
- **4,750 invoices:** when no person looks, 1% is too many errors. With 1 error in 4,750, we can be about 95% confident that the true rate is below 0.1%, ten times stricter. A product that is really wrong 0.02% of the time would pass about 75% of the time.

### Stage 3 has two phases

| Phase | Who approves | How much a person checks |
|---|---|---|
| **Qualification pilot** | The manager still approves. The product only marks what it *would* have approved. | All 4,750 eligible invoices, without seeing the product's answer |
| **Live auto-approval** | The product, for eligible invoices only | 5% picked at random each week |
| **After a serious error** | The manager again | Everything of that type, until the cause is fixed and the pilot is passed again |

The pilot has to check everything. Over 4 months, 5% of about 4,800 eligible invoices is only 240, far too few to show an error rate below 0.1%. The 5% check afterwards is there to notice if quality slips. It isn't proof.

The cost is high: at 4 minutes each, 4,750 checks take about 317 hours, or roughly half of one person's time for 4 months.

### What could be auto-approved

All of these must be true:

1. The total is $250 or less.
2. The company has approved at least 5 earlier invoices from this vendor, with none found wrong.
3. Every check that applies has passed. Nothing is overridden or unreadable, and the policies agree.
4. The company has turned it on. It is off by default.

These approvals appear in the log as automatic and can be undone. The product still can't pay anyone.

**Stage 3 is far away, and that supports cutting it.** If 30% of invoices are eligible, 4,750 of them means about 16,000 invoices, or 50 companies for 4 months. It also goes against what P1 and P2 told us: both want a person to approve money. We'd interview companies again before starting it.

### If something goes wrong

If a silent error leads to a wrong payment, we turn off "Ready to approve" for that type of invoice the same day and send those invoices to "Needs you". We tell the affected company what happened. The rollout goes back one stage and has to pass its test again on new invoices.

## 4. What these numbers can't tell us

- **Small groups move a lot.** With 20 companies, a 50% retention result could mean anything from about 30% to 70%. At that size it's a direction, not proof that we beat 32%.
- **Retention alone doesn't prove why people stayed.** We'd call the companies that left, as well as those that stayed.
- **The prototype can't measure this yet.** It records decisions, overrides and undos on 6 sample invoices, but it doesn't read real files, track sign-ups or measure active review time.
