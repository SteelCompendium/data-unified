---
agility: -1
ev: "96"
file_basename: crucible-dragon
file_dpath: monster/dragon/statblock
free_strike: 7
immunities:
    - Fire 6
intuition: 3
item_id: crucible-dragon
item_name: Crucible Dragon
keywords:
    - Dragon
    - Elemental
level: 6
might: 4
name: Crucible Dragon
organization: Solo
presence: 2
reason: 3
scc: mcdm.monsters.v1/monster.dragon.statblock/crucible-dragon
size: "4"
source: mcdm.monsters.v1
speed: 8
stability: 6
stamina: "450"
type: statblock
---

```ds-sb
agility: -1
ev: "96"
features:
    - effects:
        - effect: At the end of each of their turns, the dragon can take 10 damage to end one effect on them that can be ended by a saving throw. This damage can't be reduced in any way.
          name: End Effect
        - effect: The dragon can take two turns each round. They can't take turns consecutively.
          name: Solo Turns
      feature_type: trait
      icon: ☠️
      name: Solo Monster
      type: feature
    - effects:
        - effect: The dragon's scales create a 3 aura of magnetism around them that affects large masses of metal. Any creature who enters the area for the first time in a round or starts their turn there while wearing metal or while slagged (see Slag Spew) is pulled up to 2 squares toward the dragon. A creature pulled this way who has M < 3 is unable to willingly move away from the dragon.
      feature_type: trait
      icon: ❇️
      name: Magnetized Wyrmscale Aura
      type: feature
    - ability_type: Signature Ability
      distance: 10 x 2 line within 1
      effects:
        - effect: Each target makes an Agility test.
          name: Effect
          tier1: 13 fire damage; the target is slagged (save ends)
          tier2: 10 fire damage; the target is slagged (save ends)
          tier3: 6 fire damage
        - effect: A slagged target is coated in molten metal and takes 2d6 fire damage at the start of each of their turns. If a slagged target has M < 3 they are [restrained](scc.v1:mcdm.heroes.v1/condition/restrained) (save ends) whenever they take cold damage.
      feature_type: ability
      icon: "\U0001F533"
      keywords:
        - Area
        - Magic
      name: Slag Spew
      target: Each creature and object in the area
      type: feature
      usage: Main action
    - distance: Melee 3
      effects:
        - roll: Power Roll + 4
          tier1: 11 damage; M < 2 [prone](scc.v1:mcdm.heroes.v1/condition/prone)
          tier2: 17 damage; M < 3 [prone](scc.v1:mcdm.heroes.v1/condition/prone)
          tier3: 20 damage; M < 4 [prone](scc.v1:mcdm.heroes.v1/condition/prone)
        - effect: The dragon can make a [free strike](scc.v1:mcdm.heroes.v1/feature.common.main-actions/free-strike) against each slagged target knocked [prone](scc.v1:mcdm.heroes.v1/condition/prone) this way.
          name: Effect
        - cost: 1 Malice
          effect: The strike deals 1d6 cold damage.
      feature_type: ability
      icon: "\U0001F5E1"
      keywords:
        - Melee
        - Strike
        - Weapon
      name: Forge Hammer Tail Slam
      target: Two creatures or objects
      type: feature
      usage: Main action
    - effects:
        - effect: Once per round while the dragon is [flying](scc.v1:mcdm.heroes.v1/movement/fly) using their Thermodynamic Flight ability, they give off a blast of steam to extend the duration of their flight until the end of the next round. Each creature in a 4 cube within 1 underneath the dragon when they use this ability takes 7 fire damage.
      feature_type: trait
      icon: ⭐️
      name: Heat Buffer
      type: feature
    - cost: 1 Malice
      distance: 2 burst
      effects:
        - effect: The dragon expels blistering steam, dealing 7 fire damage to each target in the area. The dragon then [shifts](scc.v1:mcdm.heroes.v1/movement/shifting) up to their speed vertically and can [fly](scc.v1:mcdm.heroes.v1/movement/fly) until the end of the round. The dragon loses their ability to fly until they use Thermodynamic Flight again.
          name: Effect
      feature_type: ability
      icon: ❇️
      keywords:
        - Area
      name: Thermodynamic Flight
      target: Each enemy in the area
      type: feature
      usage: Maneuver
    - cost: 1 Malice
      distance: Self
      effects:
        - effect: The dragon drops to the ground and uses Forge Hammer Tail Slam, which deals an extra 4 damage for each square they descended.
          name: Effect
      feature_type: ability
      icon: ❗️
      name: Hammer and Anvil
      target: Self
      trigger: While [flying](scc.v1:mcdm.heroes.v1/movement/fly), the dragon starts their turn or moves.
      type: feature
      usage: Free triggered action
    - cost: 1 Malice
      distance: 3 burst
      effects:
        - effect: The target must be size 2 or smaller.
          name: Special
          roll: Power Roll + 4
          tier1: Push 5
          tier2: Push 7
          tier3: Push 10, ignoring [stability](scc.v1:mcdm.heroes.v1/rule.character/stability)
      feature_type: ability
      icon: ❗️
      keywords:
        - Area
        - Magic
      name: Polarize Aura
      target: Each creature and object in the area
      trigger: The dragon is targeted by two melee strikes in the current turn.
      type: feature
      usage: Triggered action
    - cost: Villain Action 1
      distance: 6 burst
      effects:
        - roll: Power Roll + 4
          tier1: 4 fire damage; I < 2 [frightened](scc.v1:mcdm.heroes.v1/condition/frightened) (save ends)
          tier2: 6 fire damage; I < 3 [frightened](scc.v1:mcdm.heroes.v1/condition/frightened) (save ends)
          tier3: 8 fire damage; I < 4 [frightened](scc.v1:mcdm.heroes.v1/condition/frightened) (save ends)
      feature_type: ability
      icon: ☠️
      keywords:
        - Area
        - Magic
      name: Heart of the Forge
      target: Each enemy in the area
      type: feature
      usage: '-'
    - cost: Villain Action 2
      distance: Self
      effects:
        - effect: Shields embedded under the dragon's scales emerge, and the dragon gains damage immunity 6 at the start of each round until the end of the encounter. If the dragon takes any damage, they lose this immunity until the end of the current round.
          name: Effect
      feature_type: ability
      icon: ☠️
      name: Subdermal Shielding
      target: Self
      type: feature
      usage: '-'
    - cost: Villain Action 3
      distance: 10 burst
      effects:
        - effect: Each target makes a **Might test**.
          name: Effect
          tier1: 16 damage; pull 10 or push 10
          tier2: 13 damage; pull 8 or push 8
          tier3: 7 damage; pull 5 or push 5.
      feature_type: ability
      icon: ☠️
      name: Polarity Chaos
      target: Each creature and object in the area
      type: feature
      usage: '-'
free_strike: 7
immunities:
    - Fire 6
intuition: 3
keywords:
    - Dragon
    - Elemental
level: 6
metadata:
    scc: mcdm.monsters.v1/monster.dragon.statblock/crucible-dragon
    source: mcdm.monsters.v1
might: 4
name: Crucible Dragon
organization: Solo
presence: 2
reason: 3
role: ""
size: "4"
speed: 8
stability: 6
stamina: "450"
type: statblock
```
