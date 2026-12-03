# Changelog

All notable changes to rsg-adminmenu. Newest first.

## 3.1.3

### Fixed
- "Illegal mix of collations (utf8mb4_general_ci, utf8mb4_unicode_ci)" on the player list and dashboard leaderboard, where `player_playtime` is joined to rsg-core's `players` on `citizenid`. Every table is now created with `COLLATE=utf8mb4_general_ci` (in `install.sql`, `server/server_database.lua` and the txAdmin recipe's `rsgcore.sql`), and on start any existing rsg-adminmenu table whose collation differs from `players.citizenid` is converted to match.

### Documentation
- `DOCS.md` rewritten to the 14-section layout; the generated technical reference was folded into the numbered sections.

### Removed
- Partial `cs`, `hu` and `it` locales (each missing 700+ keys); the resource now ships the same 11 languages as the rest of the framework.

## 3.1.2

### Documentation
- `DOCS.md`: added a generated technical reference (dependencies, database, configuration, exports, callbacks, events, commands, items, locales) with code examples, read straight from the source.
