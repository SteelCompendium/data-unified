---
action_type: '[Main action](scc.v1:mcdm.heroes.v1/rule.combat/turn)'
class: beastheart
distance: '[Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee) 1 or [ranged](scc.v1:mcdm.heroes.v1/rule.combat/ranged) 5'
effects:
    - roll: Power Roll + [Might](scc.v1:mcdm.heroes.v1/rule.character/might)
      tier1: 2 + M cold, fire, lightning, or sonic damage
      tier2: 4 + M cold, fire, lightning, or sonic damage
      tier3: 6 + M cold, fire, lightning, or sonic damage
    - effect: You can spend 1 [surge](scc.v1:mcdm.heroes.v1/rule.resource/surge) without gaining its benefits. If you do, your companion can use this ability as a free [triggered action](scc.v1:mcdm.heroes.v1/rule.combat/triggered-action), targeting a different creature or object with the same [power roll](scc.v1:mcdm.heroes.v1/rule.dice/power-roll), but they don't trigger this effect.
      name: Effect
feature_type: ability
file_basename: stormrage
file_dpath: feature/ability/beastheart/level-1
flavor: Lances of primordial energy leap from you and your companion to sear, crush, or freeze your foe.
item_id: stormrage
item_name: Stormrage
keywords:
    - Beastheart
    - Magic
    - '[Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee)'
    - '[Ranged](scc.v1:mcdm.heroes.v1/rule.combat/ranged)'
    - '[Strike](scc.v1:mcdm.heroes.v1/rule.combat/strike)'
    - Weapon
level: "1"
name: Stormrage
power_roll_characteristic: '[Might](scc.v1:mcdm.heroes.v1/rule.character/might)'
scc: mcdm.beastheart.v1/feature.ability.beastheart.level-1/stormrage
source: mcdm.beastheart.v1
subtype: signature
target: One creature or object
tier1: 2 + M cold, fire, lightning, or sonic damage
tier2: 4 + M cold, fire, lightning, or sonic damage
tier3: 6 + M cold, fire, lightning, or sonic damage
type: ability
---

```ds-feature
distance: '[Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee) 1 or [ranged](scc.v1:mcdm.heroes.v1/rule.combat/ranged) 5'
effects:
    - roll: Power Roll + [Might](scc.v1:mcdm.heroes.v1/rule.character/might)
      tier1: 2 + M cold, fire, lightning, or sonic damage
      tier2: 4 + M cold, fire, lightning, or sonic damage
      tier3: 6 + M cold, fire, lightning, or sonic damage
    - effect: You can spend 1 [surge](scc.v1:mcdm.heroes.v1/rule.resource/surge) without gaining its benefits. If you do, your companion can use this ability as a free [triggered action](scc.v1:mcdm.heroes.v1/rule.combat/triggered-action), targeting a different creature or object with the same [power roll](scc.v1:mcdm.heroes.v1/rule.dice/power-roll), but they don't trigger this effect.
      name: Effect
feature_type: ability
flavor: Lances of primordial energy leap from you and your companion to sear, crush, or freeze your foe.
keywords:
    - Beastheart
    - Magic
    - '[Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee)'
    - '[Ranged](scc.v1:mcdm.heroes.v1/rule.combat/ranged)'
    - '[Strike](scc.v1:mcdm.heroes.v1/rule.combat/strike)'
    - Weapon
metadata:
    action_type: '[Main action](scc.v1:mcdm.heroes.v1/rule.combat/turn)'
    class: beastheart
    distance: '[Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee) 1 or [ranged](scc.v1:mcdm.heroes.v1/rule.combat/ranged) 5'
    effects:
        - roll: Power Roll + [Might](scc.v1:mcdm.heroes.v1/rule.character/might)
          tier1: 2 + M cold, fire, lightning, or sonic damage
          tier2: 4 + M cold, fire, lightning, or sonic damage
          tier3: 6 + M cold, fire, lightning, or sonic damage
        - effect: You can spend 1 [surge](scc.v1:mcdm.heroes.v1/rule.resource/surge) without gaining its benefits. If you do, your companion can use this ability as a free [triggered action](scc.v1:mcdm.heroes.v1/rule.combat/triggered-action), targeting a different creature or object with the same [power roll](scc.v1:mcdm.heroes.v1/rule.dice/power-roll), but they don't trigger this effect.
          name: Effect
    flavor: Lances of primordial energy leap from you and your companion to sear, crush, or freeze your foe.
    keywords:
        - Beastheart
        - Magic
        - '[Melee](scc.v1:mcdm.heroes.v1/rule.combat/melee)'
        - '[Ranged](scc.v1:mcdm.heroes.v1/rule.combat/ranged)'
        - '[Strike](scc.v1:mcdm.heroes.v1/rule.combat/strike)'
        - Weapon
    level: "1"
    name: Stormrage
    power_roll_characteristic: '[Might](scc.v1:mcdm.heroes.v1/rule.character/might)'
    scc: mcdm.beastheart.v1/feature.ability.beastheart.level-1/stormrage
    subtype: signature
    target: One creature or object
    tier1: 2 + M cold, fire, lightning, or sonic damage
    tier2: 4 + M cold, fire, lightning, or sonic damage
    tier3: 6 + M cold, fire, lightning, or sonic damage
    type: ability
name: Stormrage
target: One creature or object
type: feature
usage: '[Main action](scc.v1:mcdm.heroes.v1/rule.combat/turn)'
```
