---
class: summoner
effects:
    - effect: Your portfolio comprises the minions you've learned to summon. Each summoner circle specializes in a portfolio of creatures with which the summoner can build their armies, as shown on the Summoner Circle Portfolio table. Your circle allows you to select minions to add to your own portfolio.
    - effect: |-
        ###### Summoner Circle Portfolio

        | Circle | Portfolio |
        |--------|-----------|
        | Blight | Demon Portfolio |
        | Graves | Undead Portfolio |
        | Spring | Fey Portfolio |
        | Storms | Elemental Portfolio |
feature_source: circle
level: "1"
name: Portfolio
scc: mcdm.summoner.v1/feature.summoner.level-1/portfolio
type: feature
---

Your portfolio comprises the minions you've learned to summon. Each summoner circle specializes in a portfolio of creatures with which the summoner can build their armies, as shown on the Summoner Circle Portfolio table. Your circle allows you to select minions to add to your own portfolio.

#### Summoner Circle Portfolio

| Circle | Portfolio |
|--------|-----------|
| Blight | Demon Portfolio |
| Graves | Undead Portfolio |
| Spring | Fey Portfolio |
| Storms | Elemental Portfolio |

### Demon Portfolio Signature Minion

Select two of the following [signature minions](minions.md). Signature minions are summoned at the start of combat and at the start of your turn for free. You can also use Call Forth to summon any number of signature minions for their essence cost.

#### Ensnarer {data-scc="mcdm.summoner.v1/monster.minion.summoner.demon.statblock/ensnarer"}

This vaguely humanoid form is warped and distorted by a demon nestled inside them. They extend long tongues from multiple orifices to drag victims in close.

| Abyssal, Demon | - | - | Signature Minion Brute | 1 essence per minion summoned |
|:--------:|:--------------:|:----------------------:|:-:|:-----------------------------:|
| **1M**<br>Size | **5**<br>Speed | **2**<br>Stamina | **0**<br>Stability | **2**<br>Free Strike |
| **—**<br>Immunity | **—**<br>Movement | - | **Holy 1**<br>Weakness | **—**<br>Free Strike Damage Type |
| **+2**<br>Might | **0**<br>Agility | **-1**<br>Reason | **-1**<br>Intuition | **-1**<br>Presence |

> ⭐️ **Extended Barbed Strike**
>
> The ensnarer's melee [free strikes](../../common/main-actions/free-strike.md) have a distance of 3 and inflict [pull](../../../movement/forced-movement.md) 1. The [pull](../../../movement/forced-movement.md) distance increases by 1 for each additional ensnarer striking the same target. Choose the ensnarer that the target is being pulled to before applying [forced movement](../../../movement/forced-movement.md).

> ⭐️ **Soulsight**
>
> Each creature adjacent to the ensnarer can't be [hidden](../../common/maneuvers/hide.md) from them.

#### Rasquine {data-scc="mcdm.summoner.v1/monster.minion.summoner.demon.statblock/rasquine"}

The rasquine are skulking demons that shimmer in the light. They teleport into position before biting the necks of their prey.

| Abyssal, Demon | - | - | Signature Minion Ambusher | 1 essence per minion summoned |
|:--------:|:--------------:|:-------------------------:|:-:|:-----------------------------:|
| **1S**<br>Size | **4**<br>Speed | **2**<br>Stamina | **0**<br>Stability | **2**<br>Free Strike |
| **—**<br>Immunity | **Teleport**<br>Movement | - | **Holy 1**<br>Weakness | **—**<br>Free Strike Damage Type |
| **-1**<br>Might | **0**<br>Agility | **-1**<br>Reason | **-1**<br>Intuition | **+2**<br>Presence |

> ⭐️ **Skulker**
>
> Once per turn, the rasquine can [hide](../../common/maneuvers/hide.md) as a [free maneuver](../../../rule/combat/free-maneuver.md) after [teleporting](../../../movement/teleport.md).

> ⭐️ **Soulsight**
>
> Each creature adjacent to the rasquine can't be [hidden](../../common/maneuvers/hide.md) from them.

#### Razor {data-scc="mcdm.summoner.v1/monster.minion.summoner.demon.statblock/razor"}

Razors appear to be a diminutive variant of the ruinant demon. Their bodies are swift, tumbling mounds of scarred flesh and deadly claws.

| Abyssal, Demon | - | - | Signature Minion Harrier | 1 essence per minion summoned |
|:-----:|:--------------:|:------------------------:|:-:|:-----------------------------:|
| **1M**<br>Size | **6**<br>Speed | **2**<br>Stamina | **0**<br>Stability | **1**<br>Free Strike |
| **—**<br>Immunity | **—**<br>Movement | - | **Holy 1**<br>Weakness | **—**<br>Free Strike Damage Type |
| **0**<br>Might | **+2**<br>Agility | **-1**<br>Reason | **-1**<br>Intuition | **-1**<br>Presence |

