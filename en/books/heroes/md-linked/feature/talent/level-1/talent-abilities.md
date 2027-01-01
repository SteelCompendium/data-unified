---
class: talent
effects:
    - effect: You manifest a variety of psionic powers that let you impact the environment, bolster your allies, and empower yourself. You can choose abilities across different [talent traditions](talent-tradition.md) or focus on abilities tied to your chosen tradition to dedicate yourself to its power.
    - effect: |-
        ##### Signature Abilities

        Choose two [signature abilities](../../../rule/combat/signature-ability.md) from the following options. [Signature abilities](../../../rule/combat/signature-ability.md) can be used at will. (*Quick Build:* [Incinerate](../../ability/talent/level-1/incinerate.md), [Kinetic Grip](../../ability/talent/level-1/kinetic-grip.md).)
    - effect: |-
        ##### Heroic Abilities

        You know a range of [heroic abilities](../../../rule/general/heroic-ability.md), all of which cost clarity to fuel them.
    - effect: |-
        ###### 3-Clarity Ability

        Choose one [heroic ability](../../../rule/general/heroic-ability.md) from the following options, each of which costs 3 clarity to use. (*Quick Build:* [Choke](../../ability/talent/level-1/choke.md).)
    - effect: |-
        ###### 5-Clarity Ability

        Choose one [heroic ability](../../../rule/general/heroic-ability.md) from the following options, each of which costs 5 clarity to use. (*Quick Build:* [Inertia Soak](../../ability/talent/level-1/inertia-soak.md).)
level: "1"
name: Talent Abilities
scc: mcdm.heroes.v1/feature.talent.level-1/talent-abilities
type: feature
---

You manifest a variety of psionic powers that let you impact the environment, bolster your allies, and empower yourself. You can choose abilities across different [talent traditions](talent-tradition.md) or focus on abilities tied to your chosen tradition to dedicate yourself to its power.

## Signature Abilities

Choose two [signature abilities](../../../rule/combat/signature-ability.md) from the following options. [Signature abilities](../../../rule/combat/signature-ability.md) can be used at will. (*Quick Build:* [Incinerate](../../ability/talent/level-1/incinerate.md), [Kinetic Grip](../../ability/talent/level-1/kinetic-grip.md).)

### Entropic Bolt {data-scc="mcdm.heroes.v1/feature.ability.talent.level-1/entropic-bolt" data-subtype="signature"}


*You advance an enemy's age for a moment.*

| **Chronopathy, Psionic, [Ranged](../../../rule/combat/ranged.md), [Strike](../../../rule/combat/strike.md)** |               **[Main action](../../../rule/combat/turn.md)** |
|------------------------------------------|------------------------------:|
| **📏 [Ranged](../../../rule/combat/ranged.md) 10**                         | **🎯 One creature or object** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Presence](../../../rule/character/presence.md):**

- **≤11:** 2 + P corruption damage; P < WEAK, [slowed](../../../condition/slowed.md) (save ends)
- **12-16:** 3 + P corruption damage; P < AVERAGE, [slowed](../../../condition/slowed.md) (save ends)
- **17+:** 5 + P corruption damage; P < STRONG, [slowed](../../../condition/slowed.md) (save ends)

**Effect:** The target takes an extra 1 corruption damage for each additional time they are targeted by this ability during the encounter.

**Strained:** You gain 1 clarity when you obtain a tier 2 or tier 3 outcome on the [power roll](../../../rule/dice/power-roll.md).

### Hoarfrost {data-scc="mcdm.heroes.v1/feature.ability.talent.level-1/hoarfrost" data-subtype="signature"}


*You blast a foe with a pulse of cold energy.*

| **Cryokinesis, Psionic, [Ranged](../../../rule/combat/ranged.md)**, **Strike** |     **[Main action](../../../rule/combat/turn.md)** |
|----------------------------------------------|--------------------:|
| **📏 [Ranged](../../../rule/combat/ranged.md) 10**                             | **🎯 One creature** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Reason](../../../rule/character/reason.md):**

