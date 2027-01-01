---
disengage_bonus: "+1"
equipment_text: You wear no armor and wield only your unarmed [strikes](../rule/combat/strike.md)—which become devastating natural weapons as your ferocity grows.
file_basename: corven
file_dpath: kit
flavor: With this stormwight kit, you channel your primordial ferocity into the form of a crow, becoming stealthy and quick. Corven are tied to the mountain passes and the hot winds that flow through them. This aspect is associated with the warm and fast-rising anabatic wind.
item_id: corven
item_name: Corven
kit_type: Martial
melee_damage_bonus: +2/+2/+2
name: Corven
scc: mcdm.heroes.v1/kit/corven
source: mcdm.heroes.v1
speed_bonus: "+3"
stamina_bonus: +3 per [echelon](../rule/general/echelon.md)
type: kit
---

With this stormwight kit, you channel your primordial ferocity into the form of a crow, becoming stealthy and quick. [Corven](corven.md) are tied to the mountain passes and the hot winds that flow through them. This aspect is associated with the warm and fast-rising anabatic wind.

```ds-feature
distance: 1 [burst](../rule/combat/burst.md)
effects:
    - roll: Power Roll + [Agility](../rule/character/agility.md)
      tier1: 3 damage
      tier2: 6 damage
      tier3: 8 damage
    - effect: You can [shift](../movement/shifting.md) up to 2 squares before or after making the [power roll](../rule/dice/power-roll.md).
      name: Effect
feature_type: ability
flavor: Foes who try to close in around you do so at their peril.
keywords:
    - Area
    - '[Melee](../rule/combat/melee.md)'
    - Weapon
metadata:
    action_type: Main action
    distance: 1 [burst](../rule/combat/burst.md)
    effects:
        - roll: Power Roll + [Agility](../rule/character/agility.md)
          tier1: 3 damage
          tier2: 6 damage
          tier3: 8 damage
        - effect: You can [shift](../movement/shifting.md) up to 2 squares before or after making the [power roll](../rule/dice/power-roll.md).
          name: Effect
    flavor: Foes who try to close in around you do so at their peril.
    keywords:
        - Area
        - '[Melee](../rule/combat/melee.md)'
        - Weapon
    name: Wing Buffet
    power_roll_characteristic: '[Agility](../rule/character/agility.md)'
    subtype: signature
    target: Each enemy in the area
    tier1: 3 damage
    tier2: 6 damage
    tier3: 8 damage
    type: ability
name: Wing Buffet
target: Each enemy in the area
type: feature
usage: Main action
```
