---
class: "null"
effects:
    - effect: You rely on a unique blend of martial techniques and psionic prowess to take down your foes and defend your allies.
    - effect: |-
        ##### Signature Abilities

        Choose two [signature abilities](../../../rule/combat/signature-ability.md) from the following options. [Signature abilities](../../../rule/combat/signature-ability.md) can be used at will. (*Quick Build:* [Faster Than the Eye](../../ability/null/level-1/faster-than-the-eye.md), [Inertial Step](../../ability/null/level-1/inertial-step.md).)
    - effect: |-
        ##### Heroic Abilities

        You have mastered a range of [heroic abilities](../../../rule/general/heroic-ability.md), all of them channeled through your discipline.
    - effect: |-
        ###### 3-Discipline Ability

        Choose one [heroic ability](../../../rule/general/heroic-ability.md) from the following options, each of which costs 3 discipline to use. (*Quick Build:* [Chronal Spike](../../ability/null/level-1/chronal-spike.md).)
    - effect: |-
        ###### 5-Discipline Ability

        Choose one [heroic ability](../../../rule/general/heroic-ability.md) from the following options, each of which costs 5 discipline to use. (*Quick Build:* [A Squad Unto Myself](../../ability/null/level-1/a-squad-unto-myself.md).)
level: "1"
name: Null Abilities
scc: mcdm.heroes.v1/feature.null.level-1/null-abilities
type: feature
---

You rely on a unique blend of martial techniques and psionic prowess to take down your foes and defend your allies.

## Signature Abilities

Choose two [signature abilities](../../../rule/combat/signature-ability.md) from the following options. [Signature abilities](../../../rule/combat/signature-ability.md) can be used at will. (*Quick Build:* [Faster Than the Eye](../../ability/null/level-1/faster-than-the-eye.md), [Inertial Step](../../ability/null/level-1/inertial-step.md).)

### Dance of Blows {data-scc="mcdm.heroes.v1/feature.ability.null.level-1/dance-of-blows" data-subtype="signature"}


*You strike everywhere at once, tricking an enemy into moving out of position.*

| **Area, Psionic, Weapon** |               **[Main action](../../../rule/combat/turn.md)** |
|---------------------------|------------------------------:|
| **📏 1 [burst](../../../rule/combat/burst.md)**            | **🎯 Each enemy in the area** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Agility](../../../rule/character/agility.md):**

- **≤11:** 3 damage
- **12-16:** 4 damage
- **17+:** 5 damage

**Effect:** You can [slide](../../../movement/forced-movement.md) one [adjacent](../../../rule/combat/adjacent.md) enemy up to a number of squares equal to your [Intuition](../../../rule/character/intuition.md) score.

### Faster Than the Eye {data-scc="mcdm.heroes.v1/feature.ability.null.level-1/faster-than-the-eye" data-subtype="signature"}


*You strike so quickly that your hands become a blur.*

| **[Melee](../../../rule/combat/melee.md), Psionic, [Strike](../../../rule/combat/strike.md), Weapon** |                 **[Main action](../../../rule/combat/turn.md)** |
|------------------------------------|--------------------------------:|
| **📏 [Melee](../../../rule/combat/melee.md) 1**                     | **🎯 Two creatures or objects** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Agility](../../../rule/character/agility.md):**

- **≤11:** 4 damage
- **12-16:** 5 damage
- **17+:** 7 damage

**Effect:** You can deal damage equal to your [Agility](../../../rule/character/agility.md) score to one creature or object [adjacent](../../../rule/combat/adjacent.md) to you.

### Inertial Step {data-scc="mcdm.heroes.v1/feature.ability.null.level-1/inertial-step" data-subtype="signature"}


*You flit about the battlefield and take an opportunistic strike.*

| **[Melee](../../../rule/combat/melee.md), Psionic, [Strike](../../../rule/combat/strike.md), Weapon** |               **[Main action](../../../rule/combat/turn.md)** |
|------------------------------------|------------------------------:|
| **📏 [Melee](../../../rule/combat/melee.md) 1**                     | **🎯 One creature or object** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Agility](../../../rule/character/agility.md):**

- **≤11:** 5 + A damage
- **12-16:** 7 + A damage
- **17+:** 10 + A damage

**Effect:** You can [shift](../../../movement/shifting.md) up to half your [speed](../../../rule/character/speed.md) before or after you make this [strike](../../../rule/combat/strike.md).

### Joint Lock {data-scc="mcdm.heroes.v1/feature.ability.null.level-1/joint-lock" data-subtype="signature"}


*You contort your enemy's body into a stance they struggle to escape from.*

