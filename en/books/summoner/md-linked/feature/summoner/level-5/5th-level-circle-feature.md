---
class: summoner
effects:
    - effect: Your circle grants you a feature as shown on the 5th-Level Summoner Circle Features table.
    - effect: |-
        ###### 5th-Level Summoner Circle Features

        | Circle | Feature |
        |--------|---------|
        | Blight | Shaping, Soul Flense |
        | Graves | Channel, Dread March |
        | Spring | Flash Powder, Pixie Lift |
        | Storms | Nature Watch, Split |
feature_source: circle
level: "5"
name: 5th-Level Circle Feature
scc: mcdm.summoner.v1/feature.summoner.level-5/5th-level-circle-feature
type: feature
---

Your circle grants you a feature as shown on the 5th-Level Summoner Circle Features table.

#### 5th-Level Summoner Circle Features

| Circle | Feature |
|--------|---------|
| Blight | Shaping, Soul Flense |
| Graves | Channel, Dread March |
| Spring | Flash Powder, Pixie Lift |
| Storms | Nature Watch, Split |

## Channel {data-scc="mcdm.summoner.v1/feature.summoner.level-5/channel" data-subclass="graves"}

You can spend 1 uninterrupted minute to perform a ritual and use your body as a host for a willing spirit of a creature who died in the area. While hosting the spirit, you have access to their memories of the 24 hours leading up to their death and any skills they knew in life. You can also magically change your appearance to look like them while they were alive.

You can attempt to stop channeling the spirit at any time. If the spirit is hostile to you or you've hosted them for at least 1 hour, you must make a medium [Presence](../../../rule/character/presence.md) [test](../../../rule/test/test.md). On success, the spirit leaves your body. On failure, you become fully possessed by a haunt; you have no access to your skills and you can't get above a tier 2 result on [power rolls](../../../rule/dice/power-roll.md) until you exorcise the haunt either by completing the [Find a Cure](../../../project/find-a-cure.md) downtime project in Draw Steel: Heroes or taking a [respite](../../../rule/resource/respite.md) with an exorcist.

After you stop channeling their spirit, you can't use this feature to channel the same creature again.

## Dread March {data-scc="mcdm.summoner.v1/feature.summoner.level-5/dread-march" data-subclass="graves"}

You and your undead [minions](../level-1/minions.md) don't spend additional [speed](../../../rule/character/speed.md) to move through [difficult terrain](../../../movement/difficult-terrain.md). If one or more of your undead [minions](../level-1/minions.md) would die while using their move action, they can choose to not die until the end of your [turn](../../../rule/combat/turn.md).

## Flash Powder {data-scc="mcdm.summoner.v1/feature.summoner.level-5/flash-powder" data-subclass="spring"}

Each ally that gains [temporary Stamina](../../../rule/health/temporary-stamina.md) from your [Pixie Dust](../level-1/pixie-dust.md) feature also gains one of the following effects until the end of their next [turn](../../../rule/combat/turn.md) (or for 10 minutes if used outside of combat):

- **Flight:** Their [speed](../../../rule/character/speed.md) gains the [Fly](../../../movement/fly.md) keyword.
- **Vanish:** They become invisible.
- **Water Weird:** As a [free maneuver](../../../rule/combat/free-maneuver.md) once per [turn](../../../rule/combat/turn.md), they can [teleport](../../../movement/teleport.md) to a body of water within 5 squares of them.
- **Panacea:** They can end one [condition](../../../rule/combat/condition.md) affecting them or stand up.

## Nature Watch {data-scc="mcdm.summoner.v1/feature.summoner.level-5/nature-watch" data-subclass="storms"}

You can spend 1 uninterrupted minute each day to perform a ritual and summon a special elemental mote called a beacon to patrol the area. This mote telepathically communicates any hostile creatures, hazards, or traps within 20 squares of them to you no matter how far away you are. You know the number of nearby hazards and which direction they're in relative to where the beacon is, but not their exact position. You can have a number of beacons active equal to your level.

