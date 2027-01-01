---
class: summoner
effects:
    - effect: 'Your circle now allows you to add a champion to your portfolio. Champions follow the same rules as your other minions, with the following exceptions:'
    - effect: |-
        - You can only summon and command one instance of your champion.
        - Your champion is in their own squad that does not count toward your maximum number of squads.
        - Your champion can regain [Stamina](../../../rule/health/stamina.md) and gain [temporary Stamina](../../../rule/health/temporary-stamina.md).
        - Your champion uses your [Recoveries](../../../rule/health/recoveries.md) to regain [Stamina](../../../rule/health/stamina.md).
        - Your champion can take the [Heal](../../common/main-actions/heal.md) and [Defend](../../common/main-actions/defend.md) Actions.
        - Your champion uses the normal rules for maneuvers.
        - You have an [edge](../../../rule/dice/edge.md) whenever you use an ability with the Champion keyword from your Champion's space.
        - Your champion refuses to be referred to as a minion.
    - effect: After summoning a champion, you can't summon them again until you earn a [Victory](../../../rule/resource/victories.md).
    - effect: Your champion gains additional features at 10th level. This includes a special Champion Action ability that costs eidos to use (see [Eidos](../level-10/eidos.md)). This ability can be activated once per encounter at the end of any other creature's [turn](../../../rule/combat/turn.md).
feature_source: circle
level: "8"
name: Portfolio Champion
scc: mcdm.summoner.v1/feature.summoner.level-8/portfolio-champion
type: feature
---

Your circle now allows you to add a champion to your portfolio. Champions follow the same rules as your other minions, with the following exceptions:

- You can only summon and command one instance of your champion.
- Your champion is in their own squad that does not count toward your maximum number of squads.
- Your champion can regain [Stamina](../../../rule/health/stamina.md) and gain [temporary Stamina](../../../rule/health/temporary-stamina.md).
- Your champion uses your [Recoveries](../../../rule/health/recoveries.md) to regain [Stamina](../../../rule/health/stamina.md).
- Your champion can take the [Heal](../../common/main-actions/heal.md) and [Defend](../../common/main-actions/defend.md) Actions.
- Your champion uses the normal rules for maneuvers.
- You have an [edge](../../../rule/dice/edge.md) whenever you use an ability with the Champion keyword from your Champion's space.
- Your champion refuses to be referred to as a minion.

After summoning a champion, you can't summon them again until you earn a [Victory](../../../rule/resource/victories.md).

Your champion gains additional features at 10th level. This includes a special Champion Action ability that costs eidos to use (see [Eidos](../level-10/eidos.md)). This ability can be activated once per encounter at the end of any other creature's [turn](../../../rule/combat/turn.md).

## Demon Portfolio Champion

Your champion is an Aspect of a demon lord. They have borne witness to your exploits and struck a deal with you: Allow their children to feed and you can call forth a modicum of their power. Morality is none of their concern, but certainly a hero is enough of an arbiter of whose souls deserve to be fed to demons, right?

The demon lord's Aspect enjoys bringing enemies in close with their appendages or flinging victims and throwing them to the gnashing horde. They're willing to put your connection to this world at risk if it means taking one more bite.

### Demon Lord's Aspect {data-scc="mcdm.summoner.v1/monster.champion.summoner.demon.statblock/demon-lords-aspect"}

| Abyssal, Demon | - | - | Champion | 9 essence for one champion |
|:-:|:--------------:|:--------:|:-:|:--------------------------:|
| **2**<br>Size | **5**<br>Speed | **SPECIAL**<br>Stamina | **2**<br>Stability | **9**<br>Free Strike |
| **Corruption 5**<br>Immunity | **Teleport**<br>Movement | - | **—**<br>Weakness | **Corruption**<br>Free Strike Damage Type |
| **+2**<br>Might | **+5**<br>Agility | **+5**<br>Reason | **+2**<br>Intuition | **+2**<br>Presence |

Stamina: Your maximum Stamina