> ⭐️ **Teeth!**
>
> Once per turn, whenever an adjacent enemy [grabs](../../common/maneuvers/grab.md) the razor or uses a melee ability against them, that enemy takes 1 damage for each razor adjacent to them.

> ⭐️ **Soulsight**
>
> Each creature adjacent to the razor can't be [hidden](../../common/maneuvers/hide.md) from them.

### Demon Portfolio 3-Essence Minion

Choose two of the following minions. You can use Call Forth to summon the listed number of 3-Essence minions for their essence cost.

#### Archer Spittlich {data-scc="mcdm.summoner.v1/monster.minion.summoner.demon.statblock/archer-spittlich"}

These minor demons resemble larger pitlings. They can spit a nerve-numbing phlegm at long distance that makes it easy to catch their next meal.

| Abyssal, Demon | - | - | Minion Artillery | 3 essence for two minions |
|:----------------:|:--------------:|:----------------:|:-:|:-------------------------:|
| **1S**<br>Size | **5**<br>Speed | **5 \| 5**<br>Stamina | **2**<br>Stability | **5**<br>Free Strike |
| **—**<br>Immunity | **—**<br>Movement | - | **Holy 1**<br>Weakness | **Poison**<br>Free Strike Damage Type |
| **0**<br>Might | **+2**<br>Agility | **-1**<br>Reason | **-1**<br>Intuition | **0**<br>Presence |

> ⭐️ **Splash Strike**
>
> The spittlich's ranged [free strikes](../../common/main-actions/free-strike.md) have a distance of 10 and deal 2 poison damage to an enemy adjacent to the target. Creatures that take poison damage from this spittlich can't [shift](../../../movement/shifting.md) until the start of the spittlich's next turn.

> ⭐️ **Soulsight**
>
> Each creature adjacent to the spittlich can't be [hidden](../../common/maneuvers/hide.md) from them.

#### Fanged Musilex {data-scc="mcdm.summoner.v1/monster.minion.summoner.demon.statblock/fanged-musilex"}

Ensnarers knot and twist their bodies together to form heaving, heavy musilexes. They're compelled to drag everything in toward their body.

| Abyssal, Demon | - | - | Minion Brute | 3 essence for two minions |
|:--------------:|:--------------:|:------------:|:-:|:-------------------------:|
| **1L**<br>Size | **6**<br>Speed | **6 \| 6**<br>Stamina | **1**<br>Stability | **5**<br>Free Strike |
| **—**<br>Immunity | **—**<br>Movement | - | **Holy 1**<br>Weakness | **—**<br>Free Strike Damage Type |
| **+2**<br>Might | **+1**<br>Agility | **-1**<br>Reason | **-1**<br>Intuition | **0**<br>Presence |

> ⭐️ **Mawful Strike**
>
> The musilex's melee [free strikes](../../common/main-actions/free-strike.md) have a distance of 2 + R and inflict [pull](../../../movement/forced-movement.md) 2. The [pull](../../../movement/forced-movement.md) distance increases by 2 for each additional musilex striking the same target. Choose the musilex that the target is being pulled to before applying [forced movement](../../../movement/forced-movement.md). If the target is pulled adjacent to the musilex, the musilex either deals an additional 2 damage or [grabs](../../common/maneuvers/grab.md) them.

> ⭐️ **Soulsight**
>
> Each creature adjacent to the musilex can't be [hidden](../../common/maneuvers/hide.md) from them.

#### Twisted Bengrul {data-scc="mcdm.summoner.v1/monster.minion.summoner.demon.statblock/twisted-bengrul"}

The bengrul is an undulating heap of glass and flesh. They shatter pieces of themselves to disrupt senses and inflict grisly wounds on their prey.

| Abyssal, Demon | - | - | Minion Hexer | 3 essence for two minions |
|:---------------:|:--------------:|:------------:|:-:|:-------------------------:|
| **1L**<br>Size | **5**<br>Speed | **5 \| 5**<br>Stamina | **1**<br>Stability | **4**<br>Free Strike |
| **—**<br>Immunity | **—**<br>Movement | - | **Holy 1**<br>Weakness | **Psychic**<br>Free Strike Damage Type |
| **+2**<br>Might | **+1**<br>Agility | **-1**<br>Reason | **-1**<br>Intuition | **0**<br>Presence |

> 🏹 **Mind Twist 2d10 + R (Signature Ability)**
>
> | **Magic, Ranged, Strike** | **[Main action](../../../rule/combat/turn.md)** |
> |---------------------------|----------------:|
> | **📏 Ranged 5** | **🎯 One creature or object per minion** |
>
> 4 damage; P < WEAK twisted (save ends)
>
> 6 damage; P < AVERAGE twisted (save ends)
>
> 8 damage; P < STRONG twisted (save ends)
>
> **Effect:** A twisted target can't take advantage of [edges](../../../rule/dice/edge.md) or [search for hidden creatures](../../common/maneuvers/search-for-hidden-creatures.md) until the condition ends.

> ⭐️ **Soulsight**
>
> Each creature adjacent to the ensnarer can't be [hidden](../../common/maneuvers/hide.md) from them.