## Pixie Lift {data-scc="mcdm.summoner.v1/feature.summoner.level-5/pixie-lift" data-subclass="spring"}

Your [speed](../../../rule/character/speed.md) gains the [Fly](../../../movement/fly.md) and [Hover](../../../movement/hover.md) keywords. You lose the [Hover](../../../movement/hover.md) keyword from this feature while you are [dazed](../../../condition/dazed.md), [dying](../../../rule/health/dying.md), or you fly more than 1 square above the surface of the ground.

If your [speed](../../../rule/character/speed.md) previously had the [Fly](../../../movement/fly.md) keyword, you can now [fly](../../../movement/fly.md) while sneaking an additional number of squares equal to your [Reason](../../../rule/character/reason.md).

## Shaping {data-scc="mcdm.summoner.v1/feature.summoner.level-5/shaping" data-subclass="blight"}

You can spend 1 uninterrupted minute to perform a ritual that causes one of your [minions](../level-1/minions.md) to fold their shape and disguise themself to look like a duplicate of you, including speaking basic Caelian, allowing them to (potentially) freely move through civilization while completing their tasks. You can have a number of [minions](../level-1/minions.md) disguised at the same time equal to your [Reason](../../../rule/character/reason.md) score.

## Split {data-scc="mcdm.summoner.v1/feature.summoner.level-5/split" data-subclass="storms"}

Once during your [turn](../../../rule/combat/turn.md), you can use a [free maneuver](../../../rule/combat/free-maneuver.md) to deal [damage](../../../rule/damage/damage.md) to one of your elemental [minions](../level-1/minions.md) equal to half their maximum [Stamina](../../../rule/health/stamina.md) in order to create one additional copy of that [minion](../level-1/minions.md) in an [adjacent](../../../rule/combat/adjacent.md) unoccupied space and add them to their squad, even if you're at your minion maximum. You can't use this feature if it would kill one or more of the [minions](../level-1/minions.md) in the squad.

## Soul Flense {data-scc="mcdm.summoner.v1/feature.summoner.level-5/soul-flense" data-subclass="blight"}

As a maneuver, you can command one or more of your demon [minions](../level-1/minions.md) to each deal [damage](../../../rule/damage/damage.md) equal to their [free strike](../../common/main-actions/free-strike.md) value to an [adjacent](../../../rule/combat/adjacent.md) ally. This [damage](../../../rule/damage/damage.md) can't be reduced. The ally then ends a [condition](../../../rule/combat/condition.md) affecting them and confers it to the demon that attacked them.

Additionally, whenever one of your demon [minions](../level-1/minions.md) Death Snaps, their target is P < WEAK affected by a [condition](../../../rule/combat/condition.md) the [minion](../level-1/minions.md) was suffering from. The [potency](../../../rule/character/potency.md) increases by 1 on each subsequent Death Snap the target takes [damage](../../../rule/damage/damage.md) from in the same [turn](../../../rule/combat/turn.md) (maximum +2).

## New Portfolio Minion {data-scc="mcdm.summoner.v1/feature.summoner.level-5/new-portfolio-minion"}

Your circle allows you to select new [minions](../level-1/minions.md) to add to your [portfolio](../level-1/portfolio.md).

### Demon Portfolio 7-Essence Minion

Choose one of the following minions.

#### Faded Blightling {data-scc="mcdm.summoner.v1/monster.minion.summoner.demon.statblock/faded-blightling"}

This cherubin creature is bloated and warped by demonic energy. The lights from their myriad eyes have all but gone out, now resembling pustules across their body.

| Abyssal, Demon | - | - | Minion Support | 7 essence for two minions |
|:----------------:|:--------------:|:--------------:|:-:|:-------------------------:|
| **1L**<br>Size | **5**<br>Speed | **17 \| 17**<br>Stamina | **0**<br>Stability | **7**<br>Free Strike |
| **—**<br>Immunity | **Fly**<br>Movement | - | **Holy 1**<br>Weakness | **Corruption**<br>Free Strike Damage Type |
| **0**<br>Might | **0**<br>Agility | **-1**<br>Reason | **+4**<br>Intuition | **+3**<br>Presence |

