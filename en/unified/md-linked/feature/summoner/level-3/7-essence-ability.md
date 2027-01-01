---
class: summoner
effects:
    - effect: Choose one [heroic ability](../../../rule/general/heroic-ability.md) from the following options, each of which costs 7 [essence](../level-1/essence.md) to use.
feature_source: summoner
level: "3"
name: 7-Essence Ability
scc: mcdm.summoner.v1/feature.summoner.level-3/7-essence-ability
type: feature
---

Choose one [heroic ability](../../../rule/general/heroic-ability.md) from the following options, each of which costs 7 [essence](../level-1/essence.md) to use.

## Blitz Tactics {data-scc="mcdm.summoner.v1/feature.ability.summoner.level-3/blitz-tactics" data-cost="7 Essence"}

*Rush 'em! CRUSH 'EM!*

| **Magic** | **Free maneuver** |
|-----------|------------------:|
| **📏 Self** | **🎯 Special** |

**Effect:** Until the end of the encounter or you are [dying](../../../rule/health/dying.md), each [minion](../level-1/minions.md) under your control during the encounter is the target of the following effect. The first time on a [turn](../../../rule/combat/turn.md) that the target moves through an enemy's space, the enemy can choose to [shift](../../../movement/shifting.md) 1 square or be M < WEAK (or M < AVERAGE if the target is larger than the enemy) knocked [prone](../../../condition/prone.md). The [potency](../../../rule/character/potency.md) increases by 1 for each subsequent target that moves through the enemy's space during the same move action.

## Cavalry Call {data-scc="mcdm.summoner.v1/feature.ability.summoner.level-3/cavalry-call" data-cost="7 Essence"}

*A lone squad appears to disrupt the enemy's plans and peels off their forces, one by one.*

| **Magic** | **Main action** |
|-----------|----------------:|
| **📏 Summoner's Range** | **🎯 Special** |

**Effect:** You summon a temporary squad containing 6 of your signature [minions](../level-1/minions.md) regardless of your minion maximum within distance. Whenever one of these [minions](../level-1/minions.md) deals [damage](../../../rule/damage/damage.md) to an enemy, the enemy is R < AVERAGE compelled to move 5 squares toward the source of the [damage](../../../rule/damage/damage.md) (provoking [opportunity attacks](../../../rule/combat/opportunity-attack.md)). The [potency](../../../rule/character/potency.md) increases by 1 for enemies targeted by two or more of these [minions](../level-1/minions.md).

These [minions](../level-1/minions.md) die at the end of your [turn](../../../rule/combat/turn.md), activate no effects upon death, and you gain no [essence](../level-1/essence.md) from their deaths.

## Essence Funnel {data-scc="mcdm.summoner.v1/feature.ability.summoner.level-3/essence-funnel" data-cost="7 Essence"}

*You rapidly summon and sacrifice minions in order to power a devastating blast of magic.*

| **Area, Magic** | **Main action** |
|-----------------|----------------:|
| **📏 10 × 1 line within 1** | **🎯 Each enemy and object in the area** |

**Power Roll + Reason:**

- **≤11:** 5 [damage](../../../rule/damage/damage.md); [push](../../../movement/forced-movement.md) 2
- **12-16:** 9 [damage](../../../rule/damage/damage.md); [push](../../../movement/forced-movement.md) 4
- **17+:** 12 [damage](../../../rule/damage/damage.md); [push](../../../movement/forced-movement.md) 6

**Special:** You can choose to kill any number of your [minions](../level-1/minions.md) within your Summoner's Range as a part of this ability, provided they haven't used a main action or maneuver during the [turn](../../../rule/combat/turn.md). Each target takes an additional 1 [damage](../../../rule/damage/damage.md), plus 1 [damage](../../../rule/damage/damage.md) for each [minion](../level-1/minions.md) killed this way. These [minions](../level-1/minions.md) activate no effects upon death, and you gain no [essence](../level-1/essence.md) from their deaths.

## Lead By Example {data-scc="mcdm.summoner.v1/feature.ability.summoner.level-3/lead-by-example" data-cost="7 Essence"}

*Your minions watch as your implement crackles with power, ready to slam unbelievable force into your foe.*

| **Magic, Melee, Ranged, Strike** | **Main action** |
|----------------------------------|----------------:|
| **📏 Melee 1 or Summoner's Range** | **🎯 One enemy or object** |

**Power Roll + Reason:**

- **≤11:** 8 + R [damage](../../../rule/damage/damage.md); R < WEAK [dazed](../../../condition/dazed.md) (save ends)
- **12-16:** 12 + R [damage](../../../rule/damage/damage.md); R < AVERAGE [dazed](../../../condition/dazed.md) (save ends)
- **17+:** 16 + R [damage](../../../rule/damage/damage.md); R < STRONG [dazed](../../../condition/dazed.md) (save ends)
