# Steam Achievement Showcase

A lightweight Windows desktop widget for Steam achievement hunters. It keeps your achievement total and perfect-game count visible while you play, with animation and sound when the numbers go up.

[![Download latest release](https://img.shields.io/badge/Download-Windows%20installer-1f6feb?style=for-the-badge&logo=windows)](https://github.com/tmanruns/Steam-Achievement-Showcase/releases/latest)

## What it does

- Displays your Steam avatar, username, and current game
- Tracks total achievements and completed games
- Refreshes every 15 seconds while gaming and every 60 seconds while idle
- Plays a sound and animation when your achievement count increases
- Supports custom widget colors and saved positioning
- Stays on top without getting in the way

## Install

1. Open the [latest release](https://github.com/tmanruns/Steam-Achievement-Showcase/releases/latest).
2. Download `Steam.Achievement.Showcase.Setup.1.0.0.exe`.
3. Run the installer.
4. Enter your SteamID64 and Steam Web API key during first-time setup.

The current release is for Windows.

## First-time setup

### SteamID64

Use [steamid.io](https://steamid.io/) to look up your SteamID64.

### Steam Web API key

Create a free key at [steamcommunity.com/dev/apikey](https://steamcommunity.com/dev/apikey).

Your Steam profile and game details must be public for the widget to retrieve achievement data. Treat your API key like a password: do not post it in an issue, screenshot, or chat message.

## Custom setup and feature work

Want a custom color/theme, layout adjustment, installation help, or a new feature? [Submit a custom-build request](https://github.com/tmanruns/Steam-Achievement-Showcase/issues/new?template=custom-build.yml).

Small requests are welcome. You will receive a scope and price before any paid work begins. Never include passwords, Steam API keys, payment information, or other secrets in a public GitHub issue.

## Troubleshooting

If the widget shows no data:

1. Confirm the SteamID64 is correct.
2. Confirm the Steam profile and game details are public.
3. Confirm the API key is valid.
4. Restart the widget after changing Steam privacy settings.

For reproducible bugs, open a GitHub issue and include the Windows version, app version, expected behavior, and actual behavior. Remove all keys and personal information first.

## Technology

Electron, Node.js, Axios, and Cheerio.

## Roadmap

- Monthly achievement summaries
- Friends leaderboard
- Expanded achievement notifications
- More themes and layout options

## License

MIT License. See [LICENSE](LICENSE).

Built by [tmanruns](https://github.com/tmanruns).
