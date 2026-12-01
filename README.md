# Utilities

**Utilities** is a modular Discord bot that brings server administration, moderation, community features, AI chat, and a comprehensive Pokétwo assistant into one application.

It is built around `discord.py` hybrid commands, so supported commands can be used as traditional prefix commands or Discord slash commands. Its feature modules are organised into cogs, interactive controls use Discord components, and MongoDB provides persistence for features that need to survive restarts.

## Features

### Pokétwo assistant

A feature-rich toolkit for servers that use Pokétwo:

- **Automatic Pokémon recognition** — identifies Pokémon from spawn images, with an on-demand recognition command and optional prediction review logging.
- **Spawn notifications** — configurable pings for Shiny Hunt targets, collection lists, reserves, Pokémon types, regions, and special categories.
- **Automatic channel locks** — locks a channel when a matching spawn appears, with configurable delays, unlock times, channel allowlists, and unlock restrictions.
- **Catch timers** — announces when a locked spawn becomes available to everyone and helps identify catches made before the timer expires.
- **Catch tracking** — personal catch statistics, server leaderboards, and the ability to combine statistics across linked servers.
- **Starboard and AFK controls** — highlight notable catches and let members choose which notifications they receive.
- **Pokédex and helper tools** — look up Pokémon, solve hints, and extract information from Pokétwo messages.

### Server moderation and administration

- Moderation actions including kick, ban, timed mute, nickname management, and warnings.
- Moderation history and member information lookups.
- Message management tools for purging, pinning, forwarding, and sticky messages.
- Channel, category, and role creation and management.
- Channel locking, hiding, permission configuration, and other administrative controls.
- Configurable automoderation through a dedicated trap channel.

### Community features

- **Verification** — image CAPTCHA verification with configurable attempts, expiry, roles, and panel text.
- **Support tickets** — category-based ticket panels, claiming, closing, reopening, staff notifications, and HTML transcripts.
- **Giveaways** — persistent entries, scheduled endings, participant lists, and winner rerolls.
- **Welcome tools** — welcome messages, invite attribution, greet pings, and autoroles.
- **Invite tracking** — tracks joins, departures, rejoins, and invite usage.
- **Community games** — includes a configurable Guess the Number game.

### AI chatbot

- OpenRouter-powered chat with support for multiple API keys and configurable fallback models.
- Per-user, per-channel conversation memory, with commands to inspect or reset it.
- Image-attachment support.
- Channel-level activation controlled by server administrators.
- An optional owner-only tools mode for managing bot files and extensions. Mutating actions require explicit confirmation.

### General utilities and owner tools

- Personal reminders and timers.
- Random number generation and bot latency checks.
- Automatically generated help based on the cogs currently loaded.
- Owner commands for extension management, slash-command synchronisation, updates, restarts, and runtime statistics.
- Configurable cog loading, allowing features to be enabled or disabled without editing the application entry point.

## Commands

Supported commands are available as both prefix commands and slash commands. The default prefix is `.` and can be changed in `botconfig.json`.

| Example | Purpose |
| --- | --- |
| `.help` or `/help` | Browse the commands currently loaded by the bot. |
| `.help <command>` | View the usage and details for a command. |
| `.ping` or `/ping` | Check bot latency. |
| `.remind <time> <text>` | Create a personal reminder. |
| `.timer <time> [name]` | Start a timer. |
| `.rec` or `/rec` | Identify a Pokémon from an image. |
| `.dex <name or number>` | Look up a Pokémon. |
| `.catches` | View catch statistics. |
| `.ai` | Open the AI chatbot overview. |

The exact command set depends on which cogs are enabled. Use `.help` in Discord for the live command list and command-specific arguments.

## Requirements

