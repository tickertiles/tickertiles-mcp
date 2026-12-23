# TickerTiles

TickerTiles explains why US stocks moved. Ask about one stock, your whole list or the day, and get the reason in plain
words, how much of the move was the market, its theme, its industry, style factors or the company itself, and a dated
link to the numbers. Ask what a company filed with the SEC, how fast it grows or who reports owning it, and get dated,
linked answers from the filings.

## Routines

| Routine | Ask | What you get |
|---|---|---|
| `why-did-it-move` | "TT why did NVDA move?" | The reason, and which part of the move was largest |
| `why-my-list-moved` | "TT why did my watchlist move?" | Each stock grouped by what drove it, and what they shared |
| `what-changed` | "TT what did I miss on my stocks?" | Which names had a notable move, why, and which stayed quiet |
| `check-a-company` | "TT how is Microsoft doing?" | Growth, margins, cash flow and debt as filed, and what it filed lately |
| `who-owns-it` | "TT which institutions report owning Microsoft?" | Who reports owning it, and how many started or ended a position |
| `find-companies` | "TT which companies have several insiders buying?" | The companies that filed it, dated and linked |
| `before-the-open` | "TT get me ready for the open." | How each stock finished the last session, why, and one technical reading |
| `after-the-close` | "TT what moved in the stock market today, and why?" | The session's notable moves, then how your list did |
| `build-a-dashboard` | "TT build a dashboard from my watchlist." | A chart, a table and a grid in the TickerTiles iPhone app |

Start with a name for TickerTiles so your app picks the right routine: TickerTiles, TT, AskT, AskTT, ask T or ask TT.
Capitals don't matter. For example, "tt why did nvda move".

In an app that can schedule work, ask for `before-the-open` on weekdays at 8:30 AM Eastern or `after-the-close` at 7:30
PM Eastern. In Hermes, nobody can approve a tool during a scheduled run. Before you schedule one, ask Hermes in chat to
call each of its tools once, and choose "Always" each time:

- `before-the-open`: `list_watchlists`, `get_technicals`, `get_move_attribution`, `why_did_it_move` and
  `movers_explained`
- `after-the-close`: `movers_explained`, `list_watchlists`, `get_move_attribution` and `why_did_it_move`

The routines use TickerTiles' own tools, so you can also ask in your own words: where a stock or fund stands technically
as of the last close, what a fund holds, or to make a watchlist and change it.

## Your TickerTiles account

The plugin works with your TickerTiles account, whether you made it in the app or with Apple or Google. A free account
is enough to start: it covers the latest session with a daily allowance of data answers (watchlist and dashboard
requests don't count), who reports owning a stock, what a fund holds, SEC filings and financials for Apple, Microsoft,
Alphabet, Meta and NVIDIA, one dashboard of three tiles and unlimited watchlists. Earlier sessions, the past week, month
and quarter, other companies' filings and financials, the full list from a company search, a manager's 13F book and a
larger allowance depend on your TickerTiles plan. The first time your app connects, it opens
TickerTiles' sign-in page in your browser.

## What to know before you install

- This package is configuration and written instructions. It holds no code, runs no commands and reads no files.
- Every tool call goes to one place: `https://mcp.tickertiles.com/mcp`, the hosted service run by TickerTiles, signed in as
  you. The service supplies the list of tools when your app connects, so a pinned copy of this package doesn't fix it.
- Answers enter your chat, so they reach the AI model your app uses.
- Sign-in is OAuth 2.1 with PKCE. Your app keeps the sign-in; there is no API key to paste.
- Reading tools are marked read-only. Tools that create or change your TickerTiles watchlists and dashboards are not,
  and tools that delete are marked as destructive. The package marks the server untrusted, so Hermes asks for your
  approval before every tool, reading tools included, until you choose "Session" or "Always" for that tool.
- It doesn't trade, hold money, see brokerage accounts or give investment advice. Answers about moves are words with links,
  the figures in answers about filings come from SEC filings, and live prices stay in the TickerTiles app and on
  tickertiles.com.

## Privacy, terms and support

- Privacy: [tickertiles.com/privacy](https://tickertiles.com/privacy/). TickerTiles never keeps your conversation; for each
  request it keeps a record of which AI app called which tool and how it ended, for 180 days.
- Terms: [tickertiles.com/terms](https://tickertiles.com/terms/).
- Help: [mcp.tickertiles.com/help](https://mcp.tickertiles.com/help). Support:
  [tickertiles.com/contact](https://tickertiles.com/contact/).

## License

The plugin's own text is MIT licensed. The TickerTiles service and its source code are TickerTiles' own and are not
covered by that license; use of the service is subject to the [TickerTiles terms](https://tickertiles.com/terms/).
