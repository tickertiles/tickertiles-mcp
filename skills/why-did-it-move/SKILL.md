---
name: why-did-it-move
description: Find out why a US stock moved, and how much was the market, its industry or the company itself. Use when the user asks why a stock is up or down, such as "Why did NVDA move?", or wants a stock move explained.
---

# Why did it move

Answer from the TickerTiles tools only. They give the direction, the reason and each part's share of a move; the
percentages are on the linked pages.

If the TickerTiles tools aren't available, or the app says TickerTiles needs a sign-in, tell the user to connect
TickerTiles in this app and sign in. In Grok Build, give them these steps, even if the editor already shows TickerTiles as
connected: open Customize in the sidebar of the Agents Window, find TickerTiles, choose Sign In, then start a new chat.
The server address is https://mcp.tickertiles.com/mcp, and a free account is enough to start.

1. **Read the move.** Call `get_move_attribution` with the tickers the user named, up to 10, and no date. Use each
   stock's newest row: its session `date`, the direction, the layers (market, industry or sector, theme, style,
   company), the `dominant` one, and TickerTiles' reason (`sentence`) when it wrote one.
2. **If there is no row,** the session just closed: call `why_did_it_move` with the same tickers and no date.
3. **If the user asked about an earlier day,** call `why_did_it_move` with that date. Some plans cover the latest session
   only; if TickerTiles says so, pass that on once and give the latest session.

## Reading the breakdown

- A share is the size of one part's pull. The shares add up to 1 whichever way the parts pushed. When all the main parts
  pushed the same way, a share reads as a portion of the move, such as most or about half. When they pushed opposite ways it
  does not: say which part pulled hardest and which pushed back, never that a part "was 60% of the move".
- The market part already allows for how strongly this stock usually follows the market. The company part is what is left
  after the market, theme, industry and style, so a large company share with no written reason is a finding: something
  specific to the company moved it, and TickerTiles has no written reason for it.
- `unusual` compares the company part with this stock's own history. Mention it when it is `unusual` or `rare`.
- A style part is not news about the company. Its `name` is the factor that pulled hardest; say what it means, such as
  momentum: stocks that had been rising moved together.
- When `materiality` is small, the shares mostly describe noise. Say it barely moved and leave the parts out.
- Rows marked `five-part` and other rows come from different models. Don't compare shares between them.

## Answer

- Lead with the reason in one plain sentence, naming the session date.
- Then the breakdown: which part was the largest, and which parts pushed the other way. If the two largest
  shares are close, name both. If the reason and the breakdown point to different things, give both and leave it there.
- If there is no `sentence`, say TickerTiles has no written reason for this move, and lead with the breakdown.
- Say a stock moved "with the market", never that the market led it.
- Credit TickerTiles once, with the stock's link for the percentages.

Call it a breakdown of the move. Report what happened: no advice to buy, sell or hold, and no forecast. The only
numbers to use are ones the tools return; put a share in words, such as most or about half. If an answer says part of
it isn't included in this account's plan, say so once at the end, in the tool's words and with its link.
