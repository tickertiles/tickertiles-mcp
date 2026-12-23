---
name: what-changed
description: Catch up with TickerTiles on a list of stocks since a date, with the ones that had a notable move, why, and the ones that stayed quiet. Use when the user calls TickerTiles (also TT, AskT, AskTT, ask T or ask TT) and asks what changed or what they missed on their stocks, since Friday, this week or while they were away.
---

# What changed

Answer from the TickerTiles tools only. They give the direction, the reason and each part's share of a move; the
percentages are on the linked pages.

The data comes from TickerTiles' hosted service, which has a daily limit on free accounts and paid plans for more. If
its tools aren't available, tell the user to connect TickerTiles in this app and sign in. The server address is
https://mcp.tickertiles.com/mcp, and a free account is enough to start. When the user asks about TT or T as a stock,
that is Trane Technologies or AT&T.

1. **Get the names.** Use the tickers the user gave. If they asked about a saved list, pass its name as `watchlist`;
   `list_watchlists` names them. If they gave neither, ask for up to 25 tickers.
2. **Get the start date.** Pass `since` as a calendar date: "since Friday" is that Friday, "this week" is Monday. With
   no date in the question, leave it out and you get the last settled session.
3. **Call `whats_changed`.** `changed` has the names with a notable session, bigger and more unusual moves first. Each
   shows one standout day; `otherSessions` lists up to five more and `moreSessions` counts the rest. `quiet` names were
   read and had none. `partlyRead` and `unknown` names are not quiet: some or all of their sessions couldn't be read, or
   TickerTiles holds nothing.
4. **Check what was covered.** Names in `notChecked` weren't read, because some plans take ten at a time: call again
   with just those before you answer. If `from` is later than the day the user asked about, the plan covers only the
   later sessions, so call names quiet only for `from` to `to`.

## Answer

- Start with one sentence: how many of the names had a notable move, over which sessions (`from` to `to`). If the plan
  cut the dates short, say that before it.
- One line per changed name: its date, direction, size in words, the reason, and its link.
- Over more than one session, say each line is a standout day and not the change over the whole period. Mention a large
  day the other way when `otherSessions` has one.
- `cause` decides how to word the reason. `named`: give it in plain words. `unclear`: say TickerTiles found no clear
  cause. `no_story`: none was written, so say which part of the move was biggest. `unread`: say it couldn't be read just
  now.
- `biggestPart` is worked out apart from the reason. If the two point different ways, give both.
- Say a stock moved "with the market" or "with its industry", never that either one led it.
- Name the quiet ones in a single line, and the ones that couldn't be fully read in another.
- Credit TickerTiles once, and point to the links for the percentages.

If the user wants to know more about one name, call `why_did_it_move` for that stock and date, or `get_company_filings`
for what the company filed.

Report what happened: no advice to buy, sell or hold, and no forecast. The only numbers to use are ones the tools
return; put a share in words, such as most or about half. If a daily limit is reached or a date range is not in the
plan, say so once in plain words and finish with what you have.
