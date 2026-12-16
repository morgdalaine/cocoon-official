# Changelog

What's new in Cocoon, newest first.

## 1.1.0 · 2026-12-15

### New

- `/value add path:hp amount:-5` changes a number by an amount and shows the change, like `hp: 12 → 7`. Use a negative amount to subtract.

### Better messages

- A `/roll` too long for Discord now shows only the total, instead of failing.
- Rolling more than 999 dice in one group now says so, instead of calling the roll unreadable.
- **Edit post** explains when it can't find the character because it was renamed or deleted.
- Cocoon tells you when it's missing the **Manage Webhooks** permission or can't see the channel.

### Fixes

- Character names over 80 characters, or containing "discord" or "clyde", are refused when you create, rename or import a character. Discord won't post under them, so posting used to fail later.
- Changes you make while a `/cocoon delete` or `/sheet import` prompt is open are no longer lost.

### Security

- Sheets can no longer use a name that could change how Cocoon works for everyone.

## 1.0.0 · 2026-12-15

The first release of Cocoon: a Discord bot for character sheets, dice rolls and play-by-post, for any game.

- **Characters** that belong to you, not the server, and follow you everywhere Cocoon is. Create, rename, recolor, give them avatars, and choose an active one per server.
- **Sheets** of named values, grouped and nested however you like. Set and read them with `/value`, or export and import the whole sheet as YAML.
- **Rolling** with full dice notation, pulling numbers straight from your sheet with `@{path}`.
- **Play-by-post** as your character, under their name, avatar and color, with inline values and `[[dice]]` rolls. Edit or delete your posts from the message menu.
- `/help` to get started, `/cocoon nuke` to delete everything of yours.
