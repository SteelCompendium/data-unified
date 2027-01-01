---
action_type: '[Main action](scc.v1:mcdm.heroes.v1/rule.combat/turn)'
class: beastheart
cost: 5 Ferocity
distance: '[Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee) 1'
effects:
    - effect: Your companion can [teleport](scc.v1:mcdm.heroes.v1/movement/teleport) up to 5 squares before and after making the [power roll](scc.v1:mcdm.heroes.v1/rule.dice/power-roll). Instead of grabbing the target, your companion can pick up a target object that is smaller than they are. You can forgo dealing damage with this ability.
      name: Effect
      roll: Power Roll + [Might](scc.v1:mcdm.heroes.v1/rule.character/might)
      tier1: 6 + M damage; M < WEAK [grabbed](scc.v1:mcdm.heroes.v1/condition/grabbed)
      tier2: 8 + M damage; M < AVERAGE [grabbed](scc.v1:mcdm.heroes.v1/condition/grabbed)
      tier3: 12 + M damage; M < STRONG [grabbed](scc.v1:mcdm.heroes.v1/condition/grabbed)
    - effect: After making the [power roll](scc.v1:mcdm.heroes.v1/rule.dice/power-roll), your companion can [teleport](scc.v1:mcdm.heroes.v1/movement/teleport) with a [grabbed](scc.v1:mcdm.heroes.v1/condition/grabbed) creature or held object, provided the creature or object can fit in the destination. You choose which squares [adjacent](scc.v1:mcdm.heroes.v1/rule.combat/adjacent) to your companion the [grabbed](scc.v1:mcdm.heroes.v1/condition/grabbed) creature or held object is [teleported](scc.v1:mcdm.heroes.v1/movement/teleport) to.
flavor: Your companion blinks out of existence, returning with a visitor you were particularly hoping to meet.
keywords:
    - Companion
    - Magic
    - '[Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee)'
    - '[Strike](scc.v1:mcdm.heroes.v1/rule.combat/strike)'
    - Weapon
level: "2"
name: Fetch!
power_roll_characteristic: '[Might](scc.v1:mcdm.heroes.v1/rule.character/might)'
scc: mcdm.beastheart.v1/feature.ability.beastheart.level-2/fetch
subclass: guardian
target: One creature or object
tier1: 6 + M damage; M < WEAK [grabbed](scc.v1:mcdm.heroes.v1/condition/grabbed)
tier2: 8 + M damage; M < AVERAGE [grabbed](scc.v1:mcdm.heroes.v1/condition/grabbed)
tier3: 12 + M damage; M < STRONG [grabbed](scc.v1:mcdm.heroes.v1/condition/grabbed)
type: ability
---

*Your companion blinks out of existence, returning with a visitor you were particularly hoping to meet.*

| **Companion, Magic, [Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee), [Strike](scc.v1:mcdm.heroes.v1/rule.combat/strike), Weapon** | **[Main action](scc.v1:mcdm.heroes.v1/rule.combat/turn)** |
|---------------------------------------------|----------------:|
| **📏 [Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee) 1**                              | **🎯 One creature or object** |

**Effect:** Your companion can [teleport](scc.v1:mcdm.heroes.v1/movement/teleport) up to 5 squares before and after making the [power roll](scc.v1:mcdm.heroes.v1/rule.dice/power-roll). Instead of grabbing the target, your companion can pick up a target object that is smaller than they are. You can forgo dealing damage with this ability.

**[Power Roll](scc.v1:mcdm.heroes.v1/rule.dice/power-roll) + [Might](scc.v1:mcdm.heroes.v1/rule.character/might):**

- **≤11:** 6 + M damage; M < WEAK [grabbed](scc.v1:mcdm.heroes.v1/condition/grabbed)
- **12-16:** 8 + M damage; M < AVERAGE [grabbed](scc.v1:mcdm.heroes.v1/condition/grabbed)
- **17+:** 12 + M damage; M < STRONG [grabbed](scc.v1:mcdm.heroes.v1/condition/grabbed)

After making the [power roll](scc.v1:mcdm.heroes.v1/rule.dice/power-roll), your companion can [teleport](scc.v1:mcdm.heroes.v1/movement/teleport) with a [grabbed](scc.v1:mcdm.heroes.v1/condition/grabbed) creature or held object, provided the creature or object can fit in the destination. You choose which squares [adjacent](scc.v1:mcdm.heroes.v1/rule.combat/adjacent) to your companion the [grabbed](scc.v1:mcdm.heroes.v1/condition/grabbed) creature or held object is [teleported](scc.v1:mcdm.heroes.v1/movement/teleport) to.
