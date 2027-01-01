---
class: fury
effects:
    - effect: Your [primordial aspect](../level-1/primordial-aspect.md) grants your choice of one of two [heroic abilities](../../../rule/general/heroic-ability.md).
    - effect: |-
        ##### 9th-Level Berserker Abilities

        Choose one of the following abilities.
    - effect: |-
        ##### 9th-Level Reaver Abilities

        Choose one of the following abilities.
    - effect: |-
        ##### 9th-Level Stormwight Abilities

        Choose one of the following abilities.
level: "9"
name: 9th-Level Aspect Ability
scc: mcdm.heroes.v1/feature.fury.level-9/9th-level-aspect-ability
type: feature
---

Your [primordial aspect](../level-1/primordial-aspect.md) grants your choice of one of two [heroic abilities](../../../rule/general/heroic-ability.md).

## 9th-Level Berserker Abilities

Choose one of the following abilities.

### Death Comes for You All! {data-scc="mcdm.heroes.v1/feature.ability.fury.level-9/death-comes-for-you-all" data-cost="11 Ferocity" data-subclass="berserker"}


*You use your weapon to create a destructive shockwave.*

| **Area, Magic, [Melee](../../../rule/combat/melee.md), Weapon** |               **[Main action](../../../rule/combat/turn.md)** |
|--------------------------------|------------------------------:|
| **📏 3 [burst](../../../rule/combat/burst.md)**                 | **🎯 Each enemy in the area** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Might](../../../rule/character/might.md):**

- **≤11:** 7 damage; [push](../../../movement/forced-movement.md) 3
- **12-16:** 10 damage; [push](../../../movement/forced-movement.md) 5
- **17+:** 15 damage; [push](../../../movement/forced-movement.md) 7

**Effect:** If this [forced movement](../../../movement/forced-movement.md) causes a target to be hurled through an object, that target takes an extra 10 damage.

### Primordial Vortex {data-scc="mcdm.heroes.v1/feature.ability.fury.level-9/primordial-vortex" data-cost="11 Ferocity" data-subclass="berserker"}


*You channel the power of the Primordial Chaos to pull foes to you.*

| **Area, Magic, [Melee](../../../rule/combat/melee.md), Weapon** |               **[Main action](../../../rule/combat/turn.md)** |
|--------------------------------|------------------------------:|
| **📏 3 [burst](../../../rule/combat/burst.md)**                 | **🎯 Each enemy in the area** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Might](../../../rule/character/might.md):**

- **≤11:** 3 damage; vertical [pull](../../../movement/forced-movement.md) 3
- **12-16:** 5 damage; vertical [pull](../../../movement/forced-movement.md) 5
- **17+:** 8 damage; vertical [pull](../../../movement/forced-movement.md) 7

**Effect:** If this [forced movement](../../../movement/forced-movement.md) causes a target to slam into you, you take no damage from the collision and the target takes the damage you would have taken.

## 9th-Level Reaver Abilities

Choose one of the following abilities.

### Primordial Bane {data-scc="mcdm.heroes.v1/feature.ability.fury.level-9/primordial-bane" data-cost="11 Ferocity" data-subclass="reaver"}


*You attune the target to be weaker to a specific element.*

| **Magic, [Melee](../../../rule/combat/melee.md), [Strike](../../../rule/combat/strike.md), Weapon** |     **[Main action](../../../rule/combat/turn.md)** |
|----------------------------------|--------------------:|
| **📏 [Melee](../../../rule/combat/melee.md) 1**                   | **🎯 One creature** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Might](../../../rule/character/might.md):**

- **≤11:** 11 + M damage
- **12-16:** 16 + M damage
- **17+:** 21 + M damage

**Effect:** Choose acid, cold, corruption, fire, lightning, poison, or sonic damage. The target loses any [damage immunity](../../../rule/damage/damage-immunity.md) to the chosen type and gains weakness 10 to the chosen type (save ends).

### Shower of Blood {data-scc="mcdm.heroes.v1/feature.ability.fury.level-9/shower-of-blood" data-cost="11 Ferocity" data-subclass="reaver"}


*You shock your foes with the brutality of your [strike](../../../rule/combat/strike.md), resetting the balance of combat.*

| **[Melee](../../../rule/combat/melee.md), [Strike](../../../rule/combat/strike.md), Weapon** |     **[Main action](../../../rule/combat/turn.md)** |
|---------------------------|--------------------:|
| **📏 [Melee](../../../rule/combat/melee.md) 1**            | **🎯 One creature** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Might](../../../rule/character/might.md):**

- **≤11:** 12 + M damage
- **12-16:** 18 + M damage
- **17+:** 24 + M damage

**Effect:** Each enemy within 5 squares of you is distracted until the end of the round. While a creature is distracted this way, they can't take [triggered actions](../../../rule/combat/triggered-action.md) or free [triggered actions](../../../rule/combat/triggered-action.md), [ability rolls](../../../rule/dice/ability-roll.md) made against them gain an [edge](../../../rule/dice/edge.md), and their [characteristic](../../../rule/character/characteristic.md) scores are considered 1 lower for the purpose of resisting [potencies](../../../rule/character/potency.md).

## 9th-Level Stormwight Abilities

Choose one of the following abilities.

### Death Rattle {data-scc="mcdm.heroes.v1/feature.ability.fury.level-9/death-rattle" data-cost="11 Ferocity" data-subclass="stormwight"}


*You unleash an otherworldly cry that rips through your enemies, killing the weakest of them.*

| **Area, Magic** |               **[Main action](../../../rule/combat/turn.md)** |
|-----------------|------------------------------:|
| **📏 3 [burst](../../../rule/combat/burst.md)**  | **🎯 Each enemy in the area** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Might](../../../rule/character/might.md):**

- **≤11:** 4 psychic damage; any target who is a minion is reduced to 0 [Stamina](../../../rule/health/stamina.md)
- **12-16:** 6 psychic damage; any target who is a minion is reduced to 0 [Stamina](../../../rule/health/stamina.md), as does one [winded](../../../rule/health/winded.md) target who is not a leader or solo creature
- **17+:** 10 psychic damage; each target who is not a leader or solo creature is [winded](../../../rule/health/winded.md); any target who is a minion is reduced to 0 [Stamina](../../../rule/health/stamina.md), as does one [winded](../../../rule/health/winded.md) target who is not a leader or solo creature

### Deluge {data-scc="mcdm.heroes.v1/feature.ability.fury.level-9/deluge" data-cost="11 Ferocity" data-subclass="stormwight"}


*You summon your [primordial storm](../stormwight-kits/primordial-storm.md).*

| **Area, Magic, [Ranged](../../../rule/combat/ranged.md)** |               **[Main action](../../../rule/combat/turn.md)** |
|-------------------------|------------------------------:|
| **📏 5 [cube](../../../rule/combat/cube.md) within 10** | **🎯 Each enemy in the area** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Might](../../../rule/character/might.md):**

- **≤11:** 7 damage
- **12-16:** 10 damage
- **17+:** 15 damage

**Effect:** This ability deals your primordial [damage type](../../../rule/damage/damage-type.md) and ignores [damage immunity](../../../rule/damage/damage-immunity.md).
