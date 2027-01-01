---
class: conduit
effects:
    - effect: Choose one of your domains. You gain a [heroic ability](../../../rule/general/heroic-ability.md) from that domain, as shown on the 2nd-Level [Conduit](../../../class/conduit.md) Domain Abilities table.
    - effect: |-
        ###### 2nd-Level Conduit Domain Abilities Table

        | Domain     | Ability                      |
        |------------|------------------------------|
        | Creation   | [Statue of Power](../../ability/conduit/level-2/statue-of-power.md)              |
        | Death      | Reap                         |
        | Fate       | [Blessing of Fate and Destiny](../../ability/conduit/level-2/blessing-of-fate-and-destiny.md) |
        | Knowledge  | [The Gods Command You Obey](../../ability/conduit/level-2/the-gods-command-you-obey.md)    |
        | Life       | [Wellspring of Grace](../../ability/conduit/level-2/wellspring-of-grace.md)          |
        | Love       | [Our Hearts Your Strength](../../ability/conduit/level-2/our-hearts-your-strength.md)     |
        | Nature     | [Nature Judges Thee](../../ability/conduit/level-2/nature-judges-thee.md)           |
        | Protection | [Sacred Bond](../../ability/conduit/level-2/sacred-bond.md)                  |
        | Storm      | [Saint's Tempest](../../ability/conduit/level-2/saints-tempest.md)              |
        | Sun        | [Morning Light](../../ability/conduit/level-2/morning-light.md)                |
        | Trickery   | [Divine Comedy](../../ability/conduit/level-2/divine-comedy.md)                |
        | War        | [Blessing of Insight](../../ability/conduit/level-2/blessing-of-insight.md)          |
level: "2"
name: 2nd-Level Domain Ability
scc: mcdm.heroes.v1/feature.conduit.level-2/2nd-level-domain-ability
type: feature
---

Choose one of your domains. You gain a [heroic ability](../../../rule/general/heroic-ability.md) from that domain, as shown on the 2nd-Level [Conduit](../../../class/conduit.md) Domain Abilities table.

### 2nd-Level Conduit Domain Abilities Table

| Domain     | Ability                      |
|------------|------------------------------|
| Creation   | [Statue of Power](../../ability/conduit/level-2/statue-of-power.md)              |
| Death      | Reap                         |
| Fate       | [Blessing of Fate and Destiny](../../ability/conduit/level-2/blessing-of-fate-and-destiny.md) |
| Knowledge  | [The Gods Command You Obey](../../ability/conduit/level-2/the-gods-command-you-obey.md)    |
| Life       | [Wellspring of Grace](../../ability/conduit/level-2/wellspring-of-grace.md)          |
| Love       | [Our Hearts Your Strength](../../ability/conduit/level-2/our-hearts-your-strength.md)     |
| Nature     | [Nature Judges Thee](../../ability/conduit/level-2/nature-judges-thee.md)           |
| Protection | [Sacred Bond](../../ability/conduit/level-2/sacred-bond.md)                  |
| Storm      | [Saint's Tempest](../../ability/conduit/level-2/saints-tempest.md)              |
| Sun        | [Morning Light](../../ability/conduit/level-2/morning-light.md)                |
| Trickery   | [Divine Comedy](../../ability/conduit/level-2/divine-comedy.md)                |
| War        | [Blessing of Insight](../../ability/conduit/level-2/blessing-of-insight.md)          |

### Blessing of Fate and Destiny {data-scc="mcdm.heroes.v1/feature.ability.conduit.level-2/blessing-of-fate-and-destiny" data-cost="5 Piety" data-subclass="fate"}


*Your enemies suffer their fate; your allies embrace their destiny!*

| **Magic, [Ranged](../../../rule/combat/ranged.md)**  |        **[Main action](../../../rule/combat/turn.md)** |
|--------------------|-----------------------:|
| **📏 [Ranged](../../../rule/combat/ranged.md) 10**   | **🎯 Three creatures** |

**Effect:** You can target yourself instead of one creature with this ability. Choose one of the following effects, which lasts until the end of the encounter or until you are [dying](../../../rule/health/dying.md):

- Whenever a target makes a [power roll](../../../rule/dice/power-roll.md), they can roll three dice and choose which two rolls to use.
- Whenever a target makes a [power roll](../../../rule/dice/power-roll.md), they must roll three dice and use the lowest two rolls.

### Blessing of Insight {data-scc="mcdm.heroes.v1/feature.ability.conduit.level-2/blessing-of-insight" data-cost="5 Piety" data-subclass="war"}


*The gods grant insight revealing where best to strike your enemies.*

| **Magic, [Ranged](../../../rule/combat/ranged.md)**  |              **[Maneuver](../../../rule/combat/turn.md)** |
|--------------------|--------------------------:|
| **📏 [Ranged](../../../rule/combat/ranged.md) 10**   | **🎯 Self and each ally** |

**Effect:** Until the end of the encounter or until you are [dying](../../../rule/health/dying.md), each target gains 1 [surge](../../../rule/resource/surge.md) at the end of each of your [turns](../../../rule/combat/turn.md).

### Divine Comedy {data-scc="mcdm.heroes.v1/feature.ability.conduit.level-2/divine-comedy" data-cost="5 Piety" data-subclass="trickery"}


*You and your allies swap places to confound your foes.*

| **Area, Magic**  |                          **[Maneuver](../../../rule/combat/turn.md)** |
|------------------|--------------------------------------:|
| **📏 5 [burst](../../../rule/combat/burst.md)**   | **🎯 Self and each ally in the area** |

**Effect:** Each target can choose another creature in the area, then swap places with that creature. The creature they choose must be able to fit into the space they leave and vice versa.

### The Gods Command You Obey {data-scc="mcdm.heroes.v1/feature.ability.conduit.level-2/the-gods-command-you-obey" data-cost="5 Piety" data-subclass="knowledge"}


*You speak with the voice of your [saint](../../../rule/world/saint.md), commanding your enemies.*

| **Magic, [Ranged](../../../rule/combat/ranged.md), [Strike](../../../rule/combat/strike.md)** |     **[Main action](../../../rule/combat/turn.md)** |
|---------------------------|--------------------:|
| **📏 [Ranged](../../../rule/combat/ranged.md) 10**          | **🎯 One creature** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Intuition](../../../rule/character/intuition.md):**

- **≤11:** 4 + I holy damage; P < WEAK, before taking damage, the target makes a [free strike](../../common/main-actions/free-strike.md) against a target you choose
- **12-16:** 7 + I holy damage; P < AVERAGE, before taking damage, the target uses an ability of your choice and you choose any targets for that ability
- **17+:** 11 + I holy damage; P < STRONG, before taking damage, the target shifts up to their [speed](../../../rule/character/speed.md) to a location you choose, uses an ability of your choice, and you choose any targets for that ability

### Morning Light {data-scc="mcdm.heroes.v1/feature.ability.conduit.level-2/morning-light" data-cost="5 Piety" data-subclass="sun"}


*Light shines at your command, burning your foes and blessing your allies.*

| **Area, Magic**  |               **[Main action](../../../rule/combat/turn.md)** |
|------------------|------------------------------:|
| **📏 3 [burst](../../../rule/combat/burst.md)**   | **🎯 Each enemy in the area** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Intuition](../../../rule/character/intuition.md):**

