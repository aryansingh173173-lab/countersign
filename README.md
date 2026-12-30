# Countersign: an invoice checker that shows its work

AntBox Product Intern take-home: **The Week-3 AI Trust Cliff**
**Persona:** SMB Finance and Ops Managers who review vendor invoices.

## The idea in three lines

- **Problem:** AI invoice tools can sound sure about a wrong total, so people either trust them blindly or recheck everything.
- **Our bet:** people don't need an AI that is always right. They need to see what it checked, so they know where to look.
- **What we built:** a queue that sorts invoices into **Ready to approve**, **Needs you** and **Can't read**, shows the source of every amount, and records each decision.

**The main trade-off:** we accept more false alarms to avoid missing real errors. A person approves everything, so we save checking time but not all of the work.

![Countersign showing that Meridian's lines add up to $955 while its total says $1,055](assets/countersign-invoice-review.png)

## Try the prototype

**Live link:** https://aryansingh173173-lab.github.io/countersign/prototype/

The tour takes about 5 minutes. After step 1, a yellow guide at the top of the app takes you to the key screens:

1. Click **Try 6 sample invoices** to see the sorted queue.
2. Open **Northgate Courier**. Three checks pass, and the fourth says there is no purchase order to compare. Next to each amount is a picture cut from the invoice. Select one to see it on the page.
3. Open **Kestrel**, a scan we can't read. Type the amount, or ask for a clearer copy.
4. Open **Brightline**, where two invoices look like the same order. Keep one, or say they are separate.
5. Open **Halden**, where two policies disagree. The app tells you the choice applies to the whole batch. Under January, the Ops Manager can approve it. Under August, it goes back to the vendor first, and then to the Finance Director. You can play both roles.
6. Open **Meridian**, correct $1,055.00 to $955.00 and approve it. Then open the **Decision log**.
7. Decide the rest to see the batch summary: what you approved, and what you kept out of payment.

To run it again, select **Start over** in the yellow bar.

**Try to break it:** on Meridian, enter $999.00 and keep it. The app lets you, but it never calls that a pass.

The invoices are fictional. The AI reading and the vendor's replies are simulated. The checks, totals and log respond to what you click.

## Files

| | File | What's inside |
|---|---|---|
| A | [01_user_research.md](01_user_research.md) | What people told us, with quotes, and what changed our minds |
| B | [02_competitive_teardown.md](02_competitive_teardown.md) | ChatGPT and Notion AI tested on the same two invoice tasks |
| C | [03_prd_and_strategy.md](03_prd_and_strategy.md) | 3 features, 4 cuts, the failure matrix (with 2 Stretch cases) and trade-offs |
| D | [prototype/](prototype/) | The web app. It needs no install. |
| E | [05_metrics_and_experiment.md](05_metrics_and_experiment.md) | Metrics, the ship-or-kill rule and the full staged rollout (Stretch) |

File 04, the usability test, is a Stretch item and isn't included. Screenshots and test invoices are in [assets/](assets/).

## How AI was used

Claude, an AI assistant, built the prototype, ran the tool tests and drafted these documents. File 01 says how each set of interview answers was collected.
