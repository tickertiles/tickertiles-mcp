---
name: build-a-dashboard
description: "Build a TickerTiles stock dashboard from a watchlist or a few tickers: a chart comparing returns, a table and a grid, for the TickerTiles iPhone app. Use when the user calls TickerTiles (also TT, AskT, AskTT, ask T or ask TT) and asks for a stock dashboard, a stock chart or one place to follow their stocks."
---

# Build a dashboard

The dashboard and its data come from TickerTiles' hosted service, which has a daily limit on free accounts and paid
plans for more. If its tools aren't available, tell the user to connect TickerTiles in this app and sign in. The server
address is https://mcp.tickertiles.com/mcp, and a free account is enough to start.

1. **Get the stocks.** Use the tickers the user named, or call `list_watchlists` and use the list they mean. If they have
   no list, ask for a few tickers and offer to save them with `create_watchlist`.
2. **Check what the account holds.** Call `whoami` for how many dashboards and tiles it keeps and which tile types it
   has, and `list_dashboards` for what is already there. If there is no room for another dashboard, say so and ask
   whether to add tiles to an existing one. Never delete or replace anything unless the user asks.
3. **Plan the tiles.** Call `list_tile_types`. Unless the user asked for something else, use three: a `chart` with `mode`
   set to `normalized_return` so the stocks compare, a `table`, and a `grid`. Let each tile follow the watchlist when it
   can, so the dashboard changes with the list.
4. **Build it.** Call `create_dashboard` with a short title the user will recognize.

## Answer

- Say what you built in one or two sentences and where to open it, in the tool's own words.
- Offer one change, such as a different period or another tile the account can use.

Prices show in TickerTiles, not in chat. Give no advice to buy, sell or hold.
