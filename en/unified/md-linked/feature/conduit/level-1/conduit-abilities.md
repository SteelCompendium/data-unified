---
class: conduit
effects:
    - effect: Your training and faith let you specialize in magic that buffs your allies, debuffs your foes, and allows you to hold your own in combat alongside your friends.
    - effect: |-
        ##### Signature Abilities

        Choose two [signature abilities](../../../rule/combat/signature-ability.md) from the following options. [Signature abilities](../../../rule/combat/signature-ability.md) can be used at will. (*Quick Build:* [Blessed Light](../../ability/conduit/level-1/blessed-light.md), [Staggering Curse](../../ability/conduit/level-1/staggering-curse.md).)
    - effect: |-
        ##### Heroic Abilities

        You make use of a number of [heroic abilities](../../../rule/general/heroic-ability.md), all of which channel piety to empower them.
    - effect: |-
        ###### 3-Piety Ability

        Choose one [heroic ability](../../../rule/general/heroic-ability.md) from the following options, each of which costs 3 piety to use. (*Quick Build:* [Violence Will Not Aid Thee](../../ability/conduit/level-1/violence-will-not-aid-thee.md).)
    - effect: |-
        ###### 5-Piety Ability

        Choose one [heroic ability](../../../rule/general/heroic-ability.md) from the following options, each of which costs 5 piety to use. (*Quick Build:* [Curse of Terror](../../ability/conduit/level-1/curse-of-terror.md).)
level: "1"
name: Conduit Abilities
scc: mcdm.heroes.v1/feature.conduit.level-1/conduit-abilities
type: feature
---

Your training and faith let you specialize in magic that buffs your allies, debuffs your foes, and allows you to hold your own in combat alongside your friends.

## Signature Abilities

Choose two [signature abilities](../../../rule/combat/signature-ability.md) from the following options. [Signature abilities](../../../rule/combat/signature-ability.md) can be used at will. (*Quick Build:* [Blessed Light](../../ability/conduit/level-1/blessed-light.md), [Staggering Curse](../../ability/conduit/level-1/staggering-curse.md).)

### Blessed Light {data-scc="mcdm.heroes.v1/feature.ability.conduit.level-1/blessed-light" data-subtype="signature"}


*Burning radiance falls upon your foe, transferring some of their energy to a nearby ally.*

| **Magic, [Ranged](../../../rule/combat/ranged.md), [Strike](../../../rule/combat/strike.md)** |               **[Main action](../../../rule/combat/turn.md)** |
|---------------------------|------------------------------:|
| **📏 [Ranged](../../../rule/combat/ranged.md) 10**          | **🎯 One creature or object** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Intuition](../../../rule/character/intuition.md):**

- **≤11:** 3 + I holy damage
- **12-16:** 5 + I holy damage
- **17+:** 8 + I holy damage

**Effect:** One ally within [distance](../../../rule/combat/distance.md) gains a number of [surges](../../../rule/resource/surge.md) equal to the [tier outcome](../../../rule/dice/tier-outcome.md) of your [power roll](../../../rule/dice/power-roll.md).

### Drain {data-scc="mcdm.heroes.v1/feature.ability.conduit.level-1/drain" data-subtype="signature"}


*You drain the energy from your target to revitalize yourself or an ally.*

| **Magic, [Melee](../../../rule/combat/melee.md), [Strike](../../../rule/combat/strike.md)** |     **[Main action](../../../rule/combat/turn.md)** |
|--------------------------|--------------------:|
| **📏 [Melee](../../../rule/combat/melee.md) 1**           | **🎯 One creature** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Intuition](../../../rule/character/intuition.md):**

- **≤11:** 2 + I corruption damage
- **12-16:** 5 + I corruption damage
- **17+:** 7 + I corruption damage

**Effect:** You or one ally within [distance](../../../rule/combat/distance.md) can spend a [Recovery](../../../rule/health/recoveries.md).

### Holy Lash {data-scc="mcdm.heroes.v1/feature.ability.conduit.level-1/holy-lash" data-subtype="signature"}


*A tendril of divine energy shoots forth to draw in your foe.*

| **Magic, [Ranged](../../../rule/combat/ranged.md), [Strike](../../../rule/combat/strike.md)**  |               **[Main action](../../../rule/combat/turn.md)** |
|----------------------------|------------------------------:|
| **📏 [Ranged](../../../rule/combat/ranged.md) 10**           | **🎯 One creature or object** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Intuition](../../../rule/character/intuition.md):**

