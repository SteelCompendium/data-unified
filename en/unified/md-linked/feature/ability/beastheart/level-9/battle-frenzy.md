---
action_type: '[Main action](../../../../rule/combat/turn.md)'
class: beastheart
cost: 11 Ferocity
distance: 5 [burst](../../../../rule/combat/burst.md)
effects:
    - effect: This ability targets only creatures you choose within [distance](../../../../rule/combat/distance.md).
      name: Special
      roll: Power Roll + [Might](../../../../rule/character/might.md)
      tier1: P < WEAK the target is battle-frenzied
      tier2: P < AVERAGE the target is battle-frenzied
      tier3: The target is battle-frenzied
    - effect: If a target resists the [potency](../../../../rule/character/potency.md), they can choose to become battle-frenzied.
      name: Effect
    - effect: A battle-frenzied creature must use a free [triggered action](../../../../rule/combat/triggered-action.md) to make a [melee](../../../../rule/combat/melee.md) [free strike](../../../common/main-actions/free-strike.md) against themself or a creature [adjacent](../../../../rule/combat/adjacent.md) to them. You choose each creature's target. After making this [strike](../../../../rule/combat/strike.md), they are no longer battle frenzied.
flavor: Your companion shatters the floodgates that keep their rampage dammed up, and it cascades into the unprepared minds of nearby creatures.
keywords:
    - Area
    - Companion
    - Magic
level: "9"
name: Battle Frenzy
power_roll_characteristic: '[Might](../../../../rule/character/might.md)'
scc: mcdm.beastheart.v1/feature.ability.beastheart.level-9/battle-frenzy
subclass: punisher
target: Special
tier1: P < WEAK the target is battle-frenzied
tier2: P < AVERAGE the target is battle-frenzied
tier3: The target is battle-frenzied
type: ability
---

*Your companion shatters the floodgates that keep their rampage dammed up, and it cascades into the unprepared minds of nearby creatures.*

| **Area, Companion, Magic** | **[Main action](../../../../rule/combat/turn.md)** |
|----------------------------|----------------:|
| **📏 5 [burst](../../../../rule/combat/burst.md)**             | **🎯 Special**  |

**Special:** This ability targets only creatures you choose within [distance](../../../../rule/combat/distance.md).

**[Power Roll](../../../../rule/dice/power-roll.md) + [Might](../../../../rule/character/might.md):**

- **≤11:** P < WEAK the target is battle-frenzied
- **12-16:** P < AVERAGE the target is battle-frenzied
- **17+:** The target is battle-frenzied

**Effect:** If a target resists the [potency](../../../../rule/character/potency.md), they can choose to become battle-frenzied.

A battle-frenzied creature must use a free [triggered action](../../../../rule/combat/triggered-action.md) to make a [melee](../../../../rule/combat/melee.md) [free strike](../../../common/main-actions/free-strike.md) against themself or a creature [adjacent](../../../../rule/combat/adjacent.md) to them. You choose each creature's target. After making this [strike](../../../../rule/combat/strike.md), they are no longer battle frenzied.
