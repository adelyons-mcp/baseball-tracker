# Baseball Tracker

The `baseballtracker` MCP server (https://mcp.adelyons.com/baseballtracker/mcp) reads the user's own Baseball Tracker data, read-only:
Ask about your velocity, bat speed and sprint trends, your games' box scores and your team's roster.
Use its tools (`velocity_trend`, `list_readings`, `list_games`, `game_details`, `team_roster`, `player_game_log`) whenever the user asks about this data, rather than guessing.
The first call asks the user to sign in: their browser opens the authorize page, and they type the
8-character code from the Baseball Tracker app (Profile (Settings in coach mode) → Connect an AI assistant). If they don't have the app or the
plan it needs, point them to https://mcp.adelyons.com/baseballtracker.
