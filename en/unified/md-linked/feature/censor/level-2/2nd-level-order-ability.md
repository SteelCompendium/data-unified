---
class: censor
effects:
    - effect: Your [censor order](../level-1/censor-order.md) grants your choice of one of two [heroic abilities](../../../rule/general/heroic-ability.md).
    - effect: |-
        ##### 2nd-Level Exorcist Ability

        Choose one of the following abilities.
    - effect: |-
        ##### 2nd-Level Oracle Ability

        Choose one of the following abilities.
    - effect: |-
        ##### 2nd-Level Paragon Ability

        Choose one of the following abilities.
level: "2"
name: 2nd-Level Order Ability
scc: mcdm.heroes.v1/feature.censor.level-2/2nd-level-order-ability
type: feature
---

Your [censor order](../level-1/censor-order.md) grants your choice of one of two [heroic abilities](../../../rule/general/heroic-ability.md).

## 2nd-Level Exorcist Ability

Choose one of the following abilities.

### It Is Justice You Fear {data-scc="mcdm.heroes.v1/feature.ability.censor.level-2/it-is-justice-you-fear" data-cost="5 Wrath" data-subclass="exorcist"}


*I am but a vessel. Your own deeds weigh upon you.*

| **Magic, [Ranged](../../../rule/combat/ranged.md), [Strike](../../../rule/combat/strike.md)** |     **[Main action](../../../rule/combat/turn.md)** |
|---------------------------|--------------------:|
| **📏 [Ranged](../../../rule/combat/ranged.md) 10**          | **🎯 One creature** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Might](../../../rule/character/might.md):**

- **≤11:** 8 + M holy damage; P < WEAK, [frightened](../../../condition/frightened.md) (save ends)
- **12-16:** 12 + M holy damage; P < AVERAGE, [frightened](../../../condition/frightened.md) (save ends)
- **17+:** 15 + M holy damage; P < STRONG, [frightened](../../../condition/frightened.md) (save ends)

**Effect:** If the target is already [frightened](../../../condition/frightened.md) of you or another creature and this ability would frighten them again, they instead take psychic damage equal to twice your [Presence](../../../rule/character/presence.md) score.

### Revelator {data-scc="mcdm.heroes.v1/feature.ability.censor.level-2/revelator" data-cost="5 Wrath" data-subclass="exorcist"}


*You channel holy energy to harm unbelievers and reveal those hidden from your [judgment](../../ability/censor/level-1/judgment.md).*

| **Area, Magic** |                  **[Maneuver](../../../rule/combat/turn.md)** |
|-----------------|------------------------------:|
| **📏 3 [burst](../../../rule/combat/burst.md)**  | **🎯 Each enemy in the area** |

**Effect:** Each target takes holy damage equal to twice your [Presence](../../../rule/character/presence.md) score. Additionally, each hidden target is automatically revealed and can't become hidden again until the start of your next [turn](../../../rule/combat/turn.md). You can then use your [Judgment](../../ability/censor/level-1/judgment.md) ability against one target as a free [triggered action](../../../rule/combat/triggered-action.md).

## 2nd-Level Oracle Ability

Choose one of the following abilities.

### Prescient Grace {data-scc="mcdm.heroes.v1/feature.ability.censor.level-2/prescient-grace" data-cost="5 Wrath" data-subclass="oracle" data-subtype="triggered"}


*Gifted by a prescient vision, you warn an ally of an impending attack.*

| **Magic, [Ranged](../../../rule/combat/ranged.md)** |          **[Triggered](../../../rule/combat/triggered-action.md)** |
|-------------------|-----------------------:|
| **📏 [Ranged](../../../rule/combat/ranged.md) 10**  | **🎯 Self or one ally** |

**Trigger:** An enemy within 10 squares starts their [turn](../../../rule/combat/turn.md).

**Effect:** You can spend a [Recovery](../../../rule/health/recoveries.md) to allow the target to regain [Stamina](../../../rule/health/stamina.md) equal to your [recovery value](../../../rule/health/recoveries.md). The target can then take their [turn](../../../rule/combat/turn.md) immediately before the triggering enemy.

### With My Blessing {data-scc="mcdm.heroes.v1/feature.ability.censor.level-2/with-my-blessing" data-cost="5 Wrath" data-subclass="oracle"}


*A word in prayer, and the gods show the way.*

| **Magic, [Ranged](../../../rule/combat/ranged.md)** |         **[Main action](../../../rule/combat/turn.md)** |
|-------------------|------------------------:|
| **📏 [Ranged](../../../rule/combat/ranged.md) 10**  | **🎯 Self or one ally** |

**Effect:** The target can use a free [triggered action](../../../rule/combat/triggered-action.md) to use a [strike](../../../rule/combat/strike.md) [signature ability](../../../rule/combat/signature-ability.md) or a [strike](../../../rule/combat/strike.md) [heroic ability](../../../rule/general/heroic-ability.md), and has a double [edge](../../../rule/dice/edge.md) on that ability. If a [heroic ability](../../../rule/general/heroic-ability.md) is chosen, reduce its [Heroic Resource](../../../rule/resource/heroic-resource.md) cost by 3 (to a minimum cost of 0).

## 2nd-Level Paragon Ability

Choose one of the following abilities.

### Blessing of the Faithful {data-scc="mcdm.heroes.v1/feature.ability.censor.level-2/blessing-of-the-faithful" data-cost="5 Wrath" data-subclass="paragon"}


*The gods reward your faith.*

| **Area, Magic** |                          **[Maneuver](../../../rule/combat/turn.md)** |
|-----------------|--------------------------------------:|
| **📏 3 [aura](../../../rule/combat/aura.md)**   | **🎯 Self and each ally in the area** |

**Effect:** Until the end of the encounter or until you are [dying](../../../rule/health/dying.md), each target gains 1 [surge](../../../rule/resource/surge.md) at the end of each of your [turns](../../../rule/combat/turn.md).

### Sentenced {data-scc="mcdm.heroes.v1/feature.ability.censor.level-2/sentenced" data-cost="5 Wrath" data-subclass="paragon"}


*The shock of your condemnation freezes your enemy in their boots.*

| **Magic, [Melee](../../../rule/combat/melee.md), [Strike](../../../rule/combat/strike.md), Weapon** |               **[Main action](../../../rule/combat/turn.md)** |
|----------------------------------|------------------------------:|
| **📏 [Melee](../../../rule/combat/melee.md) 1**                   |           **🎯 One creature** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Presence](../../../rule/character/presence.md):**

- **≤11:** 5 + P damage; P < WEAK, [restrained](../../../condition/restrained.md) (save ends)
- **12-16:** 9 + P damage; P < AVERAGE, [restrained](../../../condition/restrained.md) (save ends)
- **17+:** 12 + P damage; P < STRONG, [restrained](../../../condition/restrained.md) (save ends)

**Effect:** While the target is [restrained](../../../condition/restrained.md) this way, your abilities that impose [forced movement](../../../movement/forced-movement.md) can still move them.
