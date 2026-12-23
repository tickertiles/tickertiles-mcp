# Changelog

## 1.1.4 (2026-12-22)

- Each of the nine routines now gives the sign-in steps for Grok Build, where the editor and the chat can keep separate
  sign-ins. The README has the same steps.
- For Grok Build and Gemini CLI. No change to the other packages, the server's address, its tools or sign-in.

## 1.1.3, the portable plugin (2026-12-22)

- In `agent-plugin/`, the routines also answer to AskT, AskTT, ask T and ask TT, next to TickerTiles and TT.
- They say that TT and T, asked about as stocks, are Trane Technologies and AT&T.
- No change to the other packages, the server's address, its tools or sign-in.

## 1.1.2, the portable plugin (2026-12-22)

- In `agent-plugin/`, each routine now answers when you ask TickerTiles by name, or TT for short, and says that the data
  comes from TickerTiles' service, with a daily limit on free accounts and paid plans for more.
- Corrects the approval note: in Hermes you are asked before every tool, reading tools included, until you choose
  "Session" or "Always" for it. The 1.0.8 note below said otherwise.
- Says what a scheduled run needs in Hermes: choose "Always" for the routine's tools first.
- No change to the other packages, the server's address, its tools or sign-in.

## 1.1.1 (2026-12-22)

- Each of the nine routines now says how to connect TickerTiles when its tools aren't there yet, so a routine copied on
  its own still works.
- No change to the server's address, its tools or sign-in.

## 1.1.0 (2026-12-22)

- TickerTiles now answers from SEC filings as well: what a company filed, its growth, margins, cash flow and debt as it
  reported them, which companies filed something in common, and who reports owning a stock. It also says what changed on a
  list of stocks, searches explained moves by reason, and shows what a fund holds and how much two funds overlap.
- Four new routines: what changed, check a company, who owns it and find companies. The portable plugin carries all nine.
- The descriptions and READMEs say what is new and what a free account covers, and all versions align at 1.1.0.
- No change to the server's address or to sign-in.

## 1.0.8 (2026-12-22)

- The portable plugin in `agent-plugin/` now carries the five routines, a README and an icon, so any app that reads Agent
  Plugins 1.0.0 gets the whole workflow. In Hermes it asks for your approval before any tool that isn't read-only runs.
- Two routines, why did it move and why my list moved, now say how to read a breakdown: what a share means when parts push
  opposite ways, when stocks share one story, and when a move is too small to explain.
- Fixes the headers of three routines (before the open, after the close, build a dashboard), which strict apps could not read.
- No change to the server's address or its tools.

## 1.0.7 (Grok Build)

- Five routines as skills in `skills/`: why did it move, why my list moved, before the open, after the close, and build a
  dashboard. They answer in words with dated links.
- The Grok Build description leads with why a stock moved, shows what to ask and says what a free account covers. No
  change to the server's address or its tools.

## 1.0.6, what a free account covers (2026-12-20)

- The READMEs say what a free TickerTiles account covers in AI apps: the latest session, a daily allowance of data
  answers (watchlist and dashboard requests don't count), one dashboard of three tiles and unlimited watchlists.
  Earlier sessions, the past week, month and quarter, and a larger allowance depend on the account's plan. No
  manifest changes.

## 1.0.6, Antigravity plugin (2026-12-20)

- Adds an Antigravity plugin in `antigravity-plugin/` (`plugin.json`, `mcp_config.json`, README and logo) for the
  Antigravity app, CLI and IDE. Same server and tools, same version. The manifests at the repository root are unchanged.

## 1.0.6, GitHub Copilot manifest (2026-12-20)

- Adds an Agent Plugins 1.0.0 manifest in `agent-plugin/` (`plugin.json` and `mcp.json`) for GitHub Copilot: VS Code, the
  Copilot CLI and the Copilot app. Same server and tools, same version. The manifests at the repository root are unchanged.

## 1.0.6 (2026-12-20)

- Descriptions name the five-part move breakdown the server answers since 2026-12-20: the market, a theme where a stock
  has one, its industry, style factors and the company itself, for a stock's latest session and for its past week, month
  and quarter. Earlier sessions keep the market, sector and company. Versions align at 1.0.6 for Claude Code, Grok
  Build and Gemini CLI. No change to the server's address or its tools.

## 1.0.5 (2026-12-20)

- The Claude plugin's README describes the plugin only, without setup steps, as Claude's plugin directory asks. Setup
  stays in this repository's top-level README, which again leads with the one-step Claude Code install line. No change to the server or its tools.

## 1.0.4 (2026-12-20)

- The Claude plugin moves to its own folder, `plugins/tickertiles`, holding only its manifest, server entry, README and
  license, as Claude's plugin directory asks of a new plugin. Its name shows as TickerTiles. The top-level README
  gains the two-step Claude Code install line for older versions. Grok Build and Gemini CLI are unchanged. No change to
  the server or its tools.

## 1.0.3 (2026-12-19)

- The Claude plugin icon sits where the Claude plugin directory looks for it. The README no longer names the logo file.
  No change to the server or its tools.

## 1.0.3 (2026-12-18)

- The same server packaged for Claude (`.claude-plugin/plugin.json`, `.mcp.json`) and Gemini CLI
  (`gemini-extension.json`). No change to the server or its tools.

## 1.0.3

- First release in the Grok Build marketplace: the hosted TickerTiles server (`https://mcp.tickertiles.com/mcp`),
  OAuth sign-in with dynamic client registration. Same server and listing words as TickerTiles 1.0.3 in the official
  MCP Registry (`com.tickertiles/tickertiles`).