- **≤11:** 2 + R cold damage; M < WEAK, [slowed](../../../condition/slowed.md) ([EoT](../../../rule/combat/end-of-turn.md))
- **12-16:** 4 + R cold damage; M < AVERAGE, [slowed](../../../condition/slowed.md) ([EoT](../../../rule/combat/end-of-turn.md))
- **17+:** 6 + R cold damage; M < STRONG, [slowed](../../../condition/slowed.md) ([EoT](../../../rule/combat/end-of-turn.md))

**Strained:** You are [slowed](../../../condition/slowed.md) until the end of your next [turn](../../../rule/combat/turn.md). Additionally, a target [slowed](../../../condition/slowed.md) by this ability is [restrained](../../../condition/restrained.md) instead.

### Incinerate {data-scc="mcdm.heroes.v1/feature.ability.talent.level-1/incinerate" data-subtype="signature"}


*The air erupts into a column of smokeless flame.*

| **Area, Fire, Psionic, Pyrokinesis, [Ranged](../../../rule/combat/ranged.md)** |               **[Main action](../../../rule/combat/turn.md)** |
|----------------------------------------------|------------------------------:|
| **📏 3 [cube](../../../rule/combat/cube.md) within 10**                      | **🎯 Each enemy in the area** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Reason](../../../rule/character/reason.md):**

- **≤11:** 2 fire damage
- **12-16:** 4 fire damage
- **17+:** 6 fire damage

**Effect:** A column of fire remains in the area until the start of your next [turn](../../../rule/combat/turn.md). Each enemy who enters the area for the first time in a [combat round](../../../rule/combat/combat-round.md) or starts their turn there takes 2 fire damage.

**Strained:** The size of the [cube](../../../rule/combat/cube.md) increases by 2, but the fire disappears at the end of your [turn](../../../rule/combat/turn.md).

### Kinetic Grip {data-scc="mcdm.heroes.v1/feature.ability.talent.level-1/kinetic-grip" data-subtype="signature"}


*You lift and hurl your foe away from you.*

| **Psionic, [Ranged](../../../rule/combat/ranged.md), Telekinesis** |               **[Main action](../../../rule/combat/turn.md)** |
|----------------------------------|------------------------------:|
| **📏 [Ranged](../../../rule/combat/ranged.md) 10**                 | **🎯 One creature or object** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Reason](../../../rule/character/reason.md):**

- **≤11:** [Slide](../../../movement/forced-movement.md) 2 + R
- **12-16:** [Slide](../../../movement/forced-movement.md) 4 + R
- **17+:** [Slide](../../../movement/forced-movement.md) 6 + R; [prone](../../../condition/prone.md)

**Strained:** You must vertical [push](../../../movement/forced-movement.md) the target instead of [sliding](../../../movement/forced-movement.md) them.

### Kinetic Pulse {data-scc="mcdm.heroes.v1/feature.ability.talent.level-1/kinetic-pulse" data-subtype="signature"}


*The force of your mind hurls enemies backward.*

| **Area, Psionic, Telepathy** |               **[Main action](../../../rule/combat/turn.md)** |
|------------------------------|------------------------------:|
| **📏 1 [burst](../../../rule/combat/burst.md)**               | **🎯 Each enemy in the area** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Reason](../../../rule/character/reason.md):**

- **≤11:** 2 psychic damage
- **12-16:** 5 psychic damage; [push](../../../movement/forced-movement.md) 1
- **17+:** 7 psychic damage; [push](../../../movement/forced-movement.md) 2

**Strained:** The size of the [burst](../../../rule/combat/burst.md) increases by 2, and you are [bleeding](../../../condition/bleeding.md) until the start of your next [turn](../../../rule/combat/turn.md).

### Materialize {data-scc="mcdm.heroes.v1/feature.ability.talent.level-1/materialize" data-subtype="signature"}


*You picture an object in your mind and give it form—directly above your opponent's head.*

| **Psionic, [Ranged](../../../rule/combat/ranged.md), Resopathy, [Strike](../../../rule/combat/strike.md)** |               **[Main action](../../../rule/combat/turn.md)** |
|----------------------------------------|------------------------------:|
| **📏 [Ranged](../../../rule/combat/ranged.md) 10**                       | **🎯 One creature or object** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Reason](../../../rule/character/reason.md):**

