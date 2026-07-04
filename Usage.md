# Usage

## Commands

All commands are client-side (`/afkspam ...`):

| Command | Effect |
|---|---|
| `/afkspam on` | Enable the spammer |
| `/afkspam off` | Disable the spammer |
| `/afkspam toggle` | Toggle it on/off |
| `/afkspam status` | Show current settings |
| `/afkspam message <text>` | Set the message that gets sent |
| `/afkspam interval <seconds>` | Set how often the message is sent (minimum 1 second) |

## Config screen

- **Fabric**: with Mod Menu installed, open Mods, find AFK Chat Spammer, click the config
  (cog) icon.
- **NeoForge** / **Forge**: open the Mods screen, select AFK Chat Spammer, click **Config**.

The screen exposes the same three settings as the commands: enabled, message, interval.

Settings are stored in `config/afkchatspammer.json` in your instance folder.
