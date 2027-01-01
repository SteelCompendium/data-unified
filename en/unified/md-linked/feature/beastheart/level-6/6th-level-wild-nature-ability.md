---
class: beastheart
effects:
    - effect: Your [wild nature](../level-1/wild-nature.md) grants your choice of one of two [heroic abilities](../../../rule/general/heroic-ability.md).
    - effect: |-
        ##### 6th-Level Guardian Abilities

        Choose one of the following abilities.
    - effect: |-
        ##### 6th-Level Prowler Abilities

        Choose one of the following abilities.
    - effect: |-
        ##### 6th-Level Punisher Abilities

        Choose one of the following abilities.
    - effect: |-
        ##### 6th-Level Spark Abilities

        Choose one of the following abilities.
level: "6"
name: 6th-Level Wild Nature Ability
scc: mcdm.beastheart.v1/feature.beastheart.level-6/6th-level-wild-nature-ability
type: feature
---

Your [wild nature](../level-1/wild-nature.md) grants your choice of one of two [heroic abilities](../../../rule/general/heroic-ability.md).

### 6th-Level Guardian Abilities

Choose one of the following abilities.

### Sic 'Em! {data-scc="mcdm.beastheart.v1/feature.ability.beastheart.level-6/sic-em" data-cost="9 Ferocity" data-subclass="guardian"}

*Your companion rushes forward to protect you from a dangerous foe.*

| **Charge, Companion, [Melee](../../../rule/combat/melee.md), [Strike](../../../rule/combat/strike.md), Weapon** | **[Main action](../../../rule/combat/turn.md)** |
|----------------------------------------------|----------------:|
| **📏 [Melee](../../../rule/combat/melee.md) 1**                               | **🎯 One creature** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Might](../../../rule/character/might.md):**

- **≤11:** 11 + M damage; [taunted](../../../condition/taunted.md) (save ends); M < WEAK [prone](../../../condition/prone.md)
- **12-16:** 16 + M damage; [taunted](../../../condition/taunted.md) (save ends); M < AVERAGE [prone](../../../condition/prone.md)
- **17+:** 21 + M damage; [taunted](../../../condition/taunted.md) (save ends); M < STRONG [prone](../../../condition/prone.md) and can't stand ([EoT](../../../rule/combat/end-of-turn.md))

**Spend 2 Ferocity:** Your companion can use this ability as a [triggered action](../../../rule/combat/triggered-action.md) against an enemy who damages you.

### Stare Down {data-scc="mcdm.beastheart.v1/feature.ability.beastheart.level-6/stare-down" data-cost="9 Ferocity" data-subclass="guardian"}

*Your companion locks eyes with an enemy, imposing their will upon the enemy and daring them to move a muscle.*

| **Companion, Magic, [Ranged](../../../rule/combat/ranged.md)** |        **[Maneuver](../../../rule/combat/turn.md)** |
|------------------------------|--------------------:|
| **📏 [Ranged](../../../rule/combat/ranged.md) 5**              | **🎯 One creature** |

**Effect:** The first time the target uses a move action, main action, maneuver, or [triggered action](../../../rule/combat/triggered-action.md) before the start of your next [turn](../../../rule/combat/turn.md), your companion makes the following [power roll](../../../rule/dice/power-roll.md) before the target acts. If the target hasn't acted before the start of your next [turn](../../../rule/combat/turn.md), they are [frightened](../../../condition/frightened.md) of your companion (save ends).

**[Power Roll](../../../rule/dice/power-roll.md) + [Intuition](../../../rule/character/intuition.md):**

- **≤11:** 9 + I psychic damage; I < WEAK [weakened](../../../condition/weakened.md) (save ends)
- **12-16:** 13 + I psychic damage; I < AVERAGE [weakened](../../../condition/weakened.md) (save ends)
- **17+:** 18 + I psychic damage; I < STRONG [weakened](../../../condition/weakened.md) (save ends)

### 6th-Level Prowler Abilities

Choose one of the following abilities.

### Soft Underbelly {data-scc="mcdm.beastheart.v1/feature.ability.beastheart.level-6/soft-underbelly" data-cost="9 Ferocity" data-subclass="prowler"}

*Your companion ducks under your enemy's guard and rakes open their soft vitals, leaving them vulnerable.*

| **Companion, [Melee](../../../rule/combat/melee.md), [Strike](../../../rule/combat/strike.md), Weapon** | **[Main action](../../../rule/combat/turn.md)** |
|--------------------------------------|----------------:|
| **📏 [Melee](../../../rule/combat/melee.md) 2**                       | **🎯 One creature** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Might](../../../rule/character/might.md):**

- **≤11:** 10 + M damage; A < WEAK [bleeding](../../../condition/bleeding.md) (save ends)
- **12-16:** 15 + M damage; A < AVERAGE [bleeding](../../../condition/bleeding.md) (save ends)
- **17+:** 20 + M damage; A < STRONG [bleeding](../../../condition/bleeding.md) (save ends)

**Effect:** While [bleeding](../../../condition/bleeding.md) this way, the target has [damage weakness](../../../rule/damage/damage-weakness.md) 5.

### Wraith Heart {data-scc="mcdm.beastheart.v1/feature.ability.beastheart.level-6/wraith-heart" data-cost="9 Ferocity" data-subclass="prowler"}

*You and your companion become soul-freezing wraiths.*

| **Magic**   |    **[Move](../../../rule/combat/turn.md)** |
|-------------|------------:|
| **📏 Self** | **🎯 Self** |

**Effect:** You and your companion [shift](../../../movement/shifting.md) up to your [speeds](../../../rule/character/speed.md). During this movement, you are both invisible, can move through enemies and objects, and ignore [difficult terrain](../../../movement/difficult-terrain.md). You each deal corruption damage equal to your own [Intuition](../../../rule/character/intuition.md) score to each enemy you pass through during this movement. You can both damage each enemy once this way.