### Elemental Portfolio Signature Minion

You gain the elemental mote and can choose one of the following [signature minions](minions.md). Signature minions are summoned at the start of combat and at the start of your turn for free. You can also use Call Forth to summon any number of signature minions for their essence cost.

#### Elemental Mote {data-scc="mcdm.summoner.v1/monster.minion.summoner.elemental.statblock/elemental-mote"}

This near-pure form of autonomous essence just barely maintains their form. They can shift their nature to match their surroundings.

| Elemental | - | - | Signature Minion Hexer | 1 essence per minion summoned |
|:--------------:|:---------:|:----------------------:|:-:|:-----------------------------:|
| **1T**<br>Size | **5**<br>Speed | **1**<br>Stamina | **0**<br>Stability | **1**<br>Free Strike |
| **—**<br>Immunity | **Fly**<br>Movement | - | **—**<br>Weakness | **—**<br>Free Strike Damage Type |
| **0**<br>Might | **0**<br>Agility | **0**<br>Reason | **0**<br>Intuition | **+2**<br>Presence |

> ⭐️ **Dweomer Burst**
>
> When the mote is reduced to 0 [Stamina](../../../rule/health/stamina.md), each enemy adjacent to the mote has a [bane](../../../rule/dice/bane.md) on their next [strike](../../../rule/combat/strike.md).

> ⭐️ **Catalyst**
>
> Once per turn, the mote can transform into an adjacent allied [signature minion](minions.md), maintaining their current Stamina. The minion must be reassigned to a new squad if their new name differs from the other squad members.
>
> Alternatively, you can spend 1 essence to transform the mote into any [signature minion](minions.md) in the elemental portfolio you don't have, as if you summoned the new minion into the mote's space.

#### Brisk Gale {data-scc="mcdm.summoner.v1/monster.minion.summoner.elemental.statblock/brisk-gale"}

The gales are twisting ribbons of cloud and debris endlessly dancing in place. They disrupt the air and allow their allies to move freely.

| Elemental (Air) | - | - | Signature Minion Harrier | 1 essence per minion summoned |
|:----------:|:---------------:|:------------------------:|:-:|:-----------------------------:|
| **1S**<br>Size | **5**<br>Speed | **2**<br>Stamina | **0**<br>Stability | **1**<br>Free Strike |
| **Sonic R**<br>Immunity | **Fly**<br>Movement | - | **—**<br>Weakness | **Sonic**<br>Free Strike Damage Type |
| **-2**<br>Might | **+2**<br>Agility | **0**<br>Reason | **0**<br>Intuition | **+1**<br>Presence |

> ⭐️ **Cutting the Air**
>
> The gale doesn't provoke [opportunity attacks](../../../rule/combat/opportunity-attack.md) by moving.

> ⭐️ **Whirlwind**
>
> When the gale is reduced to 0 [Stamina](../../../rule/health/stamina.md), winds whip in their space until the end of the encounter. You or an ally that enters this space or starts their turn there can immediately [shift](../../../movement/shifting.md) (including vertically).

#### Fire Plume {data-scc="mcdm.summoner.v1/monster.minion.summoner.elemental.statblock/fire-plume"}

A fire plume burns so bright that their true shape is hard to discern from the flames. They sputter and spit motes of fire in high arcs.

| Elemental (Fire) | - | - | Signature Minion Artillery | 1 essence per minion summoned |
|:----------:|:----------------:|:--------------------------:|:-:|:-----------------------------:|
| **1T**<br>Size | **5**<br>Speed | **1**<br>Stamina | **0**<br>Stability | **2**<br>Free Strike |
| **Fire R**<br>Immunity | **—**<br>Movement | - | **—**<br>Weakness | **Fire**<br>Free Strike Damage Type |
| **-2**<br>Might | **+1**<br>Agility | **0**<br>Reason | **0**<br>Intuition | **+2**<br>Presence |

> ⭐️ **Spitfire Strike**
>
> The plume's ranged [free strikes](../../common/main-actions/free-strike.md) have a distance of 10.

> ⭐️ **Pyre**
>
> When the plume is reduced to 0 [Stamina](../../../rule/health/stamina.md), their space becomes wreathed in flames until the end of the encounter. An enemy that enters this space or starts their turn there takes 2 fire damage.

#### Walking Boulder {data-scc="mcdm.summoner.v1/monster.minion.summoner.elemental.statblock/walking-boulder"}

These massive clods of animated stone roll upon smaller piles of rocks that could be perceived as limbs. Walking boulders are useful for taking up space and forming barricades.

| Elemental (Earth) | - | - | Signature Minion Defender | 1 essence per minion summoned |
|:---------------:|:-----------------:|:-------------------------:|:-:|:-----------------------------:|
| **2**<br>Size | **4**<br>Speed | **3**<br>Stamina | **R**<br>Stability | **1**<br>Free Strike |
| **—**<br>Immunity | **Climb**<br>Movement | - | **—**<br>Weakness | **—**<br>Free Strike Damage Type |
| **+2**<br>Might | **-2**<br>Agility | **0**<br>Reason | **0**<br>Intuition | **+1**<br>Presence |

