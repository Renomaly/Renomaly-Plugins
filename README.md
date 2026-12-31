# Renomaly Plugins

Custom Dalamud plugin repository for Renomaly's plugins.

## Install

1. In game, open `/xlsettings` and go to **Experimental**.
2. Under **Custom Plugin Repositories**, add:

   ```
   https://raw.githubusercontent.com/Renomaly/Renomaly-Plugins/main/pluginmaster.json
   ```

3. Tick the box, click **Save**, then find the plugins in `/xlplugins`.

## Plugins

| Plugin | About |
| --- | --- |
| ChromaLink | Nameplate, chat and alert styling for groups of players you care about. Builds are on the [chromalink release](https://github.com/Renomaly/Renomaly-Plugins/releases/tag/chromalink); the source is private. |
| Curio | Testing build. See which mounts, minions, emotes and other collectables you're missing, how to get each one, and what to go for next. Needs plugin testing builds turned on in Dalamud's settings. Builds are on the [curio release](https://github.com/Renomaly/Renomaly-Plugins/releases/tag/curio); the source is private. |
| EstateKeeper | Your FFXIV housing companion: open plots ranked by winning chance, lottery entries across characters, watchlist and estate reminders. Source and builds: [Renomaly/EstateKeeper](https://github.com/Renomaly/EstateKeeper). |
| Relicarium | Testing build. Guides you through all six relic weapon series one task at a time, with 3D weapons, a tracker for every job and a shopping list. Needs plugin testing builds turned on in Dalamud's settings. Builds are on the [relicarium release](https://github.com/Renomaly/Renomaly-Plugins/releases/tag/relicarium); the source is private. |

## How this repo is updated

Each plugin's source lives in its own private repository. Its CI builds the plugin, uploads `latest.zip`
to a release in this repository tagged with the plugin's name in lowercase, and updates its own
`pluginmaster.json` entry. Icons live in `icons/`.
