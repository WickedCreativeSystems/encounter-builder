# Encounter Builder

Plan tabletop fights in an Obsidian note. List the party and the monsters, and the block adds up the XP against the 5E encounter budget (low, moderate or high) or Pathfinder 2e's (trivial to extreme). When it looks right, **Start fight** hands it to [Quick Initiative](https://github.com/walkertbrown/quick-initiative).

![Encounter Builder in a note: the XP bar, the creatures with their CR, and the note's text beside it](docs/demo.png)

**Try it in your browser** before installing: https://bulkhead.bananafest-destiny.com/press/encounter-builder/ runs the real plugin code over a sample note.

## Build an encounter

Write an `encounter-builder` block, one line per character or creature:

````
```encounter-builder
party 4x level 3
3x Goblin Warrior
Bugbear Warrior
Ogre cr 2
```
````

Switch to reading view (or live preview) and the block shows:

- the total XP, with a bar marked at the Low, Moderate and High budgets for this party
- each creature with its CR and XP, and **−** / **+** buttons that change the count in the note
- an add box: type `2x Wolf` or `Troll cr 5` and press Enter; it suggests the 329 SRD monsters as you type
- notes when something looks risky (below)
- **Start fight**, which writes an `initiative` block under the encounter

The command **Insert encounter** drops a starter block at the cursor.

## The party

| Write | Meaning |
| --- | --- |
| `party 4x level 3` | four characters of level 3 |
| `Aria level 4` | one character; any line with a level is a character |
| `Borin player hp 44 ac 18` | a character with no level counts as level 1 |

Mixed levels are fine: each character adds their own budget. Set a **Default party** in settings and you can leave the party out of each encounter.

## Creatures

| Write | Meaning |
| --- | --- |
| `3x Goblin Warrior` | that many; a monster from the SRD 5.2.1 needs only its name |
| `3x [[Goblin Warrior]]` or `x3` | that many, CR read from the linked note |
| `Ogre cr 2` | CR on the line |
| `Bandit captain xp 450` | XP on the line, for creatures from other games |
| `hp 59 ac 11 init +2` | passed on to Quick Initiative |

A linked note gives its CR from a `cr` field in its frontmatter, the way Fantasy Statblocks writes it (`cr: 1/4`, `cr: 0.25` and `cr: 2` all work). Creatures kept only in Fantasy Statblocks' own bestiary (not as notes) are not read; add `cr` to the line.

### The SRD monsters

The 329 monsters of the SRD 5.2.1 are built in, by name: `Owlbear`, `2x Goblin Warrior`, `Adult Red Dragon`. Plurals work too (`3x Wolves`). Hover a creature's CR to see its type, AC and HP. **Start fight** passes their HP, AC and initiative on to Quick Initiative, so a fight against SRD monsters needs no notes at all.

Only the name, CR, size, type, AC, HP and initiative are kept, not the stat blocks. Your own numbers come first: a `cr` or `xp` on the line, or a linked note with a `cr`, is used instead of the SRD's.

## The budget

The XP budget per character and the XP for each CR come from the encounter-building rules in the SRD 5.2.1, the 2024 version of the rules:

- **Low**, **Moderate** and **High** are the budget for that difficulty, added up over the party.
- An encounter is the lowest difficulty whose budget its XP fits in. Past High it reads **Over high**.
- There is no multiplier for the number of creatures in these rules. Instead the block warns when a fight has more than two creatures per character, a creature whose CR is above the party's level, more than three different stat blocks, or a crowd of CR 0 creatures.

Turn the warnings off in settings if you know what you're doing.

## Pathfinder 2e

Put a `system pf2e` line in the block, or set **Rules** to Pathfinder 2e in settings for every block (a block can still say `system 5e`).

````
```encounter-builder
system pf2e
party 4x level 3
2x [[Goblin Warrior]] level -1
Bugbear boss level 2
Ogre level 3
```
````

In Pathfinder a level on a line is the creature's level. Characters are the `party` line, or lines marked `pc` (`Aria level 3 pc`). A linked note gives its level from a `level` field in its frontmatter.

The math is GM Core's (pages 75 and 76):

- A creature is worth XP by its level against the party level: 10 at four below, 40 at the party level, 160 at four above.
- The budget for four characters is **Trivial** 40, **Low** 60, **Moderate** 80, **Severe** 120 and **Extreme** 160. Each character more or fewer moves each one by its character adjustment (10, 20, 20, 30, 40), so five characters get 50, 80, 100, 150 and 200.
- A creature more than four levels from the party is off the table and counts nothing; the block says so. Give it an `xp` to count it. Hazards take an `xp` too (`Spiked pit xp 15`).
- If the characters are different levels, the party level is their average, rounded down, and the block says which it used.

The Pathfinder numbers come from Pathfinder GM Core by Paizo, under the ORC License. Encounter Builder isn't made or endorsed by Paizo.

## Start fight

Press **Start fight** and an `initiative` block appears under the encounter with everyone in it. Characters are marked `player`; levels, CR and XP are left out. With Quick Initiative installed it turns into a tracker, ready to roll. Without it, it's a plain list you can copy anywhere.

## Privacy

Encounter Builder does not use the network, has no accounts, collects nothing and sends nothing. It only edits the `encounter-builder` block it is drawing, and adds the `initiative` block when you press Start fight.

## Install

From Obsidian: open Settings → Community plugins. A new vault starts in Restricted mode, with no Browse button: press **Exit Restricted mode** (not **Turn on and reload**, which turns Restricted mode back on). Then press **Browse**, search "Encounter Builder", press **Install**, then **Enable**.

By hand: download `main.js`, `manifest.json` and `styles.css` from [the latest release](https://github.com/WickedCreativeSystems/encounter-builder/releases/latest) into `<your vault>/.obsidian/plugins/encounter-builder/`. Make the `plugins` and `encounter-builder` folders if they aren't there. `.obsidian` is a hidden folder, so turn on hidden files in your file manager to see it. Then open Settings → Community plugins, press **Exit Restricted mode** if it shows, press the reload button (the circular-arrow icon) next to Installed plugins, and switch Encounter Builder on.

## Also from this maker

- [Mapsmith](https://github.com/walkertbrown/mapsmith): towns, dungeons and ships drawn from a seed right in your note, with numbered places you can click for a name, a hook and a note. Press **Explore** to walk a dungeon room by room. Free, with a $6 Pro save that brings any map into Foundry, Atlas VTT or Roll20 with its walls and doors (walls in Roll20 need a paid Roll20 plan).
- [Quick Initiative](https://github.com/walkertbrown/quick-initiative): a light initiative tracker that keeps the fight as text in the note.
- [Session Log](https://github.com/walkertbrown/session-log): a quick log for game night. With Quick Initiative, fights log themselves.
- [Dice Tray](https://github.com/walkertbrown/dice-tray): rolls dice, random tables and note sections inline, and reads Dice Roller's `dice:` syntax.
- [Tabletop Clocks](https://github.com/walkertbrown/tabletop-clocks): segmented clocks for danger, plans and factions, ticked with a click and kept as text in the note.

## Source

https://github.com/walkertbrown/encounter-builder

## On your players' phones

[DM Screen](https://github.com/walkertbrown/dm-screen), from the same maker, shows the fight on your players' phones once you start it: the turn order, hit points and conditions, with a battle map beside it. They open a link or a QR code in any phone browser, with nothing to install. DM Screen is paid ($12 once, [on itch.io](https://bulkhead.bananafest-destiny.com/go/dm-screen/encounter-builder-readme)) with a free one-hour trial. Encounter Builder stays free.

## Playing alone

[Solo Oracle](https://github.com/walkertbrown/solo-oracle), from the same maker, is for games with no GM: ask it yes or no, frame scenes, keep threads and people, and roll on your own tables, with every answer written into the note. It's free.

## Build

```
npm install
npm test
npm run build
```

MIT licensed. 5E compatible.

This work includes material from the System Reference Document 5.2.1 ("SRD 5.2.1") by Wizards of the Coast LLC, available at https://www.dndbeyond.com/srd. The SRD 5.2.1 is licensed under the Creative Commons Attribution 4.0 International License, available at https://creativecommons.org/licenses/by/4.0/legalcode.

## All four paid tools for $20

[The Tabletop Toolkit](https://bulkhead.bananafest-destiny.com/go/bundle/encounter-builder) on itch has DM Screen, Mapsmith Pro, Solo Oracle Pro and Bulkhead (a starship deck-plan maker). Bought one by one they cost $36. Together they are $20 until 1 January.

The plugin's settings tab shows the same link, as one fixed line at the bottom. It is part of the plugin, loads nothing from the internet, and only opens the page if you click it (the click goes through our site, which counts it).