> ⭐️ **Obstruct**
>
> The boulder obstructs [line of effect](../../../rule/combat/line-of-effect.md) for enemies.

> ⭐️ **Pile Up (1 Essence)**
>
> When one or more boulders is reduced to 0 [Stamina](../../../rule/health/stamina.md), they each leave behind a stone [wall](../../../rule/combat/wall.md) equal to their size in their space until the end of the encounter.

> **Traits with an Essence Cost**
>
> Some minion stat blocks have traits that can only be activated if you spend the [heroic resource](../../../rule/resource/heroic-resource.md) listed in the top corner of the trait. For example, when a crux of ash is reduced to 0 [Stamina](../../../rule/health/stamina.md), you can spend 1 essence to use their Ashen Cloud trait.

### Elemental Portfolio 3-Essence Minion

Choose two of the following minions. You can use Call Forth to summon the listed number of 3-Essence minions for their essence cost.

#### Crux of Ash {data-scc="mcdm.summoner.v1/monster.minion.summoner.elemental.statblock/crux-of-ash"}

The crux is a curtain of billowing hot ash with an avian head. They cover their victims in a burning cloak of charcoal and soot.

| Elemental (Fire, Air) | - | - | Minion Ambusher | 3 essence for two minions |
|:-----------:|:---------------------:|:---------------:|:-:|:-------------------------:|
| **1M**<br>Size | **5**<br>Speed | **6 \| 6**<br>Stamina | **0**<br>Stability | **5**<br>Free Strike |
| **Fire R, Sonic R**<br>Immunity | **Fly**<br>Movement | - | **—**<br>Weakness | **—**<br>Free Strike Damage Type |
| **-2**<br>Might | **-2**<br>Agility | **0**<br>Reason | **0**<br>Intuition | **+1**<br>Presence |

> ⭐️ **Soot Strike**
>
> The crux's melee [free strikes](../../common/main-actions/free-strike.md) M < AVERAGE automatically [hide](../../common/maneuvers/hide.md) each ally from the target until the start of the crux's next turn, until the target uses a [maneuver](../../../rule/combat/turn.md) to clear the soot, until the crux takes damage, or until the crux is destroyed.

> ⭐️ **Ashen Cloud (1 Essence)**
>
> When the crux is reduced to 0 [Stamina](../../../rule/health/stamina.md), the area within 1 square of the crux is clouded by ash until it is dispersed by wind. You or any ally are [concealed](../../../rule/combat/concealment.md) while occupying an affected square. An enemy can't establish [line of effect](../../../rule/combat/line-of-effect.md) beyond the ash while occupying an affected square.

#### Flow of Magma {data-scc="mcdm.summoner.v1/monster.minion.summoner.elemental.statblock/flow-of-magma"}

This elemental is a long, serpentine creature of heated rock. Flows of magma drool trails of lava from their fangs after biting their prey.

| Elemental (Fire, Earth) | - | - | Minion Harrier | 3 essence for two minions |
|:-------------:|:-----------------------:|:--------------:|:-:|:-------------------------:|
| **1L**<br>Size | **5**<br>Speed | **6 \| 6**<br>Stamina | **2**<br>Stability | **4**<br>Free Strike |
| **Fire R**<br>Immunity | **Climb**<br>Movement | - | **—**<br>Weakness | **Fire**<br>Free Strike Damage Type |
| **+2**<br>Might | **-2**<br>Agility | **0**<br>Reason | **0**<br>Intuition | **+1**<br>Presence |

> 🏹 **Molten Strike 2d10 + R (Signature Ability)**
>
> | **Magic, Melee, Strike** | **[Main action](../../../rule/combat/turn.md)** |
> |--------------------------|----------------:|
> | **📏 Melee 2** | **🎯 One creature or object per minion** |
>
> 4 fire damage; [shift](../../../movement/shifting.md) 3
>
> 6 fire damage; [shift](../../../movement/shifting.md) 4
>
> 8 fire damage; [shift](../../../movement/shifting.md) 5
>
> **Effect:** Each square that the flow [shifts](../../../movement/shifting.md) into becomes wreathed in flames until the start of the flow's next turn. An enemy that enters an affected square takes 2 damage.

> ⭐️ **Eruption (1 Essence)**
>
> When the flow is reduced to 0 [Stamina](../../../rule/health/stamina.md), they launch lava into an area equal to 1 + their size within 5 squares. The affected area becomes [difficult terrain](../../../movement/difficult-terrain.md) for enemies until the end of the encounter. An enemy that enters an affected square or starts their turn there takes A < AVERAGE 4 fire damage.

#### Desolation of Sand {data-scc="mcdm.summoner.v1/monster.minion.summoner.elemental.statblock/desolation-of-sand"}

The desolations have vaguely humanoid sand forms with no legs. Their glass hose “arms” shift and bristle before firing high pressure streams of sand at their foes.

