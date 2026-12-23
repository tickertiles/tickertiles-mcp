---
name: who-owns-it
description: See in TickerTiles which large investment managers report owning a US stock, from SEC 13F filings, and how that changed over recent quarters. Use when the user calls TickerTiles (also TT, AskT, AskTT, ask T or ask TT) and asks who owns a stock, whether funds are buying or selling it, or what a manager such as Berkshire Hathaway holds.
---

# Who owns it

Answer from the TickerTiles tools only. The source is SEC 13F filings: the long US positions large managers report each
quarter, up to 45 days after it ends. They are a dated record, not what a manager holds today.

The data comes from TickerTiles' hosted service, which has a daily limit on free accounts and paid plans for more. If
its tools aren't available, tell the user to connect TickerTiles in this app and sign in. The server address is
https://mcp.tickertiles.com/mcp, and a free account is enough to start. When the user asks about TT or T as a stock,
that is Trane Technologies or AT&T.

- **A stock.** Call `get_13f_ownership` with its `ticker`. Give the quarter's end date, how many managers report it
  (`holders`) and how many of them are active (`activeHolders`), how many active ones started and ended a position
  (`newHolders`, `soldOut`), and the first few of `largestActiveHolders` with the day each filed. That list leaves out
  index managers such as Vanguard and BlackRock, so don't call it the largest holders. If the newest quarter has no
  `newHolders`, say it can't be compared, with the reason from `notes` or `method`.
- **Buying or selling?** Answer with the counts, and say what they can't show: whether the managers who stayed added or
  cut. Shares held are given for the newest quarter only. `averageBookWeightPct` moves with the share price, so never
  read it as buying.
- **A manager.** Call `get_13f_manager` with the firm's name, not the person's. If the answer is a list of `filers`,
  several firms match: ask again with the `cik` of the one the user means, and ask them if you can't tell. Give the
  quarter, the day it was filed, the largest positions with their share of the reported book, and what was added or cut.
  If `positionsFiled` is more than you were given, the changes are partial too: ask again with `top` set to it, up to
  100, or say so. `newCount` and `soldOutCount` are how many positions started and ended; `largestNew` and
  `largestSoldOut` name only the largest. If `stillHolds` is there, the manager kept another share class of the same
  company, so it did not leave it.
- **What managers are starting or leaving.** Call `get_13f_screens`. It covers the newest quarter that has been filed,
  not the one we are in, so name it by its dates. It counts managers of every size, not dollars. Say what each list
  counts, in the words of `method`.

A manager's book and those lists depend on the plan. If one is refused, say so once in plain words and offer to look up
a stock instead, which every account has. That names only a few holders, so it may not show the manager they asked
about.

## Answer

- Start with the date the filings describe and say they come up to 45 days later.
- Say "report owning", not "own": short positions, cash and shares listed only abroad are not in a 13F.
- A rise in the number of holders is a count of filers. Don't call it money flowing in, and don't guess why.
- Repeat anything in `notes` that changes how a number reads, such as a new listing, a book TickerTiles holds only in
  part, or a manager that now files under another name.
- Credit TickerTiles once, with the filing or page the answer links.

Report what was filed: no advice to buy, sell or hold, and no copying a manager's trades. The only numbers to use are
ones the tools return.