> 🏹 **Grasping Appendages 2d10 + 5 ([Signature Ability](../../../rule/combat/signature-ability.md))**
>
> | **Melee, Strike, Weapon** | **[Main action](../../../rule/combat/turn.md)** |
> |---------------------------|----------------:|
> | **📏 Melee 5** | **🎯 Two creatures or objects** |
>
> 9 corruption [damage](../../../rule/damage/damage.md); [pull](../../../movement/forced-movement.md) 2
>
> 12 corruption [damage](../../../rule/damage/damage.md); [pull](../../../movement/forced-movement.md) 4
>
> 14 corruption [damage](../../../rule/damage/damage.md); [pull](../../../movement/forced-movement.md) 5
>
> **Effect:** A target [pulled](../../../movement/forced-movement.md) [adjacent](../../../rule/combat/adjacent.md) to the Aspect is [grabbed](../../../condition/grabbed.md).

> ⭐️ **Warping Strike**
>
> The Aspect's [free strikes](../../common/main-actions/free-strike.md) [teleport](../../../movement/teleport.md) the target 5 squares.

> ⭐️ **Champion's Ire**
>
> If the Aspect only targets one creature or object with a [strike](../../../rule/combat/strike.md), they deal additional [damage](../../../rule/damage/damage.md) to the target equal to your [Reason](../../../rule/character/reason.md).

> ❗️ **I Like Your Taste**
>
> | **—** | **[Free triggered action](../../../rule/combat/triggered-action.md)** |
> |-------|---------------------------:|
> | **📏 Self** | **🎯 Self** |
>
> **Trigger:** The Aspect takes [damage](../../../rule/damage/damage.md) from an enemy.
>
> **Effect:** The Aspect has a double [edge](../../../rule/dice/edge.md) on their next [power roll](../../../rule/dice/power-roll.md). They can choose to give this benefit to an ally within your Summoner's Range instead.

> ⭐️ **Frenzy**
>
> When the Aspect is reduced to 0 [Stamina](../../../rule/health/stamina.md), they make a [free strike](../../common/main-actions/free-strike.md) against each [adjacent](../../../rule/combat/adjacent.md) enemy before [dying](../../../rule/health/dying.md).

### Demon Lord's Aspect Advancement Features {data-scc="mcdm.summoner.v1/monster.champion.summoner.demon.advancement-features/demon-lords-aspect"}

> **Level 10 Champion Advancement Feature**
>
> ⭐️ **Size Increase**
>
> The Aspect is now size 3.
>
> ❗️ **Reality Flense (1 Eidos)**
>
> | **—** | **Champion Action** |
> |-------|--------------------:|
> | **📏 20 burst** | **🎯 Self and each non-minion ally in the area** |
>
> **Effect:** Each target [teleports](../../../movement/teleport.md) up to their [speed](../../../rule/character/speed.md) and makes a [free strike](../../common/main-actions/free-strike.md). If a target has a [Save Ends](../../../rule/general/saving-throw.md) [condition](../../../rule/combat/condition.md), they can inflict the [condition](../../../rule/combat/condition.md) onto a creature with their [strike](../../../rule/combat/strike.md) and end the [condition](../../../rule/combat/condition.md) on themself.

## Elemental Portfolio Champion

Your champion is a Portent of a dragon yet to manifest. Through defending the innocent, you have made yourself and your elementals a close neighbor to the malice that threatens them. The dragon desires you bring their creation about and lends you strength to see your justice through.

As a harbinger of ruin, the dragon's Portent has incredibly potent impact and control of the environment. Their final shape has yet to be determined; use this to your advantage and call upon the affinity that will end conflict the quickest.

### Dragon's Portent {data-scc="mcdm.summoner.v1/monster.champion.summoner.elemental.statblock/dragons-portent"}

| Dragon, Elemental | - | - | Champion | 9 essence for one champion |
|:-:|:-----------------:|:--------:|:-:|:--------------------------:|
| **2**<br>Size | **6**<br>Speed | **SPECIAL**<br>Stamina | **4**<br>Stability | **9**<br>Free Strike |
| **Affinity 5**<br>Immunity | **Fly**<br>Movement | - | **—**<br>Weakness | **Affinity**<br>Free Strike Damage Type |
| **+2**<br>Might | **+2**<br>Agility | **+5**<br>Reason | **+5**<br>Intuition | **+2**<br>Presence |