| Elemental (Air, Earth) | - | - | Minion Hexer | 3 essence for two minions |
|:------------------:|:----------------------:|:------------:|:-:|:-------------------------:|
| **1M**<br>Size | **5**<br>Speed | **5 \| 5**<br>Stamina | **1**<br>Stability | **4**<br>Free Strike |
| **Sonic R**<br>Immunity | **Burrow**<br>Movement | - | **—**<br>Weakness | **—**<br>Free Strike Damage Type |
| **+1**<br>Might | **+2**<br>Agility | **0**<br>Reason | **0**<br>Intuition | **-2**<br>Presence |

> ⭐️ **Burying Strike**
>
> The desolation's [free strikes](../../common/main-actions/free-strike.md) inflict M < AVERAGE [slowed](../../../condition/slowed.md) (save ends). If the target is already [slowed](../../../condition/slowed.md), then they are M < STRONG [restrained](../../../condition/restrained.md) ([EoT](../../../rule/combat/end-of-turn.md)).

> ⭐️ **Sand Through Your Fingers**
>
> The desolation doesn't provoke [opportunity attacks](../../../rule/combat/opportunity-attack.md) by moving.

> ⭐️ **Shifting Sand Pit (1 Essence)**
>
> When the desolation is reduced to 0 [Stamina](../../../rule/health/stamina.md), the area within 1 square of the desolation becomes [difficult terrain](../../../movement/difficult-terrain.md) for enemies until the end of the encounter. You or an ally that enters the affected area can immediately [shift](../../../movement/shifting.md) 3.

### Fey Portfolio Signature Minion

Select two of the following [signature minions](minions.md). Signature minions are summoned at the start of combat and at the start of your turn for free. You can also use Call Forth to summon any number of signature minions for their essence cost.

#### Nixie Soakreed {data-scc="mcdm.summoner.v1/monster.minion.summoner.fey.statblock/nixie-soakreed"}

These nixies are especially tiny. Their hair grows longer than their bodies and curls into reeds. The water soakreeds swim in tends to turn thick and cling to surfaces.

| Fey | - | - | Signature Minion Controller | 1 essence per minion summoned |
|:--------------:|:---:|:---------------------------:|:-:|:-----------------------------:|
| **1T**<br>Size | **5**<br>Speed | **1**<br>Stamina | **0**<br>Stability | **1**<br>Free Strike |
| **—**<br>Immunity | **Swim**<br>Movement | - | **—**<br>Weakness | **—**<br>Free Strike Damage Type |
| **-2**<br>Might | **-1**<br>Agility | **0**<br>Reason | **+2**<br>Intuition | **+1**<br>Presence |

> ⭐️ **Water Weird**
>
> Once per turn during their move action, each nixie under your control can [teleport](../../../movement/teleport.md) to a body of water within 5. The soakreed can't [teleport](../../../movement/teleport.md) into water created by their own soaking bog.

> ⭐️ **Soaking Bog**
>
> The area within 1 square of the soakreed is filled with swampy water. An enemy that starts their turn in the area is A < WEAK [slowed](../../../condition/slowed.md) ([EoT](../../../rule/combat/end-of-turn.md)). The [potency](../../../rule/character/potency.md) increases by 1 for each additional soaking bog the target occupies (maximum +2).

> ⭐️ **Minuscule**
>
> The soakreed has [cover](../../../rule/combat/cover.md) while occupying a larger creature's space.

#### Pixie Bellringer {data-scc="mcdm.summoner.v1/monster.minion.summoner.fey.statblock/pixie-bellringer"}

The bellringers are glowing pixies that jingle as they fly. Historically, these pixies worked alongside bowman to ensure their arrows struck true.

| Fey | - | - | Signature Minion Support | 1 essence per minion summoned |
|:----------------:|:---:|:------------------------:|:-:|:-----------------------------:|
| **1T**<br>Size | **5**<br>Speed | **2**<br>Stamina | **0**<br>Stability | **1**<br>Free Strike |
| **—**<br>Immunity | **Fly, hover**<br>Movement | - | **—**<br>Weakness | **—**<br>Free Strike Damage Type |
| **-3**<br>Might | **+1**<br>Agility | **0**<br>Reason | **0**<br>Intuition | **+2**<br>Presence |

> ⭐️ **Ringing Strike**
>
> The bellringer's [free strikes](../../common/main-actions/free-strike.md) grant an [edge](../../../rule/dice/edge.md) to the next [strike](../../../rule/combat/strike.md) made against the target, or a double [edge](../../../rule/dice/edge.md) if two or more bellringers strike the same target.

> ⭐️ **Fairy Chime**
>
> Each ally within 1 square of a bellringer has a +1 to [saving throws](../../../rule/general/saving-throw.md). Each enemy within 1 square of a bellringer has a -1 to [saving throws](../../../rule/general/saving-throw.md).

> ⭐️ **Minuscule**
>
> The bellringer has [cover](../../../rule/combat/cover.md) while occupying a larger creature's space.

