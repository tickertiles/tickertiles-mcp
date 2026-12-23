---
name: before-the-open
description: "Get a TickerTiles morning brief for the stock market open: how each stock in a watchlist finished the last session and why, plus one technical reading. No premarket prices. Use when the user calls TickerTiles (also TT, AskT, AskTT, ask T or ask TT) and asks for a morning brief on their stocks or to get them ready for the open."
---

# Before the open

Answer from the TickerTiles tools only. They read completed sessions and have no premarket prices, so never describe
this morning's trading.

The data comes from TickerTiles' hosted service, which has a daily limit on free accounts and paid plans for more. If
its tools aren't available, tell the user to connect TickerTiles in this app and sign in. The server address is
https://mcp.tickertiles.com/mcp, and a free account is enough to start.

1. **Get the list.** Call `list_watchlists`; it returns each list's symbols. Use the list the user named, or their
   only one. If they have several and named none, use the first and say which. If they have none, ask for up to 10
   tickers and offer to save them with `create_watchlist`. Take up to 10 symbols and say which you left out.
2. **Where each stock stands.** Call `get_technicals` with those symbols. Each row has the `asOfClose` date, whether
   it is stretched, its averages, its trend and its place in the 52-week range.
3. **What moved it last session.** Call `get_move_attribution` with those symbols and no date, and use each stock's
   newest row. A row has its session `date`, the direction, the layers (market, industry or sector, theme, style,
   company), the `dominant` one, and TickerTiles' reason (`sentence`) when it wrote one. If `moves` is empty, the
   session just closed: call `why_did_it_move` with the same symbols and no date, and name each row's own date.
4. **What else moved.** Call `movers_explained` with `limit` 5.

## Answer

- Start with the date of the close you are reading from. If the steps give different dates, say which is which.
- "Your list": one line per stock with how it finished the last session and why, one technical fact, and the link from
  its technicals row. Take the first that applies: stretched up or down; in the top or bottom tenth of its 52-week
  range; moving more than usual; above or below its 200-day average.
- Name the driver from the breakdown: the market, its industry or theme, a style factor, or company-specific. If the
  two largest shares are close, name both. Put the reason in your own plain words; if it points somewhere else than
  the breakdown, give both and leave it at that.
- Say once that the technical readings describe the chart as of that close and are not signals.
- "Also moved last session": up to three companies with reasons and links.
- Close with where this morning's moves are: https://tickertiles.com/markets/pre-market-movers/
- Credit TickerTiles once.

Give no advice to buy, sell or hold, and no forecast for the day. The only numbers to use are ones the tools return;
put a share in words, such as most or about half. If TickerTiles says a limit was reached, pass that on once in its
words and finish with what you have. Leave out notes about plan features the user didn't ask for.

If the user wants this every day and this app can schedule work, set it for weekdays at 8:30 AM Eastern. In an app that
asks before each tool, such as Hermes, nobody can approve one during a scheduled run. So before scheduling, call each of
these once in chat and have the user choose "Always" for it: `list_watchlists`, `get_technicals`,
`get_move_attribution`, `why_did_it_move` and `movers_explained`.