| **[Melee](../../../rule/combat/melee.md), Psionic, [Strike](../../../rule/combat/strike.md), Weapon** |               **[Main action](../../../rule/combat/turn.md)** |
|------------------------------------|------------------------------:|
| **📏 [Melee](../../../rule/combat/melee.md) 1**                     | **🎯 One creature or object** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Agility](../../../rule/character/agility.md):**

- **≤11:** 4 + A damage; A < WEAK, [grabbed](../../../condition/grabbed.md)
- **12-16:** 7 + A damage; A < AVERAGE, [grabbed](../../../condition/grabbed.md)
- **17+:** 9 + A damage; A < STRONG, [grabbed](../../../condition/grabbed.md)

### Kinetic Strike {data-scc="mcdm.heroes.v1/feature.ability.null.level-1/kinetic-strike" data-subtype="signature"}


*Your opponent staggers. They cannot ignore you.*

| **[Melee](../../../rule/combat/melee.md), Psionic, [Strike](../../../rule/combat/strike.md), Weapon** |               **[Main action](../../../rule/combat/turn.md)** |
|------------------------------------|------------------------------:|
| **📏 [Melee](../../../rule/combat/melee.md) 1**                     | **🎯 One creature or object** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Agility](../../../rule/character/agility.md):**

- **≤11:** 4 + A damage; [taunted](../../../condition/taunted.md) ([EoT](../../../rule/combat/end-of-turn.md))
- **12-16:** 5 + A damage; [taunted](../../../condition/taunted.md) ([EoT](../../../rule/combat/end-of-turn.md)), [slide](../../../movement/forced-movement.md) 1
- **17+:** 6 + A damage; [taunted](../../../condition/taunted.md) ([EoT](../../../rule/combat/end-of-turn.md)), [slide](../../../movement/forced-movement.md) 2

### Magnetic Strike {data-scc="mcdm.heroes.v1/feature.ability.null.level-1/magnetic-strike" data-subtype="signature"}


*The force of your blow extends past the limits of your body, pulling your enemy closer.*

| **[Melee](../../../rule/combat/melee.md), Psionic, [Strike](../../../rule/combat/strike.md), Weapon** |     **[Main action](../../../rule/combat/turn.md)** |
|------------------------------------|--------------------:|
| **📏 [Melee](../../../rule/combat/melee.md) 2**                     | **🎯 One creature** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Agility](../../../rule/character/agility.md):**

- **≤11:** 5 + A psychic damage; vertical [pull](../../../movement/forced-movement.md) 1
- **12-16:** 8 + A psychic damage; vertical [pull](../../../movement/forced-movement.md) 2
- **17+:** 11 + A psychic damage; vertical [pull](../../../movement/forced-movement.md) 3

### Phase Inversion Strike {data-scc="mcdm.heroes.v1/feature.ability.null.level-1/phase-inversion-strike" data-subtype="signature"}


*You step momentarily out of phase as you pull an enemy through you.*

| **[Melee](../../../rule/combat/melee.md), Psionic, [Strike](../../../rule/combat/strike.md), Weapon** |               **[Main action](../../../rule/combat/turn.md)** |
|------------------------------------|------------------------------:|
| **📏 [Melee](../../../rule/combat/melee.md) 1**                     | **🎯 One creature or object** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Agility](../../../rule/character/agility.md):**

- **≤11:** 4 + A damage; [push](../../../movement/forced-movement.md) 2
- **12-16:** 6 + A damage; [push](../../../movement/forced-movement.md) 4
- **17+:** 8 + A damage; [push](../../../movement/forced-movement.md) 6

**Effect:** Before the [push](../../../movement/forced-movement.md) is resolved, you [teleport](../../../movement/teleport.md) the target to a square [adjacent](../../../rule/combat/adjacent.md) to you and opposite the one they started in. If the target can't be [teleported](../../../movement/teleport.md) this way, you can't [push](../../../movement/forced-movement.md) them.

### Pressure Points {data-scc="mcdm.heroes.v1/feature.ability.null.level-1/pressure-points" data-subtype="signature"}


*You strike at key nerve clusters to leave your foe staggered.*

| **[Melee](../../../rule/combat/melee.md), Psionic, [Strike](../../../rule/combat/strike.md), Weapon** |               **[Main action](../../../rule/combat/turn.md)** |
|------------------------------------|------------------------------:|
| **📏 [Melee](../../../rule/combat/melee.md) 1**                     | **🎯 One creature or object** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Agility](../../../rule/character/agility.md):**