- **≤11:** 3 + I holy damage; vertical [pull](../../../movement/forced-movement.md) 2
- **12-16:** 5 + I holy damage; vertical [pull](../../../movement/forced-movement.md) 3
- **17+:** 8 + I holy damage; vertical [pull](../../../movement/forced-movement.md) 4

### Lightfall {data-scc="mcdm.heroes.v1/feature.ability.conduit.level-1/lightfall" data-subtype="signature"}


*A rain of holy light scours your enemies and repositions your allies.*

| **Area, Magic**  |               **[Main action](../../../rule/combat/turn.md)** |
|------------------|------------------------------:|
| **📏 2 [burst](../../../rule/combat/burst.md)**   | **🎯 Each enemy in the area** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Intuition](../../../rule/character/intuition.md):**

- **≤11:** 2 holy damage
- **12-16:** 3 holy damage
- **17+:** 5 holy damage

**Effect:** You can [teleport](../../../movement/teleport.md) yourself and each ally in the area to unoccupied spaces in the area.

### Sacrificial Offer {data-scc="mcdm.heroes.v1/feature.ability.conduit.level-1/sacrificial-offer" data-subtype="signature"}


*Divine magic tears at your foe and defends a nearby friend.*

| **Magic, [Ranged](../../../rule/combat/ranged.md), [Strike](../../../rule/combat/strike.md)**  |     **[Main action](../../../rule/combat/turn.md)** |
|----------------------------|--------------------:|
| **📏 [Ranged](../../../rule/combat/ranged.md) 10**           | **🎯 One creature** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Intuition](../../../rule/character/intuition.md):**

- **≤11:** 2 + I corruption damage
- **12-16:** 4 + I corruption damage
- **17+:** 6 + I corruption damage

**Effect:** Choose yourself or one ally within [distance](../../../rule/combat/distance.md). That character can impose a [bane](../../../rule/dice/bane.md) on one [power roll](../../../rule/dice/power-roll.md) made against them before the end of their next [turn](../../../rule/combat/turn.md).

### Staggering Curse {data-scc="mcdm.heroes.v1/feature.ability.conduit.level-1/staggering-curse" data-subtype="signature"}


*A blast of judgment disorients your foe.*

| **Magic, [Melee](../../../rule/combat/melee.md), [Strike](../../../rule/combat/strike.md)**  |               **[Main action](../../../rule/combat/turn.md)** |
|---------------------------|------------------------------:|
| **📏 [Melee](../../../rule/combat/melee.md) 1**            | **🎯 One creature or object** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Intuition](../../../rule/character/intuition.md):**

- **≤11:** 3 + I holy damage; [slide](../../../movement/forced-movement.md) 1
- **12-16:** 5 + I holy damage; [slide](../../../movement/forced-movement.md) 2
- **17+:** 8 + I holy damage; [slide](../../../movement/forced-movement.md) 3

### Warrior's Prayer {data-scc="mcdm.heroes.v1/feature.ability.conduit.level-1/warriors-prayer" data-subtype="signature"}


*Your quickly uttered prayer lends aggressive divine energy to a friend engaged in [melee](../../../rule/combat/melee.md).*

| **Magic, [Ranged](../../../rule/combat/ranged.md), [Strike](../../../rule/combat/strike.md)**  |     **[Main action](../../../rule/combat/turn.md)** |
|----------------------------|--------------------:|
| **📏 [Ranged](../../../rule/combat/ranged.md) 10**           | **🎯 One creature** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Intuition](../../../rule/character/intuition.md):**

- **≤11:** 3 + I holy damage
- **12-16:** 6 + I holy damage
- **17+:** 9 + I holy damage

**Effect:** You or one ally within [distance](../../../rule/combat/distance.md) gains [temporary Stamina](../../../rule/health/temporary-stamina.md) equal to your [Intuition](../../../rule/character/intuition.md) score.

### Wither {data-scc="mcdm.heroes.v1/feature.ability.conduit.level-1/wither" data-subtype="signature"}


*A bolt of holy energy saps the life from a foe.*

| **Magic, [Ranged](../../../rule/combat/ranged.md), [Strike](../../../rule/combat/strike.md)**  |               **[Main action](../../../rule/combat/turn.md)** |
|----------------------------|------------------------------:|
| **📏 [Ranged](../../../rule/combat/ranged.md) 10**           | **🎯 One creature or object** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Intuition](../../../rule/character/intuition.md):**