> 🏹 **Blighted Strike 2d10 + R (Signature Ability)**
>
> | **Magic, Ranged, Strike** | **[Main action](../../../rule/combat/turn.md)** |
> |---------------------------|----------------:|
> | **📏 Ranged 5** | **🎯 One creature or object per minion** |
>
> 7 corruption [damage](../../../rule/damage/damage.md); P < WEAK [bleeding](../../../condition/bleeding.md) (EoT)
>
> 11 corruption [damage](../../../rule/damage/damage.md); P < AVERAGE [bleeding](../../../condition/bleeding.md) (EoT)
>
> 16 corruption [damage](../../../rule/damage/damage.md); P < STRONG [bleeding](../../../condition/bleeding.md) (EoT)
>
> **Effect:** Instead of taking [damage](../../../rule/damage/damage.md), you or an ally targeted by this ability impose a double [bane](../../../rule/dice/bane.md) on the next [strike](../../../rule/combat/strike.md) that targets them.

> ⭐️ **Wilted Wings**
>
> The blightling must land on the ground at the end of their [turn](../../../rule/combat/turn.md) or fall [prone](../../../condition/prone.md).

> ⭐️ **Soulsight**
>
> Each creature [adjacent](../../../rule/combat/adjacent.md) to the blightling can't be hidden from them.

#### Gorrre {data-scc="mcdm.summoner.v1/monster.minion.summoner.demon.statblock/gorrre"}

The gorrre demons evoke features of rhino and orangutan while clad in heavy armor. They've been utilized as jail guards by devils, as few prisoners can ever hope to outrun a monster with unlimited endurance.

| Abyssal, Demon | - | - | Minion Brute | 7 essence for two minions |
|:------:|:--------------:|:------------:|:-:|:-------------------------:|
| **2**<br>Size | **5**<br>Speed | **17 \| 17**<br>Stamina | **2**<br>Stability | **8**<br>Free Strike |
| **—**<br>Immunity | **—**<br>Movement | - | **Holy 1**<br>Weakness | **—**<br>Free Strike Damage Type |
| **+4**<br>Might | **+3**<br>Agility | **0**<br>Reason | **-1**<br>Intuition | **0**<br>Presence |

> ⭐️ **Gorrring Strike**
>
> The gorrre must [charge](../../common/main-actions/charge.md) before making a [strike](../../../rule/combat/strike.md). The target is M < STRONG knocked [prone](../../../condition/prone.md) if the gorrre moved through an enemy or object other than the target during the [charge](../../common/main-actions/charge.md).

> ⭐️ **Devastating Charge**
>
> The gorrre ignores [difficult terrain](../../../movement/difficult-terrain.md) while [charging](../../common/main-actions/charge.md) and destroys unattended, [size](../../../rule/character/size.md) 1 objects in their path. Each enemy they move through during a [charge](../../common/main-actions/charge.md) takes 3 [damage](../../../rule/damage/damage.md).

> ⭐️ **Soulsight**
>
> Each creature [adjacent](../../../rule/combat/adjacent.md) to the gorrre can't be hidden from them.

#### Vicisittante {data-scc="mcdm.summoner.v1/monster.minion.summoner.demon.statblock/vicisittante"}

It's difficult to identify the base nature of a vicisittante apart from an ever-changing mass of burning flesh. Any surface they touch immediately scars as the demon leaves parts of themselves behind.

| Abyssal, Demon | - | - | Minion Harrier | 7 essence for two minions |
|:------------:|:--------------:|:--------------:|:-:|:-------------------------:|
| **2**<br>Size | **10**<br>Speed | **17 \| 17**<br>Stamina | **0**<br>Stability | **7**<br>Free Strike |
| **—**<br>Immunity | **—**<br>Movement | - | **Holy 1**<br>Weakness | **Psychic**<br>Free Strike Damage Type |
| **+3**<br>Might | **+4**<br>Agility | **0**<br>Reason | **0**<br>Intuition | **-1**<br>Presence |

