# Changelog

## Hour of Twilight adaptation · 2026-12-10

Changes relative to the [Total RP 3 WotLK backport](https://github.com/joyvanderveeken/Total-RP-3-WotLK), which reports version 1.0.13.

- Use HoT archetypes and their colors in player tooltips, chat, the directory, and new RP profile defaults. Refresh local archetype data after the server resolves it and propagate changes to MSP. Use HoT talent icons for archetype tokens.
- Fix the circular load dependency between the main and data addons, and have the data addon own the account-wide character register. Declare the XML namespace used by the library manifest and align both addon manifests with the upstream version.
- Fall back to a character-based hash if the Battle.net API is unavailable. Simplify the existing Wrath group fallback and remove unused party-category constants.
- Guard optional world-map POI frames and use the standard tooltip if the map tooltip is unavailable. Show HoT's scaled dungeon level in player tooltips when the client provides it.
- Send RP broadcasts only after the configured channel has been joined, and filter incoming broadcasts by their exact protocol header.

### Validation

- The compatibility scan found no high-severity issues or Lua syntax errors, and all XML files parsed.
- On the live HoT client, the main window, profile editor, profile switching, directory, settings, and character tooltip opened. A changed profile field persisted across `/reload`. The test profile showed the **Historian** archetype, and all seven modules displayed **Loaded**.
- The world map displayed the RP scan button and its tooltip. A scan produced no visible result during the single-client test. Live map discovery and two-way profile exchange still need a second client running a compatible addon.
