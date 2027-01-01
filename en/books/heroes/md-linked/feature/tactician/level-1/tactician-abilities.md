---
class: tactician
effects:
    - effect: You are a formidable combatant in your own right, but your greatest strength is the abilities you wield that let you shape control of the battlefield.
    - effect: |-
        ##### Heroic Abilities

        Your [heroic abilities](../../../rule/general/heroic-ability.md) cover a range of combat tactics, all of which require focus to use.
    - effect: |-
        ###### 3-Focus Ability

        Choose one [heroic ability](../../../rule/general/heroic-ability.md) from the following options, each of which costs 3 focus to use. (*Quick Build:* [Inspiring Strike](../../ability/tactician/level-1/inspiring-strike.md).)
level: "1"
name: Tactician Abilities
scc: mcdm.heroes.v1/feature.tactician.level-1/tactician-abilities
type: feature
---

You are a formidable combatant in your own right, but your greatest strength is the abilities you wield that let you shape control of the battlefield.

## Kit Signature Ability {data-scc="mcdm.heroes.v1/feature.tactician.level-1/kit-signature-ability"}

Each kit from your [Field Arsenal](field-arsenal.md) feature grants you a [signature ability](../../../rule/combat/signature-ability.md). [Signature abilities](../../../rule/combat/signature-ability.md) can be used at will.

## Heroic Abilities

Your [heroic abilities](../../../rule/general/heroic-ability.md) cover a range of combat tactics, all of which require focus to use.

### 3-Focus Ability

Choose one [heroic ability](../../../rule/general/heroic-ability.md) from the following options, each of which costs 3 focus to use. (*Quick Build:* [Inspiring Strike](../../ability/tactician/level-1/inspiring-strike.md).)

### Battle Cry {data-scc="mcdm.heroes.v1/feature.ability.tactician.level-1/battle-cry" data-cost="3 Focus"}


*You shout a phrase that galvanizes your team.*

| **[Ranged](../../../rule/combat/ranged.md)**       |        **[Maneuver](../../../rule/combat/turn.md)** |
|------------------|--------------------:|
| **📏 [Ranged](../../../rule/combat/ranged.md) 10** | **🎯 Three allies** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Reason](../../../rule/character/reason.md):**

- **≤11:** Each target gains 1 [surge](../../../rule/resource/surge.md).
- **12-16:** Each target gains 2 [surges](../../../rule/resource/surge.md).
- **17+:** Each target gains 3 [surges](../../../rule/resource/surge.md).

### Concussive Strike {data-scc="mcdm.heroes.v1/feature.ability.tactician.level-1/concussive-strike" data-cost="3 Focus"}


*Your precise strike leaves your foe struggling to respond.*

| **[Melee](../../../rule/combat/melee.md), [Ranged](../../../rule/combat/ranged.md), [Strike](../../../rule/combat/strike.md), Weapon** |               **[Main action](../../../rule/combat/turn.md)** |
|-----------------------------------|------------------------------:|
| **📏 [Melee](../../../rule/combat/melee.md) 1 or [ranged](../../../rule/combat/ranged.md) 5**        | **🎯 One creature or object** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Might](../../../rule/character/might.md):**

- **≤11:** 3 + M damage; M < WEAK, [dazed](../../../condition/dazed.md) (save ends)
- **12-16:** 5 + M damage; M < AVERAGE, [dazed](../../../condition/dazed.md) (save ends)
- **17+:** 8 + M damage; M < STRONG, [dazed](../../../condition/dazed.md) (save ends)

### Inspiring Strike {data-scc="mcdm.heroes.v1/feature.ability.tactician.level-1/inspiring-strike" data-cost="3 Focus"}


*Your attack gives an ally hope.*

| **[Melee](../../../rule/combat/melee.md), [Ranged](../../../rule/combat/ranged.md), [Strike](../../../rule/combat/strike.md), Weapon** |               **[Main action](../../../rule/combat/turn.md)** |
|-----------------------------------|------------------------------:|
| **📏 [Melee](../../../rule/combat/melee.md) 1 or [ranged](../../../rule/combat/ranged.md) 5**        | **🎯 One creature or object** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Might](../../../rule/character/might.md):**

- **≤11:** 3 + M damage; you or one ally within 10 squares of you can spend a [Recovery](../../../rule/health/recoveries.md)
- **12-16:** 5 + M damage; you or one ally within 10 squares of you can spend a [Recovery](../../../rule/health/recoveries.md)
- **17+:** 8 + M damage; you and one ally within 10 squares of you can spend a [Recovery](../../../rule/health/recoveries.md), and each of you gains an [edge](../../../rule/dice/edge.md) on the next [ability roll](../../../rule/dice/ability-roll.md) you make during the encounter

### Squad! Forward! {data-scc="mcdm.heroes.v1/feature.ability.tactician.level-1/squad-forward" data-cost="3 Focus"}


*On your command, you and your allies force back the enemy line.*

| **[Ranged](../../../rule/combat/ranged.md)**       |               **[Maneuver](../../../rule/combat/turn.md)** |
|------------------|---------------------------:|
| **📏 [Ranged](../../../rule/combat/ranged.md) 10** | **🎯 Self and two allies** |

**Effect:** Each target can move up to their [speed](../../../rule/character/speed.md).
