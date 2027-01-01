---
action_type: feature
class: troubadour
effects:
    - effect: During battles, you are fueled by the dynamic ups, downs, and upside downs of the fray, from which you derive a [Heroic Resource](scc.v1:mcdm.heroes.v1/rule.resource/heroic-resource) called drama.
    - effect: |-
        ##### Drama in Combat

        At the start of a combat encounter or some other stressful situation tracked in [combat rounds](scc.v1:mcdm.heroes.v1/rule.combat/combat-round) (as determined by the Director), you gain drama equal to your [Victories](scc.v1:mcdm.heroes.v1/rule.resource/victories). At the start of each of your [turns](scc.v1:mcdm.heroes.v1/rule.combat/turn) during combat, you gain 1d3 drama.
    - effect: 'Additionally, you gain drama when certain events occur during a combat encounter:'
    - effect: |-
        - The first time three or more heroes use an ability on the same [turn](scc.v1:mcdm.heroes.v1/rule.combat/turn), you gain 2 drama.
        - The first time any hero is made [winded](scc.v1:mcdm.heroes.v1/rule.health/winded) during the encounter, you gain 2 drama.
        - Whenever a creature within your [line of effect](scc.v1:mcdm.heroes.v1/rule.combat/line-of-effect) rolls a [natural 19 or 20](scc.v1:mcdm.heroes.v1/rule.dice/natural-19-20), you gain 3 drama.
        - When you or another hero dies, you gain 10 drama.
    - effect: When you are dead, you continue to gain drama during combat as long as your body is intact. If you have 30 drama during the encounter in which you died, you can come back to life with 1 [Stamina](scc.v1:mcdm.heroes.v1/rule.health/stamina) and 0 drama (no action required). If you are still dead after the encounter in which you died, you can't gain drama during future encounters.
    - effect: You lose any remaining drama at the end of the encounter.
    - effect: |-
        ##### Drama Outside of Combat

        Though you can't gain drama outside of combat, you can use your [heroic abilities](scc.v1:mcdm.heroes.v1/rule.general/heroic-ability) and effects that cost drama without spending it. Whenever you use an ability or effect outside of combat that costs drama, you can't use that same ability or effect outside of combat again until you earn 1 or more [Victories](scc.v1:mcdm.heroes.v1/rule.resource/victories) or finish a [respite](scc.v1:mcdm.heroes.v1/rule.resource/respite).
    - effect: When you use an ability outside of combat that lets you spend unlimited drama on its effect, such as [Artful Flourish](scc.v1:mcdm.heroes.v1/feature.ability.troubadour.level-1/artful-flourish), you can use it as if you had spent an amount of drama equal to your [Victories](scc.v1:mcdm.heroes.v1/rule.resource/victories).
    - effect: |-
        > **The Auteur [Troubadour](scc.v1:mcdm.heroes.v1/class/troubadour)**
        >
        > Abilities like [Guest Star](scc.v1:mcdm.heroes.v1/feature.ability.troubadour.level-2/guest-star), [Missed Cue](scc.v1:mcdm.heroes.v1/feature.troubadour.level-3/missed-cue), and [Twist at the End](scc.v1:mcdm.heroes.v1/feature.ability.troubadour.level-2/twist-at-the-end) allow the auteur to rewrite bits of what happens in the battle by temporarily removing creatures from an encounter, bringing people back to life, or causing a new ally to appear. These abilities and features are no more powerful than any other, but they're narratively different from shooting rays of fire or swinging a sword.
        >
        > This is because, uniquely among all the [subclasses](scc.v1:mcdm.heroes.v1/rule.general/subclass) in *Draw Steel*, the auteur knows that the combat encounter playing out at your table is really a story being told sometime later, probably in a tavern.
        >
        > When the auteur uses these abilities, they are changing that story. They rewrite stories to make them more dramatic in the telling. What *actually* happened is a matter of some debate. Even the people who were there don't agree on exactly what took place. How people *remember* it is what's important!
        >
        > This is pretty weird, but also very fun. If it's too weird for you or your table, you could always interpret those abilities as a kind of magic. A school of conjuring that really does change the battlefield, which the auteur merely *flavors* as rewriting the story.
