---
action_type: Free Triggered Action
class: beastheart
effects:
    - effect: When someone is pushed into you, you reach out to steady an ally or send a foe careening off in another direction.
    - effect: You end the [forced movement](scc.v1:mcdm.heroes.v1/movement/forced-movement). You can then [push](scc.v1:mcdm.heroes.v1/movement/forced-movement) the creature up to a number of squares equal to 1 + your [Might](scc.v1:mcdm.heroes.v1/rule.character/might) score. The creature takes 1 damage for each square they are [force moved](scc.v1:mcdm.heroes.v1/movement/forced-movement) this way.
      name: Effect
    - cost: Spend 1 Ferocity
      effect: You and your companions can each use this free [triggered action](scc.v1:mcdm.heroes.v1/rule.combat/triggered-action) on the same [turn](scc.v1:mcdm.heroes.v1/rule.combat/turn).
feature_type: ability
file_basename: this-ones-yours
file_dpath: feature/ability/beastheart/level-2
item_id: this-ones-yours
item_name: This One's Yours
level: "2"
name: This One's Yours
scc: mcdm.beastheart.v1/feature.ability.beastheart.level-2/this-ones-yours
source: mcdm.beastheart.v1
subclass: punisher
trigger: A creature [force moved](scc.v1:mcdm.heroes.v1/movement/forced-movement) by another creature enters a space [adjacent](scc.v1:mcdm.heroes.v1/rule.combat/adjacent) to you.
type: ability
---

```ds-feature
effects:
    - effect: When someone is pushed into you, you reach out to steady an ally or send a foe careening off in another direction.
    - effect: You end the [forced movement](scc.v1:mcdm.heroes.v1/movement/forced-movement). You can then [push](scc.v1:mcdm.heroes.v1/movement/forced-movement) the creature up to a number of squares equal to 1 + your [Might](scc.v1:mcdm.heroes.v1/rule.character/might) score. The creature takes 1 damage for each square they are [force moved](scc.v1:mcdm.heroes.v1/movement/forced-movement) this way.
      name: Effect
    - cost: Spend 1 Ferocity
      effect: You and your companions can each use this free [triggered action](scc.v1:mcdm.heroes.v1/rule.combat/triggered-action) on the same [turn](scc.v1:mcdm.heroes.v1/rule.combat/turn).
feature_type: ability
metadata:
    action_type: Free Triggered Action
    class: beastheart
    effects:
        - effect: When someone is pushed into you, you reach out to steady an ally or send a foe careening off in another direction.
        - effect: You end the [forced movement](scc.v1:mcdm.heroes.v1/movement/forced-movement). You can then [push](scc.v1:mcdm.heroes.v1/movement/forced-movement) the creature up to a number of squares equal to 1 + your [Might](scc.v1:mcdm.heroes.v1/rule.character/might) score. The creature takes 1 damage for each square they are [force moved](scc.v1:mcdm.heroes.v1/movement/forced-movement) this way.
          name: Effect
        - cost: Spend 1 Ferocity
          effect: You and your companions can each use this free [triggered action](scc.v1:mcdm.heroes.v1/rule.combat/triggered-action) on the same [turn](scc.v1:mcdm.heroes.v1/rule.combat/turn).
    level: "2"
    name: This One's Yours
    scc: mcdm.beastheart.v1/feature.ability.beastheart.level-2/this-ones-yours
    subclass: punisher
    trigger: A creature [force moved](scc.v1:mcdm.heroes.v1/movement/forced-movement) by another creature enters a space [adjacent](scc.v1:mcdm.heroes.v1/rule.combat/adjacent) to you.
    type: ability
name: This One's Yours
trigger: A creature [force moved](scc.v1:mcdm.heroes.v1/movement/forced-movement) by another creature enters a space [adjacent](scc.v1:mcdm.heroes.v1/rule.combat/adjacent) to you.
type: feature
usage: Free Triggered Action
```