> 🏹 **Cerebral Flay 2d10 + R (Signature Ability)**
>
> | **Melee, Psionic, Strike** | **[Main action](../../../rule/combat/turn.md)** |
> |----------------------------|----------------:|
> | **📏 Melee 1** | **🎯 One creature or object per minion** |
>
> 7 psychic [damage](../../../rule/damage/damage.md); P < WEAK [weakened](../../../condition/weakened.md) (save ends)
>
> 11 psychic [damage](../../../rule/damage/damage.md); P < AVERAGE [weakened](../../../condition/weakened.md) (save ends)
>
> 16 psychic [damage](../../../rule/damage/damage.md); P < STRONG [weakened](../../../condition/weakened.md) (save ends)
>
> **Effect:** A target [weakened](../../../condition/weakened.md) by this ability is always considered [flanked](../../../rule/combat/flanking.md) by the vicisittante regardless of position until the [condition](../../../rule/combat/condition.md) ends.

> ⭐️ **Soulsight**
>
> Each creature [adjacent](../../../rule/combat/adjacent.md) to the vicisittante can't be hidden from them.

### Elemental Portfolio 7-Essence Minion

Choose one of the following minions.

#### Iron Reaver {data-scc="mcdm.summoner.v1/monster.minion.summoner.elemental.statblock/iron-reaver"}

Iron reavers are long, gnashing lines of centipede-like bladed legs. Their bodies endlessly shed metal shavings and hard sheets of iron as they move.

| Elemental (Earth, Fire, Void) | - | - | Minion Harrier | 7 essence for three minions |
|:-----------:|:-----------------------------:|:--------------:|:-:|:---------------------------:|
| **1L**<br>Size | **6**<br>Speed | **10 \| 10 \| 10**<br>Stamina | **R**<br>Stability | **6**<br>Free Strike |
| **Poison R**<br>Immunity | **Burrow**<br>Movement | - | **—**<br>Weakness | **—**<br>Free Strike Damage Type |
| **+3**<br>Might | **+4**<br>Agility | **0**<br>Reason | **0**<br>Intuition | **-1**<br>Presence |

> ⭐️ **Decentralized Segments**
>
> The reaver has [cover](../../../rule/combat/cover.md) while [adjacent](../../../rule/combat/adjacent.md) to another reaver they were summoned with. Whenever they receive an effect that allows them to move or [shift](../../../movement/shifting.md) outside of their move action, they share the effect with each [adjacent](../../../rule/combat/adjacent.md) reaver they were summoned with.

> ⭐️ **Bladed Strike**
>
> The reaver's [free strikes](../../common/main-actions/free-strike.md) inflict M < WEAK [bleeding](../../../condition/bleeding.md) (save ends). Each time the reaver inflicts [bleeding](../../../condition/bleeding.md) on a creature, they can [shift](../../../movement/shifting.md) 2 and make an additional [free strike](../../common/main-actions/free-strike.md) on a new target.

> ⭐️ **Iron Barricade (1 Essence)**
>
> When the reaver is reduced to 0 [Stamina](../../../rule/health/stamina.md), they create a line equal to 2 × their [size](../../../rule/character/size.md) centered on their space of iron shards on the ground until the end of the encounter. You or any ally has [cover](../../../rule/combat/cover.md) and [damage immunity](../../../rule/damage/damage-immunity.md) 2 while occupying an affected square.

#### Knight of Blood {data-scc="mcdm.summoner.v1/monster.minion.summoner.elemental.statblock/knight-of-blood"}

These faceless suits of armor have visible rivers of deep red blood flowing throughout their being. Their blood has a powerful pull to it, causing any open wounds nearby to rip deeper and leak toward the knight.

