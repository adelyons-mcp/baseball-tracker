# Baseball Tracker: Gemini CLI extension

Ask about your velocity, bat speed and sprint trends, your games' box scores and your team's roster.

Ask Gemini CLI about your own [Baseball Tracker](https://mcp.adelyons.com/baseballtracker) data. Read-only: it can't change anything in
the app. By [Adelyons](https://adelyons.com/).

## Install

```bash
gemini extensions install https://github.com/adelyons-mcp/baseball-tracker
```

## Connect

1. In the Baseball Tracker app, open **Profile (Settings in coach mode) → Connect an AI assistant** and tap Connect. You get an 8-character
   code that works once, for ten minutes.
2. In Gemini CLI, run `/mcp auth baseballtracker`. Your browser opens the authorize page; type the code.
3. Ask in plain words. Tools: `velocity_trend`, `list_readings`, `list_games`, `game_details`, `team_roster`, `player_game_log`.

Disconnect any time from the same screen in the app. Some apps include this with their paid plan
or Pro; the app's Connect screen says so.

## Other assistants

The same server works in Claude, ChatGPT, the Gemini app and any MCP client: `https://mcp.adelyons.com/baseballtracker/mcp`.
Step-by-step setup: https://mcp.adelyons.com/baseballtracker#setup

## Privacy

Read-only access to your own data, only while a connection exists. The server keeps counts and
timings only, never your questions or the answers. Privacy policy: https://adelyons.com/privacy.html
· Support: dev@adelyons.com
