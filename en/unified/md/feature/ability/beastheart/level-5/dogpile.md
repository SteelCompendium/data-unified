---
action_type: '[Main action](scc.v1:mcdm.heroes.v1/rule.combat/turn)'
class: beastheart
cost: 9 Ferocity
distance: '[Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee) 1'
effects:
    - roll: Power Roll + [Might](scc.v1:mcdm.heroes.v1/rule.character/might)
      tier1: 10 + M damage; M < WEAK [grabbed](scc.v1:mcdm.heroes.v1/condition/grabbed) and [prone](scc.v1:mcdm.heroes.v1/condition/prone)
      tier2: 15 + M damage; M < AVERAGE [grabbed](scc.v1:mcdm.heroes.v1/condition/grabbed) and [prone](scc.v1:mcdm.heroes.v1/condition/prone)
      tier3: 20 + M damage; M < STRONG [grabbed](scc.v1:mcdm.heroes.v1/condition/grabbed) and [prone](scc.v1:mcdm.heroes.v1/condition/prone)
    - effect: Each ally [adjacent](scc.v1:mcdm.heroes.v1/rule.combat/adjacent) to the target can use a free [triggered action](scc.v1:mcdm.heroes.v1/rule.combat/triggered-action) to deal damage to the target equal to their highest [characteristic](scc.v1:mcdm.heroes.v1/rule.character/characteristic) score.
      name: Effect
flavor: You and your allies surround your enemy like a pack of wolves, mobbing them and pulling them down.
keywords:
    - Beastheart
    - '[Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee)'
    - '[Strike](scc.v1:mcdm.heroes.v1/rule.combat/strike)'
    - Weapon
level: "5"
name: Dogpile
power_roll_characteristic: '[Might](scc.v1:mcdm.heroes.v1/rule.character/might)'
scc: mcdm.beastheart.v1/feature.ability.beastheart.level-5/dogpile
target: One creature
tier1: 10 + M damage; M < WEAK [grabbed](scc.v1:mcdm.heroes.v1/condition/grabbed) and [prone](scc.v1:mcdm.heroes.v1/condition/prone)
tier2: 15 + M damage; M < AVERAGE [grabbed](scc.v1:mcdm.heroes.v1/condition/grabbed) and [prone](scc.v1:mcdm.heroes.v1/condition/prone)
tier3: 20 + M damage; M < STRONG [grabbed](scc.v1:mcdm.heroes.v1/condition/grabbed) and [prone](scc.v1:mcdm.heroes.v1/condition/prone)
type: ability
---

*You and your allies surround your enemy like a pack of wolves, mobbing them and pulling them down.*

| **Beastheart, [Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee), [Strike](scc.v1:mcdm.heroes.v1/rule.combat/strike), Weapon** |     **[Main action](scc.v1:mcdm.heroes.v1/rule.combat/turn)** |
|---------------------------------------|--------------------:|
| **📏 [Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee) 1**                        | **🎯 One creature** |

**[Power Roll](scc.v1:mcdm.heroes.v1/rule.dice/power-roll) + [Might](scc.v1:mcdm.heroes.v1/rule.character/might):**

- **≤11:** 10 + M damage; M < WEAK [grabbed](scc.v1:mcdm.heroes.v1/condition/grabbed) and [prone](scc.v1:mcdm.heroes.v1/condition/prone)
- **12-16:** 15 + M damage; M < AVERAGE [grabbed](scc.v1:mcdm.heroes.v1/condition/grabbed) and [prone](scc.v1:mcdm.heroes.v1/condition/prone)
- **17+:** 20 + M damage; M < STRONG [grabbed](scc.v1:mcdm.heroes.v1/condition/grabbed) and [prone](scc.v1:mcdm.heroes.v1/condition/prone)

**Effect:** Each ally [adjacent](scc.v1:mcdm.heroes.v1/rule.combat/adjacent) to the target can use a free [triggered action](scc.v1:mcdm.heroes.v1/rule.combat/triggered-action) to deal damage to the target equal to their highest [characteristic](scc.v1:mcdm.heroes.v1/rule.character/characteristic) score.