- Python **3.12** (the project's documented development target).
- A Discord application and bot token.
- The **Message Content Intent** and **Server Members Intent** enabled in the Discord Developer Portal.
- MongoDB for persistent features. MongoDB Atlas or a self-hosted MongoDB instance can be used.
- An OpenRouter API key if the AI chatbot is enabled.

The project dependencies are listed in [`requirements.txt`](requirements.txt). They include `discord.py`, `aiohttp`, `numpy`, `firebase-admin`, `pymongo`, `motor`, `certifi`, `psutil`, `onnxruntime`, and `Pillow`.

## Setup

### 1. Get the source code

```bash
git clone https://github.com/Kurtis-Lam/utilities.git
cd utilities
```

### 2. Install dependencies

```bash
python -m pip install -r requirements.txt
```

### 3. Create `botconfig.json`

Create a file named **`botconfig.json`** in the same directory as `main.py`. This is the configuration filename read by the application.

```json
{
  "TOKEN": "YOUR_DISCORD_BOT_TOKEN",
  "MONGO_URI": "YOUR_MONGODB_CONNECTION_STRING",
  "PREFIX": ".",
  "POKETWO_ID": 716390085896962058,
  "OWNER_IDS": [123456789012345678],
  "SYNC_SLASH_COMMANDS": true,
  "AI_CHATBOT_KEYS": [
    "YOUR_OPENROUTER_API_KEY"
  ],
  "AI_CHATBOT_FALLBACK_MODELS": [],
  "COGS": {
    "general": ["help", "ping"],
    "utilities": ["utilities", "ai"],
    "moderation": ["members", "messages", "automod"],
    "server": ["channels", "categories", "roles"],
    "community": ["verify", "tickets", "giveaway", "invites", "joins"],
    "games": ["gtn"],
    "poketwo_config": ["baseconfigs", "autolock", "timer"],
    "poketwo_management": ["set", "toggle", "settings"],
    "poketwo_helper": ["afk", "autolock", "autolockdm", "catches", "lockunlock", "pings", "recognizer", "starboard"],
    "poketwo_utils": ["catchtime", "dex", "extract", "hintsolver"],
    "owner": ["utils", "gitstats", "pull", "reload", "restart", "stats"]
  }
}
```

Replace the example values with your own credentials and IDs. The `COGS` object maps each folder under `cogs/` to the cog modules that should be loaded from that folder. Keep the module names aligned with the files in your checkout; remove entries for features you do not want to load.

| Setting | Required | Description |
| --- | --- | --- |
| `TOKEN` | Yes | Discord bot token. |
| `POKETWO_ID` | Yes | User ID of the Pokétwo bot. The application validates this during startup. |
| `COGS` | Yes | Folder-to-cog mapping that controls which extensions load. |
| `MONGO_URI` | Recommended | MongoDB connection string for database-backed features and persistent state. The bot can start without it, but MongoDB-dependent functionality will be unavailable. |
| `OWNER_IDS` | No | Discord user IDs permitted to run owner-only commands. |
| `PREFIX` | No | Prefix for text commands. Defaults to `.`. |
| `SYNC_SLASH_COMMANDS` | No | Whether to synchronise slash commands on startup. Defaults to `true`. |
| `AI_CHATBOT_KEYS` | For AI | OpenRouter API keys used by the chatbot. |
| `AI_CHATBOT_FALLBACK_MODELS` | No | Optional fallback model list for the AI chatbot. |

**Keep `botconfig.json` private.** It contains your Discord token, database connection string, and potentially API keys. Do not commit it or share it publicly. Use a separate local configuration file for each deployment.

### 4. Configure the Discord bot

In the Discord Developer Portal:

1. Enable **Message Content Intent** and **Server Members Intent** under *Bot → Privileged Gateway Intents*.
2. Invite the bot with the application-command scope and the permissions required by the cogs you enabled.
3. Grant only the permissions your server actually needs. For example, moderation and channel-management features require their corresponding Discord permissions; ticketing and verification need permissions to manage channels, roles, and messages as configured.

### 5. Start the bot

```bash
python main.py
```

On startup, Utilities reads `botconfig.json`, prepares its shared database connection when configured, loads the selected cogs, and synchronises slash commands when enabled.

## Project structure

```text
utilities/
├── main.py                 # Application entry point and bot lifecycle
├── botconfig.json          # Local configuration; create this yourself
├── requirements.txt        # Python dependencies
├── cogs/                   # Modular command and feature extensions
├── views/                  # Discord views, buttons, menus, and layouts
├── recognizer/             # Pokémon image-recognition implementation
├── models/                 # Model assets used by recognition features
├── data/                   # Pokémon metadata and supporting data
├── assets/                 # Static assets
└── LICENSE                 # Project license
```

The `COGS` setting in `botconfig.json` determines which modules under `cogs/` are loaded. This keeps the bot modular and makes it possible to run a smaller feature set without changing `main.py`.

## Technical overview

- **Framework:** `discord.py` with hybrid commands and application-command support.
- **Architecture:** modular extensions (cogs) with reusable Discord views and interactive components.
- **Persistence:** a shared asynchronous MongoDB client using Motor.
- **HTTP:** a shared `aiohttp` client session.
- **Recognition:** ONNX Runtime-based image inference, with supporting model and data assets in the repository.
- **AI:** OpenRouter integration with configurable keys and model fallbacks.

## License

This project is distributed under the **PolyForm Noncommercial License 1.0.0**. Read [`LICENSE`](LICENSE) before using, modifying, or redistributing the project. The current license does not grant general commercial-use rights; contact the author to discuss commercial licensing.

## Acknowledgements

Built and maintained by **Kurtis Lam**.

Utilities is an independent community project and is not an official product of Discord or Pokétwo.
