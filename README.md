# WFRP 4e Accessible Character Builder

A large-text, high-contrast, voice-assisted character builder for **Warhammer Fantasy Roleplay, 4th Edition**, made by **V.A.T.A.C.S.** (the app shows "Property of V.A.T.A.C.S." under its title) for players who are blind or have low vision. It works like a step-by-step wizard, with a play screen for use at the table.

**Unofficial fan tool.** Not affiliated with, endorsed by, or sponsored by Games Workshop or Cubicle 7. *Warhammer* and *Warhammer Fantasy Roleplay* are trademarks of their respective owners. This project contains no descriptive book text, artwork or logos.

## Features

- Big text with adjustable size, three high-contrast themes
- Voice read-out (can be turned off if you use a screen reader such as TalkBack)
- Step-by-step flow: species, career, stats, skills, talents, gear, then a play screen
- "?" buttons that explain the selected species, career, talent or item
- Undo, and a one-tap backup and restore of your whole setup
- Runs entirely in your browser. Nothing is sent anywhere. Everything is stored on your own device.

## Using it

Open the page (or https://vatacs.github.io/wfrp4e-accessible-builder/) in any modern browser, such as Chrome or Firefox on Android.

**Android tip:** if you downloaded the file, open it from your Files app with a browser, not from a mail or chat preview.

### Adding rulebook content

**What is built in:** the five core species (Human, Dwarf, Halfling, High Elf, Wood Elf) with their starting numbers, the list of skill names, the XP cost tables, and the names of regional and species variants (for example Dwarf holds or Halfling clans). These are game mechanics and names only, with no descriptive book text.

**What is not built in:** careers, talents, weapons, armour, and the skill and talent lists for each species and variant. You bring your own:

1. Convert a rulebook PDF you own to JSON with any PDF to JSON tool (2-space indentation is fine).
2. Use the upload button and pick the file.
3. Review what it found, then press **Save all**.

The reader parses the file on your own device. Results can contain mistakes, so check them against your book.

You can also upload a plain JSON list of species (name, baseStats, skills, talents) to add your own variants.

### Backup

Use the backup button to save your character and everything you loaded in one file. Upload that file to restore it. It contains book content you loaded, so keep it to yourself and do not publish it.

## Please do not

Do not upload converted books, backup files or PDFs to this repository. They are copies of copyrighted books.

## Licence

MIT. See `LICENSE`.