| Elemental (Earth, Fire, Rot, Water) | - | - | Minion Controller | 7 essence for two minions |
|:---------------:|:-----------------------------------:|:-----------------:|:-:|:-------------------------:|
| **1L**<br>Size | **6**<br>Speed | **16 \| 16**<br>Stamina | **R**<br>Stability | **7**<br>Free Strike |
| **Corruption R**<br>Immunity | **—**<br>Movement | - | **—**<br>Weakness | **Corruption**<br>Free Strike Damage Type |
| **+4**<br>Might | **+2**<br>Agility | **0**<br>Reason | **0**<br>Intuition | **+3**<br>Presence |

> ⭐️ **Scarlet Death**
>
> The knight's melee [strikes](../../../rule/combat/strike.md) inflict P < STRONG [bleeding](../../../condition/bleeding.md) (save ends). While [bleeding](../../../condition/bleeding.md) this way, the target can't roll lower than a 3 on the die used to resolve [bleeding](../../../condition/bleeding.md) damage.

> ⭐️ **Red River (2 Essence)**
>
> When the knight is reduced to 0 [Stamina](../../../rule/health/stamina.md), they move up to their [speed](../../../rule/character/speed.md) ignoring [opportunity attacks](../../../rule/combat/opportunity-attack.md). Each square that they exit during this movement pools with blood until the end of the encounter. Each affected square is considered [difficult terrain](../../../movement/difficult-terrain.md) for enemies and deals 3 corruption [damage](../../../rule/damage/damage.md) to an enemy when they first enter it on a [turn](../../../rule/combat/turn.md). Whenever a [bleeding](../../../condition/bleeding.md) enemy starts their [turn](../../../rule/combat/turn.md) within 10 squares of the blood pool, they are pulled 2 toward the nearest affected square, ignoring [stability](../../../rule/character/stability.md).

#### Light of the Sun {data-scc="mcdm.summoner.v1/monster.minion.summoner.elemental.statblock/light-of-the-sun"}

These elementals are blazing white avian-shaped beings that are nearly impossible to perceive directly. Between a light of the sun's talons is a massive glowing sword that can split the heaviest of defenses asunder.

| Elemental (Air, Green, Fire, Void) | - | - | Minion Support | 7 essence for two minions |
|:----------------:|:----------------------------------:|:--------------:|:-:|:-------------------------:|
| **2**<br>Size | **6**<br>Speed | **17 \| 17**<br>Stamina | **0**<br>Stability | **7**<br>Free Strike |
| **Corruption R, fire R**<br>Immunity | **Fly**<br>Movement | - | **—**<br>Weakness | **Fire**<br>Free Strike Damage Type |
| **0**<br>Might | **+2**<br>Agility | **+4**<br>Reason | **0**<br>Intuition | **+3**<br>Presence |

> 🏹 **Solar Blade 2d10 + R (Signature Ability)**
>
> | **Magic, Melee, Strike** | **[Main action](../../../rule/combat/turn.md)** |
> |--------------------------|----------------:|
> | **📏 Melee 1** | **🎯 One creature or object per minion** |
>
> 7 fire [damage](../../../rule/damage/damage.md); I < WEAK [dazed](../../../condition/dazed.md) (EoT)
>
> 11 fire [damage](../../../rule/damage/damage.md); I < AVERAGE [dazed](../../../condition/dazed.md) (EoT)
>
> 16 fire [damage](../../../rule/damage/damage.md); I < STRONG [dazed](../../../condition/dazed.md) (save ends)
>
> **Effect:** A target [dazed](../../../condition/dazed.md) by this ability has their [stability](../../../rule/character/stability.md) reduced to 0 until the [condition](../../../rule/combat/condition.md) ends.

