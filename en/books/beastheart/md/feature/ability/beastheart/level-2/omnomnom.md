---
action_type: '[Main action](scc.v1:mcdm.heroes.v1/rule.combat/turn)'
class: beastheart
cost: 5 Ferocity
distance: '[Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee) 1'
effects:
    - effect: This ability targets only creatures who are [grabbed](scc.v1:mcdm.heroes.v1/condition/grabbed) and are your companion's [size](scc.v1:mcdm.heroes.v1/rule.character/size) or smaller.
      name: Special
      roll: Power Roll + [Might](scc.v1:mcdm.heroes.v1/rule.character/might)
      tier1: 6 + M damage; M < WEAK the target is swallowed
      tier2: 10 + M damage; M < AVERAGE the target is swallowed
      tier3: 14 + M damage; M < STRONG the target is swallowed
    - effect: A swallowed creature shares your companion's space, is [grabbed](scc.v1:mcdm.heroes.v1/condition/grabbed) and [restrained](scc.v1:mcdm.heroes.v1/condition/restrained), and has [line of effect](scc.v1:mcdm.heroes.v1/rule.combat/line-of-effect) only to your companion. Nothing has [line of effect](scc.v1:mcdm.heroes.v1/rule.combat/line-of-effect) to the swallowed creature.
      name: Effect
    - effect: Once per round at the start of your [turn](scc.v1:mcdm.heroes.v1/rule.combat/turn), the swallowed creature takes acid damage equal to 1 + your companion's [Might](scc.v1:mcdm.heroes.v1/rule.character/might) score. If the swallowed creature escapes the grab, your companion immediately regurgitates the creature, who lands [prone](scc.v1:mcdm.heroes.v1/condition/prone) in an unoccupied square [adjacent](scc.v1:mcdm.heroes.v1/rule.combat/adjacent) to your companion. Your companion can also regurgitate a swallowed creature as a [free maneuver](scc.v1:mcdm.heroes.v1/rule.combat/free-maneuver). Your companion can have only one creature swallowed at a time.
flavor: What do you have in your mouth? No! Bad boy!
keywords:
    - Companion
    - '[Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee)'
    - '[Strike](scc.v1:mcdm.heroes.v1/rule.combat/strike)'
    - Weapon
level: "2"
name: Omnomnom
power_roll_characteristic: '[Might](scc.v1:mcdm.heroes.v1/rule.character/might)'
scc: mcdm.beastheart.v1/feature.ability.beastheart.level-2/omnomnom
subclass: guardian
target: One creature
tier1: 6 + M damage; M < WEAK the target is swallowed
tier2: 10 + M damage; M < AVERAGE the target is swallowed
tier3: 14 + M damage; M < STRONG the target is swallowed
type: ability
---

*What do you have in your mouth? No! Bad boy!*

| **Companion, [Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee), [Strike](scc.v1:mcdm.heroes.v1/rule.combat/strike), Weapon** | **[Main action](scc.v1:mcdm.heroes.v1/rule.combat/turn)** |
|--------------------------------------|----------------:|
| **📏 [Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee) 1**                       | **🎯 One creature** |

**Special:** This ability targets only creatures who are [grabbed](scc.v1:mcdm.heroes.v1/condition/grabbed) and are your companion's [size](scc.v1:mcdm.heroes.v1/rule.character/size) or smaller.

**[Power Roll](scc.v1:mcdm.heroes.v1/rule.dice/power-roll) + [Might](scc.v1:mcdm.heroes.v1/rule.character/might):**

- **≤11:** 6 + M damage; M < WEAK the target is swallowed
- **12-16:** 10 + M damage; M < AVERAGE the target is swallowed
- **17+:** 14 + M damage; M < STRONG the target is swallowed

**Effect:** A swallowed creature shares your companion's space, is [grabbed](scc.v1:mcdm.heroes.v1/condition/grabbed) and [restrained](scc.v1:mcdm.heroes.v1/condition/restrained), and has [line of effect](scc.v1:mcdm.heroes.v1/rule.combat/line-of-effect) only to your companion. Nothing has [line of effect](scc.v1:mcdm.heroes.v1/rule.combat/line-of-effect) to the swallowed creature.

Once per round at the start of your [turn](scc.v1:mcdm.heroes.v1/rule.combat/turn), the swallowed creature takes acid damage equal to 1 + your companion's [Might](scc.v1:mcdm.heroes.v1/rule.character/might) score. If the swallowed creature escapes the grab, your companion immediately regurgitates the creature, who lands [prone](scc.v1:mcdm.heroes.v1/condition/prone) in an unoccupied square [adjacent](scc.v1:mcdm.heroes.v1/rule.combat/adjacent) to your companion. Your companion can also regurgitate a swallowed creature as a [free maneuver](scc.v1:mcdm.heroes.v1/rule.combat/free-maneuver). Your companion can have only one creature swallowed at a time.
