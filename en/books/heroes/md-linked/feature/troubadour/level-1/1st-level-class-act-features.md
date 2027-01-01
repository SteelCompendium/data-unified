---
class: troubadour
effects:
    - effect: Your [troubadour class act](troubadour-class-act.md) grants you two features, as shown on the 1st-Level Class Act Features table.
    - effect: |-
        ###### 1st-Level Class Act Features Table

        | Class Act  | Features                           |
        |------------|------------------------------------|
        | Auteur     | Blocking, [Dramatic Monologue](../../ability/troubadour/level-1/dramatic-monologue.md)       |
        | Duelist    | [Acrobatics](../../ability/troubadour/level-1/acrobatics.md), [Star Power](../../ability/troubadour/level-1/star-power.md)             |
        | Virtuoso   | [Power Chord](../../ability/troubadour/level-1/power-chord.md), [Virtuoso Performances](virtuoso-performances.md) |
level: "1"
name: 1st-Level Class Act Features
scc: mcdm.heroes.v1/feature.troubadour.level-1/1st-level-class-act-features
type: feature
---

Your [troubadour class act](troubadour-class-act.md) grants you two features, as shown on the 1st-Level Class Act Features table.

### 1st-Level Class Act Features Table

| Class Act  | Features                           |
|------------|------------------------------------|
| Auteur     | Blocking, [Dramatic Monologue](../../ability/troubadour/level-1/dramatic-monologue.md)       |
| Duelist    | [Acrobatics](../../ability/troubadour/level-1/acrobatics.md), [Star Power](../../ability/troubadour/level-1/star-power.md)             |
| Virtuoso   | [Power Chord](../../ability/troubadour/level-1/power-chord.md), [Virtuoso Performances](virtuoso-performances.md) |

## Acrobatics {data-scc="mcdm.heroes.v1/feature.troubadour.level-1/acrobatics" data-subclass="duelist"}

You have the following performance ability, which is usable with your [Routines](routines.md) feature.

### Acrobatics {data-scc="mcdm.heroes.v1/feature.ability.troubadour.level-1/acrobatics" data-subclass="duelist"}


*Folks love a good tumble.*

| **Area, Magic, Performance** |                         **[No action](../../../rule/combat/turn.md)** |
|------------------------------|--------------------------------------:|
| **📏 5 [aura](../../../rule/combat/aura.md)**                | **🎯 Self and each ally in the area** |

**Effect:** While this performance is active, each target who starts their [turn](../../../rule/combat/turn.md) in the area can automatically obtain a tier 3 outcome on one [test](../../../rule/test/test.md) made to jump, tumble, or climb as part of their movement before the end of their [turn](../../../rule/combat/turn.md).

## Blocking {data-scc="mcdm.heroes.v1/feature.troubadour.level-1/blocking" data-subclass="auteur"}

You have the following performance ability, which is usable with your [Routines](routines.md) feature.

### Blocking {data-scc="mcdm.heroes.v1/feature.ability.troubadour.level-1/blocking" data-subclass="auteur"}


*No, no, no, you lose the audience that way. Try it like this...*

| **Area, Magic, Performance** |                    **[No action](../../../rule/combat/turn.md)** |
|------------------------------|---------------------------------:|
| **📏 2 [aura](../../../rule/combat/aura.md)**                | **🎯 Each creature in the area** |

**Effect:** At the end of each of your [turns](../../../rule/combat/turn.md) while this performance is active, you can choose up to a number of targets equal to your [Presence](../../../rule/character/presence.md) score and [teleport](../../../movement/teleport.md) those targets to unoccupied spaces in the area. A target can't be [teleported](../../../movement/teleport.md) in a way that would harm them (such as over a cliff), leave them [dying](../../../rule/health/dying.md), or result in them suffering a [condition](../../../rule/combat/condition.md) or other negative effect.

## Dramatic Monologue {data-scc="mcdm.heroes.v1/feature.troubadour.level-1/dramatic-monologue" data-subclass="auteur"}

You have the following ability.

### Dramatic Monologue {data-scc="mcdm.heroes.v1/feature.ability.troubadour.level-1/dramatic-monologue" data-subclass="auteur"}


*It doesn't need to make sense. Just say it with emotion.*

| **Magic, [Ranged](../../../rule/combat/ranged.md)** |   **[Maneuver](../../../rule/combat/turn.md)** |
|-------------------|---------------:|
| **📏 [Ranged](../../../rule/combat/ranged.md) 10**  | **🎯 Special** |

**Effect:** Choose one of the following effects:

