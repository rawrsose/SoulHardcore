# SoulHardcore

A hardcore soul-revival plugin for **Purpur 26.2**. When you die, you don't just respawn — your soul becomes a physical, fragile object in the world, and its fate is in someone else's hands.

## How it works

**Death isn't the end — it's a waiting room.**
When a player dies, their normal drops are stripped and replaced with a **Soul Head**: a player head tagged to that exact player. The dead player is locked into a ghost-like state — Adventure mode, invulnerable, invisible, no collision, can't pick up items, break/place blocks, interact, drop items, or use chat commands (aside from `/msg`, `/tell`, `/r`, `/reply`). This lockdown persists across relogs and server restarts.

**Two ways a Soul Head can go:**
- **Revived** — another player places the head as a block. The dead player teleports there, fully healed, back in Survival.
- **Consumed** — another player right-clicks the dropped head to eat it instead. This permanently removes that revival chance, grants the eater Resistance and Fire Resistance, and re-kills the victim if they were somehow still alive.

**The counterplay — Soulbreaker Obsidian.**
A throwable weapon (given via command) that, on hitting a soul-eater, forces them to drop every head they've consumed and strips their buffs — a way to punish soul-eaters and recover lost souls.

**Heads are hard to lose.** They can't take damage, can't despawn, survive explosions, and if they somehow end up below the world they're teleported back to spawn automatically.

## Requirements

- **Purpur 26.2** (or compatible fork)
- **Java 25** — required both to build and to run, since Purpur 26.2's API targets Java 25

## Installation

1. Download the latest `SoulHardcore-1.0.0.jar` from [Releases](../../releases) (or build it yourself — see below).
2. Drop it into your server's `/plugins` folder.
3. Restart the server.
4. Confirm it loaded — check console for `SoulHardcore enabled for Purpur 26.2.`

## Building from source

```bash
git clone https://github.com/<your-username>/SoulHardcore.git
cd SoulHardcore
./gradlew build   # or: gradle build
```

The compiled jar will be at `build/libs/SoulHardcore-1.0.0.jar`.

## Commands

| Command | Description | Permission |
|---|---|---|
| `/soulhardcore head <player>` | Manually spawn a Soul Head for a player | `soulhardcore.admin` |
| `/soulhardcore revive <player>` | Force-revive a player | `soulhardcore.admin` |
| `/soulhardcore giveobsidian [player]` | Give a Soulbreaker Obsidian | `soulhardcore.admin` |

All admin commands default to **op** only.

## Configuration

`config.yml`:

```yaml
# Number of blocks a player may walk while dead/in the special Adventure state.
dead-movement: true

# Duration of effects in seconds. 0 means permanent while the player owns eaten heads.
protection-amplifier: 0
fire-resistance: true

# Maximum distance at which a dropped head can be eaten by right-clicking it.
head-interaction-range: 6.0

# Speed of the thrown Soulbreaker obsidian projectile.
obsidian-projectile-speed: 1.7
```
