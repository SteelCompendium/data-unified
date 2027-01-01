---
action_type: '[Main action](scc.v1:mcdm.heroes.v1/rule.combat/turn)'
class: beastheart
cost: 5 Ferocity
distance: '[Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee) 1'
effects:
    - roll: Power Roll + [Might](scc.v1:mcdm.heroes.v1/rule.character/might)
      tier1: 5 + M damage
      tier2: 8 + M damage
      tier3: 12 + M damage
    - effect: Your companion enters the target's space. Until your companion is no longer in the target's space, they can end their [turn](scc.v1:mcdm.heroes.v1/rule.combat/turn) in that space, [strikes](scc.v1:mcdm.heroes.v1/rule.combat/strike) against them also affect the target, and your [strikes](scc.v1:mcdm.heroes.v1/rule.combat/strike) against the target gain an [edge](scc.v1:mcdm.heroes.v1/rule.dice/edge).
      name: Effect
flavor: Your companion darts around their target, staying out of reach and using them as a shield.
keywords:
    - Charge
    - Companion
    - '[Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee)'
    - '[Strike](scc.v1:mcdm.heroes.v1/rule.combat/strike)'
    - Weapon
level: "2"
name: On You Like Your Shadow
power_roll_characteristic: '[Might](scc.v1:mcdm.heroes.v1/rule.character/might)'
scc: mcdm.beastheart.v1/feature.ability.beastheart.level-2/on-you-like-your-shadow
subclass: prowler
target: One creature or object
tier1: 5 + M damage
tier2: 8 + M damage
tier3: 12 + M damage
type: ability
---

*Your companion darts around their target, staying out of reach and using them as a shield.*

| **Charge, Companion, [Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee), [Strike](scc.v1:mcdm.heroes.v1/rule.combat/strike), Weapon** | **[Main action](scc.v1:mcdm.heroes.v1/rule.combat/turn)** |
|----------------------------------------------|----------------:|
| **📏 [Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee) 1**                               | **🎯 One creature or object** |

**[Power Roll](scc.v1:mcdm.heroes.v1/rule.dice/power-roll) + [Might](scc.v1:mcdm.heroes.v1/rule.character/might):**

- **≤11:** 5 + M damage
- **12-16:** 8 + M damage
- **17+:** 12 + M damage

**Effect:** Your companion enters the target's space. Until your companion is no longer in the target's space, they can end their [turn](scc.v1:mcdm.heroes.v1/rule.combat/turn) in that space, [strikes](scc.v1:mcdm.heroes.v1/rule.combat/strike) against them also affect the target, and your [strikes](scc.v1:mcdm.heroes.v1/rule.combat/strike) against the target gain an [edge](scc.v1:mcdm.heroes.v1/rule.dice/edge).
