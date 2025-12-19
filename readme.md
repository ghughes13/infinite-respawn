# Data flow:

/link-steam:

Discord → Bot

Bot → Steam (resolve steamId)

Bot → DynamoDB UserSteamLinks



Achievement poller:

Job → DynamoDB UserSteamLinks (get mappings)

Job → Steam (achievements & global percent)

Job → DynamoDB UserGameAchievements (state)

Job → Discord channel (notifications)



/pick-game:

Discord → Bot

Bot → DynamoDB UserSteamLinks

Bot → Steam GetOwnedGames (or UserGameLibraries cache)

Bot → returns chosen game to Discord



# Big picture

## EC2 instance

Runs the actual Discord bot (Node/TS).

Maintains the WebSocket connection to Discord.

Handles slash commands, /link-steam, /pick-game, etc.

## AWS Lambda (cron via EventBridge)

Wakes up every X minutes.

Reads from DynamoDB (linked users + state).

Calls Steam APIs to check achievements / libraries.

When it finds something cool (rare achievements), it notifies Discord (via webhook or bot token).

## DynamoDB

UserSteamLinks (discord ↔ steam)

UserGameAchievements (last seen state)

Optional UserGameLibraries (cached libraries)


# EC2 side (Discord bot in TS)

What EC2 actually does for your bot:

Host a Node/TS process that:
Uses discord.js (or similar) to connect to Discord.
Registers slash commands.
Talks to DynamoDB.

Because EC2 is “just a server”, you:
ssh into it.
git pull or docker pull your bot code.
npm install and run.

Use PM2 or systemd to keep it alive.