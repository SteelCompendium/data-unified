---
class: beastheart
effects:
    - effect: Choose one [heroic ability](../../../rule/general/heroic-ability.md) from the following options, each of which costs 7 ferocity to use.
level: "3"
name: 7-Ferocity Ability
scc: mcdm.beastheart.v1/feature.beastheart.level-3/7-ferocity-ability
type: feature
---

Choose one [heroic ability](../../../rule/general/heroic-ability.md) from the following options, each of which costs 7 ferocity to use.

## Death and Violence {data-scc="mcdm.beastheart.v1/feature.ability.beastheart.level-3/death-and-violence" data-cost="7 Ferocity" data-action-type="Triggered Action"}

*You leap from your foe's corpse.*

| **Beastheart, Magic, [Ranged](../../../rule/combat/ranged.md)** | **[Triggered Action](../../../rule/combat/triggered-action.md)** |
|-------------------------------|---------------------:|
| **📏 [Ranged](../../../rule/combat/ranged.md) 10**              | **🎯 One creature**  |

**Trigger:** Your companion uses an ability that reduces the target to 0 [Stamina](../../../rule/health/stamina.md).

**Effect:** The target dies. You [teleport](../../../movement/teleport.md) to the target's space, [shift](../../../movement/shifting.md) up to a number of squares equal to your [Might](../../../rule/character/might.md) score, and can then make a [melee](../../../rule/combat/melee.md) [free strike](../../common/main-actions/free-strike.md). You then make the following [power roll](../../../rule/dice/power-roll.md), targeting each enemy within 5 squares of the target:

**[Power Roll](../../../rule/dice/power-roll.md) + [Might](../../../rule/character/might.md):**

- **≤11:** P < WEAK [frightened](../../../condition/frightened.md) (save ends)
- **12-16:** 4 psychic damage; P < AVERAGE [frightened](../../../condition/frightened.md) (save ends)
- **17+:** 8 psychic damage; P < STRONG [frightened](../../../condition/frightened.md) (save ends)

## Head to Head {data-scc="mcdm.beastheart.v1/feature.ability.beastheart.level-3/head-to-head" data-cost="7 Ferocity"}

*Your bloody-forehead smash drives your companion into a frenzy.*

| **Beastheart, [Melee](../../../rule/combat/melee.md), [Strike](../../../rule/combat/strike.md)** | **[Main action](../../../rule/combat/turn.md)** |
|-------------------------------|----------------:|
| **📏 [Melee](../../../rule/combat/melee.md) 1**                | **🎯 One creature** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Might](../../../rule/character/might.md):**

- **≤11:** 13 + M damage; P < WEAK [dazed](../../../condition/dazed.md) (save ends)
- **12-16:** 19 + M damage; P < AVERAGE [dazed](../../../condition/dazed.md) (save ends)
- **17+:** 25 + M damage; P < STRONG [dazed](../../../condition/dazed.md) (save ends)

**Effect:** You are [bleeding](../../../condition/bleeding.md) (save ends). Until the end of your next [turn](../../../rule/combat/turn.md), your companion gains an [edge](../../../rule/dice/edge.md) on [power rolls](../../../rule/dice/power-roll.md).

## Jaws of Death {data-scc="mcdm.beastheart.v1/feature.ability.beastheart.level-3/jaws-of-death" data-cost="7 Ferocity"}

*Spectral teeth clamp on a foe, chaining them to you and draining their life essence.*

| **Beastheart, Magic, [Melee](../../../rule/combat/melee.md), [Ranged](../../../rule/combat/ranged.md)** | **[Main action](../../../rule/combat/turn.md)** |
|--------------------------------------|----------------:|
| **📏 [Melee](../../../rule/combat/melee.md) 1 or [ranged](../../../rule/combat/ranged.md) 5**           | **🎯 One creature** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Intuition](../../../rule/character/intuition.md):**

- **≤11:** 7 + I damage; P < WEAK [weakened](../../../condition/weakened.md) (save ends)
- **12-16:** 10 + I damage; P < AVERAGE [weakened](../../../condition/weakened.md) (save ends)
- **17+:** 14 + I damage; P < STRONG [weakened](../../../condition/weakened.md) (save ends)

**Effect:** Whenever a target more than 3 squares away from you fails the [saving throw](../../../rule/general/saving-throw.md) while [weakened](../../../condition/weakened.md) this way, you can [pull](../../../movement/forced-movement.md) the target up to a number of squares equal to your [Intuition](../../../rule/character/intuition.md) score as a free [triggered action](../../../rule/combat/triggered-action.md).

## Shieldbreaker {data-scc="mcdm.beastheart.v1/feature.ability.beastheart.level-3/shieldbreaker" data-cost="7 Ferocity"}

*You smash through their guard and shatter their armor, leaving them wide open.*

| **Beastheart, [Melee](../../../rule/combat/melee.md), [Ranged](../../../rule/combat/ranged.md), [Strike](../../../rule/combat/strike.md), Weapon** | **[Main action](../../../rule/combat/turn.md)** |
|-----------------------------------------------|----------------:|
| **📏 [Melee](../../../rule/combat/melee.md) 1 or [ranged](../../../rule/combat/ranged.md) 5**                    | **🎯 One creature** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Might](../../../rule/character/might.md):**

- **≤11:** 9 + M damage
- **12-16:** 14 + M damage
- **17+:** 19 + M damage

**Effect:** The next creature who damages the target before the start of your next [turn](../../../rule/combat/turn.md) gains 3 [surges](../../../rule/resource/surge.md), which they can use on the triggering damage.
