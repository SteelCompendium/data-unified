---
class: "null"
effects:
    - effect: Choose one [heroic ability](../../../rule/general/heroic-ability.md) from the following options, each of which costs 9 discipline to use.
level: "5"
name: 9-Discipline Ability
scc: mcdm.heroes.v1/feature.null.level-5/9-discipline-ability
type: feature
---

Choose one [heroic ability](../../../rule/general/heroic-ability.md) from the following options, each of which costs 9 discipline to use.

## Anticipating Strike {data-scc="mcdm.heroes.v1/feature.ability.null.level-5/anticipating-strike" data-cost="9 Discipline" data-subtype="triggered"}


*You suddenly strike an enemy, then grab them in a psionically enhanced grip.*

| **[Melee](../../../rule/combat/melee.md), Psionic, [Strike](../../../rule/combat/strike.md), Weapon** |  **Free [triggered](../../../rule/combat/triggered-action.md)** |
|------------------------------------|--------------------:|
| **📏 [Melee](../../../rule/combat/melee.md) 1**                     | **🎯 One creature** |

**Trigger:** The target moves or uses a main action.

**[Power Roll](../../../rule/dice/power-roll.md) + [Agility](../../../rule/character/agility.md):**

- **≤11:** 7 + A damage; I < WEAK, [restrained](../../../condition/restrained.md) (save ends)
- **12-16:** 10 + A damage; I < AVERAGE, [restrained](../../../condition/restrained.md) (save ends)
- **17+:** 13 + A damage; I < STRONG, [restrained](../../../condition/restrained.md) (save ends)

**Effect:** This [strike](../../../rule/combat/strike.md) resolves before the triggering movement or main action.

## Iron Grip {data-scc="mcdm.heroes.v1/feature.ability.null.level-5/iron-grip" data-cost="9 Discipline"}


*You grab the target with [supernatural](../../../rule/general/supernatural.md) force.*

| **[Melee](../../../rule/combat/melee.md), Psionic, [Strike](../../../rule/combat/strike.md), Weapon** |     **[Main action](../../../rule/combat/turn.md)** |
|------------------------------------|--------------------:|
| **📏 [Melee](../../../rule/combat/melee.md) 1**                     | **🎯 One creature** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Agility](../../../rule/character/agility.md):**

- **≤11:** 10 + A damage; A < WEAK, [grabbed](../../../condition/grabbed.md)
- **12-16:** 14 + A damage; A < AVERAGE, [grabbed](../../../condition/grabbed.md)
- **17+:** 18 + A damage; A < STRONG, [grabbed](../../../condition/grabbed.md)

**Effect:** While [grabbed](../../../condition/grabbed.md) this way, the target takes a [bane](../../../rule/dice/bane.md) on the [Escape Grab](../../common/maneuvers/escape-grab.md) maneuver. Each time they use that maneuver, they take damage equal to twice your [Agility](../../../rule/character/agility.md) score.

## Phase Leap {data-scc="mcdm.heroes.v1/feature.ability.null.level-5/phase-leap" data-cost="9 Discipline"}


*You leap beyond reality, leaving an afterimage of yourself.*

| **Psionic** |    **[Move](../../../rule/combat/turn.md)** |
|-------------|------------:|
| **📏 Self** | **🎯 Self** |

**Effect:** You jump up to your [speed](../../../rule/character/speed.md) without provoking [opportunity attacks](../../../rule/combat/opportunity-attack.md). Until the end of your next [turn](../../../rule/combat/turn.md), a static afterimage of you remains in the space you left, and any enemy [adjacent](../../../rule/combat/adjacent.md) to your afterimage takes a [bane](../../../rule/dice/bane.md) on [ability rolls](../../../rule/dice/ability-roll.md). You can use your abilities from your own space or from the space of your afterimage as if you were still there. Additionally, if your [Null Field](../level-1/null-field.md) ability is active, your afterimage also projects the [aura](../../../rule/combat/aura.md) from that ability, which you control as if you were in the afterimage's space.

## Synaptic Reset {data-scc="mcdm.heroes.v1/feature.ability.null.level-5/synaptic-reset" data-cost="9 Discipline"}


*You expand your nullifying power to mitigate harmful effects.*

| **Area, Psionic** |                          **[Maneuver](../../../rule/combat/turn.md)** |
|-------------------|--------------------------------------:|
| **📏 3 [burst](../../../rule/combat/burst.md)**    | **🎯 Self and each ally in the area** |

**Effect:** Each target can end any [conditions](../../../rule/combat/condition.md) or effects on themself, and gains 5 [temporary Stamina](../../../rule/health/temporary-stamina.md) for each [condition](../../../rule/combat/condition.md) or effect removed.
