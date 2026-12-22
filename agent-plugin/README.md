# TickerTiles

TickerTiles explains why US stocks moved. Ask about one stock, your whole list or the day, and get the reason in plain
words, how much of the move was the market, its theme, its industry, style factors or the company itself, and a dated
link to the numbers.

## Routines

| Routine | Ask | What you get |
|---|---|---|
| `why-did-it-move` | "Why did NVDA move?" | The reason, and which part of the move was largest |
| `why-my-list-moved` | "Why did my watchlist move?" | Each stock grouped by what drove it, and what they shared |
| `before-the-open` | "Get me ready for the open." | How each stock finished the last session, why, and one technical reading |
| `after-the-close` | "What moved in the stock market today, and why?" | The session's notable moves, then how your list did |
| `build-a-dashboard` | "Build a dashboard from my watchlist." | A chart, a table and a grid in the TickerTiles iPhone app |

In an app that can schedule work, ask for `before-the-open` on weekdays at 8:30 AM Eastern or `after-the-close` at
7:30 PM Eastern.

The routines use TickerTiles' own tools, so you can also ask in your own words: where a stock or fund stands technically
as of the last close, or to make a watchlist and change it.

## Your TickerTiles account

The plugin works with your TickerTiles account, whether you made it in the app or with Apple or Google. A free account
is enough to start: it covers the latest session with a daily allowance of data answers (watchlist and dashboard
requests don't count), one dashboard of three tiles and unlimited watchlists. Earlier sessions, the past week, month
and quarter, and a larger allowance depend on your TickerTiles plan. The first time your app connects, it opens
TickerTiles' sign-in page in your browser.

## What to know before you install

- This package is configuration and written instructions. It holds no code, runs no commands and reads no files.
- Every tool call goes to one place: `https://mcp.tickertiles.com/mcp`, the hosted service run by TickerTiles, signed in as
  you. The service supplies the list of tools when your app connects, so a pinned copy of this package doesn't fix it.
- Answers enter your chat, so they reach the AI model your app uses.
- Sign-in is OAuth 2.1 with PKCE. Your app keeps the sign-in; there is no API key to paste.
- Reading tools are marked read-only. Tools that create or change your TickerTiles watchlists and dashboards are not, and
  tools that delete are marked as destructive. In Hermes, the package asks for your approval before any tool that isn't
  read-only runs.
- It doesn't trade, hold money, see brokerage accounts or give investment advice. Answers in chat are words with links;
  prices stay in the TickerTiles app and on tickertiles.com.

## Privacy, terms and support

- Privacy: [tickertiles.com/privacy](https://tickertiles.com/privacy/). TickerTiles never keeps your conversation; for each
  request it keeps a record of which AI app called which tool and how it ended, for 180 days.
- Terms: [tickertiles.com/terms](https://tickertiles.com/terms/).
- Help: [mcp.tickertiles.com/help](https://mcp.tickertiles.com/help). Support:
  [tickertiles.com/contact](https://tickertiles.com/contact/).

## License

The plugin's own text is MIT licensed. The TickerTiles service and its source code are TickerTiles' own and are not
covered by that license; use of the service is subject to the [TickerTiles terms](https://tickertiles.com/terms/).
