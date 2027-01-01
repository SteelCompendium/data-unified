---
class: troubadour
effects:
    - effect: Your [troubadour class act](../level-1/troubadour-class-act.md) grants your choice of one of two [heroic abilities](../../../rule/general/heroic-ability.md).
    - effect: |-
        ##### 2nd-Level Auteur Ability

        Choose one of the following abilities.
    - effect: |-
        ##### 2nd-Level Duelist Ability

        Choose one of the following abilities.
    - effect: |-
        ##### 2nd-Level Virtuoso Ability

        Choose one of the following abilities.
level: "2"
name: 2nd-Level Class Act Ability
scc: mcdm.heroes.v1/feature.troubadour.level-2/2nd-level-class-act-ability
type: feature
---

Your [troubadour class act](../level-1/troubadour-class-act.md) grants your choice of one of two [heroic abilities](../../../rule/general/heroic-ability.md).

## 2nd-Level Auteur Ability

Choose one of the following abilities.

### Guest Star {data-scc="mcdm.heroes.v1/feature.ability.troubadour.level-2/guest-star" data-cost="5 Drama" data-subclass="auteur"}


*We offered them a percentage of the gross. So they're working for free!*

| **Magic, [Ranged](../../../rule/combat/ranged.md)** | **[Main action](../../../rule/combat/turn.md)** |
|-------------------|----------------:|
| **📏 [Ranged](../../../rule/combat/ranged.md) 10**  |  **🎯 Special** |

**Effect:** A [guest star](../../ability/troubadour/level-2/guest-star.md) appears to help you during the encounter: either a bystander within [distance](../../../rule/combat/distance.md) uplifted by your magic, or a mysterious new hero who appears in an unoccupied space within [distance](../../../rule/combat/distance.md). This [guest star](../../ability/troubadour/level-2/guest-star.md) is controlled by you, has their own [turn](../../../rule/combat/turn.md), and shares your [characteristics](../../../rule/character/characteristic.md). Their [Stamina](../../../rule/health/stamina.md) maximum is half yours. They have no abilities other than your [melee](../../../rule/combat/melee.md) and [ranged](../../../rule/combat/ranged.md) [free strikes](../../common/main-actions/free-strike.md). At the end of the encounter, or when the [guest star](../../ability/troubadour/level-2/guest-star.md) is reduced to 0 [Stamina](../../../rule/health/stamina.md), they retreat or revert to a bystander. The same bystander can't be uplifted this way more than once during an encounter.

### Twist at the End {data-scc="mcdm.heroes.v1/feature.ability.troubadour.level-2/twist-at-the-end" data-cost="5 Drama" data-subclass="auteur"}


*You didn't see that coming, did you?!*

| **Magic, [Ranged](../../../rule/combat/ranged.md)** |       **[Main action](../../../rule/combat/turn.md)** |
|-------------------|----------------------:|
| **📏 [Ranged](../../../rule/combat/ranged.md) 10**  | **🎯 One dead enemy** |

**Effect:** A target who is not a leader or solo creature comes back to life with half their [Stamina](../../../rule/health/stamina.md) and becomes an ally under the Director's control. The players can work with the Director to determine when the target takes their [turn](../../../rule/combat/turn.md) each [combat round](../../../rule/combat/combat-round.md). At the end of the encounter, the target turns to dust and is blown away.

## 2nd-Level Duelist Ability

Choose one of the following abilities.

### Classic Chandelier Stunt {data-scc="mcdm.heroes.v1/feature.ability.troubadour.level-2/classic-chandelier-stunt" data-cost="5 Drama" data-subclass="duelist"}


*Audiences love this bit.*

| **[Melee](../../../rule/combat/melee.md), [Strike](../../../rule/combat/strike.md), Weapon** |                  **[Main action](../../../rule/combat/turn.md)** |
|---------------------------|---------------------------------:|
| **📏 [Melee](../../../rule/combat/melee.md) 1**            | **🎯 Self and one willing ally** |

**Effect:** Each target can [shift](../../../movement/shifting.md) up to 5 squares, including vertically, but must end this movement [adjacent](../../../rule/combat/adjacent.md) to the other target and on solid ground. Each target can then make a [melee](../../../rule/combat/melee.md) [free strike](../../common/main-actions/free-strike.md) that deals extra damage equal to twice their highest [characteristic](../../../rule/character/characteristic.md) score.

### En Garde! {data-scc="mcdm.heroes.v1/feature.ability.troubadour.level-2/en-garde" data-cost="5 Drama" data-subclass="duelist"}


*Wait, it's... Guard! Turn! Parry! Dodge! Spin! Thrust! Ha!*

| **[Melee](../../../rule/combat/melee.md), [Strike](../../../rule/combat/strike.md), Weapon** |     **[Main action](../../../rule/combat/turn.md)** |
|---------------------------|--------------------:|
| **📏 [Melee](../../../rule/combat/melee.md) 1**            | **🎯 One creature** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Agility](../../../rule/character/agility.md):**

- **≤11:** 7 + **A** damage
- **12-16:** 11 + **A** damage
- **17+:** 16 + **A** damage

**Effect:** The target can make a [melee](../../../rule/combat/melee.md) [free strike](../../common/main-actions/free-strike.md) against you. If they do, you can make a [melee](../../../rule/combat/melee.md) [free strike](../../common/main-actions/free-strike.md) against the target.

## 2nd-Level Virtuoso Ability

Choose one of the following abilities.

### Encore {data-scc="mcdm.heroes.v1/feature.ability.troubadour.level-2/encore" data-cost="5 Drama" data-subclass="virtuoso"}


*Again! Again!*

| **Magic, [Strike](../../../rule/combat/strike.md)** | **[Main action](../../../rule/combat/turn.md)** |
|-------------------|----------------:|
| **📏 Special**    |  **🎯 Special** |

**Effect:** You use an ability that you have observed being used this [combat round](../../../rule/combat/combat-round.md). The ability must have the [Strike](../../../rule/combat/strike.md) keyword, cost 5 or fewer of a [Heroic Resource](../../../rule/resource/heroic-resource.md), and cost no Malice. When you make the [strike](../../../rule/combat/strike.md), you use your [Presence](../../../rule/character/presence.md) score for any [power rolls](../../../rule/dice/power-roll.md), and any damage you deal is sonic damage.

### Tough Crowd {data-scc="mcdm.heroes.v1/feature.ability.troubadour.level-2/tough-crowd" data-cost="5 Drama" data-subclass="virtuoso"}


*Your fans don't seem to like the opening act...*

| **Area, Magic, [Ranged](../../../rule/combat/ranged.md)** | **[Main action](../../../rule/combat/turn.md)** |
|-------------------------|----------------:|
| **📏 3 [cube](../../../rule/combat/cube.md) within 10** |  **🎯 Special** |

**Effect:** The area is haunted by a swirling horde of phantoms until the end of the encounter. Allies can enter any square of the area without spending movement. At the end of each of your [turns](../../../rule/combat/turn.md), you can make one [power roll](../../../rule/dice/power-roll.md) that targets each enemy in the area.

**[Power Roll](../../../rule/dice/power-roll.md) + [Presence](../../../rule/character/presence.md):**

- **≤11:** 5 corruption damage; M < WEAK, [pull](../../../movement/forced-movement.md) 1 toward the center of the area
- **12-16:** 9 corruption damage; M < AVERAGE, [pull](../../../movement/forced-movement.md) 2 toward the center of the area
- **17+:** 12 corruption damage; M < STRONG, [pull](../../../movement/forced-movement.md) 3 toward the center of the area
