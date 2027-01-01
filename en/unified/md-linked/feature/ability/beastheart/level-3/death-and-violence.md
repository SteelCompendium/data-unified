---
action_type: Triggered Action
class: beastheart
cost: 7 Ferocity
distance: '[Ranged](../../../../rule/combat/ranged.md) 10'
effects:
    - effect: 'The target dies. You [teleport](../../../../movement/teleport.md) to the target''s space, [shift](../../../../movement/shifting.md) up to a number of squares equal to your [Might](../../../../rule/character/might.md) score, and can then make a [melee](../../../../rule/combat/melee.md) [free strike](../../../common/main-actions/free-strike.md). You then make the following [power roll](../../../../rule/dice/power-roll.md), targeting each enemy within 5 squares of the target:'
      name: Effect
      roll: Power Roll + [Might](../../../../rule/character/might.md)
      tier1: P < WEAK [frightened](../../../../condition/frightened.md) (save ends)
      tier2: 4 psychic damage; P < AVERAGE [frightened](../../../../condition/frightened.md) (save ends)
      tier3: 8 psychic damage; P < STRONG [frightened](../../../../condition/frightened.md) (save ends)
flavor: You leap from your foe's corpse.
keywords:
    - Beastheart
    - Magic
    - '[Ranged](../../../../rule/combat/ranged.md)'
level: "3"
name: Death and Violence
power_roll_characteristic: '[Might](../../../../rule/character/might.md)'
scc: mcdm.beastheart.v1/feature.ability.beastheart.level-3/death-and-violence
target: One creature
tier1: P < WEAK [frightened](../../../../condition/frightened.md) (save ends)
tier2: 4 psychic damage; P < AVERAGE [frightened](../../../../condition/frightened.md) (save ends)
tier3: 8 psychic damage; P < STRONG [frightened](../../../../condition/frightened.md) (save ends)
trigger: Your companion uses an ability that reduces the target to 0 [Stamina](../../../../rule/health/stamina.md).
type: ability
---

*You leap from your foe's corpse.*

| **Beastheart, Magic, [Ranged](../../../../rule/combat/ranged.md)** | **[Triggered Action](../../../../rule/combat/triggered-action.md)** |
|-------------------------------|---------------------:|
| **📏 [Ranged](../../../../rule/combat/ranged.md) 10**              | **🎯 One creature**  |

**Trigger:** Your companion uses an ability that reduces the target to 0 [Stamina](../../../../rule/health/stamina.md).

**Effect:** The target dies. You [teleport](../../../../movement/teleport.md) to the target's space, [shift](../../../../movement/shifting.md) up to a number of squares equal to your [Might](../../../../rule/character/might.md) score, and can then make a [melee](../../../../rule/combat/melee.md) [free strike](../../../common/main-actions/free-strike.md). You then make the following [power roll](../../../../rule/dice/power-roll.md), targeting each enemy within 5 squares of the target:

**[Power Roll](../../../../rule/dice/power-roll.md) + [Might](../../../../rule/character/might.md):**

- **≤11:** P < WEAK [frightened](../../../../condition/frightened.md) (save ends)
- **12-16:** 4 psychic damage; P < AVERAGE [frightened](../../../../condition/frightened.md) (save ends)
- **17+:** 8 psychic damage; P < STRONG [frightened](../../../../condition/frightened.md) (save ends)
