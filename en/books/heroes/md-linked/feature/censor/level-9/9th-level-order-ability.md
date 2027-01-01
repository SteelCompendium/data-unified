---
class: censor
effects:
    - effect: Your [censor order](../level-1/censor-order.md) grants your choice of one of two [heroic abilities](../../../rule/general/heroic-ability.md).
    - effect: |-
        ##### 9th-Level Exorcist Abilities

        Choose one of the following abilities.
    - effect: |-
        ##### 9th-Level Oracle Abilities

        Choose one of the following abilities.
    - effect: |-
        ##### 9th-Level Paragon Abilities

        Choose one of the following abilities.
level: "9"
name: 9th-Level Order Ability
scc: mcdm.heroes.v1/feature.censor.level-9/9th-level-order-ability
type: feature
---

Your [censor order](../level-1/censor-order.md) grants your choice of one of two [heroic abilities](../../../rule/general/heroic-ability.md).

## 9th-Level Exorcist Abilities

Choose one of the following abilities.

### Banish {data-scc="mcdm.heroes.v1/feature.ability.censor.level-9/banish" data-cost="11 Wrath" data-subclass="exorcist"}


*You sever the target's tenuous connection to the world.*

| **[Melee](../../../rule/combat/melee.md), [Strike](../../../rule/combat/strike.md), Weapon**  |     **[Main action](../../../rule/combat/turn.md)** |
|----------------------------|--------------------:|
| **📏 [Melee](../../../rule/combat/melee.md) 1**             | **🎯 One creature** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Might](../../../rule/character/might.md):**

- **≤11:** 5 + M damage; P < WEAK, the target is banished (save ends)
- **12-16:** 8 + M damage; P < AVERAGE, the target is banished (save ends)
- **17+:** 11 + M damage; P < STRONG, the target is banished (save ends)

**Effect:** This ability gains an [edge](../../../rule/dice/edge.md) against demons, [devils](../../../ancestry/devil.md), undead, and creatures not native to your current world. If you know the target's true name, this ability has a double [edge](../../../rule/dice/edge.md). While banished, the target is sent to another manifold in the timescape and removed from the encounter map. A banished target can do nothing but make [saving throws](../../../rule/general/saving-throw.md), and takes 10 holy damage each time they do so. If the target is reduced to 0 [Stamina](../../../rule/health/stamina.md) while banished, they are lost to the timescape.

### Terror Manifest {data-scc="mcdm.heroes.v1/feature.ability.censor.level-9/terror-manifest" data-cost="11 Wrath" data-subclass="exorcist"}


*"I know what you fear."*

| **Magic, [Ranged](../../../rule/combat/ranged.md), [Strike](../../../rule/combat/strike.md)**  |     **[Main action](../../../rule/combat/turn.md)** |
|----------------------------|--------------------:|
| **📏 [Ranged](../../../rule/combat/ranged.md) 10**           | **🎯 One creature** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Presence](../../../rule/character/presence.md):**

- **≤11:** 7 + P psychic damage; P < WEAK, [frightened](../../../condition/frightened.md) (save ends)
- **12-16:** 10 + P psychic damage; P < AVERAGE, [frightened](../../../condition/frightened.md) (save ends)
- **17+:** 13 + P psychic damage; P < STRONG, [frightened](../../../condition/frightened.md) (save ends)

**Effect:** While [frightened](../../../condition/frightened.md) this way, if a target who is a leader or solo creature is [winded](../../../rule/health/winded.md), they take an extra 25 psychic damage. If a target [frightened](../../../condition/frightened.md) this way is not a leader or solo creature and is [winded](../../../rule/health/winded.md), they are reduced to 0 [Stamina](../../../rule/health/stamina.md).

## 9th-Level Oracle Abilities

Choose one of the following abilities.

### Blessing and a Curse {data-scc="mcdm.heroes.v1/feature.ability.censor.level-9/blessing-and-a-curse" data-cost="11 Wrath" data-subclass="oracle" data-subtype="triggered"}


*The gods bless and damn in equal measure.*

| **Magic, [Ranged](../../../rule/combat/ranged.md)**  |       **[Triggered](../../../rule/combat/triggered-action.md)** |
|--------------------|--------------------:|
| **📏 [Ranged](../../../rule/combat/ranged.md) 10**   | **🎯 One creature** |

**Trigger:** The target makes a [power roll](../../../rule/dice/power-roll.md).

**Effect:** The target obtains a tier 1 or tier 3 outcome on their [power roll](../../../rule/dice/power-roll.md) (your choice). You can then choose another target within [distance](../../../rule/combat/distance.md), who obtains the opposite outcome on their next [power roll](../../../rule/dice/power-roll.md).

### Fulfill Your Destiny {data-scc="mcdm.heroes.v1/feature.ability.censor.level-9/fulfill-your-destiny" data-cost="11 Wrath" data-subclass="oracle" data-subtype="triggered"}


*You have looked at various futures, and only this one works.*

| **Magic, [Ranged](../../../rule/combat/ranged.md)**  |   **[Triggered](../../../rule/combat/triggered-action.md)** |
|--------------------|----------------:|
| **📏 [Ranged](../../../rule/combat/ranged.md) 10**   | **🎯 One ally** |

**Trigger:** You or another hero ends their [turn](../../../rule/combat/turn.md).

**Effect:** The target takes their [turn](../../../rule/combat/turn.md) after the triggering hero, and immediately removes all [conditions](../../../rule/combat/condition.md) and negative effects on themself. During their [turn](../../../rule/combat/turn.md), the target has a double [edge](../../../rule/dice/edge.md) on [power rolls](../../../rule/dice/power-roll.md).

## 9th-Level Paragon Abilities

Choose one of the following abilities.

### Apostate {data-scc="mcdm.heroes.v1/feature.ability.censor.level-9/apostate" data-cost="11 Wrath" data-subclass="paragon"}


*You channel holy energy to seal an enemy's fate.*

| **[Melee](../../../rule/combat/melee.md), [Strike](../../../rule/combat/strike.md), Weapon** |     **[Main action](../../../rule/combat/turn.md)** |
|---------------------------|--------------------:|
| **📏 [Melee](../../../rule/combat/melee.md) 1**            | **🎯 One creature** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Might](../../../rule/character/might.md):**

- **≤11:** 13 + M holy damage
- **12-16:** 19 + M holy damage
- **17+:** 26 + M holy damage

**Effect:** Until the end of the encounter or until you are [dying](../../../rule/health/dying.md), the target has [damage weakness](../../../rule/damage/damage-weakness.md) 10.

### Edict of Unyielding Resolve {data-scc="mcdm.heroes.v1/feature.ability.censor.level-9/edict-of-unyielding-resolve" data-cost="11 Wrath" data-subclass="paragon"}


*You and your allies are clad in shimmering armor.*

| **Area, Magic** |                          **[Maneuver](../../../rule/combat/turn.md)** |
|-----------------|--------------------------------------:|
| **📏 2 [aura](../../../rule/combat/aura.md)**   | **🎯 Self and each ally in the area** |

**Effect:** Until the end of the encounter or until you are [dying](../../../rule/health/dying.md), each target who starts their [turn](../../../rule/combat/turn.md) in the area gains 10 [temporary Stamina](../../../rule/health/temporary-stamina.md).
