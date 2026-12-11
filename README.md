# Beekeeping Hive Journal: Gemini CLI extension

Ask about your hives, inspections, mite counts, treatments and honey harvests.

Ask Gemini CLI about your own [Beekeeping Hive Journal](https://mcp.adelyons.com/combwise) data. Read-only: it can't change anything in
the app. By [Adelyons](https://adelyons.com/).

## Install

```bash
gemini extensions install https://github.com/adelyons-mcp/beekeeping-hive-journal
```

## Connect

1. In the Beekeeping Hive Journal app, open **Backup & export → Connect an AI assistant** and tap Connect. You get an 8-character
   code that works once, for ten minutes.
2. In Gemini CLI, run `/mcp auth combwise`. Your browser opens the authorize page; type the code.
3. Ask in plain words. Tools: `list_hives`, `search_inspections`, `hive_trends`, `treatments_and_harvests`, `needs_attention`, `add_inspection`.

Disconnect any time from the same screen in the app. Some apps include this with their paid plan
or Pro; the app's Connect screen says so.

## Other assistants

The same server works in Claude, ChatGPT, the Gemini app and any MCP client: `https://mcp.adelyons.com/combwise/mcp`.
Step-by-step setup: https://mcp.adelyons.com/combwise#setup

## Privacy

Read-only access to your own data, only while a connection exists. The server keeps counts and
timings only, never your questions or the answers. Privacy policy: https://adelyons.com/privacy.html
· Support: dev@adelyons.com
