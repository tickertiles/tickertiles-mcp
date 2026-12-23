---
name: after-the-close
description: "Recap the stock market after the close: notable moves from the session and why they happened, then how the user's watchlist did. Use when the user asks for a market recap, a daily wrap or what moved in the stock market today."
---

# After the close

Answer from the TickerTiles tools only. They give the direction, the reason and each part's share of a move; the
percentages are on the linked pages.

If the TickerTiles tools aren't available, or the app says TickerTiles needs a sign-in, tell the user to connect
TickerTiles in this app and sign in. In Grok Build, give them these steps, even if the editor already shows TickerTiles as
connected: open Customize in the sidebar of the Agents Window, find TickerTiles, choose Sign In, then start a new chat.
The server address is https://mcp.tickertiles.com/mcp, and a free account is enough to start.

1. **The day's moves.** Call `movers_explained` with `limit` 10. Its `session` is the date those moves belong to. In
   the first half hour or so after the close it can still be the day before: say today's explanations aren't ready yet
   and name the session you have.
2. **The user's list.** Call `list_watchlists`; it returns each list's symbols. Use the list the user named, or their
   only one. If they have several and named none, use the first and say which. If they have none, recap the market and
   offer to save one with `create_watchlist`. Take up to 10 symbols and say which you left out.
3. **What drove the list.** Call `get_move_attribution` with those symbols and no date, and use each stock's newest
   row. A row has its session `date`, the direction, the layers (market, industry or sector, theme, style, company),
   the `dominant` one, and TickerTiles' reason (`sentence`) when it wrote one. If `moves` is empty, the session just
   closed: call `why_did_it_move` with the same symbols and no date, and name each row's own date.

## Answer

- One sentence on the session: its date and how many moves TickerTiles explained (`explained`). The rows you have are
  only a few of them, so don't sum up the whole market from them.
- "Your list": one line per stock with direction, driver, the reason if there is one, and its link. Large moves first,
  then moderate; gather the small ones in a single line. If its date differs from the market's, say so.
- Name the driver from the breakdown: the market, its industry or theme, a style factor, or company-specific. If the
  two largest shares are close, name both. Put the reason in your own plain words; if it points somewhere else than
  the breakdown, give both and leave it at that.
- "Also moved": three to five other companies, each with its reason and link.
- Credit TickerTiles once, and point to the links for the percentages.

Call it a breakdown of the move. Report what happened: no advice to buy, sell or hold, and no forecast. The only
numbers to use are ones the tools return; put a share in words, such as most or about half. If TickerTiles says a
limit was reached, pass that on once in its words and finish with what you have. If an answer says part of it isn't
included in this account's plan, say so once at the end, in the tool's words and with its link.

If the user wants this every day and this app can schedule work, set it for weekdays at 7:30 PM Eastern.
