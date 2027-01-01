---
class: summoner
effects:
    - effect: Choose one [heroic ability](../../../rule/general/heroic-ability.md) from the following options, each of which costs 11 essence to use.
feature_source: summoner
level: "9"
name: 11-Essence Ability
scc: mcdm.summoner.v1/feature.summoner.level-9/11-essence-ability
type: feature
---

Choose one [heroic ability](../../../rule/general/heroic-ability.md) from the following options, each of which costs 11 essence to use.

## 10,000 Minions {data-scc="mcdm.summoner.v1/feature.ability.summoner.level-9/10000-minions" data-cost="11 Essence"}

*The battle is now a war. Your entire army storms the field.*

| **Magic** | **Main action** |
|-----------|----------------:|
| **📏 Special** | **🎯 Special** |

**Effect:** Until the end of the encounter or you are [dying](../../../rule/health/dying.md), each square on the ground is considered teeming with minions. An enemy that ends their [turn](../../../rule/combat/turn.md) in an affected square takes 5 [damage](../../../rule/damage/damage.md). This [damage](../../../rule/damage/damage.md) can't be reduced.

Additionally, you can use [Minion Bridge](../../ability/summoner/level-1/minion-bridge.md) treating each affected square as an eligible minion (up to a maximum of 10 additional squares).

## Bodyguard Tactics {data-scc="mcdm.summoner.v1/feature.ability.summoner.level-9/bodyguard-tactics" data-cost="11 Essence"}

*You surround your allies with a nigh-endless supply of summons that stand in the way of all impacts.*

| **Area, Magic** | **Main action** |
|-----------------|----------------:|
| **📏 5 burst** | **🎯 Self and each non-minion ally in the area** |

**Effect:** Until the end of the encounter or you are [dying](../../../rule/health/dying.md), each target has [damage immunity](../../../rule/damage/damage-immunity.md) 5 and can use a [free triggered action](../../../rule/combat/triggered-action.md) once per [turn](../../../rule/combat/turn.md) whenever they are [force moved](../../../movement/forced-movement.md) to reduce the distance by half.

## I Abjure Thee {data-scc="mcdm.summoner.v1/feature.ability.summoner.level-9/i-abjure-thee" data-cost="11 Essence"}

*Cast those not affixed to this manifold into the void of a minion's existence.*

| **Area, Magic** | **Main action** |
|-----------------|----------------:|
| **📏 3 burst** | **🎯 Special** |

**Effect:** Each enemy minion in the area is permanently removed from the encounter map. Up to three non-leader or non-solo enemies in the area are removed from the encounter for 1 [round](../../../rule/combat/combat-round.md).

A leader or a solo enemy in the area that has R, I, or P < AVERAGE is [weakened](../../../condition/weakened.md) and [slowed](../../../condition/slowed.md) ([save ends](../../../rule/general/saving-throw.md)) as they are partially removed from the manifold. You can increase the [potency](../../../rule/character/potency.md) by 1 for each of your minions [adjacent](../../../rule/combat/adjacent.md) to the target you choose to sacrifice as a part of using this ability.

## The Champion's Wrath {data-scc="mcdm.summoner.v1/feature.ability.summoner.level-9/the-champions-wrath" data-cost="11 Essence"}

*Your champion appears and goes into a rampage, clearing the way for your minions to march forth.*

| **Area, Champion, Magic, Weapon** | **Main action** |
|-----------------------------------|----------------:|
| **📏 4 burst** | **🎯 Each enemy in the area** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Reason](../../../rule/character/reason.md):**

- **≤11:** 6 [damage](../../../rule/damage/damage.md); [push](../../../movement/forced-movement.md) 4 M < WEAK push is vertical
- **12-16:** 10 [damage](../../../rule/damage/damage.md); [push](../../../movement/forced-movement.md) 5 M < AVERAGE push is vertical
- **17+:** 14 [damage](../../../rule/damage/damage.md); [push](../../../movement/forced-movement.md) 6 M < STRONG push is vertical

**Effect:** You can use this ability as if in the space of one of your minions within your Summoner's Range.

You can change the [damage type](../../../rule/damage/damage-type.md) to be a type that your champion deals on their stat block (see [Portfolio Champion](../level-8/portfolio-champion.md)). For each enemy reduced to 0 [Stamina](../../../rule/health/stamina.md) by this ability, an ally within [distance](../../../rule/combat/distance.md) can move up to their [speed](../../../rule/character/speed.md).
