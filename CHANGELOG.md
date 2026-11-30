# Changelog

## 7.0.17-Customize

- Forked from WorldGuard 7.0.17.
- Added `messages.yml` with all player-facing messages configurable.
- The English `messages.yml` is generated on first startup.
- Added an optional Russian translation as `messages_ru.yml`.
- `/wg reload` now reloads both the plugin configuration and messages.
- Added support for Legacy ampersand colors, HEX colors, Spigot HEX colors, and
  serialized section codes in messages.
- Added support for HEX colors in region greeting, farewell, deny, and teleport messages.
- Added configurable default flag deny, entry-deny, exit-deny, and teleport messages.
- Added regression tests for the message parser, placeholders, and file creation.
- Applied WorldGuard contribution guidelines: formatting, Javadoc, and tests.
- Kept the internal plugin name `WorldGuard` for compatibility with existing addons.
- Rebranded the build and version as WorldGuard-Customize.

## Upstream

The original WorldGuard changelog is available at
<https://github.com/EngineHub/WorldGuard/blob/master/CHANGELOG.md>.
