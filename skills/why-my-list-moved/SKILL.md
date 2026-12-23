---
name: why-my-list-moved
description: See why each stock in a watchlist moved in the latest session, and what they shared, if anything. Use when the user asks why their list, watchlist, stocks or holdings moved.
---

# Why my list moved

Answer from the TickerTiles tools only. They give the direction, the reason and each part's share of a move; the
percentages are on the linked pages.

If the TickerTiles tools aren't available, or the app says TickerTiles needs a sign-in, tell the user to connect
TickerTiles in this app and sign in. In Grok Build, give them these steps, even if the editor already shows TickerTiles as
connected: open Customize in the sidebar of the Agents Window, find TickerTiles, choose Sign In, then start a new chat.
The server address is https://mcp.tickertiles.com/mcp, and a free account is enough to start.

1. **Get the list.** Call `list_watchlists`; it returns each list's symbols. Use the list the user named, or their
   only one. If they have several and named none, ask which. If they have none, ask for up to 10 tickers and offer to
   save them with `create_watchlist`, so next time takes one question.
2. **Take up to 10 symbols.** One data answer covers 10. For a longer list, take the 10 the user cares about most, or
   the first 10, and say which ones you left out.
3. **Read what drove each stock.** Call `get_move_attribution` with those symbols and no date, and use each stock's
   newest row. A row has its session `date`, the direction, the layers (market, industry or sector, theme, style,
   company), the `dominant` one, and TickerTiles' reason (`sentence`) when it wrote one. If `moves` is empty, the
   session just closed: call `why_did_it_move` with the same symbols and no date, and name each row's own date.

## Reading the breakdowns together

- A share is the size of one part's pull in that stock alone, and the shares add up to 1 whichever way the parts pushed. Don't
  add or average shares across stocks. When a stock's parts pushed opposite ways, say which pulled hardest and which pushed
  back, never that a part "was 60% of the move".
- Stocks whose `dominant` part is the same industry or theme `name` are one story. Tell it once, list the stocks, then
  name the ones that went the other way.
- Stocks where the market was dominant moved with everything else. Put them together and don't look for a reason in each.
- Stocks where the company part was dominant are the separate stories. Give each its own line, with its reason first, and
  say so when `unusual` is `unusual` or `rare` for that stock.
- When `materiality` is small, the shares mostly describe noise. Gather those stocks in one line that says they barely moved.
- Rows marked `five-part` and other rows come from different models. Don't compare shares between them.

## Answer

- Start with one sentence: how the list moved and the main thing its stocks shared, if anything, naming the session
  date.
- Group the stocks by what drove them, largest moves first.
- Name the driver from the breakdown: the market, its industry or theme, a style factor, or company-specific. If the
  two largest shares are close, name both. Put the reason in your own plain words; if it points somewhere else than
  the breakdown, give both and leave it at that.
- One line per stock: direction, driver, the reason if there is one, and its link. With no `sentence`, say
  TickerTiles has no written reason for it and give the breakdown.
- Say a stock moved "with the market", never that the market led it.
- Credit TickerTiles once, and point to the links for the percentages.

Call it a breakdown of the move. Report what happened: no advice to buy, sell or hold, and no forecast. The only
numbers to use are ones the tools return; put a share in words, such as most or about half. If TickerTiles says a
limit was reached, pass that on once in its words and finish with what you have. If an answer says part of it isn't
included in this account's plan, say so once at the end, in the tool's words and with its link.
