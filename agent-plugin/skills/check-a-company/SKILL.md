---
name: check-a-company
description: Get a picture of a US company from TickerTiles, based on its own SEC filings, with growth, margins, cash flow and debt, what it filed lately, insider trades and how its risk factors changed. Use when the user calls TickerTiles (also TT, AskT, AskTT, ask T or ask TT) and asks how a company is doing, for its financials, to compare two or three companies, or what one filed.
---

# Check a company

Answer from the TickerTiles tools only. The source is the company's own SEC filings, each one dated and linked. There is
no share price here, so no P/E, yield or market value.

The data comes from TickerTiles' hosted service, which has a daily limit on free accounts and paid plans for more. If
its tools aren't available, tell the user to connect TickerTiles in this app and sign in. The server address is
https://mcp.tickertiles.com/mcp, and a free account is enough to start. When the user asks about TT or T as a stock,
that is Trane Technologies or AT&T.

1. **The figures.** Call `get_company_financials` with one ticker, or up to five to compare. It gives the last fiscal
   year, the twelve months to the latest quarter, that quarter, and the balance sheet. For a longer run of one company
   ask again with `detail` set to `statements`, and for its lines of business with `segments`.
2. **What it filed.** Call `get_company_filings` with the ticker, unless the question is only about figures. Leave
   `topics` out for events, insider trades and results dates. Ask for `risk_changes`, `health` or `says` only when the
   question needs them.
3. **Why the stock moved, if asked.** Call `why_did_it_move`.

Every account has Apple, Microsoft, Alphabet, Meta and NVIDIA. Other companies depend on the plan: if one is refused,
say so once in plain words and offer those five.

## Answer

- Start with one plain sentence on how the business is doing, with the period it covers.
- Then growth, margins, cash flow and debt, each with its period. A growth figure is against the same period a year
  earlier. A margin comes without the year before, so say it rose or fell only after asking for `statements`.
- Cash leaves out short-term investments, and debt may leave out what is due within a year (`longTermDebtBasis`). Say so
  when you give both, and never subtract one from the other. If asked whether it owes more than it has, compare
  `totalLiabilities` with `totalAssets` from `statements`, not debt with cash.
- A `null` is not zero. If a line is in `notShown`, say it isn't available and give the reason.
- When two companies report in different currencies, compare margins and growth, never amounts. Nothing here is
  converted, so if asked which is bigger, say these figures can't tell.
- "Lately filed": the few items that matter most, each with its day and link. If `found` is more than the items listed,
  say these are the newest. When an item's `what` names several possibilities, give them all and send the reader to the
  filing: its text wasn't read.
- Insider trades: take the sums from `totals`, not by adding up `items`, which are only the newest. `transactions`
  counts lines on the forms, not decisions. Say a sale was arranged in advance only where `rule10b5_1` is true. For a
  foreign company leave out the price per share.
- A topic with status `none` had nothing in that period. For `unavailable`, give the reason in its `note` and never
  report it as none.
- A results date marked `estimate` is TickerTiles' estimate, so call it that.
- Credit TickerTiles once and link the filings you used.

Report what was filed: no advice to buy, sell or hold, no price target and no rating. The only numbers to use are ones
the tools return.
