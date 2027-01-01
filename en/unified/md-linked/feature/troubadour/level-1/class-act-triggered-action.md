---
class: troubadour
effects:
    - effect: Your [troubadour class act](troubadour-class-act.md) grants you a [triggered action](../../../rule/combat/triggered-action.md), as shown on the Class Act [Triggered Actions](../../../rule/combat/triggered-action.md) table.
    - effect: |-
        ###### Class Act Triggered Action Table

        | Class Act | [Triggered Action](../../../rule/combat/triggered-action.md)       |
        |-----------|------------------------|
        | Auteur    | [Turnabout Is Fair Play](../../ability/troubadour/level-1/turnabout-is-fair-play.md) |
        | Duelist   | [Riposte](../../ability/troubadour/level-1/riposte.md)                |
        | Virtuoso  | [Harmonize](../../ability/troubadour/level-1/harmonize.md)              |
level: "1"
name: Class Act Triggered Action
scc: mcdm.heroes.v1/feature.troubadour.level-1/class-act-triggered-action
type: feature
---

Your [troubadour class act](troubadour-class-act.md) grants you a [triggered action](../../../rule/combat/triggered-action.md), as shown on the Class Act [Triggered Actions](../../../rule/combat/triggered-action.md) table.

### Class Act Triggered Action Table

| Class Act | [Triggered Action](../../../rule/combat/triggered-action.md)       |
|-----------|------------------------|
| Auteur    | [Turnabout Is Fair Play](../../ability/troubadour/level-1/turnabout-is-fair-play.md) |
| Duelist   | [Riposte](../../ability/troubadour/level-1/riposte.md)                |
| Virtuoso  | [Harmonize](../../ability/troubadour/level-1/harmonize.md)              |

### Harmonize {data-scc="mcdm.heroes.v1/feature.ability.troubadour.level-1/harmonize" data-cost="3 Drama" data-subclass="virtuoso" data-subtype="triggered"}


*Give the chorus a little punch.*

| **[Ranged](../../../rule/combat/ranged.md)**      |   **[Triggered](../../../rule/combat/triggered-action.md)** |
|-----------------|----------------:|
| **📏 [Ranged](../../../rule/combat/ranged.md) 5** | **🎯 One ally** |

**Trigger:** The target uses an ability that targets only one enemy and costs 3 or fewer of their [Heroic Resource](../../../rule/resource/heroic-resource.md).

**Effect:** The target can choose one additional target for the triggering ability. Any damage dealt to the additional target is sonic damage.

**Spend 1+ Drama:** You can trigger this ability when a target uses an ability that has a [Heroic Resource](../../../rule/resource/heroic-resource.md) cost of 3 + each additional drama spent.

### Riposte {data-scc="mcdm.heroes.v1/feature.ability.troubadour.level-1/riposte" data-subclass="duelist" data-subtype="triggered"}


*"I'd have brought treats had I known I'd be fighting a dog."*

| **[Melee](../../../rule/combat/melee.md)**      |           **[Triggered](../../../rule/combat/triggered-action.md)** |
|----------------|------------------------:|
| **📏 [Melee](../../../rule/combat/melee.md) 1** | **🎯 Self or one ally** |

**Trigger:** The target takes damage from a [melee](../../../rule/combat/melee.md) [strike](../../../rule/combat/strike.md).

**Effect:** The target makes a [free strike](../../common/main-actions/free-strike.md) against the creature who made the triggering strike.

### Turnabout Is Fair Play {data-scc="mcdm.heroes.v1/feature.ability.troubadour.level-1/turnabout-is-fair-play" data-subclass="auteur" data-subtype="triggered"}


*All's fair in love and whatever.*

| **[Ranged](../../../rule/combat/ranged.md)**       |       **[Triggered](../../../rule/combat/triggered-action.md)** |
|------------------|--------------------:|
| **📏 [Ranged](../../../rule/combat/ranged.md) 10** | **🎯 One creature** |

**Trigger:** The target makes an [ability roll](../../../rule/dice/ability-roll.md) that has an [edge](../../../rule/dice/edge.md), a double [edge](../../../rule/dice/edge.md), a [bane](../../../rule/dice/bane.md), or a double [bane](../../../rule/dice/bane.md).

**Effect:** An [edge](../../../rule/dice/edge.md) on the triggering roll becomes a [bane](../../../rule/dice/bane.md), or a double [edge](../../../rule/dice/edge.md) becomes an [edge](../../../rule/dice/edge.md). A [bane](../../../rule/dice/bane.md) becomes an [edge](../../../rule/dice/edge.md), or a double [bane](../../../rule/dice/bane.md) becomes a [bane](../../../rule/dice/bane.md).

**Spend 3 Drama:** An [edge](../../../rule/dice/edge.md) on the triggering roll becomes a double [bane](../../../rule/dice/bane.md), or a double [edge](../../../rule/dice/edge.md) is negated. A [bane](../../../rule/dice/bane.md) becomes a double [edge](../../../rule/dice/edge.md), or a double [bane](../../../rule/dice/bane.md) is negated.