Stamina: Your maximum Stamina

> ⭐️ **Affinity**
>
> The Portent selects an affinity for one of the following [damage types](../../../rule/damage/damage-type.md) when they are summoned: acid, cold, corruption, fire, lightning, or poison. This type determines the Portent's affinity [immunity](../../../rule/damage/damage-immunity.md) and the [damage type](../../../rule/damage/damage-type.md) of their abilities.

> 🏹 **Elemental Tail Swing 2d10 + 5 ([Signature Ability](../../../rule/combat/signature-ability.md))**
>
> | **Charge, Melee, Strike, Weapon** | **[Main action](../../../rule/combat/turn.md)** |
> |-----------------------------------|----------------:|
> | **📏 Melee 2** | **🎯 Two creatures or objects** |
>
> 9 affinity [damage](../../../rule/damage/damage.md); [push](../../../movement/forced-movement.md) 2
>
> 12 affinity [damage](../../../rule/damage/damage.md); [push](../../../movement/forced-movement.md) 4
>
> 14 affinity [damage](../../../rule/damage/damage.md); [push](../../../movement/forced-movement.md) 6

> ⭐️ **Sealing Strike**
>
> The Portent's [free strikes](../../common/main-actions/free-strike.md) inflict M < STRONG [slowed](../../../condition/slowed.md) ([save ends](../../../rule/general/saving-throw.md)). While [slowed](../../../condition/slowed.md) this way, the target takes 1d6 affinity [damage](../../../rule/damage/damage.md) at the start of each of their [turns](../../../rule/combat/turn.md).

> ⭐️ **Champion's Ire**
>
> If the Portent only targets one creature or object with a [strike](../../../rule/combat/strike.md), they deal additional [damage](../../../rule/damage/damage.md) to the target equal to your [Reason](../../../rule/character/reason.md).

> ⭐️ **Searing Wyrmscale**
>
> Whenever an [adjacent](../../../rule/combat/adjacent.md) creature deals [damage](../../../rule/damage/damage.md) to the Portent, they take 4 affinity [damage](../../../rule/damage/damage.md).

> ⭐️ **Dragon Heart**
>
> Once per [turn](../../../rule/combat/turn.md), the Portent can take 10 [damage](../../../rule/damage/damage.md) to allow you or an ally within your Summoner's Range to gain 1 [heroic resource](../../../rule/resource/heroic-resource.md). This [damage](../../../rule/damage/damage.md) can't be reduced in any way.

### Dragon's Portent Advancement Features {data-scc="mcdm.summoner.v1/monster.champion.summoner.elemental.advancement-features/dragons-portent"}

> **Level 10 Champion Advancement Feature**
>
> ⭐️ **Size Increase**
>
> The Portent is now size 3.
>
> ❗️ **A Breath Felt in a Hurricane (1 Eidos)**
>
> | **Area, Magic, Ranged** | **Champion Action** |
> |-------------------------|--------------------:|
> | **📏 4 cube within 10** | **🎯 Each enemy and object in the area** |
>
> **Effect:** 9 affinity [damage](../../../rule/damage/damage.md). The [damage](../../../rule/damage/damage.md) ignores [immunity](../../../rule/damage/damage-immunity.md). The affected area becomes [difficult terrain](../../../movement/difficult-terrain.md). An enemy has affinity [weakness](../../../rule/damage/damage-weakness.md) 5 while occupying an affected square.

## Fey Portfolio Champion

Your champion is an Attendant of a celestial. Whenever you call on their assistance, you must formally welcome and introduce them to the occasion. You can't be certain if this is truly the blessing of a celestial you've previously allied yourself with, or if you've received someone else's power—neither circumstance puts you in any less danger.

The celestial Attendant wants to swarm the map with pixies while limiting their foes' ability to do anything about it. A single neurotoxic strike is all it takes to move everyone into position.

### Celestial Attendant {data-scc="mcdm.summoner.v1/monster.champion.summoner.fey.statblock/celestial-attendant"}

