# Changelog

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
