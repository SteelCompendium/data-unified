---
action_type: '[Triggered Action](scc.v1:mcdm.heroes.v1/rule.combat/triggered-action)'
class: beastheart
distance: '[Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee) 1'
effects:
    - effect: The target takes half the damage.
      name: Effect
    - cost: Spend 1 Ferocity
      effect: You spend a [Recovery](scc.v1:mcdm.heroes.v1/rule.health/recoveries) without regaining [Stamina](scc.v1:mcdm.heroes.v1/rule.health/stamina), and the target regains [Stamina](scc.v1:mcdm.heroes.v1/rule.health/stamina) equal to your [recovery value](scc.v1:mcdm.heroes.v1/rule.health/recoveries).
flavor: You siphon away the pain and endure it yourself.
keywords:
    - Magic
level: "1"
name: The Pack Defends
scc: mcdm.beastheart.v1/feature.ability.beastheart.level-1/the-pack-defends
subclass: guardian
target: One ally
trigger: The target takes damage.
type: ability
---

*You siphon away the pain and endure it yourself.*

| **Magic**      | **[Triggered Action](scc.v1:mcdm.heroes.v1/rule.combat/triggered-action)** |
|----------------|---------------------:|
| **📏 [Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee) 1** |      **🎯 One ally** |

**Trigger:** The target takes damage.

**Effect:** The target takes half the damage.

**Spend 1 Ferocity:** You spend a [Recovery](scc.v1:mcdm.heroes.v1/rule.health/recoveries) without regaining [Stamina](scc.v1:mcdm.heroes.v1/rule.health/stamina), and the target regains [Stamina](scc.v1:mcdm.heroes.v1/rule.health/stamina) equal to your [recovery value](scc.v1:mcdm.heroes.v1/rule.health/recoveries).
