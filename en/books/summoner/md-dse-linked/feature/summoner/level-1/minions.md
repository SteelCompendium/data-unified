---
action_type: feature
class: summoner
effects:
    - effect: The creatures you control are called minions. You can summon and maintain up to a maximum of 8 minions. Your minions are considered allies at your level.
    - effect: You can manage up to two squads of minions. Newly summoned minions can either be organized into a new squad or be distributed into other squads under your control. A squad can't contain more than eight minions, and all minions in the squad must have the same name.
    - effect: The maximum [distance](../../../rule/combat/distance.md) that you can summon minions and use specific conjuring abilities is called your Summoner's Range. Your Summoner's Range is equal to 5 + your [Reason](../../../rule/character/reason.md) score. You must have [line of effect](../../../rule/combat/line-of-effect.md) to summon and give commands to minions within your Summoner's Range. Commanding a minion to take a [main action](../../../rule/combat/turn.md) or a [maneuver](../../../rule/combat/turn.md) while hidden reveals you.
    - effect: You also have special minions at your disposal called signature minions, low-cost creatures that you've become accustomed to summoning often. See [Portfolio](portfolio.md) for more details about the types of minions you can summon.
    - effect: '#### Minions in Combat'
    - effect: At the start of a combat encounter or some other stressful situation tracked in [combat rounds](../../../rule/combat/combat-round.md) (as determined by the Director), you can summon up to two of your signature minions at no cost into unoccupied spaces within your Summoner's Range (no action required).
      name: Start of Combat
    - effect: At the start of each of your turns during combat, you can summon up to three of your signature minions at no cost into unoccupied spaces within your Summoner's Range (no action required).
      name: Start of Turn
    - effect: Each minion is summoned on the ground unless they can [fly](../../../movement/fly.md) or [hover](../../../movement/hover.md). Unless an ability specifies, you can't summon any new minions beyond your minion maximum until the same number of existing minions are dismissed or destroyed.
      name: Summoning
    - effect: Minions in a squad pool their [Stamina](../../../rule/health/stamina.md) together. Whenever a minion in a squad takes [damage](../../../rule/damage/damage.md), the squad's [Stamina](../../../rule/health/stamina.md) pool is reduced by a number equal to the damage taken. Each time the pool is reduced by an amount equal to a single squad member's [Stamina](../../../rule/health/stamina.md), one minion dies (starting with the minion that took damage, followed by the next nearest minion). If there is any excess damage after all minions in the squad are dead, you take damage equal to 2 + your level. Minions can't be [winded](../../../rule/health/winded.md), can't regain [Stamina](../../../rule/health/stamina.md), and can't gain [temporary Stamina](../../../rule/health/temporary-stamina.md).
      name: Stamina
    - effect: The [damage](../../../rule/damage/damage.md) from an area effect dealt to a squad's [Stamina](../../../rule/health/stamina.md) pool can only kill up to the minions in its area. Any excess damage is ignored.
      name: Area Effects
    - effect: A squad's [Stamina](../../../rule/health/stamina.md) pool only takes the largest single instance of [damage](../../../rule/damage/damage.md) from a [strike](../../../rule/combat/strike.md) that targets two or more minions in that squad. Any additional effects still affect the minions targeted by the strike.
      name: Strikes with Multiple Targets
    - effect: You resolve any [saving throws](../../../rule/general/saving-throw.md) on [conditions](../../../rule/combat/condition.md) affecting one or more of your minions. Treat [saving throws](../../../rule/general/saving-throw.md) as if you had one instance of each condition.
      name: Conditions
    - effect: If any minion in a squad has [damage immunity](../../../rule/damage/damage-immunity.md) or [weakness](../../../rule/damage/damage-weakness.md) to a particular [damage type](../../../rule/damage/damage-type.md), apply that effect to the entire squad only once, regardless of how many minions share the same trait.
      name: Damage Immunity and Weakness
    - effect: Minions in a squad act together on your [turn](../../../rule/combat/turn.md) in any order, before, in-between, and/or after any of your actions. They can either take a move action and a [main action](../../../rule/combat/turn.md) (excluding [Heal](../../common/main-actions/heal.md) and [Defend](../../common/main-actions/defend.md)), a move action and a [maneuver](../../../rule/combat/turn.md), or two move actions. Individual minions can also make [opportunity attacks](../../../rule/combat/opportunity-attack.md).
      name: Actions
    - effect: Unless otherwise specified, a minion's [free strike](../../common/main-actions/free-strike.md) has a distance of Melee 1 or Ranged 5 and deals the damage value listed on the stat block. The minion can choose to deal untyped damage or the [damage type](../../../rule/damage/damage-type.md) next to the damage value.
      name: Free Strikes
    - effect: Whenever multiple minions [strike](../../../rule/combat/strike.md) the same target simultaneously, the damage is added together and treated as a single strike. Minions in a squad targeting the same target with a [signature ability](../../../rule/combat/signature-ability.md) only apply one instance of the signature ability while each additional minion increases the damage by a number equal to their [free strike](../../common/main-actions/free-strike.md) value.
      name: Damage
    - effect: Your minions share your pool of [surges](../../../rule/resource/surge.md) and can apply them to their strikes. Whenever one or more of your minions would gain a [surge](../../../rule/resource/surge.md) during a [turn](../../../rule/combat/turn.md), you gain that surge instead.
      name: Surges
    - effect: Unless otherwise specified on the minions' stat block, a squad uses their maneuver together as a unit. If a maneuver targets a single creature, all minions in the squad target the same creature. If a maneuver requires a [power roll](../../../rule/dice/power-roll.md), the result is equal to 8 + the minions' characteristic + the number of squad members within distance of the maneuver.
      name: Maneuvers
    - effect: An individual minion can use a maneuver to alleviate their own circumstances, such as getting up from [prone](../../../condition/prone.md) or escaping a [grab](../../../condition/grabbed.md). If they do, they can't take part in their squad's main action or maneuver.
      name: Individual Maneuvers
    - effect: Your minions have their own [characteristics](../../../rule/character/characteristic.md) for the purposes of resisting [potencies](../../../rule/character/potency.md), maneuvers, and making tests. You use your own [characteristics](../../../rule/character/characteristic.md) where a minion's stat block refers to an R or uses a [potency](../../../rule/character/potency.md) (such as M < WEAK).
      name: Characteristics
    - effect: If you are unconscious or unable to act on your [turn](../../../rule/combat/turn.md), you can't summon new minions. Additionally, your remaining minions can't deal damage; they can only act to bring you to safety.
      name: Unconscious
    - effect: At the end of combat, your minions finish their tasks (such as carrying someone to safety) and are then dismissed.
      name: End of Combat
    - effect: |-
        #### Minions Outside of Combat

        While outside of combat, you can have up to 4 minions summoned without spending [essence](essence.md). You can freely summon your signature minions this way. For other minions, while you have a number of [Victories](../../../rule/resource/victories.md) equal to the minion's essence cost or more, you can summon up to the set number of minions listed on their stat block.
    - effect: Each of your minions can be given a simple task and a destination you've previously visited and they'll fulfill it to the best of their ability. Example tasks include sending messages, scouting, and carrying supplies. Your minions aren't [followers](../../../rule/general/follower.md) and can't make [project rolls](../../../rule/downtime/project-roll.md) until you can summon specialists (see [Minion Machinations](../level-6/minion-machinations.md)).
    - effect: When combat begins, any of your minions who were summoned outside of combat finish their tasks and are then dismissed.
    - effect: |-
        > **Soul-y Moley!**
        >
        > Your minions are manifestations of the magic you weave and don't harbor any souls of their own. They are expressions of your own soul and are more akin to dreams than sapient creatures.
        >
        > Treat your minions as if they had your soul whenever they are targeted by abilities that affect souls. Ignore any effects that trigger when a creature with a soul dies unless you're the one being targeted.