- **≤11:** 4 fire damage
- **12-16:** 6 fire damage
- **17+:** 10 fire damage

**Effect:** Each ally in the area deals fire damage equal to your [Intuition](../../../rule/character/intuition.md) score with their next strike made before the end of their next [turn](../../../rule/combat/turn.md).

### Nature Judges Thee {data-scc="mcdm.heroes.v1/feature.ability.conduit.level-2/nature-judges-thee" data-cost="5 Piety" data-subclass="nature"}


*Mystical thorned vines appear at your bidding and bind your foes.*

| **Area, Magic, [Ranged](../../../rule/combat/ranged.md)**  |               **[Main action](../../../rule/combat/turn.md)** |
|--------------------------|------------------------------:|
| **📏 3 [cube](../../../rule/combat/cube.md) within 10**  | **🎯 Each enemy in the area** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Intuition](../../../rule/character/intuition.md):**

- **≤11:** 2 damage; A < WEAK, [restrained](../../../condition/restrained.md) (save ends)
- **12-16:** 3 damage; A < AVERAGE, [restrained](../../../condition/restrained.md) (save ends)
- **17+:** 7 damage; A < STRONG, [restrained](../../../condition/restrained.md) (save ends)

### Our Hearts Your Strength {data-scc="mcdm.heroes.v1/feature.ability.conduit.level-2/our-hearts-your-strength" data-cost="5 Piety" data-subclass="love"}


*An ally gains strength from their friends.*

| **Magic, [Ranged](../../../rule/combat/ranged.md)**  |             **[Maneuver](../../../rule/combat/turn.md)** |
|--------------------|-------------------------:|
| **📏 [Ranged](../../../rule/combat/ranged.md) 10**   | **🎯 Self and one ally** |

