# TickerTiles

TickerTiles explains the US stock market in chat. Ask why a stock moved and get TickerTiles' own explanation of the
day's notable moves, with a dated link to the numbers. See how much of a stock's latest move was the market, its
theme, its industry, style factors or the company itself (the same breakdown the TickerTiles app shows), how its past
week, month and quarter break down, and where a stock or fund stands technically as of the last close. Read what a
company filed with the SEC, compare growth, margins, cash flow and debt as companies reported them, and see who reports
owning a stock and what a fund holds. Build and change your own TickerTiles watchlists and dashboards by asking; they
appear in the TickerTiles iPhone app within seconds.

This repository holds the plugin manifest and its documentation. The server is a hosted service run by TickerTiles.

## Try asking

- "Why did NVDA move?"
- "Why did my watchlist move, and what did those stocks have in common?"
- "Give me a stock market recap: what moved today, and why?"
- "Which of AAPL, MSFT, NVDA and META had a notable move, and which stayed quiet?"
- "What has Apple filed with the SEC lately, and which of its officers and directors sold the most stock?"
- "How fast is Microsoft growing, and how do its margins compare with Alphabet's?"
- "Which institutions report owning Microsoft, and how many started or ended a position?"
- "Get me ready for the open."
- "Build a dashboard from my watchlist."

## Install

- From the Grok Build marketplace: search **TickerTiles** and install.
- Or open this link in Grok Build: `cursor://anysphere.cursor-deeplink/mcp/install?name=tickertiles&config=eyJ1cmwiOiJodHRwczovL21jcC50aWNrZXJ0aWxlcy5jb20vbWNwIn0%3D` (the same link is a button on
  [mcp.tickertiles.com/help](https://mcp.tickertiles.com/help)).
- Claude Code: `/plugin install tickertiles --marketplace tickertiles/tickertiles-mcp` (Claude Code 2.1.275 or later;
  before that, `/plugin marketplace add tickertiles/tickertiles-mcp`, then `/plugin install tickertiles@tickertiles`).
  In Claude chat, add the TickerTiles connector from Claude's directory.
- Gemini CLI: `gemini extensions install https://github.com/tickertiles/tickertiles-mcp`.
- Gemini app: on the web at [gemini.google.com](https://gemini.google.com), open Settings → Connected Apps → Custom apps →
  Add a custom app, paste `https://mcp.tickertiles.com/mcp`, choose Next and sign in. It then works in the Gemini mobile app
  too. Google currently offers custom apps to personal accounts in the US.
- Grok: at [grok.com/connectors](https://grok.com/connectors), choose New Connector → Custom and paste
  `https://mcp.tickertiles.com/mcp`.
- GitHub Copilot in VS Code: run **MCP: Add Server** from the Command Palette, choose HTTP and paste
  `https://mcp.tickertiles.com/mcp`.
- Apps that read Agent Plugins 1.0.0: the portable plugin, with the same nine routines, lives in
  [`agent-plugin/`](agent-plugin/).
- Or add the server yourself:

```json
{
  "mcpServers": {
    "tickertiles": {
      "type": "http",
      "url": "https://mcp.tickertiles.com/mcp"
    }
  }
}
```

## Sign in

Sign-in is OAuth 2.1 with PKCE. Your AI app registers itself (dynamic client registration), so there is no API key or
client ID to configure. Sign in with Apple, Google, or the email and password of your TickerTiles account, then choose
**Allow**. New to TickerTiles? Signing in with Apple or Google makes your account as you connect. A free account is
enough to start: it covers the latest session with a daily allowance of data answers (watchlist and dashboard requests
don't count), who reports owning a stock, what a fund holds, SEC filings and financials for Apple, Microsoft, Alphabet,
Meta and NVIDIA, one dashboard of three tiles and unlimited watchlists. Earlier sessions, the past week, month and
quarter, other companies' filings and financials, the full list from a company search, a manager's 13F book and a larger
allowance depend on your TickerTiles plan.

### If a Grok Build chat asks you to sign in again

Grok Build's editor and its chats can keep separate sign-ins, so a chat may say that TickerTiles needs a sign-in while the
editor shows it as connected. Open **Customize** in the sidebar of the Agents Window, find TickerTiles, choose **Sign In**,
then start a new chat.

### Grok Build cloud agents

Cloud agents don't use your editor's sign-in. In the Grok Build web app at [cursor.com/agents](https://cursor.com/agents),
add TickerTiles (`https://mcp.tickertiles.com/mcp`) from the MCP dropdown and sign in once when asked. Each person signs
in for themselves, including when a team admin adds TickerTiles for the team. Until you sign in there, cloud runs skip
TickerTiles' tools.

## What agents can do

- Tell you why a US stock moved, or what moved today and why, in TickerTiles' own words, with a dated link to the page
  with the numbers.
- Break a US stock's latest move into the market, its theme (where it has one), its industry, style factors such as
  momentum and size, and the company itself, and do the same for its past week, month and quarter. Earlier sessions
  show the market, its sector and the company.
- Take a list of up to 25 stocks (10 on a free account) and say which had a notable move, why, and which stayed quiet.
- Search TickerTiles' explained moves by reason, such as tariffs or a deal.
- Read what a company filed with the SEC, dated and linked: events, results dates, trades by its officers and directors,
  how its risk factors changed and what its annual report says.
- Show a company's growth, margins, cash flow and debt as it reported them, for up to five companies side by side.
- Find companies by what they filed: officers and directors buying or selling together, a 13D stake, an auditor change, a
  late report, or a subject such as tariffs in the annual report.
- Say how many managers report owning a stock on SEC Form 13F, how many started or ended a position, and the largest
  that aren't index managers, as of quarter end and reported up to 45 days later.
- Say what a fund holds, and how much two funds overlap.
- Say where a stock or fund stands technically as of the last close, in words.
- Measure volatility, drawdown, beta and correlation on figures you bring.
- Create watchlists, rename them, and add or remove tickers (US-listed stocks and ETFs).
- Build dashboards from TickerTiles tile types such as charts and tables, and change or remove tiles.
- List and open your watchlists and dashboards, and link to TickerTiles market heatmaps and stock pages.

## What it doesn't do

- It doesn't trade, hold money or see brokerage accounts.
- Live prices and market data stay in the TickerTiles app and on tickertiles.com. Answers about moves are words, with links;
  the figures in answers about filings come from SEC filings, each dated and linked.
- It changes only what you ask for, and your AI app asks before anything is deleted.

## Privacy, terms and support

- Privacy: [tickertiles.com/privacy](https://tickertiles.com/privacy/). TickerTiles never keeps your conversation; for each
  request it keeps a record of which AI app called which tool and how it ended, for 180 days.
- Terms: [tickertiles.com/terms](https://tickertiles.com/terms/).
- Help: [mcp.tickertiles.com/help](https://mcp.tickertiles.com/help). Support:
  [tickertiles.com/contact](https://tickertiles.com/contact/).

## License

The manifest and documentation in this repository are MIT licensed (see `LICENSE`). The hosted service at
`https://mcp.tickertiles.com/mcp` and its source code are TickerTiles' own and are not covered by that license; use of the service is
subject to the [TickerTiles terms](https://tickertiles.com/terms/).
