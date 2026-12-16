![Cocoon](banner.png)

# Cocoon

A Discord bot for character sheets, dice rolls and play-by-post, for any game.

**[Add Cocoon to your server](https://discord.com/oauth2/authorize?client_id=1581446270097039411)**

Cocoon needs to join the server as a bot, not just add its commands, so play-by-post can post as your characters.

Once Cocoon is in your server, type `/help` to see how it works.

## Using Cocoon

### Characters

| Command | What it does |
| --- | --- |
| `/cocoon create name: [color:] [avatar:]` | Make a new character. Color is a hex code like `#e8b86a`, avatar is an image. |
| `/cocoon use character:` | Choose your active character in this server. |
| `/cocoon list` | Show your characters. |
| `/cocoon edit character: [color:] [avatar:]` | Change a character's color or avatar. |
| `/cocoon rename character: new_name:` | Rename a character. |
| `/cocoon delete character:` | Delete a character. |
| `/cocoon nuke` | Delete all your characters and forget which `/pbp` posts are yours. The posts stay up, but you can no longer edit them. |

Rolls, values and posts use your **active character**, which you choose separately in each server.

### Sheets

A sheet holds named values, either numbers or short text. You can put values in groups and lists, nested as deep as you like. A value is found by its **path**, the names joined with dots:

```yaml
name: Terra
color: "#e8b86a"
values:
  hp: 12
  level: 3
  skills:
    athletics: 2
    stealth: 4
  gear:
    - rope
    - lantern
```

Here `hp`, `skills.athletics` and `gear.2` (`lantern`) are all paths. List items are numbered from 1. Names can contain spaces but not dots.

| Command | What it does |
| --- | --- |
| `/value set path: value:` | Set a value on your active character, like `skills.athletics` to `2`. |
| `/value get path:` | Show a value, or a whole group or list. |
| `/value add path: amount:` | Add to a number, like `-5` to `hp`. A negative amount subtracts. |
| `/sheet export [character:]` | Get a character's sheet as YAML. |
| `/sheet import [file:]` | Import a sheet from a `.yaml` file, or paste it into the box that opens. |

Importing a sheet whose name matches one of your characters replaces that character's sheet, after you confirm. Any other name makes a new character. Exporting, editing the YAML and importing it again is the quickest way to set up a whole sheet at once.

### Rolling

```
/roll 1d20+4
/roll 1d20 + @{skills.athletics}
/roll 4d6kh3
```

`@{path}` is replaced by that value from your active character's sheet, as on Roll20. Only numbers can be rolled. For the full dice notation (keep, drop, exploding dice and more), see the [rpg-dice-roller docs](https://dice-roller.github.io/documentation/guide/notation/).

### Play-by-post

`/pbp message:` posts as your active character, under their name and avatar and in their color. Leave the message out and Cocoon opens a box instead, for longer posts with line breaks (up to 4000 characters, against 2000 in `message`).

Inside a post:

- `@{path}` shows a value from your sheet: `Terra has @{hp} HP left.`
- `[[dice]]` rolls inline: `She climbs the wall [[1d20 + @{skills.athletics}]].`

To fix a post, right-click it (long-press on mobile) and choose **Apps → Edit post**. To remove it, choose **Apps → Delete post**. You can only edit or delete your own posts.

Play-by-post and `/value` work only in servers, since they use the character active there. `/cocoon`, `/sheet` and `/roll` also work in a private message with Cocoon.

## More

- [Changelog](CHANGELOG)
- [Terms of Service](terms)
- [Privacy Policy](privacy)

Questions? Email [cocoon_official@icloud.com](mailto:cocoon_official@icloud.com).
