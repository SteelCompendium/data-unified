---
action_type: '[Main action](../../../../rule/combat/turn.md)'
class: beastheart
cost: 9 Ferocity
distance: '[Melee](../../../../rule/combat/melee.md) 1'
effects:
    - roll: Power Roll + [Might](../../../../rule/character/might.md)
      tier1: 11 + M damage; M < WEAK [bleeding](../../../../condition/bleeding.md) (save ends)
      tier2: 17 + M damage; M < AVERAGE [bleeding](../../../../condition/bleeding.md) (save ends)
      tier3: 22 + M damage; M < STRONG [bleeding](../../../../condition/bleeding.md) (save ends)
    - effect: If the target is [grabbed](../../../../condition/grabbed.md) by your partner, the target takes extra damage equal to your [Might](../../../../rule/character/might.md) score plus your partner's [Might](../../../../rule/character/might.md) score. If the target is reduced to 0 [Stamina](../../../../rule/health/stamina.md) by this ability, each enemy within 2 squares who has P < AVERAGE is [frightened](../../../../condition/frightened.md) (save ends).
      name: Effect
flavor: In a gruesome display, you and your companion rip off a pinned enemy's limb or other body part and toss it away.
keywords:
    - '[Melee](../../../../rule/combat/melee.md)'
    - '[Strike](../../../../rule/combat/strike.md)'
    - Weapon
level: "5"
name: Rip Them Apart!
power_roll_characteristic: '[Might](../../../../rule/character/might.md)'
scc: mcdm.beastheart.v1/feature.ability.beastheart.level-5/rip-them-apart
target: One creature
tier1: 11 + M damage; M < WEAK [bleeding](../../../../condition/bleeding.md) (save ends)
tier2: 17 + M damage; M < AVERAGE [bleeding](../../../../condition/bleeding.md) (save ends)
tier3: 22 + M damage; M < STRONG [bleeding](../../../../condition/bleeding.md) (save ends)
type: ability
---

*In a gruesome display, you and your companion rip off a pinned enemy's limb or other body part and toss it away.*

| **[Melee](../../../../rule/combat/melee.md), [Strike](../../../../rule/combat/strike.md), Weapon** | **[Main action](../../../../rule/combat/turn.md)** |
|---------------------------|----------------:|
| **📏 [Melee](../../../../rule/combat/melee.md) 1**            | **🎯 One creature** |

**[Power Roll](../../../../rule/dice/power-roll.md) + [Might](../../../../rule/character/might.md):**

- **≤11:** 11 + M damage; M < WEAK [bleeding](../../../../condition/bleeding.md) (save ends)
- **12-16:** 17 + M damage; M < AVERAGE [bleeding](../../../../condition/bleeding.md) (save ends)
- **17+:** 22 + M damage; M < STRONG [bleeding](../../../../condition/bleeding.md) (save ends)

**Effect:** If the target is [grabbed](../../../../condition/grabbed.md) by your partner, the target takes extra damage equal to your [Might](../../../../rule/character/might.md) score plus your partner's [Might](../../../../rule/character/might.md) score. If the target is reduced to 0 [Stamina](../../../../rule/health/stamina.md) by this ability, each enemy within 2 squares who has P < AVERAGE is [frightened](../../../../condition/frightened.md) (save ends).