- **≤11:** 3 + I corruption damage; P < WEAK, the target takes a [bane](../../../rule/dice/bane.md) on their next [power roll](../../../rule/dice/power-roll.md)
- **12-16:** 5 + I corruption damage; P < AVERAGE, the target takes a [bane](../../../rule/dice/bane.md) on their next [power roll](../../../rule/dice/power-roll.md)
- **17+:** 8 + I corruption damage; P < STRONG, the target takes a [bane](../../../rule/dice/bane.md) on their next [power roll](../../../rule/dice/power-roll.md)

## Heroic Abilities

You make use of a number of [heroic abilities](../../../rule/general/heroic-ability.md), all of which channel piety to empower them.

### 3-Piety Ability

Choose one [heroic ability](../../../rule/general/heroic-ability.md) from the following options, each of which costs 3 piety to use. (*Quick Build:* [Violence Will Not Aid Thee](../../ability/conduit/level-1/violence-will-not-aid-thee.md).)

### Call the Thunder Down {data-scc="mcdm.heroes.v1/feature.ability.conduit.level-1/call-the-thunder-down" data-cost="3 Piety"}


*You ask your [saint](../../../rule/world/saint.md) for thunder and your prayer is answered.*

| **Area, Magic, [Ranged](../../../rule/combat/ranged.md)** |               **[Main action](../../../rule/combat/turn.md)** |
|-------------------------|------------------------------:|
| **📏 3 [cube](../../../rule/combat/cube.md) within 10** | **🎯 Each enemy in the area** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Intuition](../../../rule/character/intuition.md):**

- **≤11:** 2 sonic damage; [push](../../../movement/forced-movement.md) 1
- **12-16:** 3 sonic damage; [push](../../../movement/forced-movement.md) 2
- **17+:** 5 sonic damage; [push](../../../movement/forced-movement.md) 3

**Effect:** You can [push](../../../movement/forced-movement.md) each willing ally in the area the same [distance](../../../rule/combat/distance.md), ignoring [stability](../../../rule/character/stability.md).

### Font of Wrath {data-scc="mcdm.heroes.v1/feature.ability.conduit.level-1/font-of-wrath" data-cost="3 Piety"}


*A brilliant column of holy light appears on the battlefield, striking out at nearby enemies.*

| **Magic, [Ranged](../../../rule/combat/ranged.md)**  | **[Main action](../../../rule/combat/turn.md)** |
|--------------------|----------------:|
| **📏 [Ranged](../../../rule/combat/ranged.md) 10**   |  **🎯 Special** |

**Effect:** You summon a spirit of [size](../../../rule/character/size.md) 2 who can't be harmed, and who appears in an unoccupied space within [distance](../../../rule/combat/distance.md). The spirit lasts until the end of your next [turn](../../../rule/combat/turn.md). You and your allies can move through the spirit's space, but enemies can't. Any enemy who moves within 2 squares of the spirit for the first time in a [combat round](../../../rule/combat/combat-round.md) or starts their turn there takes holy damage equal to your [Intuition](../../../rule/character/intuition.md) score.

### Judgment's Hammer {data-scc="mcdm.heroes.v1/feature.ability.conduit.level-1/judgments-hammer" data-cost="3 Piety"}


*Your divine fury is a hammer that crashes down upon the unrighteous.*

| **Magic, [Ranged](../../../rule/combat/ranged.md), [Strike](../../../rule/combat/strike.md)**  |               **[Main action](../../../rule/combat/turn.md)** |
|----------------------------|------------------------------:|
| **📏 [Ranged](../../../rule/combat/ranged.md) 10**           | **🎯 One creature or object** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Intuition](../../../rule/character/intuition.md):**

- **≤11:** 3 + I holy damage; A < WEAK, [prone](../../../condition/prone.md)
- **12-16:** 6 + I holy damage; A < AVERAGE, [prone](../../../condition/prone.md)
- **17+:** 9 + I holy damage; A < STRONG, [prone](../../../condition/prone.md) and can't stand (save ends)

### Violence Will Not Aid Thee {data-scc="mcdm.heroes.v1/feature.ability.conduit.level-1/violence-will-not-aid-thee" data-cost="3 Piety"}


*After some holy lightning, your enemy will think twice about their next attack.*

| **Magic, [Ranged](../../../rule/combat/ranged.md), [Strike](../../../rule/combat/strike.md)**  |     **[Main action](../../../rule/combat/turn.md)** |
|----------------------------|--------------------:|
| **📏 [Ranged](../../../rule/combat/ranged.md) 10**           | **🎯 One creature** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Intuition](../../../rule/character/intuition.md):**