- **≤11:** 3 + R damage
- **12-16:** 5 + R damage
- **17+:** 8 + R damage

**Effect:** A worthless [size](../../../rule/character/size.md) 1M object drops onto the target to deal the damage, then rolls into an [adjacent](../../../rule/combat/adjacent.md) unoccupied space of your choice. The object is made of wood, stone, or metal (your choice).

**Strained:** The object explodes after the damage is dealt, and each creature [adjacent](../../../rule/combat/adjacent.md) to the target takes damage equal to your [Reason](../../../rule/character/reason.md) score. You also take damage equal to your [Reason](../../../rule/character/reason.md) score that can't be reduced in any way.

### Optic Blast {data-scc="mcdm.heroes.v1/feature.ability.talent.level-1/optic-blast" data-subtype="signature"}


*Your eyes emit rays of powerful enervating force.*

| **Metamorphosis, Psionic, [Ranged](../../../rule/combat/ranged.md)**, **Strike** |               **[Main action](../../../rule/combat/turn.md)** |
|------------------------------------------------|------------------------------:|
| **📏 [Ranged](../../../rule/combat/ranged.md) 10**                               | **🎯 One creature or object** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Reason](../../../rule/character/reason.md):**

- **≤11:** 2 + R damage; M < WEAK, [prone](../../../condition/prone.md)
- **12-16:** 4 + R damage; M < AVERAGE, [prone](../../../condition/prone.md)
- **17+:** 6 + R damage; M < STRONG, [prone](../../../condition/prone.md)

**Effect:** When targeting an object with a solid reflective surface or a creature carrying or wearing such an object (such as a mirror, an unpainted metal shield, or shiny metal plate armor), you can target one additional creature or object within 3 squares of the first target.

**Strained:** You gain 1 [surge](../../../rule/resource/surge.md) that you can use immediately, and you take damage equal to your [Reason](../../../rule/character/reason.md) score that can't be reduced in any way.

### Spirit Sword {data-scc="mcdm.heroes.v1/feature.ability.talent.level-1/spirit-sword" data-subtype="signature"}


*You form a blade of mind energy and stab your target, invigorating yourself.*

| **Animapathy, [Melee](../../../rule/combat/melee.md), Psionic, [Strike](../../../rule/combat/strike.md)** |               **[Main action](../../../rule/combat/turn.md)** |
|----------------------------------------|------------------------------:|
| **📏 [Melee](../../../rule/combat/melee.md) 2**                         | **🎯 One creature or object** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Presence](../../../rule/character/presence.md):**

- **≤11:** 3 + P damage
- **12-16:** 6 + P damage
- **17+:** 9 + P damage

**Effect:** You gain 1 [surge](../../../rule/resource/surge.md).

**Strained:** The target takes an extra 3 damage. You also take 3 damage that can't be reduced in any way.

## Heroic Abilities

You know a range of [heroic abilities](../../../rule/general/heroic-ability.md), all of which cost clarity to fuel them.

### 3-Clarity Ability

Choose one [heroic ability](../../../rule/general/heroic-ability.md) from the following options, each of which costs 3 clarity to use. (*Quick Build:* [Choke](../../ability/talent/level-1/choke.md).)

### Awe {data-scc="mcdm.heroes.v1/feature.ability.talent.level-1/awe" data-cost="3 Clarity"}


*You project psionic energy out to a creature and take on a new visage in their mind.*

| **Psionic, [Ranged](../../../rule/combat/ranged.md), [Strike](../../../rule/combat/strike.md), Telepathy** |     **[Main action](../../../rule/combat/turn.md)** |
|----------------------------------------|--------------------:|
| **📏 [Ranged](../../../rule/combat/ranged.md) 10**                       | **🎯 One creature** |

**Effect:** If you target an ally, they gain [temporary Stamina](../../../rule/health/temporary-stamina.md) equal to three times your [Presence](../../../rule/character/presence.md) score, and they can end one effect on them that is ended by a [saving throw](../../../rule/general/saving-throw.md) or that ends at the end of their [turn](../../../rule/combat/turn.md). If you target an enemy, you make a [power roll](../../../rule/dice/power-roll.md).

**[Power Roll](../../../rule/dice/power-roll.md) + [Presence](../../../rule/character/presence.md):**