#### Sprite Dandeknight {data-scc="mcdm.summoner.v1/monster.minion.summoner.fey.statblock/sprite-dandeknight"}

Dandeknights are sprite warriors whose dragonfly wingbeats emit a tonal drone. They're usually clad in tassels that shift color as they swing their weapons.

| Fey | - | - | Signature Minion Harrier | 1 essence per minion summoned |
|:-----------------:|:---:|:------------------------:|:-:|:-----------------------------:|
| **1T**<br>Size | **6**<br>Speed | **2**<br>Stamina | **0**<br>Stability | **1**<br>Free Strike |
| **—**<br>Immunity | **Fly**<br>Movement | - | **—**<br>Weakness | **—**<br>Free Strike Damage Type |
| **+2**<br>Might | **0**<br>Agility | **-1**<br>Reason | **-1**<br>Intuition | **-1**<br>Presence |

> ⭐️ **Magic Strike**
>
> When the dandeknight strikes, you can choose one of the following damage types: acid, cold, corruption, fire, lightning, poison, or sonic. The strike deals that damage.

> ⭐️ **Staccato Swings**
>
> When the dandeknight makes a [free strike](../../common/main-actions/free-strike.md), they can make two [free strikes](../../common/main-actions/free-strike.md) instead. The damage is added together and treated as a single [strike](../../../rule/combat/strike.md) if both strikes hit the same target.

> ⭐️ **Minuscule**
>
> The dandeknight has [cover](../../../rule/combat/cover.md) while occupying a larger creature's space.

### Fey Portfolio 3-Essence Minion

Choose two of the following minions. You can use Call Forth to summon the listed number of 3-Essence minions for their essence cost.

#### Pixie Hydrain {data-scc="mcdm.summoner.v1/monster.minion.summoner.fey.statblock/pixie-hydrain"}

This pixie flies on a delicate array of vibrant flower petals for wings. The color drains from their wings as they call forth acid rain showers.

| Fey | - | - | Minion Artillery | 3 essence for two minions |
|:-------------:|:---:|:----------------:|:-:|:-------------------------:|
| **1T**<br>Size | **5**<br>Speed | **5 \| 5**<br>Stamina | **0**<br>Stability | **5**<br>Free Strike |
| **Acid R**<br>Immunity | **Fly, hover**<br>Movement | - | **—**<br>Weakness | **Acid**<br>Free Strike Damage Type |
| **-3**<br>Might | **0**<br>Agility | **+1**<br>Reason | **0**<br>Intuition | **+2**<br>Presence |

> 🏹 **Burning/Healing Rain 2d10 + R (Signature Ability)**
>
> | **Magic, Ranged, Strike** | **[Main action](../../../rule/combat/turn.md)** |
> |---------------------------|----------------:|
> | **📏 Ranged 5** | **🎯 One creature or object per minion** |
>
> 5 acid damage; M < WEAK [weakened](../../../condition/weakened.md) ([EoT](../../../rule/combat/end-of-turn.md))
>
> 7 acid damage; M < AVERAGE [weakened](../../../condition/weakened.md) ([EoT](../../../rule/combat/end-of-turn.md))
>
> 9 acid damage; M < STRONG [weakened](../../../condition/weakened.md) (save ends)
>
> **Effect:** After the hydrain's squad uses this ability, you or one ally within distance can spend a [Recovery](../../../rule/health/recoveries.md) or end a [condition](../../../rule/combat/condition.md).

> ⭐️ **Minuscule**
>
> The hydrain has [cover](../../../rule/combat/cover.md) while occupying a larger creature's space.

#### Pixie Loftlilly {data-scc="mcdm.summoner.v1/monster.minion.summoner.fey.statblock/pixie-loftlilly"}

Loftlillies lazily drift through the air in flower cups. They sip on toxic nectar to emit a powerful haze from their skin.

| Fey | - | - | Minion Controller | 3 essence for two minions |
|:---------------:|:---:|:-----------------:|:-:|:-------------------------:|
| **1T**<br>Size | **5**<br>Speed | **5 \| 5**<br>Stamina | **0**<br>Stability | **4**<br>Free Strike |
| **Poison R**<br>Immunity | **Fly, hover**<br>Movement | - | **—**<br>Weakness | **Poison**<br>Free Strike Damage Type |
| **-2**<br>Might | **+1**<br>Agility | **0**<br>Reason | **0**<br>Intuition | **+2**<br>Presence |

> ⭐️ **Floating Toxins**
>
> The area within 1 square of the loftlilly causes each enemy and object with a size equal to your [Reason](../../../rule/character/reason.md) or smaller to float 1 square off the ground until they leave the area. A floating enemy that can't [fly](../../../movement/fly.md) is unable to [shift](../../../movement/shifting.md), moves 2 additional squares from [forced movement](../../../movement/forced-movement.md), and has a [bane](../../../rule/dice/bane.md) on [strikes](../../../rule/combat/strike.md).

> ⭐️ **Minuscule**
>
> The loftlilly has [cover](../../../rule/combat/cover.md) while occupying a larger creature's space.