| Fey | - | - | Champion | 9 essence for one champion |
|:-:|:---:|:--------:|:-:|:--------------------------:|
| **2**<br>Size | **7**<br>Speed | **SPECIAL**<br>Stamina | **0**<br>Stability | **9**<br>Free Strike |
| **Damage 2**<br>Immunity | **Fly, hover**<br>Movement | - | **—**<br>Weakness | **Poison**<br>Free Strike Damage Type |
| **+2**<br>Might | **+2**<br>Agility | **+5**<br>Reason | **+2**<br>Intuition | **+5**<br>Presence |

Stamina: Your maximum Stamina

> 🏹 **Pixie Swarm 2d10 + 5 ([Signature Ability](../../../rule/combat/signature-ability.md))**
>
> | **Magic, Ranged, Strike** | **[Main action](../../../rule/combat/turn.md)** |
> |---------------------------|----------------:|
> | **📏 Ranged 10** | **🎯 Two creatures or objects** |
>
> 9 [damage](../../../rule/damage/damage.md); [slide](../../../movement/forced-movement.md) 3
>
> 12 [damage](../../../rule/damage/damage.md); [slide](../../../movement/forced-movement.md) 5
>
> 14 [damage](../../../rule/damage/damage.md); [slide](../../../movement/forced-movement.md) 6
>
> **Effect:** An ally targeted by this ability can, instead, spend Recovery and [shift](../../../movement/shifting.md) the slide amount.

> ⭐️ **Neurotoxic Strike**
>
> A creature that takes [damage](../../../rule/damage/damage.md) from the Attendant's [free strike](../../common/main-actions/free-strike.md) is I < AVERAGE unable to establish [line of effect](../../../rule/combat/line-of-effect.md) beyond 3 squares ([EoT](../../../rule/combat/end-of-turn.md)).

> ⭐️ **Champion's Ire**
>
> If the Attendant only targets one creature or object with a [strike](../../../rule/combat/strike.md), they deal additional [damage](../../../rule/damage/damage.md) to the target equal to your [Reason](../../../rule/character/reason.md).

> ❗️ **Celestial Bell**
>
> | **—** | **[Free triggered action](../../../rule/combat/triggered-action.md)** |
> |-------|---------------------------:|
> | **📏 Self** | **🎯 Self** |
>
> **Trigger:** The Attendant takes [damage](../../../rule/damage/damage.md) from an enemy.
>
> **Effect:** The Attendant rings a bell, and you summon a signature minion into an unoccupied space [adjacent](../../../rule/combat/adjacent.md) to the Attendant.

> ⭐️ **Pixie Bouquet**
>
> The Attendant starts their [turn](../../../rule/combat/turn.md) with [temporary Stamina](../../../rule/health/temporary-stamina.md) equal to 2 × the number of fey minions within 1 square of them. This [temporary Stamina](../../../rule/health/temporary-stamina.md) lasts until the start of their next [turn](../../../rule/combat/turn.md).

### Celestial Attendant Advancement Features {data-scc="mcdm.summoner.v1/monster.champion.summoner.fey.advancement-features/celestial-attendant"}

> **Level 10 Champion Advancement Feature**
>
> ⭐️ **Size Increase**
>
> The Attendant is now size 3.
>
> ❗️ **A Shower of Dust (1 Eidos)**
>
> | **—** | **Champion Action** |
> |-------|--------------------:|
> | **📏 20 burst** | **🎯 Self and each non-minion ally in the area** |
>
> **Effect:** Each target gains 20 [temporary Stamina](../../../rule/health/temporary-stamina.md) and receives the benefits of one of your [Flash Powder](../level-5/flash-powder.md) effects until the end of their next [turn](../../../rule/combat/turn.md).

## Undead Portfolio Champion

Your champion is an Avatar of death. The number of creatures you and your army have laid to rest now hangs above your head and threatens to crush your skull at any moment. You were unable to gain the power of the ultimate force of nature without a memento mori to keep you humble.

The Avatar of death weighs down their foes with conditions so their army can take care of the rest. If an enemy can't handle it, well then maybe they should just die.