> ⭐️ **Radiant Field (2 Essence)**
>
> When the light is reduced to 0 [Stamina](../../../rule/health/stamina.md), the area within 1 square of the light becomes wreathed in sentient flames until the end of the encounter. An enemy that enters this area or starts their [turn](../../../rule/combat/turn.md) there takes 3 fire [damage](../../../rule/damage/damage.md) and is [slowed](../../../condition/slowed.md) (EoT). You or any ally that enters this area or starts their [turn](../../../rule/combat/turn.md) there gains 5 [temporary Stamina](../../../rule/health/temporary-stamina.md) and their [speed](../../../rule/character/speed.md) increases by 2 until the end of their [turn](../../../rule/combat/turn.md).

### Fey Portfolio 7-Essence Minion

Choose one of the following minions.

#### Nixie Corallia {data-scc="mcdm.summoner.v1/monster.minion.summoner.fey.statblock/nixie-corallia"}

Corallias are saltwater nixies with coarse, coral-like skin and curly hair with hooked ends. Their salty tears are used to hallow places of worship and ward off demons.

| Fey | - | - | Minion Support | 7 essence for two minions |
|:--------------:|:---:|:--------------:|:-:|:-------------------------:|
| **1T**<br>Size | **6**<br>Speed | **17 \| 17**<br>Stamina | **0**<br>Stability | **7**<br>Free Strike |
| **Lightning R**<br>Immunity | **Swim**<br>Movement | - | **—**<br>Weakness | **Lightning**<br>Free Strike Damage Type |
| **-2**<br>Might | **+3**<br>Agility | **+3**<br>Reason | **+4**<br>Intuition | **+1**<br>Presence |

> ⭐️ **Water Weird**
>
> Once per [turn](../../../rule/combat/turn.md) during their move action, each nixie under your control can [teleport](../../../movement/teleport.md) to a body of water within 6. The corallia can't [teleport](../../../movement/teleport.md) into water created by their own seafoam pool.

> ⭐️ **Seafoam Pool**
>
> The area within 2 squares of the corallia is filled with purifying saltwater that disables the effects of [difficult terrain](../../../movement/difficult-terrain.md) created by enemies. At the end of the corallia's [turn](../../../rule/combat/turn.md), the corallia can scrub you or an ally in the affected area and end one [condition](../../../rule/combat/condition.md).

> ⭐️ **Minuscule**
>
> The coralia has [cover](../../../rule/combat/cover.md) while occupying a larger creature's space.

#### Pixie Belladonix {data-scc="mcdm.summoner.v1/monster.minion.summoner.fey.statblock/pixie-belladonix"}

The belladonix are found among the elite guard of fey monarchs and carry themselves like royalty. Their moth-like wings ooze with vibrant colors and are barbed; the poison within threatening to completely shift the reality of their victims.

| Fey | - | - | Minion Artillery | 7 essence for two minions |
|:----------------:|:---:|:----------------:|:-:|:-------------------------:|
| **1T**<br>Size | **6**<br>Speed | **16 \| 16**<br>Stamina | **0**<br>Stability | **8**<br>Free Strike |
| **Poison R**<br>Immunity | **Fly, hover**<br>Movement | - | **—**<br>Weakness | **Poison**<br>Free Strike Damage Type |
| **-2**<br>Might | **+2**<br>Agility | **+4**<br>Reason | **0**<br>Intuition | **+4**<br>Presence |

> 🏹 **A Thorn, Woe to the Pricked 2d10 + R (Signature Ability)**
>
> | **Magic, Ranged, Strike** | **[Main action](../../../rule/combat/turn.md)** |
> |---------------------------|----------------:|
> | **📏 Ranged 15** | **🎯 One creature or object per minion** |
>
> 8 poison [damage](../../../rule/damage/damage.md); M < WEAK [restrained](../../../condition/restrained.md) (save ends)
>
> 12 poison [damage](../../../rule/damage/damage.md); M < AVERAGE [restrained](../../../condition/restrained.md) (save ends)
>
> 17 poison [damage](../../../rule/damage/damage.md); M < STRONG [restrained](../../../condition/restrained.md) (save ends)
>
> **Effect:** A target [restrained](../../../condition/restrained.md) by this ability is trapped in a poison-fueled haze and considers each creature within 1 square of them to be an enemy until the [condition](../../../rule/combat/condition.md) ends.