#### Sprite Orchiguard {data-scc="mcdm.summoner.v1/monster.minion.summoner.fey.statblock/sprite-orchiguard"}

The orchiguard is a sprite surrounded by a wheel of shields. They are usually crushed by the pressures of their own impenetrable defenses before ever being felled by enemy hands.

| Fey | - | - | Minion Defender | 3 essence for two minions |
|:-----------------:|:---:|:---------------:|:-:|:-------------------------:|
| **1S**<br>Size | **6**<br>Speed | **8 \| 8**<br>Stamina | **2**<br>Stability | **4**<br>Free Strike |
| **—**<br>Immunity | **Fly**<br>Movement | - | **—**<br>Weakness | **—**<br>Free Strike Damage Type |
| **+2**<br>Might | **0**<br>Agility | **-1**<br>Reason | **-1**<br>Intuition | **-1**<br>Presence |

> ⭐️ **Fairy Guard**
>
> Each non-orchiguard ally takes half damage from abilities while within 1 square of the orchiguard. Whenever the orchiguard reduces damage this way, they take damage equal to half their maximum [Stamina](../../../rule/health/stamina.md) and their [free strike](../../common/main-actions/free-strike.md) damage increases by 1.

> ⭐️ **Minuscule**
>
> The orchiguard has [cover](../../../rule/combat/cover.md) while occupying a larger creature's space.

### Undead Portfolio Signature Minion

Select two of the following [signature minions](minions.md). Signature minions are summoned at the start of combat and at the start of your turn for free. You can also use Call Forth to summon any number of signature minions for their essence cost. (Quick Build: Skeleton, Husk.)

#### Husk {data-scc="mcdm.summoner.v1/monster.minion.summoner.undead.statblock/husk"}

Husks have stiff corpses that snap and crackle with each sudden movement. Corrosive breath endlessly billows from their slackjawed faces.

| Undead | - | - | Signature Minion Defender | 1 essence per minion summoned |
|:----:|:------:|:-------------------------:|:-:|:-----------------------------:|
| **1M**<br>Size | **5**<br>Speed | **3**<br>Stamina | **1**<br>Stability | **1**<br>Free Strike |
| **Damage 2, Corruption R, Poison R**<br>Immunity | **—**<br>Movement | - | **—**<br>Weakness | **Corruption**<br>Free Strike Damage Type |
| **+2**<br>Might | **0**<br>Agility | **-1**<br>Reason | **-1**<br>Intuition | **-1**<br>Presence |

> ⭐️ **Rotting Strike**
>
> The husk's melee [free strikes](../../common/main-actions/free-strike.md) inflict M < WEAK [slowed](../../../condition/slowed.md) ([EoT](../../../rule/combat/end-of-turn.md)). The [potency](../../../rule/character/potency.md) increases by 1 for each additional husk adjacent to the target (maximum +2).

#### Shrieker {data-scc="mcdm.summoner.v1/monster.minion.summoner.undead.statblock/shrieker"}

The shrieker expresses their unending pain in a way that can be heard and felt for miles. A white-hot fire smolders within each of their sunken eye sockets.

| Undead | - | - | Signature Minion Artillery | 1 essence per minion summoned |
|:--------:|:------:|:---------------------------:|:-:|:-----------------------------:|
| **1M**<br>Size | **4**<br>Speed | **1**<br>Stamina | **0**<br>Stability | **2**<br>Free Strike |
| **Corruption R, Poison R**<br>Immunity | **—**<br>Movement | - | **—**<br>Weakness | **Sonic**<br>Free Strike Damage Type |
| **-2**<br>Might | **-2**<br>Agility | **0**<br>Reason | **0**<br>Intuition | **+2**<br>Presence |

> ⭐️ **Howling Strike**
>
> The shrieker's ranged [free strikes](../../common/main-actions/free-strike.md) have a distance of 12.

> ⭐️ **Shrill Alarm**
>
> Each enemy within 2 squares of the shrieker can't [hide](../../common/maneuvers/hide.md) or be [hidden](../../common/maneuvers/hide.md).

#### Skeleton {data-scc="mcdm.summoner.v1/monster.minion.summoner.undead.statblock/skeleton"}

These autonomous bone networks fall just short of replicating the structure they had in life. Skeleton bones are especially brittle and can splinter into huge shards when met with enough force.

| Undead | - | - | Signature Minion Harrier | 1 essence per minion summoned |
|:--------:|:------:|:-------------------------:|:-:|:-----------------------------:|
| **1M**<br>Size | **6**<br>Speed | **2**<br>Stamina | **0**<br>Stability | **1**<br>Free Strike |
| **Corruption R, Poison R**<br>Immunity | **—**<br>Movement | - | **—**<br>Weakness | **—**<br>Free Strike Damage Type |
| **+2**<br>Might | **0**<br>Agility | **-1**<br>Reason | **-1**<br>Intuition | **-1**<br>Presence |