- You orate a rousing tale of victory. One ally within [distance](../../../rule/combat/distance.md) gains an [edge](../../../rule/dice/edge.md) on the next [power roll](../../../rule/dice/power-roll.md) they make before the start of your next [turn](../../../rule/combat/turn.md).
- You weave a tale of high-stakes heroics. One ally within [distance](../../../rule/combat/distance.md) gains 1 [surge](../../../rule/resource/surge.md).
- You insult a foe where they're most vulnerable. One enemy within [distance](../../../rule/combat/distance.md) takes a [bane](../../../rule/dice/bane.md) on the next [power roll](../../../rule/dice/power-roll.md) they make before the end of their next [turn](../../../rule/combat/turn.md).

**Spend 1 Drama:** You can choose two targets for the chosen effect.

## Power Chord {data-scc="mcdm.heroes.v1/feature.troubadour.level-1/power-chord" data-subclass="virtuoso"}

You have the following ability.

### Power Chord {data-scc="mcdm.heroes.v1/feature.ability.troubadour.level-1/power-chord" data-subclass="virtuoso"}


*Your instrument rings true and your music blows everyone away.*

| **Area, Magic** |                  **[Maneuver](../../../rule/combat/turn.md)** |
|-----------------|------------------------------:|
| **📏 2 [burst](../../../rule/combat/burst.md)**  | **🎯 Each enemy in the area** |

**[Power Roll](../../../rule/dice/power-roll.md) + [Presence](../../../rule/character/presence.md):**

- **≤11:** [Push](../../../movement/forced-movement.md) 1
- **12-16:** [Push](../../../movement/forced-movement.md) 2
- **17+:** [Push](../../../movement/forced-movement.md) 3

## Star Power {data-scc="mcdm.heroes.v1/feature.troubadour.level-1/star-power" data-subclass="duelist"}

You have the following ability.

### Star Power {data-scc="mcdm.heroes.v1/feature.ability.troubadour.level-1/star-power" data-cost="1 Drama" data-subclass="duelist"}


*Your years of practicing fencing and dancing pay off on the battlefield.*

| **-**       | **[Maneuver](../../../rule/combat/turn.md)** |
|-------------|-------------:|
| **📏 Self** |  **🎯 Self** |

**Effect:** You gain a +2 [bonus](../../../rule/dice/bonuses-and-penalties.md) to [speed](../../../rule/character/speed.md) until the end of your [turn](../../../rule/combat/turn.md). Additionally, the next [power roll](../../../rule/dice/power-roll.md) you make this [turn](../../../rule/combat/turn.md) can't have an outcome lower than tier 2.

**Spend 1 Drama:** You gain a +4 [bonus](../../../rule/dice/bonuses-and-penalties.md) to [speed](../../../rule/character/speed.md) instead.

## Virtuoso Performances {data-scc="mcdm.heroes.v1/feature.troubadour.level-1/virtuoso-performances" data-subclass="virtuoso"}

You have the following performance abilities, which are usable with your [Routines](routines.md) feature.

### "Thunder Mother" {data-scc="mcdm.heroes.v1/feature.ability.troubadour.level-1/thunder-mother" data-subclass="virtuoso"}


*All for thunder motherrr! ♪ Run and hide for coverrr!♪*

| **Magic, Performance, [Ranged](../../../rule/combat/ranged.md), [Strike](../../../rule/combat/strike.md)** |       **[No action](../../../rule/combat/turn.md)** |
|----------------------------------------|--------------------:|
| **📏 [Ranged](../../../rule/combat/ranged.md) 10**                       | **🎯 One creature** |

**Effect:** At the end of each [combat round](../../../rule/combat/combat-round.md) while this performance is active, you can make a [power roll](../../../rule/dice/power-roll.md) against the target that ignores [cover](../../../rule/combat/cover.md). You can't target the same creature twice with this effect.

**[Power Roll](../../../rule/dice/power-roll.md) + [Presence](../../../rule/character/presence.md):**

- **≤11:** Lightning damage equal to your level
- **12-16:** Lightning damage equal to 5 + your level
- **17+:** Lightning damage equal to 10 + your level

### "Ballad of the Beast" {data-scc="mcdm.heroes.v1/feature.ability.troubadour.level-1/ballad-of-the-beast" data-subclass="virtuoso"}


*Teeth are bare! ♪ Eyes black! ♪ No escaping the beast!♪*

| **Area, Magic, Performance** |                         **[No action](../../../rule/combat/turn.md)** |
|------------------------------|--------------------------------------:|
| **📏 5 [aura](../../../rule/combat/aura.md)**                | **🎯 Self and each ally in the area** |

**Effect:** While this performance is active, each target who starts their [turn](../../../rule/combat/turn.md) in the area gains 1 [surge](../../../rule/resource/surge.md).
