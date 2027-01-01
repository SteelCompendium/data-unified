---
action_type: '[Main action](scc.v1:mcdm.heroes.v1/rule.combat/turn)'
class: beastheart
cost: 9 Ferocity
distance: '[Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee) 1'
effects:
    - roll: Power Roll + [Might](scc.v1:mcdm.heroes.v1/rule.character/might)
      tier1: 11 + M damage; [taunted](scc.v1:mcdm.heroes.v1/condition/taunted) (save ends); M < WEAK [prone](scc.v1:mcdm.heroes.v1/condition/prone)
      tier2: 16 + M damage; [taunted](scc.v1:mcdm.heroes.v1/condition/taunted) (save ends); M < AVERAGE [prone](scc.v1:mcdm.heroes.v1/condition/prone)
      tier3: 21 + M damage; [taunted](scc.v1:mcdm.heroes.v1/condition/taunted) (save ends); M < STRONG [prone](scc.v1:mcdm.heroes.v1/condition/prone) and can't stand ([EoT](scc.v1:mcdm.heroes.v1/rule.combat/end-of-turn))
    - cost: Spend 2 Ferocity
      effect: Your companion can use this ability as a [triggered action](scc.v1:mcdm.heroes.v1/rule.combat/triggered-action) against an enemy who damages you.
flavor: Your companion rushes forward to protect you from a dangerous foe.
keywords:
    - Charge
    - Companion
    - '[Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee)'
    - '[Strike](scc.v1:mcdm.heroes.v1/rule.combat/strike)'
    - Weapon
level: "6"
name: Sic 'Em!
power_roll_characteristic: '[Might](scc.v1:mcdm.heroes.v1/rule.character/might)'
scc: mcdm.beastheart.v1/feature.ability.beastheart.level-6/sic-em
subclass: guardian
target: One creature
tier1: 11 + M damage; [taunted](scc.v1:mcdm.heroes.v1/condition/taunted) (save ends); M < WEAK [prone](scc.v1:mcdm.heroes.v1/condition/prone)
tier2: 16 + M damage; [taunted](scc.v1:mcdm.heroes.v1/condition/taunted) (save ends); M < AVERAGE [prone](scc.v1:mcdm.heroes.v1/condition/prone)
tier3: 21 + M damage; [taunted](scc.v1:mcdm.heroes.v1/condition/taunted) (save ends); M < STRONG [prone](scc.v1:mcdm.heroes.v1/condition/prone) and can't stand ([EoT](scc.v1:mcdm.heroes.v1/rule.combat/end-of-turn))
type: ability
---

*Your companion rushes forward to protect you from a dangerous foe.*

| **Charge, Companion, [Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee), [Strike](scc.v1:mcdm.heroes.v1/rule.combat/strike), Weapon** | **[Main action](scc.v1:mcdm.heroes.v1/rule.combat/turn)** |
|----------------------------------------------|----------------:|
| **📏 [Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee) 1**                               | **🎯 One creature** |

**[Power Roll](scc.v1:mcdm.heroes.v1/rule.dice/power-roll) + [Might](scc.v1:mcdm.heroes.v1/rule.character/might):**

- **≤11:** 11 + M damage; [taunted](scc.v1:mcdm.heroes.v1/condition/taunted) (save ends); M < WEAK [prone](scc.v1:mcdm.heroes.v1/condition/prone)
- **12-16:** 16 + M damage; [taunted](scc.v1:mcdm.heroes.v1/condition/taunted) (save ends); M < AVERAGE [prone](scc.v1:mcdm.heroes.v1/condition/prone)
- **17+:** 21 + M damage; [taunted](scc.v1:mcdm.heroes.v1/condition/taunted) (save ends); M < STRONG [prone](scc.v1:mcdm.heroes.v1/condition/prone) and can't stand ([EoT](scc.v1:mcdm.heroes.v1/rule.combat/end-of-turn))

**Spend 2 Ferocity:** Your companion can use this ability as a [triggered action](scc.v1:mcdm.heroes.v1/rule.combat/triggered-action) against an enemy who damages you.