> ⭐️ **Minuscule**
>
> The belladonix has [cover](../../../rule/combat/cover.md) while occupying a larger creature's space.

#### Sprite Olyender {data-scc="mcdm.summoner.v1/monster.minion.summoner.fey.statblock/sprite-olyender"}

These brawny sprites wear heavy beetle armor and have a halo hovering away from their backs where their wings used to be. The faster the halo spins, the more power the olyender generates, enabling them to stand toe to toe with giants.

| Fey | - | - | Minion Brute | 7 essence for two minions |
|:---------------:|:---:|:------------:|:-:|:-------------------------:|
| **1T**<br>Size | **6**<br>Speed | **17 \| 17**<br>Stamina | **R**<br>Stability | **8**<br>Free Strike |
| **—**<br>Immunity | **Fly**<br>Movement | - | **—**<br>Weakness | **—**<br>Free Strike Damage Type |
| **+4**<br>Might | **+3**<br>Agility | **0**<br>Reason | **+1**<br>Intuition | **+2**<br>Presence |

> ⭐️ **Warrior's Toss**
>
> The olyender's melee [strikes](../../../rule/combat/strike.md) inflict [push](../../../movement/forced-movement.md) 4. If the target is [force moved](../../../movement/forced-movement.md) into an object, they are M < AVERAGE knocked [prone](../../../condition/prone.md) and can't stand (save ends).

> ⭐️ **Use Their Might**
>
> When targeting a creature with a [grab](../../common/maneuvers/grab.md) or [forced movement](../../../movement/forced-movement.md), the olyender's [size](../../../rule/character/size.md) is considered one larger than the target.

> ⭐️ **Minuscule**
>
> The olyender has [cover](../../../rule/combat/cover.md) while occupying a larger creature's space.

### Undead Portfolio 7-Essence Minion

Choose one of the following minions.

#### False Vampire {data-scc="mcdm.summoner.v1/monster.minion.summoner.undead.statblock/false-vampire"}

A false vampire is a bestial, bipedal ghoul that draws life from liquified remains. In death, their hands curl into thick hooks, their bodies turn a putrid red-green as if wearing a dress suit, and their mouth twists and extends into a large feeding needle that can pierce steel.

| Undead | - | - | Minion Brute | 7 essence for two minions |
|:-------------:|:------:|:------------:|:-:|:-------------------------:|
| **1L**<br>Size | **6**<br>Speed | **17 \| 17**<br>Stamina | **2**<br>Stability | **8**<br>Free Strike |
| **Corruption R, poison R**<br>Immunity | **Climb**<br>Movement | - | **—**<br>Weakness | **Acid**<br>Free Strike Damage Type |
| **+4**<br>Might | **+1**<br>Agility | **+3**<br>Reason | **0**<br>Intuition | **0**<br>Presence |

> ⭐️ **Proboscis Strike**
>
> The false vampire's melee [free strikes](../../common/main-actions/free-strike.md) have a distance of 2 and inflict M < AVERAGE [restrained](../../../condition/restrained.md) (EoT). The false vampire can move the target while they are [restrained](../../../condition/restrained.md) this way. At the start of a [restrained](../../../condition/restrained.md) creature's [turn](../../../rule/combat/turn.md), they take acid [damage](../../../rule/damage/damage.md) equal to your [Reason](../../../rule/character/reason.md).

> ⭐️ **Bloodthirsty**
>
> The false vampire has a [speed](../../../rule/character/speed.md) of 10 while a creature is [bleeding](../../../condition/bleeding.md) within 10.

#### Phantom of the Ripper {data-scc="mcdm.summoner.v1/monster.minion.summoner.undead.statblock/phantom-of-the-ripper"}

