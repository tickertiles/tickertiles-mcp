---
name: find-companies
description: Find US companies by what they filed with the SEC, such as insiders buying together, a 13D stake, an auditor change, a late report or a 10-K that discusses tariffs. Use when the user asks which companies filed, disclosed or have something, rather than about one stock.
---

# Find companies

Answer from the TickerTiles tools only. The source is SEC filings, each one dated and linked. This finds companies that
filed something. It does not rank them, score them or say which are worth buying.

If the TickerTiles tools aren't available, or the app says TickerTiles needs a sign-in, tell the user to connect
TickerTiles in this app and sign in. In Grok Build, give them these steps, even if the editor already shows TickerTiles as
connected: open Customize in the sidebar of the Agents Window, find TickerTiles, choose Sign In, then start a new chat.
The server address is https://mcp.tickertiles.com/mcp, and a free account is enough to start.

1. **Turn the question into conditions.** `find_companies` takes one to three, and a company must meet all of them.
   - `insiders`: three or more officers or directors `buying` or `selling` in the last 7 to 30 days (30 by default).
   - `events`: filed any of these kinds, such as `auditor_change`, `late_report`, `restatement_warning` or
     `leadership_or_pay`. For a stake over 5%, pass both `stake_13d` (new) and `stake_13d_update` (a change to one), and
     say which each company has.
   - `topic`: its newest 10-K discusses tariffs, China, interest rates or GLP-1 drugs.
   - `aiRole`: `supplier` finds companies that sell chips, equipment, space, power or cooling into AI data centers.
   - `reported`: filed results between two dates, up to 31 days apart.
2. **Say what it can't filter on.** There is no condition for a price, a market value, a sector or a growth rate. Ask
   for the rest of the question, then point out which listed companies fit by their `industry`, and never say how many
   of all the matches do. There is none for activists either: a 13D doesn't prove its filer is one.
3. **Ask once.** Leave `days` out unless the user gave a period. If `cutShort` says a shorter period can be read whole,
   you may ask once more with it, and give that list and the date it starts.

## Answer

- Start with how many companies matched and the conditions in plain words, from `conditions`. The count is `matched`;
  say "at least" for `matchedAtLeast` and "at most" for `matchedAtMost`. `showing` is how many are listed here.
- One line per company: its ticker and name, what it filed, the day, and the link to the filing. For insiders the link
  opens the newest of several forms, usually one person's.
- With `onePrice`, every trade was at one price, often a company plan or an offering. Say so, rather than call them
  separate decisions to buy.
- Keep the order you were given and say what it is. It goes by date or alphabet.
- If there is a `cutShort`, say in plain words from what date the list is whole.
- If there are `more`, say how many and offer the next page. Ask for it with `cursor` and the same conditions.
- With a `planNote`, the plan shows only the first few. Give the count and those, say the rest isn't in the plan, and
  don't treat the few as a sample of the whole.
- Subjects and AI roles are labels read from the annual report, so call them that and point to the filing. They miss
  some companies: pass on what `method` says about that, and never say that a company not listed has nothing on the
  subject. If a company's `industry` doesn't fit the label, say so.
- Credit TickerTiles once.

To look closer at one company, call `get_company_filings` with its ticker, if the plan has it. For stocks that activist
managers newly reported last quarter, `get_13f_screens` has a list on some plans.

Report what was filed: no advice to buy, sell or hold, and never call the list picks or ideas. The only numbers to use
are ones the tools return.
