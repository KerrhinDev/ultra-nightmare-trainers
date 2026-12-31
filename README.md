![Ultra Nightmare Trainers](https://coreshield.cc/img/curse/trainers/01-cover.jpg)

**English** · [Italiano](README.it.md)

# Ultra Nightmare Trainers

Cobblemon trainers that think before they move. Every turn they weigh each move and each switch against your best answers, several turns ahead, in single and double battles.

Only the server needs it: players install nothing. In single player, put it in your own game.

## They know your team

From the first turn the trainer knows all your Pokémon, their moves and their items, including the ones you haven't shown yet. We did this on purpose: it's meant to be a nightmare, not a fair match. No setting turns it off.

## What they do

- In double battles they plan the turn for both Pokémon together.
- They use Mega Evolution, Terastallization, Dynamax and Z-moves when they pay off and the battle allows them: Terastallization under generation 9 rules, Dynamax wherever the battle offers it.
- Trainers who have a bag, like those from [Radical Cobblemon Trainers](https://www.curseforge.com/minecraft/mc-mods/rctmod), use its potions when it's worth the turn.
- Every Cobblemon trainer gets this, with nothing to set up. Pokémon and moves from other addons are taken into account.
- Teams don't change: Pokémon, levels, moves and items are the ones the trainer's author chose, and damage follows the usual rules. Wild Pokémon stay as they are.
- If something goes wrong, the trainer's original AI takes that turn.

## In our tests

119 battles won out of 120 in the real game against Cobblemon’s own trainer AI at its highest level. Both sides used competitive teams picked at random from the same list.

## Settings

They are in `config/ultra-nightmare-trainers.json`. After a change, type `/ultranightmare reload`. `/ultranightmare` shows whether the mod is on, how many turns it has decided and how long the slowest one took. Both commands are for operators.

| Setting | Default | What it does |
|---|---|---|
| `enabled` | `true` | Turns the mod on or off |
| `thinkingMillisPerTurn` | `35` | How long a trainer may think each turn, from 5 to 500 milliseconds. The server waits meanwhile, so raise it with care |
| `fullDynamaxLevel` | `true` | Trainers who Dynamax do it at the highest level |
| `logDecisions` | `false` | Writes every choice to the server log, with the chances of winning the trainer saw |

## Known limits

- With several battles at once, a turn can now and then go slightly over the time limit.
- Some status moves with unusual effects, such as Metronome, Copycat and Instruct, are used only when there is nothing better.
- For moves added by other mods it looks at type, power, accuracy, category, priority and target, not at special effects. Added abilities and items are ignored.
- Revives in the bag are never used.
- In triple battles it ignores how far apart the Pokémon are. Free-for-all battles are left to the original AI.

## Download

Get it from the [releases page](https://github.com/KerrhinDev/ultra-nightmare-trainers/releases). There are two files: one for Fabric, one for NeoForge.

You need:

- Minecraft 1.21.1
- Fabric (with Fabric API) or NeoForge 21.1
- Cobblemon 1.8.0 or newer

## Reporting a problem

[Open an issue](../../issues/new/choose) or tell us on [Discord](https://discord.coreshield.cc). If the game or the server closed, attach the newest file in the `crash-reports` folder.

## License

All Rights Reserved. You can use the mod on servers and in modpacks, with credit and a link to its page. See [LICENSE](LICENSE). This repository holds the releases, the changelog and the issue tracker, not the source code.

Code and artwork were made with the help of artificial intelligence and tested in the game.

Battle data and rules come from [Pokémon Showdown](https://github.com/smogon/pokemon-showdown), by Guangcong Luo and other contributors, under the MIT license. The full text is in [LICENSE](LICENSE).

This is an unofficial fan-made addon. It is not affiliated with or endorsed by the Cobblemon team, Nintendo, Game Freak, Creatures Inc. or The Pokémon Company.