**Effect:** Until the end of the encounter or until the target is [dying](../../../rule/health/dying.md), at the start of each of the target's [turns](../../../rule/combat/turn.md), they gain a [bonus](../../../rule/dice/bonuses-and-penalties.md) to [speed](../../../rule/character/speed.md) and a [bonus](../../../rule/dice/bonuses-and-penalties.md) to [rolled damage](../../../rule/damage/rolled-damage.md) equal to the number of allies within 10 squares of them. This [bonus](../../../rule/dice/bonuses-and-penalties.md) lasts until the start of their next [turn](../../../rule/combat/turn.md).

### Reap {data-scc="mcdm.heroes.v1/feature.ability.conduit.level-2/reap" data-cost="5 Piety" data-subclass="death"}


*The gods reward those who smite their foes.*

| **Magic, [Ranged](../../../rule/combat/ranged.md)**  |     **[Maneuver](../../../rule/combat/turn.md)** |
|--------------------|-----------------:|
| **📏 [Ranged](../../../rule/combat/ranged.md) 10**   | **🎯 Each ally** |

**Effect:** Until the start of your next [turn](../../../rule/combat/turn.md), each time a target kills an enemy, they regain [Stamina](../../../rule/health/stamina.md) equal to 5 + your [Intuition](../../../rule/character/intuition.md) score.

### Sacred Bond {data-scc="mcdm.heroes.v1/feature.ability.conduit.level-2/sacred-bond" data-cost="5 Piety" data-subclass="protection"}


*You forge a divine connection between two creatures.*

| **Magic, [Ranged](../../../rule/combat/ranged.md)**  |             **[Maneuver](../../../rule/combat/turn.md)** |
|--------------------|-------------------------:|
| **📏 [Ranged](../../../rule/combat/ranged.md) 10**   | **🎯 Self and one ally** |

**Effect:** Until the end of the encounter, whenever one target takes damage, the other target can use a free [triggered action](../../../rule/combat/triggered-action.md) to take the damage instead. The original target suffers any effects associated with the damage. Additionally, whenever one target spends a [Recovery](../../../rule/health/recoveries.md), the other target can use a free [triggered action](../../../rule/combat/triggered-action.md) to spend a [Recovery](../../../rule/health/recoveries.md).

### Saint's Tempest {data-scc="mcdm.heroes.v1/feature.ability.conduit.level-2/saints-tempest" data-cost="5 Piety" data-subclass="storm"}


*A raging storm appears, striking your foes with lightning and throwing them around with wind.*

| **Area, Magic, [Ranged](../../../rule/combat/ranged.md)**  |               **[Main action](../../../rule/combat/turn.md)** |
|--------------------------|------------------------------:|
| **📏 3 [cube](../../../rule/combat/cube.md) within 10**  | **🎯 Each enemy in the area** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Intuition](../../../rule/character/intuition.md):**

- **≤11:** 2 lightning damage; vertical [slide](../../../movement/forced-movement.md) 1
- **12-16:** 5 lightning damage; vertical [slide](../../../movement/forced-movement.md) 2
- **17+:** 7 lightning damage; vertical [slide](../../../movement/forced-movement.md) 3

### Statue of Power {data-scc="mcdm.heroes.v1/feature.ability.conduit.level-2/statue-of-power" data-cost="5 Piety" data-subclass="creation"}


*A marble statue of your deity rises from the earth.*

| **Magic, [Ranged](../../../rule/combat/ranged.md)**  |   **[Maneuver](../../../rule/combat/turn.md)** |
|--------------------|---------------:|
| **📏 [Ranged](../../../rule/combat/ranged.md) 10**   | **🎯 Special** |

**Effect:** A [size](../../../rule/character/size.md) 2 statue rises out of the ground in an unoccupied space within [distance](../../../rule/combat/distance.md) and lasts until the end of the encounter. While within 3 squares of the statue, you gain 1 [surge](../../../rule/resource/surge.md) at the start of each of your [turns](../../../rule/combat/turn.md). Each ally within 3 squares of the statue gains this same benefit. The statue is destroyed if it takes 20 or more damage. It has immunity all to poison and psychic damage.

### Wellspring of Grace {data-scc="mcdm.heroes.v1/feature.ability.conduit.level-2/wellspring-of-grace" data-cost="5 Piety" data-subclass="life"}


*A holy light is emitted from your body, healing your allies.*

| **Area, Magic**  |              **[Main action](../../../rule/combat/turn.md)** |
|------------------|-----------------------------:|
| **📏 3 [aura](../../../rule/combat/aura.md)**    | **🎯 Each ally in the area** |

**Effect:** Until the end of the encounter or until you are [dying](../../../rule/health/dying.md), whenever a target starts their [turn](../../../rule/combat/turn.md) in the area, they can spend a [Recovery](../../../rule/health/recoveries.md).