- **≤11:** 4 + A damage; A < WEAK, [weakened](../../../condition/weakened.md) (save ends)
- **12-16:** 7 + A damage; A < AVERAGE, [weakened](../../../condition/weakened.md) (save ends)
- **17+:** 9 + A damage; A < STRONG, [weakened](../../../condition/weakened.md) (save ends)

## Heroic Abilities

You have mastered a range of [heroic abilities](../../../rule/general/heroic-ability.md), all of them channeled through your discipline.

### 3-Discipline Ability

Choose one [heroic ability](../../../rule/general/heroic-ability.md) from the following options, each of which costs 3 discipline to use. (*Quick Build:* [Chronal Spike](../../ability/null/level-1/chronal-spike.md).)

### Chronal Spike {data-scc="mcdm.heroes.v1/feature.ability.null.level-1/chronal-spike" data-cost="3 Discipline"}


*You foresee the best moment to strike, then exploit it.*

| **[Melee](../../../rule/combat/melee.md), Psionic, [Strike](../../../rule/combat/strike.md), Weapon** |               **[Main action](../../../rule/combat/turn.md)** |
|------------------------------------|------------------------------:|
| **📏 [Melee](../../../rule/combat/melee.md) 1**                     | **🎯 One creature or object** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Agility](../../../rule/character/agility.md):**

- **≤11:** 7 + A damage
- **12-16:** 10 + A damage
- **17+:** 13 + A damage

**Effect:** You can [shift](../../../movement/shifting.md) up to half your [speed](../../../rule/character/speed.md) before or after you make this [strike](../../../rule/combat/strike.md). Additionally, whenever an effect lets you make a [free strike](../../common/main-actions/free-strike.md) or use a [signature ability](../../../rule/combat/signature-ability.md), you can use this ability instead, paying its discipline cost as usual.

### Psychic Pulse {data-scc="mcdm.heroes.v1/feature.ability.null.level-1/psychic-pulse" data-cost="3 Discipline"}


*A burst of psionic energy interferes with your enemy's synapses.*

| **Area, Psionic** |                  **[Maneuver](../../../rule/combat/turn.md)** |
|-------------------|------------------------------:|
| **📏 2 [burst](../../../rule/combat/burst.md)**    | **🎯 Each enemy in the area** |

**Effect:** Each target takes psychic damage equal to twice your [Intuition](../../../rule/character/intuition.md) score. Until the start of your next [turn](../../../rule/combat/turn.md), the size of your [Null Field](null-field.md) ability increases by 1. At the end of your current [turn](../../../rule/combat/turn.md), each enemy in the area of your [Null Field](null-field.md) ability takes psychic damage equal to your [Intuition](../../../rule/character/intuition.md) score.

### Relentless Nemesis {data-scc="mcdm.heroes.v1/feature.ability.null.level-1/relentless-nemesis" data-cost="3 Discipline"}


*You strike, and for the next few moments, your enemy can't escape you.*

| **[Melee](../../../rule/combat/melee.md), Psionic, [Strike](../../../rule/combat/strike.md), Weapon** |               **[Main action](../../../rule/combat/turn.md)** |
|------------------------------------|------------------------------:|
| **📏 [Melee](../../../rule/combat/melee.md) 1**                     | **🎯 One creature or object** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Agility](../../../rule/character/agility.md):**

- **≤11:** 6 + A damage
- **12-16:** 8 + A damage
- **17+:** 12 + A damage

**Effect:** Until the start of your next [turn](../../../rule/combat/turn.md), whenever the target finishes moving or being [force moved](../../../movement/forced-movement.md), you can use a free [triggered action](../../../rule/combat/triggered-action.md) to [shift](../../../movement/shifting.md) up to your [speed](../../../rule/character/speed.md). You must end this [shift](../../../movement/shifting.md) [adjacent](../../../rule/combat/adjacent.md) to the target.

### Stunning Blow {data-scc="mcdm.heroes.v1/feature.ability.null.level-1/stunning-blow" data-cost="3 Discipline"}


*You focus your psionic technique into a concussive punch.*

| **[Melee](../../../rule/combat/melee.md), Psionic, [Strike](../../../rule/combat/strike.md), Weapon** |               **[Main action](../../../rule/combat/turn.md)** |
|------------------------------------|------------------------------:|
| **📏 [Melee](../../../rule/combat/melee.md) 1**                     | **🎯 One creature or object** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Agility](../../../rule/character/agility.md):**

- **≤11:** 4 + A damage; I < WEAK, [dazed](../../../condition/dazed.md) and [slowed](../../../condition/slowed.md) (save ends)
- **12-16:** 5 + A damage; I < AVERAGE, [dazed](../../../condition/dazed.md) and [slowed](../../../condition/slowed.md) (save ends)
- **17+:** 7 + A damage; I < STRONG, [dazed](../../../condition/dazed.md) and [slowed](../../../condition/slowed.md) (save ends)

