# Personal Assistant: Google Calendar over MCP + Mem0 memory

A chat assistant that answers questions about your Google Calendar and remembers things about you across sessions.

- **Calendar through MCP.** Eight Google Calendar functions are defined as tools on a [FastMCP](https://github.com/modelcontextprotocol/python-sdk) server (`mcp_calendar_client.py`), so any MCP client can call them. The Streamlit app calls the same functions directly.
- **Long-term memory with Mem0.** Preferences and reminders are stored in [Mem0](https://mem0.ai), so you can recall, search, update or delete them in a later session.
- **Streamlit chat UI.** One window for your schedule and your memories, plus sidebar shortcuts for today's schedule and the weekly overview.

## What you can ask

| Calendar | Memory |
|---|---|
| `today`: today's schedule | `remember that I prefer evening workouts` |
| `week`: this week's events | `recall workouts` / `search memory deadline` |
| `upcoming events` | `my memories` |
| `search <keyword>` | `update memory <id> <new text>` |
| `available` / `next free slot` | `delete memory <id>` / `clear memories` |

Type `help` in the app for the full list.

## Example session

```
You: remember that I prefer evening workouts
Assistant: 💾 Memory Stored: "I prefer evening workouts"

You: search memory workouts
Assistant: 🔍 Memory Search Results for 'workouts':
           5152fa3f-…: I prefer evening workouts

You: upcoming events
Assistant: 📅 Upcoming Events:
           1. Christmas Eve - All day
           2. Christmas - All day
           3. New Year's Day - All day
```

`Assistant.txt` has a longer transcript.

## How it's built

| File | Role |
|---|---|
| `app.py` | Streamlit UI; routes each message to the calendar or memory handler |
| `mcp_calendar_client.py` | FastMCP server exposing the calendar tools (runs over stdio) |
| `calendar_tools.py` | Google Calendar API client (OAuth, events, free/busy logic) |
| `mem0_manager.py` | Wrapper around the Mem0 client: add, search, update, delete memories |

## Run it locally

1. **Install dependencies** (Python 3.10+):
   ```bash
   pip install streamlit mem0ai mcp pydantic python-dotenv google-api-python-client google-auth-httplib2 google-auth-oauthlib
   ```
2. **Add your Mem0 key.** Copy `.env.example` to `.env` and set `MEM0_API_KEY` (from your Mem0 dashboard). `.env` is git-ignored, so keys never reach the repo.
3. **Connect Google Calendar.** In Google Cloud Console, enable the Calendar API and download an OAuth client file as `credentials.json`. Point `credentials_file` in `calendar_tools.py` to it. The first sign-in creates `token.json`, which is also git-ignored.
4. **Start the app:**
   ```bash
   streamlit run app.py
   ```
   Then click **Authenticate Calendar** in the sidebar.

To use the calendar tools from an MCP client instead, run `python mcp_calendar_client.py` (stdio transport).