These phantoms puppet the remnants of their corporeal forms. Unlike other spirits, the ripper tears the reality around them and leaves behind distorted or uneven "bumps" in the air, which can affect stone, metal, and flesh.

| Undead | - | - | Minion Ambusher | 7 essence for two minions |
|:---------------------:|:------:|:---------------:|:-:|:-------------------------:|
| **1M**<br>Size | **6**<br>Speed | **17 \| 17**<br>Stamina | **1**<br>Stability | **8**<br>Free Strike |
| **Corruption R, poison R**<br>Immunity | **Fly, hover**<br>Movement | - | **—**<br>Weakness | **—**<br>Free Strike Damage Type |
| **0**<br>Might | **+4**<br>Agility | **0**<br>Reason | **0**<br>Intuition | **+3**<br>Presence |

> 🏹 **Plunge of the Knife 2d10 + R (Signature Ability)**
>
> | **Melee, Strike, Weapon** | **[Main action](../../../rule/combat/turn.md)** |
> |---------------------------|----------------:|
> | **📏 Melee 1** | **🎯 One creature or object per minion** |
>
> 8 [damage](../../../rule/damage/damage.md); A < WEAK [slowed](../../../condition/slowed.md) (save ends)
>
> 13 [damage](../../../rule/damage/damage.md); A < AVERAGE [slowed](../../../condition/slowed.md) (save ends)
>
> 17 [damage](../../../rule/damage/damage.md); A < STRONG [slowed](../../../condition/slowed.md) (save ends)
>
> **Effect:** The phantom deals an additional 3 [damage](../../../rule/damage/damage.md) if they have an [edge](../../../rule/dice/edge.md).

> ⭐️ **Ripping Phase**
>
> The phantom can move through other creatures and objects at normal speed. The first time in a [round](../../../rule/combat/combat-round.md) that the phantom passes through a creature, that creature takes 3 corruption [damage](../../../rule/damage/damage.md) and has a [bane](../../../rule/dice/bane.md) on their next [strike](../../../rule/combat/strike.md). The phantom doesn't take [damage](../../../rule/damage/damage.md) from being [force moved](../../../movement/forced-movement.md) into objects.

#### Zombie Titan {data-scc="mcdm.summoner.v1/monster.minion.summoner.undead.statblock/zombie-titan"}

Zombie titan is a catchall for undead giants, patchwork ogres and mournlings, or amalgamations of a graveyard's entire population. The titan lumbers and slumps across battlefields, wanting desperately to collapse and crash into the earth like a sea of flesh and bone.

| Undead | - | - | Minion Defender | 7 essence for one minion |
|:------------:|:------:|:---------------:|:-:|:------------------------:|
| **4**<br>Size | **4**<br>Speed | **40**<br>Stamina | **R**<br>Stability | **7**<br>Free Strike |
| **Corruption R, poison R**<br>Immunity | **—**<br>Movement | - | **—**<br>Weakness | **—**<br>Free Strike Damage Type |
| **+4**<br>Might | **-3**<br>Agility | **0**<br>Reason | **+2**<br>Intuition | **+3**<br>Presence |

> ⭐️ **Big Stomp**
>
> The titan's melee [free strikes](../../common/main-actions/free-strike.md) M < STRONG knock the target [prone](../../../condition/prone.md).

> ⭐️ **Overwhelming Size**
>
> The titan can move through enemies at normal speed. If the titan ends their [turn](../../../rule/combat/turn.md) in a [prone](../../../condition/prone.md) [size](../../../rule/character/size.md) 2 or smaller creature's space, the creature can't stand.

> ⭐️ **Flesh to Mountains**
>
> When the titan is reduced to 0 [Stamina](../../../rule/health/stamina.md), their space becomes [difficult terrain](../../../movement/difficult-terrain.md). If a creature was [prone](../../../condition/prone.md) underneath the titan when the titan is killed, they take 10 [damage](../../../rule/damage/damage.md) and are [restrained](../../../condition/restrained.md) (save ends).
