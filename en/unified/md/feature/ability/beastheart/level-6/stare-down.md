---
action_type: '[Maneuver](scc.v1:mcdm.heroes.v1/rule.combat/turn)'
class: beastheart
cost: 9 Ferocity
distance: '[Ranged](scc.v1:mcdm.heroes.v1/rule.combat/ranged) 5'
effects:
    - effect: The first time the target uses a move action, main action, maneuver, or [triggered action](scc.v1:mcdm.heroes.v1/rule.combat/triggered-action) before the start of your next [turn](scc.v1:mcdm.heroes.v1/rule.combat/turn), your companion makes the following [power roll](scc.v1:mcdm.heroes.v1/rule.dice/power-roll) before the target acts. If the target hasn't acted before the start of your next [turn](scc.v1:mcdm.heroes.v1/rule.combat/turn), they are [frightened](scc.v1:mcdm.heroes.v1/condition/frightened) of your companion (save ends).
      name: Effect
      roll: Power Roll + [Intuition](scc.v1:mcdm.heroes.v1/rule.character/intuition)
      tier1: 9 + I psychic damage; I < WEAK [weakened](scc.v1:mcdm.heroes.v1/condition/weakened) (save ends)
      tier2: 13 + I psychic damage; I < AVERAGE [weakened](scc.v1:mcdm.heroes.v1/condition/weakened) (save ends)
      tier3: 18 + I psychic damage; I < STRONG [weakened](scc.v1:mcdm.heroes.v1/condition/weakened) (save ends)
flavor: Your companion locks eyes with an enemy, imposing their will upon the enemy and daring them to move a muscle.
keywords:
    - Companion
    - Magic
    - '[Ranged](scc.v1:mcdm.heroes.v1/rule.combat/ranged)'
level: "6"
name: Stare Down
power_roll_characteristic: '[Intuition](scc.v1:mcdm.heroes.v1/rule.character/intuition)'
scc: mcdm.beastheart.v1/feature.ability.beastheart.level-6/stare-down
subclass: guardian
target: One creature
tier1: 9 + I psychic damage; I < WEAK [weakened](scc.v1:mcdm.heroes.v1/condition/weakened) (save ends)
tier2: 13 + I psychic damage; I < AVERAGE [weakened](scc.v1:mcdm.heroes.v1/condition/weakened) (save ends)
tier3: 18 + I psychic damage; I < STRONG [weakened](scc.v1:mcdm.heroes.v1/condition/weakened) (save ends)
type: ability
---

*Your companion locks eyes with an enemy, imposing their will upon the enemy and daring them to move a muscle.*

| **Companion, Magic, [Ranged](scc.v1:mcdm.heroes.v1/rule.combat/ranged)** |        **[Maneuver](scc.v1:mcdm.heroes.v1/rule.combat/turn)** |
|------------------------------|--------------------:|
| **📏 [Ranged](scc.v1:mcdm.heroes.v1/rule.combat/ranged) 5**              | **🎯 One creature** |

**Effect:** The first time the target uses a move action, main action, maneuver, or [triggered action](scc.v1:mcdm.heroes.v1/rule.combat/triggered-action) before the start of your next [turn](scc.v1:mcdm.heroes.v1/rule.combat/turn), your companion makes the following [power roll](scc.v1:mcdm.heroes.v1/rule.dice/power-roll) before the target acts. If the target hasn't acted before the start of your next [turn](scc.v1:mcdm.heroes.v1/rule.combat/turn), they are [frightened](scc.v1:mcdm.heroes.v1/condition/frightened) of your companion (save ends).

**[Power Roll](scc.v1:mcdm.heroes.v1/rule.dice/power-roll) + [Intuition](scc.v1:mcdm.heroes.v1/rule.character/intuition):**

- **≤11:** 9 + I psychic damage; I < WEAK [weakened](scc.v1:mcdm.heroes.v1/condition/weakened) (save ends)
- **12-16:** 13 + I psychic damage; I < AVERAGE [weakened](scc.v1:mcdm.heroes.v1/condition/weakened) (save ends)
- **17+:** 18 + I psychic damage; I < STRONG [weakened](scc.v1:mcdm.heroes.v1/condition/weakened) (save ends)
