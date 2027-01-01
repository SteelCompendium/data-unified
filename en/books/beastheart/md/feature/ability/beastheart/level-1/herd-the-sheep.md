---
action_type: '[Main action](scc.v1:mcdm.heroes.v1/rule.combat/turn)'
class: beastheart
cost: 3 Ferocity
distance: '[Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee) 1'
effects:
    - roll: Power Roll + [Might](scc.v1:mcdm.heroes.v1/rule.character/might)
      tier1: 5 + M damage; [slide](scc.v1:mcdm.heroes.v1/movement/forced-movement) 1; I < WEAK [weakened](scc.v1:mcdm.heroes.v1/condition/weakened) (save ends)
      tier2: 8 + M damage; [slide](scc.v1:mcdm.heroes.v1/movement/forced-movement) 2; I < AVERAGE [weakened](scc.v1:mcdm.heroes.v1/condition/weakened) (save ends)
      tier3: 11 + M damage; [slide](scc.v1:mcdm.heroes.v1/movement/forced-movement) 4; I < STRONG [weakened](scc.v1:mcdm.heroes.v1/condition/weakened) (save ends)
    - effect: You and your companion can [shift](scc.v1:mcdm.heroes.v1/movement/shifting) up to a number of squares equal to the number of squares the target was [force moved](scc.v1:mcdm.heroes.v1/movement/forced-movement).
      name: Effect
flavor: Your companion circles your foe, luring them out of position with fake openings and unpredictable attacks.
keywords:
    - Companion
    - '[Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee)'
    - '[Strike](scc.v1:mcdm.heroes.v1/rule.combat/strike)'
    - Weapon
level: "1"
name: Herd the Sheep
power_roll_characteristic: '[Might](scc.v1:mcdm.heroes.v1/rule.character/might)'
scc: mcdm.beastheart.v1/feature.ability.beastheart.level-1/herd-the-sheep
target: One creature
tier1: 5 + M damage; [slide](scc.v1:mcdm.heroes.v1/movement/forced-movement) 1; I < WEAK [weakened](scc.v1:mcdm.heroes.v1/condition/weakened) (save ends)
tier2: 8 + M damage; [slide](scc.v1:mcdm.heroes.v1/movement/forced-movement) 2; I < AVERAGE [weakened](scc.v1:mcdm.heroes.v1/condition/weakened) (save ends)
tier3: 11 + M damage; [slide](scc.v1:mcdm.heroes.v1/movement/forced-movement) 4; I < STRONG [weakened](scc.v1:mcdm.heroes.v1/condition/weakened) (save ends)
type: ability
---

*Your companion circles your foe, luring them out of position with fake openings and unpredictable attacks.*

| **Companion, [Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee), [Strike](scc.v1:mcdm.heroes.v1/rule.combat/strike), Weapon** | **[Main action](scc.v1:mcdm.heroes.v1/rule.combat/turn)** |
|--------------------------------------|----------------:|
| **📏 [Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee) 1**                       | **🎯 One creature** |

**[Power Roll](scc.v1:mcdm.heroes.v1/rule.dice/power-roll) + [Might](scc.v1:mcdm.heroes.v1/rule.character/might):**

- **≤11:** 5 + M damage; [slide](scc.v1:mcdm.heroes.v1/movement/forced-movement) 1; I < WEAK [weakened](scc.v1:mcdm.heroes.v1/condition/weakened) (save ends)
- **12-16:** 8 + M damage; [slide](scc.v1:mcdm.heroes.v1/movement/forced-movement) 2; I < AVERAGE [weakened](scc.v1:mcdm.heroes.v1/condition/weakened) (save ends)
- **17+:** 11 + M damage; [slide](scc.v1:mcdm.heroes.v1/movement/forced-movement) 4; I < STRONG [weakened](scc.v1:mcdm.heroes.v1/condition/weakened) (save ends)

**Effect:** You and your companion can [shift](scc.v1:mcdm.heroes.v1/movement/shifting) up to a number of squares equal to the number of squares the target was [force moved](scc.v1:mcdm.heroes.v1/movement/forced-movement).
