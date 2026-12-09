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
| EstateKeeper | Housing lottery deadlines, entries across characters, plot watchlist and estate reminders. Builds are on the [estatekeeper release](https://github.com/Renomaly/Renomaly-Plugins/releases/tag/estatekeeper); the source is private. |

## How this repo is updated

Each plugin's source lives in its own private repository. Its CI builds the plugin, uploads `latest.zip`
to a release in this repository tagged with the plugin's name in lowercase, and updates its own
`pluginmaster.json` entry. Icons live in `icons/`.
