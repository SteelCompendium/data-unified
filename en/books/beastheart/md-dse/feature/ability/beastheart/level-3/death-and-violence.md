---
action_type: Triggered Action
class: beastheart
cost: 7 Ferocity
cost_amount: "7"
cost_resource: Ferocity
distance: '[Ranged](scc.v1:mcdm.heroes.v1/rule.combat/ranged) 10'
effects:
    - effect: 'The target dies. You [teleport](scc.v1:mcdm.heroes.v1/movement/teleport) to the target''s space, [shift](scc.v1:mcdm.heroes.v1/movement/shifting) up to a number of squares equal to your [Might](scc.v1:mcdm.heroes.v1/rule.character/might) score, and can then make a [melee](scc.v1:mcdm.heroes.v1/rule.combat/melee) [free strike](scc.v1:mcdm.heroes.v1/feature.common.main-actions/free-strike). You then make the following [power roll](scc.v1:mcdm.heroes.v1/rule.dice/power-roll), targeting each enemy within 5 squares of the target:'
      name: Effect
      roll: Power Roll + [Might](scc.v1:mcdm.heroes.v1/rule.character/might)
      tier1: P < WEAK [frightened](scc.v1:mcdm.heroes.v1/condition/frightened) (save ends)
      tier2: 4 psychic damage; P < AVERAGE [frightened](scc.v1:mcdm.heroes.v1/condition/frightened) (save ends)
      tier3: 8 psychic damage; P < STRONG [frightened](scc.v1:mcdm.heroes.v1/condition/frightened) (save ends)
feature_type: ability
file_basename: death-and-violence
file_dpath: feature/ability/beastheart/level-3
flavor: You leap from your foe's corpse.
item_id: death-and-violence
item_name: Death and Violence
keywords:
    - Beastheart
    - Magic
    - '[Ranged](scc.v1:mcdm.heroes.v1/rule.combat/ranged)'
level: "3"
name: Death and Violence
power_roll_characteristic: '[Might](scc.v1:mcdm.heroes.v1/rule.character/might)'
scc: mcdm.beastheart.v1/feature.ability.beastheart.level-3/death-and-violence
source: mcdm.beastheart.v1
target: One creature
tier1: P < WEAK [frightened](scc.v1:mcdm.heroes.v1/condition/frightened) (save ends)
tier2: 4 psychic damage; P < AVERAGE [frightened](scc.v1:mcdm.heroes.v1/condition/frightened) (save ends)
tier3: 8 psychic damage; P < STRONG [frightened](scc.v1:mcdm.heroes.v1/condition/frightened) (save ends)
trigger: Your companion uses an ability that reduces the target to 0 [Stamina](scc.v1:mcdm.heroes.v1/rule.health/stamina).
type: ability
---

```ds-feature
cost: 7 Ferocity
distance: '[Ranged](scc.v1:mcdm.heroes.v1/rule.combat/ranged) 10'
effects:
    - effect: 'The target dies. You [teleport](scc.v1:mcdm.heroes.v1/movement/teleport) to the target''s space, [shift](scc.v1:mcdm.heroes.v1/movement/shifting) up to a number of squares equal to your [Might](scc.v1:mcdm.heroes.v1/rule.character/might) score, and can then make a [melee](scc.v1:mcdm.heroes.v1/rule.combat/melee) [free strike](scc.v1:mcdm.heroes.v1/feature.common.main-actions/free-strike). You then make the following [power roll](scc.v1:mcdm.heroes.v1/rule.dice/power-roll), targeting each enemy within 5 squares of the target:'
      name: Effect
      roll: Power Roll + [Might](scc.v1:mcdm.heroes.v1/rule.character/might)
      tier1: P < WEAK [frightened](scc.v1:mcdm.heroes.v1/condition/frightened) (save ends)
      tier2: 4 psychic damage; P < AVERAGE [frightened](scc.v1:mcdm.heroes.v1/condition/frightened) (save ends)
      tier3: 8 psychic damage; P < STRONG [frightened](scc.v1:mcdm.heroes.v1/condition/frightened) (save ends)
feature_type: ability
flavor: You leap from your foe's corpse.
keywords:
    - Beastheart
    - Magic
    - '[Ranged](scc.v1:mcdm.heroes.v1/rule.combat/ranged)'
metadata:
    action_type: Triggered Action
    class: beastheart
    cost: 7 Ferocity
    distance: '[Ranged](scc.v1:mcdm.heroes.v1/rule.combat/ranged) 10'
    effects:
        - effect: 'The target dies. You [teleport](scc.v1:mcdm.heroes.v1/movement/teleport) to the target''s space, [shift](scc.v1:mcdm.heroes.v1/movement/shifting) up to a number of squares equal to your [Might](scc.v1:mcdm.heroes.v1/rule.character/might) score, and can then make a [melee](scc.v1:mcdm.heroes.v1/rule.combat/melee) [free strike](scc.v1:mcdm.heroes.v1/feature.common.main-actions/free-strike). You then make the following [power roll](scc.v1:mcdm.heroes.v1/rule.dice/power-roll), targeting each enemy within 5 squares of the target:'
          name: Effect
          roll: Power Roll + [Might](scc.v1:mcdm.heroes.v1/rule.character/might)
          tier1: P < WEAK [frightened](scc.v1:mcdm.heroes.v1/condition/frightened) (save ends)
          tier2: 4 psychic damage; P < AVERAGE [frightened](scc.v1:mcdm.heroes.v1/condition/frightened) (save ends)
          tier3: 8 psychic damage; P < STRONG [frightened](scc.v1:mcdm.heroes.v1/condition/frightened) (save ends)
    flavor: You leap from your foe's corpse.
    keywords:
        - Beastheart
        - Magic
        - '[Ranged](scc.v1:mcdm.heroes.v1/rule.combat/ranged)'
    level: "3"
    name: Death and Violence
    power_roll_characteristic: '[Might](scc.v1:mcdm.heroes.v1/rule.character/might)'
    scc: mcdm.beastheart.v1/feature.ability.beastheart.level-3/death-and-violence
    target: One creature
    tier1: P < WEAK [frightened](scc.v1:mcdm.heroes.v1/condition/frightened) (save ends)
    tier2: 4 psychic damage; P < AVERAGE [frightened](scc.v1:mcdm.heroes.v1/condition/frightened) (save ends)
    tier3: 8 psychic damage; P < STRONG [frightened](scc.v1:mcdm.heroes.v1/condition/frightened) (save ends)
    trigger: Your companion uses an ability that reduces the target to 0 [Stamina](scc.v1:mcdm.heroes.v1/rule.health/stamina).
    type: ability
name: Death and Violence
target: One creature
trigger: Your companion uses an ability that reduces the target to 0 [Stamina](scc.v1:mcdm.heroes.v1/rule.health/stamina).
type: feature
usage: Triggered Action
```