- **≤11:** 3 + I lightning damage
- **12-16:** 6 + I lightning damage
- **17+:** 9 + I lightning damage

**Effect:** The first time on a [turn](../../../rule/combat/turn.md) that the target deals damage to another creature, the target of this ability takes 1d10 lightning damage (save ends).

### 5-Piety Ability

Choose one [heroic ability](../../../rule/general/heroic-ability.md) from the following options, each of which costs 5 piety to use. (*Quick Build:* [Curse of Terror](../../ability/conduit/level-1/curse-of-terror.md).)

### Corruption's Curse {data-scc="mcdm.heroes.v1/feature.ability.conduit.level-1/corruptions-curse" data-cost="5 Piety"}


*Cursed by you, your enemy takes more damage from your allies.*

| **Magic, [Ranged](../../../rule/combat/ranged.md), [Strike](../../../rule/combat/strike.md)**  |               **[Main action](../../../rule/combat/turn.md)** |
|----------------------------|------------------------------:|
| **📏 [Ranged](../../../rule/combat/ranged.md) 10**           | **🎯 One creature or object** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Intuition](../../../rule/character/intuition.md):**

- **≤11:** 3 + I corruption damage; M < WEAK, [damage weakness](../../../rule/damage/damage-weakness.md) 5 (save ends)
- **12-16:** 6 + I corruption damage; M < AVERAGE, [damage weakness](../../../rule/damage/damage-weakness.md) 5 (save ends)
- **17+:** 9 + I corruption damage; M < STRONG, [damage weakness](../../../rule/damage/damage-weakness.md) 5 (save ends)

### Curse of Terror {data-scc="mcdm.heroes.v1/feature.ability.conduit.level-1/curse-of-terror" data-cost="5 Piety"}


*Fear of divine judgment overwhelms your foe.*

| **Magic, [Ranged](../../../rule/combat/ranged.md), [Strike](../../../rule/combat/strike.md)**  |                      **[Main action](../../../rule/combat/turn.md)** |
|----------------------------|-------------------------------------:|
| **📏 [Ranged](../../../rule/combat/ranged.md) 10**           |                  **🎯 One creature** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Intuition](../../../rule/character/intuition.md):**

- **≤11:** 6 + I holy damage; I < WEAK, [frightened](../../../condition/frightened.md) (save ends)
- **12-16:** 9 + I holy damage; I < AVERAGE, [frightened](../../../condition/frightened.md) (save ends)
- **17+:** 13 + I holy damage; I < STRONG, [frightened](../../../condition/frightened.md) (save ends)

### Faith Is Our Armor {data-scc="mcdm.heroes.v1/feature.ability.conduit.level-1/faith-is-our-armor" data-cost="5 Piety"}


*The heroes' armor glows with golden light, granting divine protection.*

| **Magic, [Ranged](../../../rule/combat/ranged.md)**        |       **[Maneuver](../../../rule/combat/turn.md)** |
|--------------------------|-------------------:|
| **📏 [Ranged](../../../rule/combat/ranged.md) 10**         | **🎯 Four allies** |

**Effect:** You can target yourself instead of one ally with this ability.

**[Power Roll](../../../rule/dice/power-roll.md) + [Intuition](../../../rule/character/intuition.md):**

- **≤11:** The target gains 5 [temporary Stamina](../../../rule/health/temporary-stamina.md).
- **12-16:** The target gains 10 [temporary Stamina](../../../rule/health/temporary-stamina.md).
- **17+:** The target gains 15 [temporary Stamina](../../../rule/health/temporary-stamina.md).

### Sermon of Grace {data-scc="mcdm.heroes.v1/feature.ability.conduit.level-1/sermon-of-grace" data-cost="5 Piety"}


*You inspire your allies with tales of your [saint](../../../rule/world/saint.md)'s great deeds.*

| **Area, Magic** |              **[Main action](../../../rule/combat/turn.md)** |
|-----------------|-----------------------------:|
| **📏 4 [burst](../../../rule/combat/burst.md)**  | **🎯 Each ally in the area** |

**Effect:** Each target can spend a [Recovery](../../../rule/health/recoveries.md). Additionally, each target can use a free [triggered action](../../../rule/combat/triggered-action.md) to end one effect on them that is ended by a [saving throw](../../../rule/general/saving-throw.md) or that ends at the end of their [turn](../../../rule/combat/turn.md), or to stand up if [prone](../../../condition/prone.md).
