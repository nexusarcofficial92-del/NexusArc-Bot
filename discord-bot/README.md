# Discord Moderation Bot

A fully-featured Discord moderation bot with 13 slash commands.

## Commands (all require Administrator permission)

| Command | Description |
|---------|-------------|
| `/ban` | Ban a user with optional reason |
| `/kick` | Kick a user with optional reason |
| `/warn` | Warn a user with a reason |
| `/warnings` | Check all warnings for a user |
| `/mute` | Timeout a user for X minutes |
| `/unmute` | Remove a user's timeout |
| `/message` | Send a message as the bot |
| `/dm` | DM any user as the bot |
| `/status` | Change the bot's activity status |
| `/serverinfo` | Display server information |
| `/giveaway` | Start a giveaway (duration in seconds) |
| `/purge` | Delete 1–100 messages (filter by user optional) |
| `/nuke` | Wipe a channel by deleting and recreating it |

## Setup

### 1. Install Node.js
Download and install Node.js v18 or higher from https://nodejs.org

### 2. Install dependencies
```
npm install
```

### 3. Create your .env file
Copy `.env.example` to `.env` and fill in your values:
```
cp .env.example .env
```

Get your values from https://discord.com/developers/applications:
- **DISCORD_TOKEN** → Bot tab → Reset Token
- **DISCORD_CLIENT_ID** → General Information → Application ID

### 4. Invite the bot to your server
In the Discord Developer Portal go to:
OAuth2 → URL Generator → check `bot` + `applications.commands` → grant **Administrator** → copy and open the URL.

### 5. Register slash commands
```
npm run deploy
```
> Commands are registered globally. Discord may take up to 1 hour to propagate them to all servers.

### 6. Start the bot
```
npm start
```

## Running without TypeScript (compiled JS)

If you'd prefer to run plain JavaScript, compile first:
```
npx tsc
node dist/index.js
```