- **≤11:** 3 + P psychic damage; I < WEAK, [frightened](../../../condition/frightened.md) (save ends)
- **12-16:** 6 + P psychic damage; I < AVERAGE, [frightened](../../../condition/frightened.md) (save ends)
- **17+:** 9 + P psychic damage; I < STRONG, [frightened](../../../condition/frightened.md) (save ends)

### Choke {data-scc="mcdm.heroes.v1/feature.ability.talent.level-1/choke" data-cost="3 Clarity"}


*You crush a foe in a telekinetic grip.*

| **Psionic, [Ranged](../../../rule/combat/ranged.md)**, **Strike, Telekinesis** |     **[Main action](../../../rule/combat/turn.md)** |
|----------------------------------------------|--------------------:|
| **📏 [Ranged](../../../rule/combat/ranged.md) 10**                             | **🎯 One creature** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Reason](../../../rule/character/reason.md):**

- **≤11:** 3 + R damage; M < WEAK, [slowed](../../../condition/slowed.md) (save ends)
- **12-16:** 5 + R damage; M < AVERAGE, [slowed](../../../condition/slowed.md) (save ends)
- **17+:** 8 + R damage; M < STRONG, [restrained](../../../condition/restrained.md) (save ends)

**Effect:** You can vertical [pull](../../../movement/forced-movement.md) the target up to 2 squares. If the target is made [restrained](../../../condition/restrained.md) by this ability, this [forced movement](../../../movement/forced-movement.md) ignores their [stability](../../../rule/character/stability.md).

### Precognition {data-scc="mcdm.heroes.v1/feature.ability.talent.level-1/precognition" data-cost="3 Clarity"}


*You give a target a glimpse into the future so that they're ready for what comes next.*

| **Chronopathy, [Melee](../../../rule/combat/melee.md), Psionic** |         **[Main action](../../../rule/combat/turn.md)** |
|---------------------------------|------------------------:|
| **📏 [Melee](../../../rule/combat/melee.md) 2**                  | **🎯 Self or one ally** |

**Effect:** [Ability rolls](../../../rule/dice/ability-roll.md) made against the target take a [bane](../../../rule/dice/bane.md) until the start of your next [turn](../../../rule/combat/turn.md). Whenever the target takes damage while under this effect, they can use a [triggered action](../../../rule/combat/triggered-action.md) to make a [free strike](../../common/main-actions/free-strike.md) against the source of the damage.

### Smolder {data-scc="mcdm.heroes.v1/feature.ability.talent.level-1/smolder" data-cost="3 Clarity"}


*Smoke flows from your enemy like tears as their skin begins to blacken and flake.*

| **Psionic, Pyrokinesis, [Ranged](../../../rule/combat/ranged.md), [Strike](../../../rule/combat/strike.md)** |     **[Main action](../../../rule/combat/turn.md)** |
|------------------------------------------|--------------------:|
| **📏 [Ranged](../../../rule/combat/ranged.md) 10**                         | **🎯 One creature** |

**Effect:** Choose the [damage type](../../../rule/damage/damage-type.md) and the weakness for this ability from one of the following: acid, corruption, or fire. The target takes damage before this ability imposes any weakness.

**[Power Roll](../../../rule/dice/power-roll.md) + [Reason](../../../rule/character/reason.md):**

- **≤11:** 3 + R damage; R < WEAK, the target has weakness 5 (save ends)
- **12-16:** 6 + R damage; R < AVERAGE, the target has weakness 5 (save ends)
- **17+:** 9 + R damage; R < STRONG, the target has weakness equal to 5 + your [Reason](../../../rule/character/reason.md) score (save ends)

### 5-Clarity Ability

Choose one [heroic ability](../../../rule/general/heroic-ability.md) from the following options, each of which costs 5 clarity to use. (*Quick Build:* [Inertia Soak](../../ability/talent/level-1/inertia-soak.md).)

### Flashback {data-scc="mcdm.heroes.v1/feature.ability.talent.level-1/flashback" data-cost="5 Clarity"}


*The target is thrown several seconds back through time and gets to do it all again.*