feature_source: summoner
feature_type: feature
file_basename: minions
file_dpath: feature/summoner/level-1
item_id: minions
item_name: Minions
level: "1"
name: Minions
scc: mcdm.summoner.v1/feature.summoner.level-1/minions
source: mcdm.summoner.v1
type: feature
---

```ds-feature
effects:
    - effect: The creatures you control are called minions. You can summon and maintain up to a maximum of 8 minions. Your minions are considered allies at your level.
    - effect: You can manage up to two squads of minions. Newly summoned minions can either be organized into a new squad or be distributed into other squads under your control. A squad can't contain more than eight minions, and all minions in the squad must have the same name.
    - effect: The maximum [distance](../../../rule/combat/distance.md) that you can summon minions and use specific conjuring abilities is called your Summoner's Range. Your Summoner's Range is equal to 5 + your [Reason](../../../rule/character/reason.md) score. You must have [line of effect](../../../rule/combat/line-of-effect.md) to summon and give commands to minions within your Summoner's Range. Commanding a minion to take a [main action](../../../rule/combat/turn.md) or a [maneuver](../../../rule/combat/turn.md) while hidden reveals you.
    - effect: You also have special minions at your disposal called signature minions, low-cost creatures that you've become accustomed to summoning often. See [Portfolio](portfolio.md) for more details about the types of minions you can summon.
    - effect: '#### Minions in Combat'
    - effect: At the start of a combat encounter or some other stressful situation tracked in [combat rounds](../../../rule/combat/combat-round.md) (as determined by the Director), you can summon up to two of your signature minions at no cost into unoccupied spaces within your Summoner's Range (no action required).
      name: Start of Combat
    - effect: At the start of each of your turns during combat, you can summon up to three of your signature minions at no cost into unoccupied spaces within your Summoner's Range (no action required).
      name: Start of Turn
    - effect: Each minion is summoned on the ground unless they can [fly](../../../movement/fly.md) or [hover](../../../movement/hover.md). Unless an ability specifies, you can't summon any new minions beyond your minion maximum until the same number of existing minions are dismissed or destroyed.
      name: Summoning
    - effect: Minions in a squad pool their [Stamina](../../../rule/health/stamina.md) together. Whenever a minion in a squad takes [damage](../../../rule/damage/damage.md), the squad's [Stamina](../../../rule/health/stamina.md) pool is reduced by a number equal to the damage taken. Each time the pool is reduced by an amount equal to a single squad member's [Stamina](../../../rule/health/stamina.md), one minion dies (starting with the minion that took damage, followed by the next nearest minion). If there is any excess damage after all minions in the squad are dead, you take damage equal to 2 + your level. Minions can't be [winded](../../../rule/health/winded.md), can't regain [Stamina](../../../rule/health/stamina.md), and can't gain [temporary Stamina](../../../rule/health/temporary-stamina.md).
      name: Stamina
    - effect: The [damage](../../../rule/damage/damage.md) from an area effect dealt to a squad's [Stamina](../../../rule/health/stamina.md) pool can only kill up to the minions in its area. Any excess damage is ignored.
      name: Area Effects
    - effect: A squad's [Stamina](../../../rule/health/stamina.md) pool only takes the largest single instance of [damage](../../../rule/damage/damage.md) from a [strike](../../../rule/combat/strike.md) that targets two or more minions in that squad. Any additional effects still affect the minions targeted by the strike.
      name: Strikes with Multiple Targets
    - effect: You resolve any [saving throws](../../../rule/general/saving-throw.md) on [conditions](../../../rule/combat/condition.md) affecting one or more of your minions. Treat [saving throws](../../../rule/general/saving-throw.md) as if you had one instance of each condition.
      name: Conditions
    - effect: If any minion in a squad has [damage immunity](../../../rule/damage/damage-immunity.md) or [weakness](../../../rule/damage/damage-weakness.md) to a particular [damage type](../../../rule/damage/damage-type.md), apply that effect to the entire squad only once, regardless of how many minions share the same trait.
      name: Damage Immunity and Weakness
    - effect: Minions in a squad act together on your [turn](../../../rule/combat/turn.md) in any order, before, in-between, and/or after any of your actions. They can either take a move action and a [main action](../../../rule/combat/turn.md) (excluding [Heal](../../common/main-actions/heal.md) and [Defend](../../common/main-actions/defend.md)), a move action and a [maneuver](../../../rule/combat/turn.md), or two move actions. Individual minions can also make [opportunity attacks](../../../rule/combat/opportunity-attack.md).
      name: Actions
    - effect: Unless otherwise specified, a minion's [free strike](../../common/main-actions/free-strike.md) has a distance of Melee 1 or Ranged 5 and deals the damage value listed on the stat block. The minion can choose to deal untyped damage or the [damage type](../../../rule/damage/damage-type.md) next to the damage value.
      name: Free Strikes
    - effect: Whenever multiple minions [strike](../../../rule/combat/strike.md) the same target simultaneously, the damage is added together and treated as a single strike. Minions in a squad targeting the same target with a [signature ability](../../../rule/combat/signature-ability.md) only apply one instance of the signature ability while each additional minion increases the damage by a number equal to their [free strike](../../common/main-actions/free-strike.md) value.
      name: Damage
    - effect: Your minions share your pool of [surges](../../../rule/resource/surge.md) and can apply them to their strikes. Whenever one or more of your minions would gain a [surge](../../../rule/resource/surge.md) during a [turn](../../../rule/combat/turn.md), you gain that surge instead.
      name: Surges
    - effect: Unless otherwise specified on the minions' stat block, a squad uses their maneuver together as a unit. If a maneuver targets a single creature, all minions in the squad target the same creature. If a maneuver requires a [power roll](../../../rule/dice/power-roll.md), the result is equal to 8 + the minions' characteristic + the number of squad members within distance of the maneuver.
      name: Maneuvers
    - effect: An individual minion can use a maneuver to alleviate their own circumstances, such as getting up from [prone](../../../condition/prone.md) or escaping a [grab](../../../condition/grabbed.md). If they do, they can't take part in their squad's main action or maneuver.
      name: Individual Maneuvers
    - effect: Your minions have their own [characteristics](../../../rule/character/characteristic.md) for the purposes of resisting [potencies](../../../rule/character/potency.md), maneuvers, and making tests. You use your own [characteristics](../../../rule/character/characteristic.md) where a minion's stat block refers to an R or uses a [potency](../../../rule/character/potency.md) (such as M < WEAK).
      name: Characteristics
    - effect: If you are unconscious or unable to act on your [turn](../../../rule/combat/turn.md), you can't summon new minions. Additionally, your remaining minions can't deal damage; they can only act to bring you to safety.
      name: Unconscious
    - effect: At the end of combat, your minions finish their tasks (such as carrying someone to safety) and are then dismissed.
      name: End of Combat
    - effect: |-
        #### Minions Outside of Combat

        While outside of combat, you can have up to 4 minions summoned without spending [essence](essence.md). You can freely summon your signature minions this way. For other minions, while you have a number of [Victories](../../../rule/resource/victories.md) equal to the minion's essence cost or more, you can summon up to the set number of minions listed on their stat block.
    - effect: Each of your minions can be given a simple task and a destination you've previously visited and they'll fulfill it to the best of their ability. Example tasks include sending messages, scouting, and carrying supplies. Your minions aren't [followers](../../../rule/general/follower.md) and can't make [project rolls](../../../rule/downtime/project-roll.md) until you can summon specialists (see [Minion Machinations](../level-6/minion-machinations.md)).
    - effect: When combat begins, any of your minions who were summoned outside of combat finish their tasks and are then dismissed.
    - effect: |-
        > **Soul-y Moley!**
        >
        > Your minions are manifestations of the magic you weave and don't harbor any souls of their own. They are expressions of your own soul and are more akin to dreams than sapient creatures.
        >
        > Treat your minions as if they had your soul whenever they are targeted by abilities that affect souls. Ignore any effects that trigger when a creature with a soul dies unless you're the one being targeted.
feature_type: feature
metadata:
    class: summoner
    effects:
        - effect: The creatures you control are called minions. You can summon and maintain up to a maximum of 8 minions. Your minions are considered allies at your level.
        - effect: You can manage up to two squads of minions. Newly summoned minions can either be organized into a new squad or be distributed into other squads under your control. A squad can't contain more than eight minions, and all minions in the squad must have the same name.
        - effect: The maximum [distance](../../../rule/combat/distance.md) that you can summon minions and use specific conjuring abilities is called your Summoner's Range. Your Summoner's Range is equal to 5 + your [Reason](../../../rule/character/reason.md) score. You must have [line of effect](../../../rule/combat/line-of-effect.md) to summon and give commands to minions within your Summoner's Range. Commanding a minion to take a [main action](../../../rule/combat/turn.md) or a [maneuver](../../../rule/combat/turn.md) while hidden reveals you.
        - effect: You also have special minions at your disposal called signature minions, low-cost creatures that you've become accustomed to summoning often. See [Portfolio](portfolio.md) for more details about the types of minions you can summon.
        - effect: '#### Minions in Combat'
        - effect: At the start of a combat encounter or some other stressful situation tracked in [combat rounds](../../../rule/combat/combat-round.md) (as determined by the Director), you can summon up to two of your signature minions at no cost into unoccupied spaces within your Summoner's Range (no action required).
          name: Start of Combat
        - effect: At the start of each of your turns during combat, you can summon up to three of your signature minions at no cost into unoccupied spaces within your Summoner's Range (no action required).
          name: Start of Turn
        - effect: Each minion is summoned on the ground unless they can [fly](../../../movement/fly.md) or [hover](../../../movement/hover.md). Unless an ability specifies, you can't summon any new minions beyond your minion maximum until the same number of existing minions are dismissed or destroyed.
          name: Summoning
        - effect: Minions in a squad pool their [Stamina](../../../rule/health/stamina.md) together. Whenever a minion in a squad takes [damage](../../../rule/damage/damage.md), the squad's [Stamina](../../../rule/health/stamina.md) pool is reduced by a number equal to the damage taken. Each time the pool is reduced by an amount equal to a single squad member's [Stamina](../../../rule/health/stamina.md), one minion dies (starting with the minion that took damage, followed by the next nearest minion). If there is any excess damage after all minions in the squad are dead, you take damage equal to 2 + your level. Minions can't be [winded](../../../rule/health/winded.md), can't regain [Stamina](../../../rule/health/stamina.md), and can't gain [temporary Stamina](../../../rule/health/temporary-stamina.md).
          name: Stamina
        - effect: The [damage](../../../rule/damage/damage.md) from an area effect dealt to a squad's [Stamina](../../../rule/health/stamina.md) pool can only kill up to the minions in its area. Any excess damage is ignored.
          name: Area Effects
        - effect: A squad's [Stamina](../../../rule/health/stamina.md) pool only takes the largest single instance of [damage](../../../rule/damage/damage.md) from a [strike](../../../rule/combat/strike.md) that targets two or more minions in that squad. Any additional effects still affect the minions targeted by the strike.
          name: Strikes with Multiple Targets
        - effect: You resolve any [saving throws](../../../rule/general/saving-throw.md) on [conditions](../../../rule/combat/condition.md) affecting one or more of your minions. Treat [saving throws](../../../rule/general/saving-throw.md) as if you had one instance of each condition.
          name: Conditions
        - effect: If any minion in a squad has [damage immunity](../../../rule/damage/damage-immunity.md) or [weakness](../../../rule/damage/damage-weakness.md) to a particular [damage type](../../../rule/damage/damage-type.md), apply that effect to the entire squad only once, regardless of how many minions share the same trait.
          name: Damage Immunity and Weakness
        - effect: Minions in a squad act together on your [turn](../../../rule/combat/turn.md) in any order, before, in-between, and/or after any of your actions. They can either take a move action and a [main action](../../../rule/combat/turn.md) (excluding [Heal](../../common/main-actions/heal.md) and [Defend](../../common/main-actions/defend.md)), a move action and a [maneuver](../../../rule/combat/turn.md), or two move actions. Individual minions can also make [opportunity attacks](../../../rule/combat/opportunity-attack.md).
          name: Actions
        - effect: Unless otherwise specified, a minion's [free strike](../../common/main-actions/free-strike.md) has a distance of Melee 1 or Ranged 5 and deals the damage value listed on the stat block. The minion can choose to deal untyped damage or the [damage type](../../../rule/damage/damage-type.md) next to the damage value.
          name: Free Strikes
        - effect: Whenever multiple minions [strike](../../../rule/combat/strike.md) the same target simultaneously, the damage is added together and treated as a single strike. Minions in a squad targeting the same target with a [signature ability](../../../rule/combat/signature-ability.md) only apply one instance of the signature ability while each additional minion increases the damage by a number equal to their [free strike](../../common/main-actions/free-strike.md) value.
          name: Damage
        - effect: Your minions share your pool of [surges](../../../rule/resource/surge.md) and can apply them to their strikes. Whenever one or more of your minions would gain a [surge](../../../rule/resource/surge.md) during a [turn](../../../rule/combat/turn.md), you gain that surge instead.
          name: Surges
        - effect: Unless otherwise specified on the minions' stat block, a squad uses their maneuver together as a unit. If a maneuver targets a single creature, all minions in the squad target the same creature. If a maneuver requires a [power roll](../../../rule/dice/power-roll.md), the result is equal to 8 + the minions' characteristic + the number of squad members within distance of the maneuver.
          name: Maneuvers
        - effect: An individual minion can use a maneuver to alleviate their own circumstances, such as getting up from [prone](../../../condition/prone.md) or escaping a [grab](../../../condition/grabbed.md). If they do, they can't take part in their squad's main action or maneuver.
          name: Individual Maneuvers
        - effect: Your minions have their own [characteristics](../../../rule/character/characteristic.md) for the purposes of resisting [potencies](../../../rule/character/potency.md), maneuvers, and making tests. You use your own [characteristics](../../../rule/character/characteristic.md) where a minion's stat block refers to an R or uses a [potency](../../../rule/character/potency.md) (such as M < WEAK).
          name: Characteristics
        - effect: If you are unconscious or unable to act on your [turn](../../../rule/combat/turn.md), you can't summon new minions. Additionally, your remaining minions can't deal damage; they can only act to bring you to safety.
          name: Unconscious
        - effect: At the end of combat, your minions finish their tasks (such as carrying someone to safety) and are then dismissed.
          name: End of Combat
        - effect: |-
            #### Minions Outside of Combat

            While outside of combat, you can have up to 4 minions summoned without spending [essence](essence.md). You can freely summon your signature minions this way. For other minions, while you have a number of [Victories](../../../rule/resource/victories.md) equal to the minion's essence cost or more, you can summon up to the set number of minions listed on their stat block.
        - effect: Each of your minions can be given a simple task and a destination you've previously visited and they'll fulfill it to the best of their ability. Example tasks include sending messages, scouting, and carrying supplies. Your minions aren't [followers](../../../rule/general/follower.md) and can't make [project rolls](../../../rule/downtime/project-roll.md) until you can summon specialists (see [Minion Machinations](../level-6/minion-machinations.md)).
        - effect: When combat begins, any of your minions who were summoned outside of combat finish their tasks and are then dismissed.
        - effect: |-
            > **Soul-y Moley!**
            >
            > Your minions are manifestations of the magic you weave and don't harbor any souls of their own. They are expressions of your own soul and are more akin to dreams than sapient creatures.
            >
            > Treat your minions as if they had your soul whenever they are targeted by abilities that affect souls. Ignore any effects that trigger when a creature with a soul dies unless you're the one being targeted.
    feature_source: summoner
    level: "1"
    name: Minions
    scc: mcdm.summoner.v1/feature.summoner.level-1/minions
    type: feature
name: Minions
type: feature
```
