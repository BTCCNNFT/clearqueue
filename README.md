# ClearQueue — AI deadline triage that explains itself

Paste the chaotic pile — assignments, bills, messages, deadlines. ClearQueue ranks
what to do first and shows its work: every rank comes with the exact signals
behind it, grouped into **Do now / Today / Schedule / Later**, with a concrete
first step for the top task.

**100% on-device.** No account, no API key, no network calls. Nothing you type
leaves the page — which matters, because the pile people paste into a triage
tool is exactly the private stuff (rent, loans, medical appointments) they
should not have to hand to a server.

## Try it

Open `index.html` in any browser, click **Load sample**, then **Build my queue**.
Or use the live demo linked from the Devpost submission.

## What it understands

- Relative dates: today / tonight / tomorrow / yesterday / overdue, weekday
  names, "in 3 days", "this week", "next week", "sometime"
- Absolute dates: `Dec 18`, `18 Dec`, `2026-12-18` (a date far in the past is
  read as next year)
- Urgency signals: urgent, asap, final notice, late fee, expires, deadline…
- Importance signals: exam, rent, bill, interview, visa, loan, submission…
  (capped, so keyword-stuffing one task cannot game the ranking)
- Effort: explicit durations ("2 hours", "15 min") or inferred — quick wins
  surface, deep work is labelled as such

## How it works

On-device heuristic NLP in a single dependency-free HTML file:

1. **Date & entity extraction** — regex/lexicon parser for the forms above.
2. **Transparent scoring** — date proximity dominates; urgency and importance
   lexicons add capped points; every point is recorded as a human-readable
   reason chip (`due tomorrow +48`, `“urgent” signal +30`, `quick win +5`).
3. **Explanation generation** — reasons, tier, effort estimate, and a
   category-specific first step ("Open the payment page and check the exact
   amount due…") for the #1 task.
4. **Export** — copy or download the ranked plan as Markdown; mark tasks done.

The scoring layer is one pure function (`buildQueue(input, now)`), isolated
from the DOM and unit-testable in Node, so a hosted LLM can later replace the
scoring layer without changing the UI. That is a deliberate design choice:
the interface contract is *ranked tasks + reasons*, whoever produces them.

## Why not just call an LLM API?

Because the users who most need triage — overloaded students — are the least
able to pay for API keys, and the data is sensitive. A transparent on-device
model that explains itself beats a black box that needs your rent details
uploaded. Responsible AI here means: private by construction, auditable by
design, free to run.

## Roadmap

- Optional hosted-LLM re-ranking behind the same interface
- Calendar import (.ics) and recurring-task detection
- Multilingual lexicons (Chinese first)
- PWA install + offline reminders

Built for **SLAY HACKS 2026**.
