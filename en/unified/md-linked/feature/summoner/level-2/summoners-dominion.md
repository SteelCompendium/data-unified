---
class: summoner
effects:
    - effect: Your circle allows you to call forth a piece of your [portfolio's](../level-1/portfolio.md) dominion like any [minion](../level-1/minions.md).
    - effect: Once per encounter, you can use a maneuver to summon a fixture from your [minions'](../level-1/minions.md) native manifold or origin into an unoccupied space on the ground within your Summoner's Range. You can spend 1 [essence](../level-1/essence.md) to relocate the fixture as a [free maneuver](../../../rule/combat/free-maneuver.md) on your [turn](../../../rule/combat/turn.md). The fixture stays until the end of the encounter, until its [Stamina](../../../rule/health/stamina.md) is reduced to 0, or until you become [dying](../../../rule/health/dying.md).
    - effect: Your fixture gains additional features at 5th and 9th level.
feature_source: circle
level: "2"
name: Summoner's Dominion
scc: mcdm.summoner.v1/feature.summoner.level-2/summoners-dominion
type: feature
---

Your circle allows you to call forth a piece of your [portfolio's](../level-1/portfolio.md) dominion like any [minion](../level-1/minions.md).

Once per encounter, you can use a maneuver to summon a fixture from your [minions'](../level-1/minions.md) native manifold or origin into an unoccupied space on the ground within your Summoner's Range. You can spend 1 [essence](../level-1/essence.md) to relocate the fixture as a [free maneuver](../../../rule/combat/free-maneuver.md) on your [turn](../../../rule/combat/turn.md). The fixture stays until the end of the encounter, until its [Stamina](../../../rule/health/stamina.md) is reduced to 0, or until you become [dying](../../../rule/health/dying.md).

Your fixture gains additional features at 5th and 9th level.

## Demon Portfolio Fixture

The boil arises from the chaotic depths of the Abyssal Waste, concentrated into a heaving mass by the pressure of a coherent reality. As it slushes and threatens to burst, the noises drive nearby demons into a frenzy.

### The Boil {data-scc="mcdm.summoner.v1/monster.fixture.demon.featureblock/the-boil"}

*Hazard Support*

| **Stamina:** 20 + your level | **Size:** 2 |
|------------------------------|------------:|

> ⭐️ **Hunger Thrush**
>
> Each enemy that starts their [turn](../../../rule/combat/turn.md) within 3 squares of the boil is I < AVERAGE [taunted](../../../condition/taunted.md) (EoT) by the boil, or I < WEAK [taunted](../../../condition/taunted.md) (EoT) by the boil and can't move further from it.

> ⭐️ **Oh, It Pops**
>
> When the boil is destroyed, each enemy within 3 squares of the boil takes acid [damage](../../../rule/damage/damage.md) equal to your level and is A < STRONG [weakened](../../../condition/weakened.md) (save ends).

### The Boil Advancement Features {data-scc="mcdm.summoner.v1/monster.fixture.demon.advancement-features/the-boil"}

> **Level 5 Fixture Advancement Feature**
>
<!-- @type: feature | @id: soul-rancor | @level: 5 -->
> ⭐️ **Soul Rancor**
>
> You gain a [surge](../../../rule/resource/surge.md) the first time in a [round](../../../rule/combat/combat-round.md) that your demon [minions](../level-1/minions.md) deal 3 or more [damage](../../../rule/damage/damage.md) to a creature while you have [line of effect](../../../rule/combat/line-of-effect.md) to the boil. You can choose to give the [surge](../../../rule/resource/surge.md) to an ally who also has [line of effect](../../../rule/combat/line-of-effect.md) to the boil.

> **Level 9 Fixture Advancement Feature**
>
<!-- @type: feature | @id: size-increase | @level: 9 -->
> ⭐️ **Size Increase**
>
> The boil is now size 3.
>
<!-- @type: feature | @id: fester-field | @level: 9 -->
> ⭐️ **Fester Field**
>
> Each non-abyssal enemy that starts their [turn](../../../rule/combat/turn.md) within 3 squares of the boil takes 5 corruption [damage](../../../rule/damage/damage.md).

## Elemental Portfolio Fixture

The storm of elements from Quintessence coalesce into a hardened, crystalline structure. It magnifies the elemental composition of any matter that passes through it and emits supernatural colors while doing so.

### Primordial Crystal {data-scc="mcdm.summoner.v1/monster.fixture.elemental.featureblock/primordial-crystal"}

*Relic Artillery*

| **Stamina:** 20 + your level | **Size:** 2 |
|------------------------------|------------:|

> ⭐️ **Magnetic Pull**
>
> Each enemy that starts their [turn](../../../rule/combat/turn.md) within 3 squares of the crystal is vertically pulled 3.

> ⭐️ **Elemental Boost**
>
> When you or an ally uses a ranged ability that draws a line through the crystal, the distance increases by 5.

### Primordial Crystal Advancement Features {data-scc="mcdm.summoner.v1/monster.fixture.elemental.advancement-features/primordial-crystal"}

> **Level 5 Fixture Advancement Feature**
>
<!-- @type: feature | @id: terra-resonance | @level: 5 -->
> ⭐️ **Terra Resonance**
>
> Each [round](../../../rule/combat/combat-round.md), you gain a [surge](../../../rule/resource/surge.md) the first time an area of terrain gains a [supernatural](../../../rule/general/supernatural.md) effect (excluding [auras](../../../rule/combat/aura.md)) while you have [line of effect](../../../rule/combat/line-of-effect.md) to the crystal. You can choose to give the [surge](../../../rule/resource/surge.md) to an ally who also has [line of effect](../../../rule/combat/line-of-effect.md) to the crystal.

> **Level 9 Fixture Advancement Feature**
>
<!-- @type: feature | @id: size-increase | @level: 9 -->
> ⭐️ **Size Increase**
>
> The crystal is now size 3.
>
<!-- @type: feature | @id: magnified-strike | @level: 9 -->
> ⭐️ **Magnified Strike**
>
> When you or an ally makes a ranged [strike](../../../rule/combat/strike.md) that draws a line through the crystal, the user gains a [surge](../../../rule/resource/surge.md) which they can use on the ability.

## Fey Portfolio Fixture

The vibrant waters of Arcadia pour through a hole in reality and pool into a verdant cup of paradise. As the pond babbles, it causes the surrounding flora to grow and provides the fey places to hide.

### Glade Pond {data-scc="mcdm.summoner.v1/monster.fixture.fey.featureblock/glade-pond"}

*Hazard Ambusher*

| **Stamina:** 20 + your level | **Size:** 2 |
|------------------------------|------------:|

> ⭐️ **Bubbling Boost**
>
> You and each non-minion ally that enters one or more squares within 3 squares of the pond or starts their [turn](../../../rule/combat/turn.md) there has their [speed](../../../rule/character/speed.md) increased by 2 until the end of their [turn](../../../rule/combat/turn.md).

> ⭐️ **Overgrowth**
>
> Each of your fey [minions](../level-1/minions.md) that ends their [turn](../../../rule/combat/turn.md) within 3 squares of the pond is hidden until the start of their next [turn](../../../rule/combat/turn.md).

### Glade Pond Advancement Features {data-scc="mcdm.summoner.v1/monster.fixture.fey.advancement-features/glade-pond"}

> **Level 5 Fixture Advancement Feature**
>
<!-- @type: feature | @id: garden-of-jest | @level: 5 -->
> ⭐️ **Garden of Jest**
>
> You can spend a [Recovery](../../../rule/health/recoveries.md) the first time in a [round](../../../rule/combat/combat-round.md) a creature gains or starts their [turn](../../../rule/combat/turn.md) with a [condition](../../../rule/combat/condition.md) while you have [line of effect](../../../rule/combat/line-of-effect.md) to the pond. Alternatively, you can choose to enable an ally who also has [line of effect](../../../rule/combat/line-of-effect.md) to the boil to spend a [Recovery](../../../rule/health/recoveries.md) instead.

> **Level 9 Fixture Advancement Feature**
>
<!-- @type: feature | @id: size-increase | @level: 9 -->
> ⭐️ **Size Increase**
>
> The pond is now size 3.
>
<!-- @type: feature | @id: folly-field | @level: 9 -->
> ⭐️ **Folly Field**
>
> Each non-fey enemy that starts their [turn](../../../rule/combat/turn.md) within 3 squares of the pond has a -1 penalty to [saving throws](../../../rule/general/saving-throw.md) and resisting [potencies](../../../rule/character/potency.md) until the start of their next [turn](../../../rule/combat/turn.md).

## Undead Portfolio Fixture

Tall iron gates from the Necropolitan Ruins arise from the earth as wailing spirits swirl around its bars. The undead refuse to stop moving while near the threshold of oblivion.

### Barrow Gates {data-scc="mcdm.summoner.v1/monster.fixture.undead.featureblock/barrow-gates"}

*Fortification Defender*

| **Stamina:** 20 + your level | **Size:** 2 |
|------------------------------|------------:|

> ⭐️ **The Bell Tolls**
>
> Each enemy that starts their [turn](../../../rule/combat/turn.md) within 3 squares of the gates is I < AVERAGE [frightened](../../../condition/frightened.md) (EoT) by the gates. The [potency](../../../rule/character/potency.md) increases by 1 for [winded](../../../rule/health/winded.md) enemies.

> ⭐️ **Undead Dominion**
>
> Each of your undead [minions](../level-1/minions.md) has [damage immunity](../../../rule/damage/damage-immunity.md) 2 while occupying a space within 3 squares of the gates.

### Barrow Gates Advancement Features {data-scc="mcdm.summoner.v1/monster.fixture.undead.advancement-features/barrow-gates"}

> **Level 5 Fixture Advancement Feature**
>
<!-- @type: feature | @id: memento-mori | @level: 5 -->
> ⭐️ **Memento Mori**
>
> You gain a [surge](../../../rule/resource/surge.md) the first time in a [round](../../../rule/combat/combat-round.md) one of your undead [minions](../level-1/minions.md) unwillingly dies while you have [line of effect](../../../rule/combat/line-of-effect.md) to the gates. You can choose to give the [surge](../../../rule/resource/surge.md) to an ally who also has [line of effect](../../../rule/combat/line-of-effect.md) to the gates.

> **Level 9 Fixture Advancement Feature**
>
<!-- @type: feature | @id: size-increase | @level: 9 -->
> ⭐️ **Size Increase**
>
> The gates are now size 3.
>
<!-- @type: feature | @id: open-the-gates | @level: 9 -->
> ⭐️ **Open the Gates**
>
> You can use [Rise!](../level-1/rise.md) as a [free triggered action](../../../rule/combat/triggered-action.md) each time an enemy dies within 3 squares of the gates while you have [line of effect](../../../rule/combat/line-of-effect.md) to the gates.
