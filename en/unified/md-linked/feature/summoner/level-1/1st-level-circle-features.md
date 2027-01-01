---
class: summoner
effects:
    - effect: Your circle grants you features as shown on the 1st-Level Summoner Circle Features table.
    - effect: |-
        ###### 1st-Level Summoner Circle Features

        | Circle | Feature |
        |--------|---------|
        | Blight | [Death Snap](death-snap.md), [Soulsense](soulsense.md) |
        | Graves | [Dead Men Tell All Tales](dead-men-tell-all-tales.md), [Rise!](rise.md) |
        | Spring | [Fairy Whispers](fairy-whispers.md), [Pixie Dust](pixie-dust.md) |
        | Storms | [Elemental Affinity](elemental-affinity.md), [Heart of Nature](heart-of-nature.md) |
feature_source: circle
level: "1"
name: 1st-Level Circle Features
scc: mcdm.summoner.v1/feature.summoner.level-1/1st-level-circle-features
type: feature
---

Your circle grants you features as shown on the 1st-Level Summoner Circle Features table.

#### 1st-Level Summoner Circle Features

| Circle | Feature |
|--------|---------|
| Blight | [Death Snap](death-snap.md), [Soulsense](soulsense.md) |
| Graves | [Dead Men Tell All Tales](dead-men-tell-all-tales.md), [Rise!](rise.md) |
| Spring | [Fairy Whispers](fairy-whispers.md), [Pixie Dust](pixie-dust.md) |
| Storms | [Elemental Affinity](elemental-affinity.md), [Heart of Nature](heart-of-nature.md) |

## Dead Men Tell All Tales {data-scc="mcdm.summoner.v1/feature.summoner.level-1/dead-men-tell-all-tales" data-subclass="graves"}

You can touch the corpse of a creature who died within the past week and ask them a question. The corpse can choose to answer the question to the best of their ability. Each additional question you ask the corpse requires a medium [Reason](../../../rule/character/reason.md) [test](../../../rule/test/test.md), where failure or consequence breaks your connection with the corpse permanently.

The corpse can also choose to refuse to answer or lie, especially if you were the one to kill them in the first place.

## Death Snap {data-scc="mcdm.summoner.v1/feature.summoner.level-1/death-snap" data-subclass="blight"}

Whenever one of your demon minions would die unwillingly, they can deal [damage](../../../rule/damage/damage.md) to an [adjacent](../../../rule/combat/adjacent.md) creature equal to their [free strike](../../common/main-actions/free-strike.md) value before dying.

## Elemental Affinity {data-scc="mcdm.summoner.v1/feature.summoner.level-1/elemental-affinity" data-subclass="storms"}

Whenever you use [Call Forth](../../ability/summoner/level-1/call-forth.md) to summon one or more non-signature elemental minions, you can summon one bonus signature minion at no cost. You can choose between a signature minion that shares an Element keyword with the minions you summoned (such as Fire, Earth, or Air) or an elemental mote.

## Fairy Whispers {data-scc="mcdm.summoner.v1/feature.summoner.level-1/fairy-whispers" data-subclass="spring"}

Whenever you send a minion to perform a task for you outside of combat, they can bring back a rumor from the destination to which you sent them. When the minion returns, make a [Reason](../../../rule/character/reason.md) [test](../../../rule/test/test.md):

- **≤11:** You learn an undoubtedly false common rumor.
- **12-16:** You learn a common rumor that is most likely true.
- **17+:** You learn an obscure rumor that could either be true or false.

You gain a [bane](../../../rule/dice/bane.md) on the test for each subsequent rumor you collect either on the same day or in the same location.

## Heart of Nature {data-scc="mcdm.summoner.v1/feature.summoner.level-1/heart-of-nature" data-subclass="storms"}

You can sense the presence of creatures with the Elemental or Dragon keywords within 1 mile of you. You can innately feel their emotions or pain, and you can't obtain lower than a tier 2 outcome on any [Intuition](../../../rule/character/intuition.md) [test](../../../rule/test/test.md) made to socially interact with them.

## Pixie Dust {data-scc="mcdm.summoner.v1/feature.summoner.level-1/pixie-dust" data-subclass="spring"}

Increase your number of [Recoveries](../../../rule/health/recoveries.md) by 2.

Whenever one of your fey minions dies within your Summoner's Range, you can spend a [Recovery](../../../rule/health/recoveries.md) to give [temporary Stamina](../../../rule/health/temporary-stamina.md) equal to twice your [Reason](../../../rule/character/reason.md) score to each non-minion ally [adjacent](../../../rule/combat/adjacent.md) to the minion when they died.

## Rise! {data-scc="mcdm.summoner.v1/feature.summoner.level-1/rise" data-subclass="graves"}

Once per [round](../../../rule/combat/combat-round.md), when a creature dies unwillingly within your Summoner's Range, you can use a [triggered action](../../../rule/combat/triggered-action.md) to summon a signature undead minion in their space at no cost, even if you're at your minion maximum, but only if they can be organized into one of your squads. The new minion can't act until the start of your next [turn](../../../rule/combat/turn.md).

This ability becomes a free [triggered action](../../../rule/combat/triggered-action.md) if the target was a minion (either yours or an enemy).

## Soulsense {data-scc="mcdm.summoner.v1/feature.summoner.level-1/soulsense" data-subclass="blight"}

While you have [line of effect](../../../rule/combat/line-of-effect.md) to a creature with a soul, you can perceive a trail of where the creature has been in the last number of minutes equal to 5 × your level.

When you finish a [respite](../../../rule/resource/respite.md), you can always perceive the soul trails of each creature that took the [respite](../../../rule/resource/respite.md) with you until your next [respite](../../../rule/resource/respite.md).