### Avatar of Death {data-scc="mcdm.summoner.v1/monster.champion.summoner.undead.statblock/avatar-of-death"}

| Undead | - | - | Champion | 9 essence for one champion |
|:-:|:------:|:--------:|:-:|:--------------------------:|
| **2**<br>Size | **6**<br>Speed | **SPECIAL**<br>Stamina | **3**<br>Stability | **9**<br>Free Strike |
| **Corruption 5, poison 5**<br>Immunity | **Fly**<br>Movement | - | **—**<br>Weakness | **Holy**<br>Free Strike Damage Type |
| **+5**<br>Might | **+2**<br>Agility | **+5**<br>Reason | **+2**<br>Intuition | **+2**<br>Presence |

Stamina: Your maximum Stamina

> 🏹 **Culling Scythe 2d10 + 5 ([Signature Ability](../../../rule/combat/signature-ability.md))**
>
> | **Melee, Strike, Weapon** | **[Main action](../../../rule/combat/turn.md)** |
> |---------------------------|----------------:|
> | **📏 Melee 2** | **🎯 Two creatures or objects** |
>
> 9 corruption [damage](../../../rule/damage/damage.md); M < WEAK [bleeding](../../../condition/bleeding.md) ([save ends](../../../rule/general/saving-throw.md))
>
> 12 corruption [damage](../../../rule/damage/damage.md); M < AVERAGE [bleeding](../../../condition/bleeding.md) ([save ends](../../../rule/general/saving-throw.md))
>
> 14 corruption [damage](../../../rule/damage/damage.md); M < STRONG [bleeding](../../../condition/bleeding.md) ([save ends](../../../rule/general/saving-throw.md))
>
> **Effect:** If the target is a creature that isn't a leader or a solo and they are still [bleeding](../../../condition/bleeding.md) at the end of the encounter, they instantly die.

> ⭐️ **Revelation Strike**
>
> The Avatar's melee [free strikes](../../common/main-actions/free-strike.md) P < WEAK instantly reduce a [winded](../../../rule/health/winded.md) non-leader or solo creature to 0 [Stamina](../../../rule/health/stamina.md), including targets [winded](../../../rule/health/winded.md) by the [strike](../../../rule/combat/strike.md).

> ⭐️ **Champion's Ire**
>
> If the Avatar only targets one creature or object with a [strike](../../../rule/combat/strike.md), they deal additional [damage](../../../rule/damage/damage.md) to the target equal to your [Reason](../../../rule/character/reason.md).

> ❗️ **Dust and Rot**
>
> | **Area** | **[Free triggered action](../../../rule/combat/triggered-action.md)** |
> |----------|---------------------------:|
> | **📏 1 burst** | **🎯 Each enemy in the burst** |
>
> **Trigger:** The Avatar takes [damage](../../../rule/damage/damage.md).
>
> **Effect:** M < AVERAGE [weakened](../../../condition/weakened.md) ([EoT](../../../rule/combat/end-of-turn.md)).

> ⭐️ **Drifting Spirit**
>
> The Avatar is unaffected by [difficult terrain](../../../movement/difficult-terrain.md) and [damage](../../../rule/damage/damage.md) from [forced movement](../../../movement/forced-movement.md).

### Avatar of Death Advancement Features {data-scc="mcdm.summoner.v1/monster.champion.summoner.undead.advancement-features/avatar-of-death"}

> **Level 10 Champion Advancement Feature**
>
> ⭐️ **Size Increase**
>
> The Avatar is now size 3.
>
> ❗️ **Gravemaker (1 Eidos)**
>
> | **Area, Magic, Ranged** | **Champion Action** |
> |-------------------------|--------------------:|
> | **📏 5 × 3 line within 1** | **🎯 Each enemy and object in the line** |
>
> **Effect:** 9 holy [damage](../../../rule/damage/damage.md). Each target is vertically [pulled](../../../movement/forced-movement.md) a number of squares equal to their [size](../../../rule/character/size.md) straight down, ignoring [stability](../../../rule/character/stability.md). If the target would be [force moved](../../../movement/forced-movement.md) into the ground, they are buried beneath the ground instead.