### 5-Discipline Ability

Choose one [heroic ability](../../../rule/general/heroic-ability.md) from the following options, each of which costs 5 discipline to use. (*Quick Build:* [A Squad Unto Myself](../../ability/null/level-1/a-squad-unto-myself.md).)

### Arcane Disruptor {data-scc="mcdm.heroes.v1/feature.ability.null.level-1/arcane-disruptor" data-cost="5 Discipline"}


*Your blow reorders a foe's body, causing pain if they attempt to channel sorcery.*

| **[Melee](../../../rule/combat/melee.md), Psionic, [Strike](../../../rule/combat/strike.md), Weapon** |     **[Main action](../../../rule/combat/turn.md)** |
|------------------------------------|--------------------:|
| **📏 [Melee](../../../rule/combat/melee.md) 1**                     | **🎯 One creature** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Agility](../../../rule/character/agility.md):**

- **≤11:** 8 + **A** psychic damage; M < WEAK, [weakened](../../../condition/weakened.md) (save ends)
- **12-16:** 12 + **A** psychic damage; M < AVERAGE, [weakened](../../../condition/weakened.md) (save ends)
- **17+:** 16 + **A** psychic damage; M < STRONG, [weakened](../../../condition/weakened.md) (save ends)

**Effect:** While [weakened](../../../condition/weakened.md) this way, the target takes damage equal to your [Intuition](../../../rule/character/intuition.md) score whenever they use a [supernatural](../../../rule/general/supernatural.md) ability that costs Malice.

### Impart Force {data-scc="mcdm.heroes.v1/feature.ability.null.level-1/impart-force" data-cost="5 Discipline"}


*A single touch from you, and your enemy flies backward.*

| **[Melee](../../../rule/combat/melee.md), Psionic, [Strike](../../../rule/combat/strike.md), Weapon** |                  **[Maneuver](../../../rule/combat/turn.md)** |
|------------------------------------|------------------------------:|
| **📏 [Melee](../../../rule/combat/melee.md) 1**                     | **🎯 One creature or object** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Intuition](../../../rule/character/intuition.md):**

- **≤11:** [Push](../../../movement/forced-movement.md) 3
- **12-16:** [Push](../../../movement/forced-movement.md) 5
- **17+:** [Push](../../../movement/forced-movement.md) 7

**Effect:** An object you target must be your [size](../../../rule/character/size.md) or smaller. You gain an [edge](../../../rule/dice/edge.md) on this ability. Additionally, for each square you [push](../../../movement/forced-movement.md) the target, they take 1 psychic damage.

### Phase Strike {data-scc="mcdm.heroes.v1/feature.ability.null.level-1/phase-strike" data-cost="5 Discipline"}


*For a moment, your foe slips out of phase with this manifold.*

| **[Melee](../../../rule/combat/melee.md), Psionic, [Strike](../../../rule/combat/strike.md), Weapon** |                           **[Main action](../../../rule/combat/turn.md)** |
|------------------------------------|------------------------------------------:|
| **📏 [Melee](../../../rule/combat/melee.md) 1**                     |                       **🎯 One creature** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Agility](../../../rule/character/agility.md):**

- **≤11:** 3 + A psychic damage; I < WEAK, the target goes out of phase (save ends)
- **12-16:** 4 + A psychic damage; I < AVERAGE, the target goes out of phase (save ends)
- **17+:** 6 + A psychic damage; I < STRONG, the target goes out of phase (save ends)

**Effect:** A target who goes out of phase is [slowed](../../../condition/slowed.md), has their [stability](../../../rule/character/stability.md) reduced by 2, and can't obtain a tier 3 outcome on [ability rolls](../../../rule/dice/ability-roll.md).

### A Squad Unto Myself {data-scc="mcdm.heroes.v1/feature.ability.null.level-1/a-squad-unto-myself" data-cost="5 Discipline"}


*You move so quickly, it seems as though an army assaulted your foes.*

| **Area, Psionic, Weapon** |               **[Main action](../../../rule/combat/turn.md)** |
|---------------------------|------------------------------:|
| **📏 2 [burst](../../../rule/combat/burst.md)**            | **🎯 Each enemy in the area** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Agility](../../../rule/character/agility.md):**

- **≤11:** 6 damage
- **12-16:** 9 damage
- **17+:** 13 damage

**Effect:** You can take the [Disengage](../../common/move-actions/disengage.md) move action as a [free maneuver](../../../rule/combat/free-maneuver.md) before or after you use this ability.
