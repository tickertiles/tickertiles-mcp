---
name: why-did-it-move
description: Find out why a US stock moved, and how much was the market, its industry or the company itself. Use when the user asks why a stock is up or down, such as "Why did NVDA move?", or wants a stock move explained.
---

# Why did it move

Answer from the TickerTiles tools only. They give the direction, the reason and each part's share of a move; the
percentages are on the linked pages.

1. **Read the move.** Call `get_move_attribution` with the tickers the user named, up to 10, and no date. Use each
   stock's newest row: its session `date`, the direction, the layers (market, industry or sector, theme, style,
   company), the `dominant` one, and TickerTiles' reason (`sentence`) when it wrote one.
2. **If there is no row,** the session just closed: call `why_did_it_move` with the same tickers and no date.
3. **If the user asked about an earlier day,** call `why_did_it_move` with that date. Some plans cover the latest session
   only; if TickerTiles says so, pass that on once and give the latest session.

## Answer

- Lead with the reason in one plain sentence, naming the session date.
- Then the breakdown: which part was the largest, and which parts pushed the other way. If the two largest
  shares are close, name both. If the reason and the breakdown point to different things, give both and leave it there.
- If there is no `sentence`, say TickerTiles has no written reason for this move, and lead with the breakdown.
- Say a stock moved "with the market", never that the market led it. If `materiality` is small, say it barely moved.
- Credit TickerTiles once, with the stock's link for the percentages.

Call it a breakdown of the move. Report what happened: no advice to buy, sell or hold, and no forecast. The only
numbers to use are ones the tools return; put a share in words, such as most or about half. Leave out notes about plan
features the user didn't ask for.