### 6th-Level Punisher Abilities

Choose one of the following abilities.

### Lead the Pack {data-scc="mcdm.beastheart.v1/feature.ability.beastheart.level-6/lead-the-pack" data-cost="9 Ferocity" data-subclass="punisher"}

*Roaring like wild beasts, your companion and your allies rush toward the foe.*

| **Companion** |   **[Maneuver](../../../rule/combat/turn.md)** |
|---------------|---------------:|
| **📏 Self**   | **🎯 Self**    |

**Effect:** Your companion [shifts](../../../movement/shifting.md) up to their [speed](../../../rule/character/speed.md) and can make a [melee](../../../rule/combat/melee.md) [free strike](../../common/main-actions/free-strike.md). As a free [triggered action](../../../rule/combat/triggered-action.md), you and up to 10 allies within 10 squares of your companion's starting position can [shift](../../../movement/shifting.md) up to their [speed](../../../rule/character/speed.md) and make [free strikes](../../common/main-actions/free-strike.md).

### Rolling Thunder {data-scc="mcdm.beastheart.v1/feature.ability.beastheart.level-6/rolling-thunder" data-cost="9 Ferocity" data-subclass="punisher"}

*The rumble of your companion's dash is a rolling thunderclap, their impact an earthquake.*

| **Companion, Magic, [Melee](../../../rule/combat/melee.md), [Strike](../../../rule/combat/strike.md)** | **[Main action](../../../rule/combat/turn.md)** |
|-------------------------------------|----------------:|
| **📏 Self**                         | **🎯 Self**     |

**Effect:** Your companion [shifts](../../../movement/shifting.md) up to their [speed](../../../rule/character/speed.md) and makes one [power roll](../../../rule/dice/power-roll.md) that targets each enemy they come [adjacent](../../../rule/combat/adjacent.md) to during the [shift](../../../movement/shifting.md). If your companion targets only one enemy with this ability, the [power roll](../../../rule/dice/power-roll.md) gains an [edge](../../../rule/dice/edge.md).

**[Power Roll](../../../rule/dice/power-roll.md) + [Might](../../../rule/character/might.md):**

- **≤11:** 9 sonic damage; M < WEAK [prone](../../../condition/prone.md)
- **12-16:** 13 sonic damage; M < AVERAGE [prone](../../../condition/prone.md)
- **17+:** 18 sonic damage; M < STRONG [prone](../../../condition/prone.md)

**Spend 2 Ferocity:** You can move up to your [speed](../../../rule/character/speed.md). The [power roll](../../../rule/dice/power-roll.md) also targets each enemy you come [adjacent](../../../rule/combat/adjacent.md) to during the move.

### 6th-Level Spark Abilities

Choose one of the following abilities.

### Elements Unleashed {data-scc="mcdm.beastheart.v1/feature.ability.beastheart.level-6/elements-unleashed" data-cost="9 Ferocity" data-subclass="spark"}

*Your companion's body becomes a bank of glowing coals, a web of arcing lightning, a cloud of rumbling thunder, or a flurry of dancing ice crystals.*

| **Companion, Magic** | **[Maneuver](../../../rule/combat/turn.md)** |
|----------------------|-------------:|
| **📏 Self**          | **🎯 Self**  |

**Effect:** Your companion transforms into a creature made of elemental energy. Choose a [damage type](../../../rule/damage/damage-type.md) from cold, fire, lightning, or sonic damage. While transformed, your companion gains the following benefits:

- Your companion can [fly](../../../movement/fly.md). If they could already [fly](../../../movement/fly.md), they gain a +2 [bonus](../../../rule/dice/bonuses-and-penalties.md) to [speed](../../../rule/character/speed.md).
- When your companion enters another creature's space for the first time on a [turn](../../../rule/combat/turn.md) or damages a creature with a [strike](../../../rule/combat/strike.md), your companion deals 5 damage of the chosen type to the creature.
- Your companion has immunity all to the chosen [damage type](../../../rule/damage/damage-type.md) and immunity 5 to all other damage.

Your companion's transformation lasts until the start of your next [turn](../../../rule/combat/turn.md). At the start of each of your [turns](../../../rule/combat/turn.md), you can spend 3 ferocity to extend the transformation's duration for one [turn](../../../rule/combat/turn.md). When you do so, you can change the chosen [damage type](../../../rule/damage/damage-type.md).

**Spend 2 Ferocity:** You also transform.

### Killing Frost {data-scc="mcdm.beastheart.v1/feature.ability.beastheart.level-6/killing-frost" data-cost="9 Ferocity" data-subclass="spark"}

*Black frost freezes boots to the floor and creeps up trapped victims until they're completely encased in ice.*

| **Area, Companion, Magic** |              **[Main action](../../../rule/combat/turn.md)** |
|----------------------------|-----------------------------:|
| **📏 5 [cube](../../../rule/combat/cube.md) within 1**     | **🎯 Each enemy in the area** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Might](../../../rule/character/might.md):**

- **≤11:** 5 cold damage; I < WEAK [restrained](../../../condition/restrained.md) (save ends)
- **12-16:** 7 cold damage; I < AVERAGE [restrained](../../../condition/restrained.md) (save ends)
- **17+:** 12 cold damage; I < STRONG [restrained](../../../condition/restrained.md) (save ends)

**Effect:** While [restrained](../../../condition/restrained.md) this way, a creature takes 5 cold damage at the start of each of your [turns](../../../rule/combat/turn.md). A creature killed by this ability becomes an ice statue and their space is [difficult terrain](../../../movement/difficult-terrain.md).