| **Chronopathy, Psionic, [Ranged](../../../rule/combat/ranged.md)** |            **[Maneuver](../../../rule/combat/turn.md)** |
|----------------------------------|------------------------:|
| **📏 [Ranged](../../../rule/combat/ranged.md) 10**                 | **🎯 Self or one ally** |

**Effect:** The target uses an ability with a base [Heroic Resource](../../../rule/resource/heroic-resource.md) cost of 7 or lower that they've previously used this round, without needing to spend the base cost. Augmentations to the ability can be paid for as usual.

**Strained:** You take 1d6 damage and are [slowed](../../../condition/slowed.md) (save ends).

### Inertia Soak {data-scc="mcdm.heroes.v1/feature.ability.talent.level-1/inertia-soak" data-cost="5 Clarity"}


*Your psionic energy surrounds the target and pushes everything else away from them.*

| **Psionic, [Ranged](../../../rule/combat/ranged.md), Telekinesis** |            **[Maneuver](../../../rule/combat/turn.md)** |
|----------------------------------|------------------------:|
| **📏 [Ranged](../../../rule/combat/ranged.md) 10**                 | **🎯 Self or one ally** |

**Effect:** The target ignores [difficult terrain](../../../movement/difficult-terrain.md) and takes no damage from [forced movement](../../../movement/forced-movement.md) until the start of your next [turn](../../../rule/combat/turn.md). Whenever the target enters a square while under this effect, they can [push](../../../movement/forced-movement.md) one [adjacent](../../../rule/combat/adjacent.md) creature up to a number of squares equal to your [Reason](../../../rule/character/reason.md) score. When [pushing](../../../movement/forced-movement.md) an ally, the target can ignore that ally's [stability](../../../rule/character/stability.md). A creature can only be force moved this way once a [turn](../../../rule/combat/turn.md).

**Strained:** You are [weakened](../../../condition/weakened.md) (save ends). While you are [weakened](../../../condition/weakened.md) this way, whenever you are force moved, the [forced movement](../../../movement/forced-movement.md) [distance](../../../rule/combat/distance.md) gains a +5 [bonus](../../../rule/dice/bonuses-and-penalties.md).

### Iron {data-scc="mcdm.heroes.v1/feature.ability.talent.level-1/iron" data-cost="5 Clarity"}


*The target's skin turns to hard, dark metal, impenetrable and dense.*

| **Metamorphosis, Psionic, [Ranged](../../../rule/combat/ranged.md)** |            **[Maneuver](../../../rule/combat/turn.md)** |
|------------------------------------|------------------------:|
| **📏 [Ranged](../../../rule/combat/ranged.md) 10**                   | **🎯 Self or one ally** |

**Effect:** The target's [stability](../../../rule/character/stability.md) increases by an amount equal to your [Reason](../../../rule/character/reason.md) score, and they gain 10 [temporary Stamina](../../../rule/health/temporary-stamina.md) and 2 [surges](../../../rule/resource/surge.md). This [stability](../../../rule/character/stability.md) increase lasts until the target no longer has [temporary Stamina](../../../rule/health/temporary-stamina.md) from this ability.

**Strained:** You can't use maneuvers (save ends).

### Perfect Clarity {data-scc="mcdm.heroes.v1/feature.ability.talent.level-1/perfect-clarity" data-cost="5 Clarity"}


*You clear the mind of nothing but the goal.*

| **Psionic, [Ranged](../../../rule/combat/ranged.md), Telepathy** |            **[Maneuver](../../../rule/combat/turn.md)** |
|--------------------------------|------------------------:|
| **📏 [Ranged](../../../rule/combat/ranged.md) 10**               | **🎯 Self or one ally** |

**Effect:** Until the start of your next [turn](../../../rule/combat/turn.md), the target gains a +3 [bonus](../../../rule/dice/bonuses-and-penalties.md) to [speed](../../../rule/character/speed.md), and they have a double [edge](../../../rule/dice/edge.md) on the next [power roll](../../../rule/dice/power-roll.md) they make. If the target obtains a tier 3 outcome on that roll, you gain 1 clarity.

**Strained:** You take 1d6 damage, and you can't use [triggered actions](../../../rule/combat/triggered-action.md) (save ends).