feature_type: feature
file_basename: drama
file_dpath: feature/troubadour/level-1
item_id: drama
item_name: Drama
level: "1"
name: Drama
scc: mcdm.heroes.v1/feature.troubadour.level-1/drama
source: mcdm.heroes.v1
type: feature
---

```ds-feature
effects:
    - effect: During battles, you are fueled by the dynamic ups, downs, and upside downs of the fray, from which you derive a [Heroic Resource](scc.v1:mcdm.heroes.v1/rule.resource/heroic-resource) called drama.
    - effect: |-
        ##### Drama in Combat

        At the start of a combat encounter or some other stressful situation tracked in [combat rounds](scc.v1:mcdm.heroes.v1/rule.combat/combat-round) (as determined by the Director), you gain drama equal to your [Victories](scc.v1:mcdm.heroes.v1/rule.resource/victories). At the start of each of your [turns](scc.v1:mcdm.heroes.v1/rule.combat/turn) during combat, you gain 1d3 drama.
    - effect: 'Additionally, you gain drama when certain events occur during a combat encounter:'
    - effect: |-
        - The first time three or more heroes use an ability on the same [turn](scc.v1:mcdm.heroes.v1/rule.combat/turn), you gain 2 drama.
        - The first time any hero is made [winded](scc.v1:mcdm.heroes.v1/rule.health/winded) during the encounter, you gain 2 drama.
        - Whenever a creature within your [line of effect](scc.v1:mcdm.heroes.v1/rule.combat/line-of-effect) rolls a [natural 19 or 20](scc.v1:mcdm.heroes.v1/rule.dice/natural-19-20), you gain 3 drama.
        - When you or another hero dies, you gain 10 drama.
    - effect: When you are dead, you continue to gain drama during combat as long as your body is intact. If you have 30 drama during the encounter in which you died, you can come back to life with 1 [Stamina](scc.v1:mcdm.heroes.v1/rule.health/stamina) and 0 drama (no action required). If you are still dead after the encounter in which you died, you can't gain drama during future encounters.
    - effect: You lose any remaining drama at the end of the encounter.
    - effect: |-
        ##### Drama Outside of Combat

        Though you can't gain drama outside of combat, you can use your [heroic abilities](scc.v1:mcdm.heroes.v1/rule.general/heroic-ability) and effects that cost drama without spending it. Whenever you use an ability or effect outside of combat that costs drama, you can't use that same ability or effect outside of combat again until you earn 1 or more [Victories](scc.v1:mcdm.heroes.v1/rule.resource/victories) or finish a [respite](scc.v1:mcdm.heroes.v1/rule.resource/respite).
    - effect: When you use an ability outside of combat that lets you spend unlimited drama on its effect, such as [Artful Flourish](scc.v1:mcdm.heroes.v1/feature.ability.troubadour.level-1/artful-flourish), you can use it as if you had spent an amount of drama equal to your [Victories](scc.v1:mcdm.heroes.v1/rule.resource/victories).
    - effect: |-
        > **The Auteur [Troubadour](scc.v1:mcdm.heroes.v1/class/troubadour)**
        >
        > Abilities like [Guest Star](scc.v1:mcdm.heroes.v1/feature.ability.troubadour.level-2/guest-star), [Missed Cue](scc.v1:mcdm.heroes.v1/feature.troubadour.level-3/missed-cue), and [Twist at the End](scc.v1:mcdm.heroes.v1/feature.ability.troubadour.level-2/twist-at-the-end) allow the auteur to rewrite bits of what happens in the battle by temporarily removing creatures from an encounter, bringing people back to life, or causing a new ally to appear. These abilities and features are no more powerful than any other, but they're narratively different from shooting rays of fire or swinging a sword.
        >
        > This is because, uniquely among all the [subclasses](scc.v1:mcdm.heroes.v1/rule.general/subclass) in *Draw Steel*, the auteur knows that the combat encounter playing out at your table is really a story being told sometime later, probably in a tavern.
        >
        > When the auteur uses these abilities, they are changing that story. They rewrite stories to make them more dramatic in the telling. What *actually* happened is a matter of some debate. Even the people who were there don't agree on exactly what took place. How people *remember* it is what's important!
        >
        > This is pretty weird, but also very fun. If it's too weird for you or your table, you could always interpret those abilities as a kind of magic. A school of conjuring that really does change the battlefield, which the auteur merely *flavors* as rewriting the story.
feature_type: feature
metadata:
    class: troubadour
    effects:
        - effect: During battles, you are fueled by the dynamic ups, downs, and upside downs of the fray, from which you derive a [Heroic Resource](scc.v1:mcdm.heroes.v1/rule.resource/heroic-resource) called drama.
        - effect: |-
            ##### Drama in Combat

            At the start of a combat encounter or some other stressful situation tracked in [combat rounds](scc.v1:mcdm.heroes.v1/rule.combat/combat-round) (as determined by the Director), you gain drama equal to your [Victories](scc.v1:mcdm.heroes.v1/rule.resource/victories). At the start of each of your [turns](scc.v1:mcdm.heroes.v1/rule.combat/turn) during combat, you gain 1d3 drama.
        - effect: 'Additionally, you gain drama when certain events occur during a combat encounter:'
        - effect: |-
            - The first time three or more heroes use an ability on the same [turn](scc.v1:mcdm.heroes.v1/rule.combat/turn), you gain 2 drama.
            - The first time any hero is made [winded](scc.v1:mcdm.heroes.v1/rule.health/winded) during the encounter, you gain 2 drama.
            - Whenever a creature within your [line of effect](scc.v1:mcdm.heroes.v1/rule.combat/line-of-effect) rolls a [natural 19 or 20](scc.v1:mcdm.heroes.v1/rule.dice/natural-19-20), you gain 3 drama.
            - When you or another hero dies, you gain 10 drama.
        - effect: When you are dead, you continue to gain drama during combat as long as your body is intact. If you have 30 drama during the encounter in which you died, you can come back to life with 1 [Stamina](scc.v1:mcdm.heroes.v1/rule.health/stamina) and 0 drama (no action required). If you are still dead after the encounter in which you died, you can't gain drama during future encounters.
        - effect: You lose any remaining drama at the end of the encounter.
        - effect: |-
            ##### Drama Outside of Combat

            Though you can't gain drama outside of combat, you can use your [heroic abilities](scc.v1:mcdm.heroes.v1/rule.general/heroic-ability) and effects that cost drama without spending it. Whenever you use an ability or effect outside of combat that costs drama, you can't use that same ability or effect outside of combat again until you earn 1 or more [Victories](scc.v1:mcdm.heroes.v1/rule.resource/victories) or finish a [respite](scc.v1:mcdm.heroes.v1/rule.resource/respite).
        - effect: When you use an ability outside of combat that lets you spend unlimited drama on its effect, such as [Artful Flourish](scc.v1:mcdm.heroes.v1/feature.ability.troubadour.level-1/artful-flourish), you can use it as if you had spent an amount of drama equal to your [Victories](scc.v1:mcdm.heroes.v1/rule.resource/victories).
        - effect: |-
            > **The Auteur [Troubadour](scc.v1:mcdm.heroes.v1/class/troubadour)**
            >
            > Abilities like [Guest Star](scc.v1:mcdm.heroes.v1/feature.ability.troubadour.level-2/guest-star), [Missed Cue](scc.v1:mcdm.heroes.v1/feature.troubadour.level-3/missed-cue), and [Twist at the End](scc.v1:mcdm.heroes.v1/feature.ability.troubadour.level-2/twist-at-the-end) allow the auteur to rewrite bits of what happens in the battle by temporarily removing creatures from an encounter, bringing people back to life, or causing a new ally to appear. These abilities and features are no more powerful than any other, but they're narratively different from shooting rays of fire or swinging a sword.
            >
            > This is because, uniquely among all the [subclasses](scc.v1:mcdm.heroes.v1/rule.general/subclass) in *Draw Steel*, the auteur knows that the combat encounter playing out at your table is really a story being told sometime later, probably in a tavern.
            >
            > When the auteur uses these abilities, they are changing that story. They rewrite stories to make them more dramatic in the telling. What *actually* happened is a matter of some debate. Even the people who were there don't agree on exactly what took place. How people *remember* it is what's important!
            >
            > This is pretty weird, but also very fun. If it's too weird for you or your table, you could always interpret those abilities as a kind of magic. A school of conjuring that really does change the battlefield, which the auteur merely *flavors* as rewriting the story.
    level: "1"
    name: Drama
    scc: mcdm.heroes.v1/feature.troubadour.level-1/drama
    type: feature
name: Drama
type: feature
```
