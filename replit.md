# Discord Vouch Bot

A Discord bot that lets server members vouch for each other using slash commands.

## Run & Operate

- `pnpm --filter @workspace/api-server run dev` — run the API server + Discord bot
- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- To re-register slash commands: `node --enable-source-maps artifacts/api-server/dist/bot/register-commands.mjs`

## Stack

- pnpm workspaces, Node.js 24, TypeScript 5.9
- API: Express 5
- Discord: discord.js v14
- Storage: JSON file (`artifacts/api-server/data/vouches.json`)
- Build: esbuild (ESM bundle)

## Where things live

- `artifacts/api-server/src/bot/` — all bot code
- `artifacts/api-server/src/bot/commands/vouch.ts` — `/vouch` command
- `artifacts/api-server/src/bot/commands/moreinfo.ts` — `/moreinfo` command
- `artifacts/api-server/src/bot/storage.ts` — JSON-based vouch persistence
- `artifacts/api-server/src/bot/register-commands.ts` — one-time command registration script
- `artifacts/api-server/data/vouches.json` — stored vouch data

## Product

- `/vouch @user [description]` — vouch for a server member with an optional description. One vouch per pair per server; self-vouching and bot-vouching are blocked.
- `/moreinfo @user` — view all vouches received by a user, showing the voucher, date, and description.

## Architecture decisions

- Bot runs in the same process as the Express API server (both start from `src/index.ts`).
- Vouches are stored in a local JSON file for simplicity; no database required.
- Slash commands are registered globally (available in all servers) using the REST API, run once via the register script.
- One vouch per (voucher, vouchee, guild) triple — duplicates are rejected ephemerally.

## User preferences

_Populate as you build — explicit user instructions worth remembering across sessions._

## Gotchas

- Slash commands registered globally can take up to 1 hour to propagate to all Discord servers. Guild-specific registration is instant but limited to one server.
- Re-run `register-commands.mjs` whenever you add or change a command's name, description, or options.
- `DISCORD_BOT_TOKEN` and `DISCORD_CLIENT_ID` must be set as secrets.

## Pointers

- See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details
