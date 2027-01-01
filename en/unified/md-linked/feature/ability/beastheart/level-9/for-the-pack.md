---
action_type: Free Triggered Action
class: beastheart
cost: 11 Ferocity
distance: Self
effects:
    - effect: Your companion makes a [power roll](../../../../rule/dice/power-roll.md), which targets each enemy in a 5 [burst](../../../../rule/combat/burst.md).
      name: Effect
      roll: Power Roll + [Intuition](../../../../rule/character/intuition.md)
      tier1: 20 cold, fire, lightning, or sonic damage
      tier2: 25 cold, fire, lightning, or sonic damage
      tier3: 30 cold, fire, lightning, or sonic damage
    - effect: Your companion dies. If you are dead and in the area, you are restored to life with 1 [Stamina](../../../../rule/health/stamina.md). You and each ally in the area can spend up to 2 [Recoveries](../../../../rule/health/recoveries.md).
      name: Effect
flavor: They'd tell stories in hushed tones of your companion's last stand—if any of them lived to tell the tale.
keywords:
    - Area
    - Companion
    - Magic
level: "9"
name: For the Pack!
power_roll_characteristic: '[Intuition](../../../../rule/character/intuition.md)'
scc: mcdm.beastheart.v1/feature.ability.beastheart.level-9/for-the-pack
subclass: spark
target: Self
tier1: 20 cold, fire, lightning, or sonic damage
tier2: 25 cold, fire, lightning, or sonic damage
tier3: 30 cold, fire, lightning, or sonic damage
trigger: After taking damage, your companion is dead or [dying](../../../../rule/health/dying.md).
type: ability
---

*They'd tell stories in hushed tones of your companion's last stand—if any of them lived to tell the tale.*

| **Area, Companion, Magic** | **Free [Triggered Action](../../../../rule/combat/triggered-action.md)** |
|----------------------------|--------------------------:|
| **📏 Self**                | **🎯 Self**               |

**Trigger:** After taking damage, your companion is dead or [dying](../../../../rule/health/dying.md).

**Effect:** Your companion makes a [power roll](../../../../rule/dice/power-roll.md), which targets each enemy in a 5 [burst](../../../../rule/combat/burst.md).

**[Power Roll](../../../../rule/dice/power-roll.md) + [Intuition](../../../../rule/character/intuition.md):**

- **≤11:** 20 cold, fire, lightning, or sonic damage
- **12-16:** 25 cold, fire, lightning, or sonic damage
- **17+:** 30 cold, fire, lightning, or sonic damage

**Effect:** Your companion dies. If you are dead and in the area, you are restored to life with 1 [Stamina](../../../../rule/health/stamina.md). You and each ally in the area can spend up to 2 [Recoveries](../../../../rule/health/recoveries.md).
