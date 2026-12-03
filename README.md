# Discord Music Bot

A slash-command music bot for Discord built with Python, `discord.py` and Lavalink (`wavelink`). It plays from search and links, supports queues and saved playlists, audio effects, radio stations, lyrics and per-server DJ roles.

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![discord.py](https://img.shields.io/badge/discord.py-2.3%2B-5865F2?logo=discord&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-16A34A)

## Features

**Playback**
- Play by search or link, plus `search` with a result list to pick from
- `pause`, `resume`, `skip`, `stop`, `seek`, `fastforward`, `rewind`, `replay`, `volume`, `voteskip`, `forceskip`
- `autoplay`, `discover`, `trending` and `mood` for finding what to play next

**Queue and playlists**
- `queue`, `remove`, `move`, `move_to_top`, `jump`, `clear_range`, `queue_limit`
- Saved playlists: `create_playlist`, `load_playlist`, `playlists`, `save_queue`, `favorites`

**Audio**
- Effects and filters: nightcore, bass boost, vaporwave, karaoke, 8D, tremolo, vibrato
- `equalizer`, `speed`, `pitch` and presets

**Extras**
- `lyrics` (Genius), Spotify link support, `radio` and `radio_list` stations
- `nowplaying` with animated embeds, a music dashboard, `stats`, `uptime`, `botinfo`

**Server control**
- DJ roles (`set_dj_role`, `remove_dj_role`, `dj_roles`), `ban_track` and `unban_track`
- Optional allow-list of servers and blocked users, per-user command rate limit

## Requirements

- Python 3.10 or newer
- A Discord application with a bot token
- A Lavalink v4 server you can reach (self-hosted or a public node)
- Optional: Spotify and Genius API credentials for Spotify links and lyrics

## Setup

```bash
git clone https://github.com/JEESAN2225/Discord-Music-bot.git
cd Discord-Music-bot
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env
```

Open `.env` and fill in at least `DISCORD_TOKEN`, `APPLICATION_ID` and your Lavalink details, then start the bot:

```bash
python main.py
```

Slash commands are synced when the bot starts. Invite the bot with the `applications.commands` and `bot` scopes and the permissions to connect and speak in voice channels.

## Configuration

All settings are environment variables, read in `config/config.py`. The main ones:

| Variable | Purpose | Default |
|---|---|---|
| `DISCORD_TOKEN` | Bot token (required) | none |
| `APPLICATION_ID` | Discord application ID (required) | none |
| `OWNERS` | Comma-separated owner user IDs | empty |
| `LAVALINK_HOST`, `LAVALINK_PORT`, `LAVALINK_PASSWORD`, `LAVALINK_SECURE` | Your Lavalink node | see `.env.example` |
| `SPOTIFY_CLIENT_ID`, `SPOTIFY_CLIENT_SECRET` | Spotify link support | empty |
| `GENIUS_API_TOKEN` | Lyrics | empty |
| `DEFAULT_VOLUME`, `MAX_QUEUE_SIZE` | Playback limits | 100, 500 |
| `AUTO_DISCONNECT_EMPTY`, `AUTO_DISCONNECT_TIME` | Leave an empty voice channel | true, 180 s |
| `ALLOWED_GUILDS`, `BLOCKED_USERS` | Restrict where and who | empty |
| `RATE_LIMIT_COMMANDS`, `RATE_LIMIT_WINDOW` | Commands per window | 10 per 60 s |
| `DATABASE_URL` | SQLite database | `sqlite:///musicbot.db` |
| `LOG_LEVEL` | Logging level | INFO |

Feature switches such as `ENABLE_LYRICS`, `ENABLE_SPOTIFY`, `ENABLE_PLAYLISTS`, `ENABLE_RADIO_MODE` and `ENABLE_DJ_FEATURES` turn parts of the bot on or off.

Never commit your `.env` file. It is listed in `.gitignore`.

## Project structure

```text
main.py              entry point
cogs/                command groups (music, queue, effects, radio, DJ, dashboard, help)
integrations/        Spotify and lyrics clients
utils/               queue, embeds, logging and Lavalink helpers
config/config.py     settings loaded from the environment
database/models.py   SQLite models for playlists, history and statistics
requirements.txt     dependencies
```

## Status

Personal project. Issues and pull requests are welcome. If you find a bug, open an issue with the command you ran and the relevant lines from `musicbot.log`.

## License

MIT, see [LICENSE](LICENSE).