> ⭐️ **Bonetrops**
>
> When the skeleton is reduced to 0 [Stamina](../../../rule/health/stamina.md), their square becomes [difficult terrain](../../../movement/difficult-terrain.md) for enemies. The first time any enemy enters this space, they take 2 damage and end this effect.

### Undead Portfolio 3-Essence Minion

Choose two of the following minions. You can use Call Forth to summon the listed number of 3-Essence minions for their essence cost. (Quick Build: Stalker Shade, Grave Knight.)

#### Grave Knight {data-scc="mcdm.summoner.v1/monster.minion.summoner.undead.statblock/grave-knight"}

The grave knights are zombie warriors that continue to fight after death. Any blood spilled at a grave knight's hand runs pitch black.

| Undead | - | - | Minion Brute | 3 essence for two minions |
|:------------:|:------:|:------------:|:-:|:-------------------------:|
| **1M**<br>Size | **6**<br>Speed | **6 \| 6**<br>Stamina | **1**<br>Stability | **5**<br>Free Strike |
| **Corruption R, Poison R**<br>Immunity | **—**<br>Movement | - | **—**<br>Weakness | **—**<br>Free Strike Damage Type |
| **+2**<br>Might | **+1**<br>Agility | **0**<br>Reason | **0**<br>Intuition | **+1**<br>Presence |

> 🏹 **Knight Strike 2d10 + R (Signature Ability)**
>
> | **Melee, Strike, Weapon** | **[Main action](../../../rule/combat/turn.md)** |
> |---------------------------|----------------:|
> | **📏 Melee 1** | **🎯 One creature or object per minion** |
>
> 5 corruption damage; M < WEAK [bleeding](../../../condition/bleeding.md) ([EoT](../../../rule/combat/end-of-turn.md))
>
> 7 corruption damage; M < AVERAGE [bleeding](../../../condition/bleeding.md) ([EoT](../../../rule/combat/end-of-turn.md))
>
> 9 corruption damage; M < STRONG [bleeding](../../../condition/bleeding.md) (save ends)

> ⭐️ **To the Grave**
>
> When the grave knight is reduced to 0 [Stamina](../../../rule/health/stamina.md), they can make a melee [free strike](../../common/main-actions/free-strike.md) before being destroyed.

#### Stalker Shade {data-scc="mcdm.summoner.v1/monster.minion.summoner.undead.statblock/stalker-shade"}

Shades are a form of umbral stalker that float free from any floor or surface. They can bend their appearance to completely vanish in the light.

| Undead | - | - | Minion Ambusher | 3 essence for two minions |
|:-------------:|:------:|:---------------:|:-:|:-------------------------:|
| **1M**<br>Size | **5**<br>Speed | **6 \| 6**<br>Stamina | **1**<br>Stability | **5**<br>Free Strike |
| **Corruption R, Poison R**<br>Immunity | **Fly, hover**<br>Movement | - | **—**<br>Weakness | **Corruption**<br>Free Strike Damage Type |
| **-2**<br>Might | **+1**<br>Agility | **0**<br>Reason | **0**<br>Intuition | **+2**<br>Presence |

> ⭐️ **Shadow Strike**
>
> The stalker shade turns invisible, [shifts](../../../movement/shifting.md) 3 squares, and reappears after making a [strike](../../../rule/combat/strike.md).

> ⭐️ **Shadow Phasing**
>
> The stalker shade can move through other creatures and objects at normal speed. The first time in a round that the stalker shade passes through a creature, that creature takes 2 corruption damage. The stalker shade doesn't take damage from being [force moved](../../../movement/forced-movement.md) into objects.

#### Zombie Lumberer {data-scc="mcdm.summoner.v1/monster.minion.summoner.undead.statblock/zombie-lumberer"}

These massive, animated ogre corpses still maintain their incredible grip strength. When a lumberer falls, they'll take anything within reach down with them.

| Undead | - | - | Minion Defender | 3 essence for two minions |
|:---------------:|:------:|:---------------:|:-:|:-------------------------:|
| **2**<br>Size | **5**<br>Speed | **8 \| 8**<br>Stamina | **R**<br>Stability | **1**<br>Free Strike |
| **Corruption R, Poison R**<br>Immunity | **—**<br>Movement | - | **—**<br>Weakness | **—**<br>Free Strike Damage Type |
| **+2**<br>Might | **-2**<br>Agility | **0**<br>Reason | **0**<br>Intuition | **+1**<br>Presence |

> ⭐️ **Zombie Clutch**
>
> The lumberer's melee [free strikes](../../common/main-actions/free-strike.md) inflict A < AVERAGE [grabbed](../../../condition/grabbed.md). A creature or object that starts their turn [grabbed](../../../condition/grabbed.md) by the lumberer takes corruption damage equal to your [Reason](../../../rule/character/reason.md).

> ⭐️ **Death Grasp**
>
> When the lumberer is reduced to 0 [Stamina](../../../rule/health/stamina.md), they can latch onto an adjacent enemy before being destroyed. The enemy is M < STRONG [restrained](../../../condition/restrained.md) ([EoT](../../../rule/combat/end-of-turn.md)).
