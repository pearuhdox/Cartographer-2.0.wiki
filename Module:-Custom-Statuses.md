Custom Statuses run off an event system, where the status debuffs can be applied directly by events.
Additionally, items can 1. be given nbt to automatically inflict specific events on mob targets or the user.

# Custom Status Events

To give an entity an event, the Event Call function must be run executed as and at the target. When making an event call this way, *every* parameter must be specified, even if with a value that would disable the effect.

- All Command Parameters must be formatted with commands as if they were in a datapack.
- All Parameters are written in pretty text for readability. However, when formatted, they are snake case (e.g. "Tick Command" is "tick_command")
- The duration parameter is the length of the event.
- The delay field is the number of ticks before the event starts.
- The merge behavior for Custom Status events should be unchanged, as "custom" allows them to properly merge
with other identical events the entity has.

---

## Slowness

Event Call: `function carto_event:api/create_single_entity_event {event:"custom_statuses/slowness",duration:200,delay:000,parameters:{amount:0.5,tick_command:""},merge_behavior:"custom"}`

Reduces the speed of the event target.

Parameters:
- Amount: The amount of speed reduction, as a percentage from 0.0 to 1.0 (1.0 is 100% Slowness)
- Tick Command: A command to run every tick this event is run.

---

## Weakness

Event Call: `function carto_event:api/create_single_entity_event {event:"custom_statuses/weakness",duration:200,delay:000,parameters:{amount:0.5,tick_command:""},merge_behavior:"custom"}`

Reduces the melee damage of the event target.

Parameters:
- Amount: The amount of melee damage reduction, as a percentage from 0.0 to 1.0 (1.0 is 100% Weakness)
- Tick Command: A command to run every tick this event is run.

---

## Armor Shred

Event Call: `function carto_event:api/create_single_entity_event {event:"custom_statuses/armor_shred",duration:200,delay:000,parameters:{amount:0.5,tick_command:""},merge_behavior:"custom"}`

Reduces the armor of the event target.

Parameters:
- Amount: The amount of armor reduction, as a percentage from 0.0 to 1.0 (1.0 is 100% Armor Lost)
- Tick Command: A command to run every tick this event is run.

---

## Speed

Event Call: `function carto_event:api/create_single_entity_event {event:"custom_statuses/speed",duration:200,delay:000,parameters:{amount:0.5,tick_command:""},merge_behavior:"custom"}`

Reduces the speed of the event target.

Parameters:
- Amount: The amount of speed increase, as a percentage from 0.0 to 1.0 (1.0 is 100% Speed)
- Tick Command: A command to run every tick this event is run.

---

## Strength

Event Call: `function carto_event:api/create_single_entity_event {event:"custom_statuses/strength",duration:200,delay:000,parameters:{amount:0.5,tick_command:""},merge_behavior:"custom"}`

Reduces the melee damage of the event target.

Parameters:
- Amount: The amount of melee damage increase, as a percentage from 0.0 to 1.0 (1.0 is 100% Strength)
- Tick Command: A command to run every tick this event is run.

---

## Armor Buff

Event Call: `function carto_event:api/create_single_entity_event {event:"custom_statuses/armor_buff",duration:200,delay:000,parameters:{amount:10.0,tick_command:""},merge_behavior:"custom"}`

Increases the armor of the event target.

Parameters:
- Amount: The amount of flat armor gained. (5.0 is 5 Armor)
- Tick Command: A command to run every tick this event is run.

---

## Blindness

Event Call: `function carto_event:api/create_single_entity_event {event:"custom_statuses/blindness",duration:200,delay:000,parameters:{amount:0.5,tick_command:""},merge_behavior:"custom"}`

Reduces the follow range of the event target.

Parameters:
- Amount: The amount of follow range reduction, as a percentage from 0.0 to 1.0 (1.0 is 100% Reduced Follow Range)
- Tick Command: A command to run every tick this event is run.

---

## Wither

Event Call: `function carto_event:api/create_single_entity_event {event:"custom_statuses/wither",duration:200,delay:000,parameters:{tick_rate:40,damage:1,owner:"@p",tick_command:"",proc_command:""},merge_behavior:"custom"}`

Deals periodic damage to the event target.

Parameters:
- Tick Rate: The number of ticks between damage of this event.
- Damage: The amount of damage dealt each time this event procs.
- Owner: The entity assigned as the owner for the event's damage.
- Tick Command: A command to run every tick this event is run.
- Proc Command: A command that runs every time damage is dealt.

---

## Bleeding

Event Call: `function carto_event:api/create_single_entity_event {event:"custom_statuses/bleeding",duration:40,delay:000,parameters:{tick_rate:38,amount:4,cap:10,owner:"@p",tick_command:"",proc_command:""},merge_behavior:"custom"}`

Deals periodic damage to the event target, that is stacked with re-applications.
Bleeding deals damage every 2 seconds (by default) reducing the remaining stacked damage by half each time.
Bleeding lasts until the stacked damage is diminished to a value lower than 2.

With this event, Duration should always be set to 40.

Parameters:
- Tick Rate: The rate which future Bleeding stacks are decayed at. Tick Rate has a forced 2 tick delay. E.g. 38 -> 40 tick delay, 1 -> 3 tick delay.
- Amount: The amount of stacked Bleeding damage to add to the Bleeding event.
- Cap: The amount of stacked Bleeding damage that cannot be exceeded with this event, after combining the previous gained damage.
- Owner: The entity assigned as the owner for this Bleeding Event's damage.
- Tick Command: A command to run every tick this event is run.
- Proc Command: A command that runs every time damage is dealt.

---

## Shocked

Event Call: `function carto_event:api/create_single_entity_event {event:"custom_statuses/shocked",duration:200,delay:000,parameters:{tick_rate:20,damage:1,targets:2,range:4,bounce_time:4,chain:0,owner:"@p",tick_command:"",proc_command:""},merge_behavior:"custom"}`

Deals periodic damage to the event target, and deals this damage to other nearby entities each time it deals damage.

Parameters:
- Tick Rate: The number of ticks between damage of this event.
- Damage: The amount of damage dealt each time this event procs.
- Owner: The entity assigned as the owner for the event's damage.
- Targets: The number of additional entities near the event target that can be dealt damage.
- Range: The radius around the event target to search for nearby entities.
- Bounce Time: The time (in ticks) which a shock proc on another entity takes to activate.
- Chain: The number of times the effect can chain off nearby mobs, allowing them to spread the damage to other further mobs.
- Tick Command: A command to run every tick this event is run.
- Proc Command: A command that runs every time damage is dealt.

---

## Infected

Event Call: `function carto_event:api/create_single_entity_event {event:"custom_statuses/infected",duration:200,delay:000,parameters:{tick_rate:20,damage:1,targets:2,range:4,death_damage:4,owner:"@p",tick_command:"",proc_command:""},merge_behavior:"custom"}`

Deals periodic damage to the event target, and spreads this event to other nearby entities when it dies.

Parameters:
- Tick Rate: The number of ticks between damage of this event.
- Damage: The amount of damage dealt each time this event procs.
- Owner: The entity assigned as the owner for the event's damage.
- Targets: The number of additional entities to spread this event to when the event target dies.
- Range: The radius around the event target to search for nearby entities when the event target dies.
- Death Damage: The amount of damage dealt to entities the effect is spread to, when it spreads.
- Tick Command: A command to run every tick this event is run.
- Proc Command: A command that runs every time damage is dealt.

---

## Evocation

Event Call: `function carto_event:api/create_single_entity_event {event:"custom_statuses/evocation",duration:60,delay:000,parameters:{damage:8,damage_range:0.1,grasp_range:4,grasp_vertical:2,grasp_horizontal:8,owner:"@p",tick_command:"",proc_command:""},merge_behavior:"custom"}`

After the specified duration, deals a burst of damage to the event target.

Parameters:
- Damage: The amount of damage dealt when this event procs.
- Owner: The entity assigned as the owner for the event's damage.
- Damage Range: The radius around the event target to deal damage to. All entities in this radius will take damage. (Must be greater than 0, can be a decimal)
- Grasp Range: The radius around the event target to pull entities towards the target. Entities already in the damage range will not be pulled. (Must be greater than or equal to Damage Range.)
- Grasp Vertical: The vertical force of the Grasp pull.
- Grasp Horizontal: The horizontal force of the Grasp pull.
- Tick Command: A command to run every tick this event is run.
- Proc Command: A command that runs every time damage is dealt.

---

## Brittle

Event Call: `function carto_event:api/create_single_entity_event {event:"custom_statuses/brittle",duration:200,delay:000,parameters:{damage:4,threshold:12,range:4,windup_time:15,fail_percent:0,owner:"@p",tick_command:"",proc_command:""},merge_behavior:"custom"}`

If the event target takes a specified amount of damage while under the effect, the effect is cleansed and a burst of damage is dealt to the event target.

Parameters:
- Damage: The damage dealt when this event procs.
- Threshold: The damage required to proc this event.
- Range: The range in which damage is dealt to other nearby entities. (Must be greater than 0, can be a decimal).
- Windup Time: The time (in ticks) it takes for Brittle to detonate after it activates.
- Fail Percent: A value from 0 to 100 representing the percentage of damage to deal when this event ends, as an automatic proc. (0 is 0%, 100 is 100%)
- Owner: The entity assigned as the owner for the event's damage.
- Tick Command: A command to run every tick this event is run.
- Proc Command: A command that runs every time damage is dealt.

---

## Exposed

Event Call: `function carto_event:api/create_single_entity_event {event:"custom_statuses/exposed",duration:400,delay:000,parameters:{percentage:25,tick_command:"",proc_command:""},merge_behavior:"custom"}`

While active, the event target receives more damage from any source of damage.

Parameters:
- Percentage: A value from 0 to 100 representing the percentage of additional damage received. (0 is 0%, 100 is 100%)
- Tick Command: A command to run every tick this event is run.
- Proc Command: A command that runs every time Exposed damage is dealt.

---

## Shackled

Event Call: `function carto_event:api/create_single_entity_event {event:"custom_statuses/shackled",duration:200,delay:000,parameters:{percentage:30,range:16,targets:12,spread:0,spread_duration:0,owner:"@p",tick_command:"",proc_command:""},merge_behavior:"custom"}`

While active, the event target will share damage it receives to other entities with Shackled events.

Parameters:
- Percentage: A value from 0 to 100 representing the percentage of additional damage shared to other entities. (0 is 0%, 100 is 100%)
- Range: The radius around the target in which other Shackled entities take damage.
- Targets: The number of other Shackled entities that will take damage (sorted by nearest to the target)
- Spread: The number of nearby entities (within range) to spread this Shackled event to when the target is first afflicted with Shackled.
- Owner: The entity assigned as the owner for the event's damage.
- Tick Command: A command to run every tick this event is run.
- Proc Command: A command that runs every time damage is dealt.

---

## Grounded

Event Call: `function carto_event:api/create_single_entity_event {event:"custom_statuses/grounded",duration:200,delay:000,parameters:{tick_command:""},merge_behavior:"none"}`

While active, the event target falls faster, cannot jump, and cannot walk up ledges. Additionally, all movement based Cartographer Mob Abilities will be disabled.

Parameters:
- Tick Command: A command to run every tick this event is run.

---

## Silenced

Event Call: `function carto_event:api/create_single_entity_event {event:"custom_statuses/grounded",duration:200,delay:000,parameters:{tick_command:""},merge_behavior:"none"}`

While active, the event target cannot fire projectiles. Additionally, all Cartographer Mob Abilities will be disabled.

Parameters:
- Tick Command: A command to run every tick this event is run.

---

## Deafened

Event Call: `function carto_event:api/create_single_entity_event {event:"custom_statuses/deafened",duration:400,delay:0,parameters:{tick_command:""},merge_behavior:"custom"}`

Disables player and mob based sound categories for the event target.

Parameters:
- Tick Command: A command to run every tick this event is run.

---

## Confused

Event Call: `function carto_event:api/create_single_entity_event {event:"custom_statuses/confused",duration:305,delay:000,parameters:{damage:4,range:12,speed_bonus:0.1,kb_bonus:1,kbr_bonus:0.5,attack_bonus:1,block_duration:400,tick_command:"",proc_command:""},merge_behavior:"custom"}`

While active, if the event target would aggro a player, they will instead aggro another hostile entity.

Parameters:
- Damage: The damage this mob takes when it aggro's a hostile entity.
- Range: The radius around the event target that a hostile entity can be targeted.
- Speed Bonus: The percentage speed improvement this mob receives while targeting a hostile entity. (e.g 0.1 is 10%)
- KB Bonus: The bonus levels of Knockback this mob inflicts while targeting a hostile entity.
- KBR Bonus: The percentage knockback resistance improvement this mob receives while targeting a hostile entity. (e.g 0.1 is 10%)
- Attack Bonus: The amount of attack damage attribute this mob receives while targeting a hostile entity.
- Block Duration: The amount of ticks after this effect ends where the event target cannot be Confused again.
- Tick Command: A command to run every tick this event is run.
- Proc Command: A command that runs every time the mob aggros on another entity.

---

## Morphed

Event Call: `function carto_event:api/create_single_entity_event {event:"custom_statuses/morphed",duration:1,delay:000,parameters:{duration:100,speed:0.2,kbr:0.2,percent_eff_health:100,block_duration:400,tick_command:"",proc_command:""},merge_behavior:"custom"}`

While active, the event target is turned into a Baby Sheep. All the damage they take as a Sheep is transferred back to the entity when the effect ends. If the entity would take damage to exceed its health pool, it transforms back immediately and dies.

Duration for this event should always be specified as 1. The actual duration of the Morphed event should be specified in Parameters.

Parameters:
- Duration: The length of time the event target is transformed.
- Speed: The Percent Speed bonus the Sheep form receives. (e.g 0.1 is 10%)
- KBR: The Knockback Resistance bonus the Sheep form receives. (e.g 0.1 is 10%)
- Percent Eff Health: The rate at which damage is amplified while in Sheep form. (E.g. 50 means that the mob has half the effective health while transformed, and 200 means the mob has twice the effective health. 100 is for exactly equivalent health.)
- Block Duration: The amount of ticks after this effect ends where the event target cannot be Morphed again.
- Tick Command: A command to run every tick this event is run.
- Proc Command: A command that runs when the mob is transformed.

---

## Frozen

Event Call: `function carto_event:api/create_single_entity_event {event:"custom_statuses/frozen",duration:60,delay:000,parameters:{shatter_damage:4,block_duration:200,tick_command:"",proc_command:""},merge_behavior:"custom"}`

While active, the event target has No AI, and cannot target, move, or attack.

Parameters:
- Shatter Damage: The amount of damage which when taken will release the mob from the effect.
- Block Duration: The amount of ticks after this effect ends where the event target cannot be Frozen again.
- Tick Command: A command to run every tick this event is run.
- Proc Command: A command that runs when the effect ends.

---

## Asleep

Event Call: `function carto_event:api/create_single_entity_event {event:"custom_statuses/asleep",duration:120,delay:000,parameters:{drowsy_time:40,damage_multiplier:20,block_duration:200,tick_command:"",proc_command:""},merge_behavior:"custom"}`

While active, the target becomes drowsy, and then after an amount of time, falls asleep. While asleep, the next hit they take will wake them up and deal more damage. Sleeping mobs cannot target, move, or attack players.

Parameters:
- Drowsy Time: The amount of ticks it takes for the status effect to make the mob sleep.
- Damage Multiplier: The percent of additional damage the hit that wakes the mob deals, in a percentage. (0 is 0%, 100 is 100%)
- Block Duration: The amount of ticks after this effect ends where the event target cannot be Asleep again.
- Tick Command: A command to run every tick this event is run.
- Proc Command: A command that runs when the effect ends.

---

## Stunned

Event Call: `function carto_event:api/create_single_entity_event {event:"custom_statuses/stunned",duration:20,delay:000,parameters:{dazed_time:20,block_duration:200},merge_behavior:"custom"}`

While active, the target cannot move, target, or attack. After the stun ends, the target is dazed, with a speed and damage penalty that wears off over time.

Parameters:
- Dazed Time: The amount of time in ticks the target remains dazed for.
- Block Duration: The amount of ticks after this effect ends where the event target cannot be Stunned again.
- Tick Command: A command to run every tick this event is run.
- Proc Command: A command that runs when the effect ends.

---

## Execute

Event Call: `function carto_event:api/create_single_entity_event {event:"custom_statuses/execute",duration:200,delay:000,parameters:{percentage:20,tick_command:"",proc_command:""},merge_behavior:"custom"}`

While active, the event target will instantly die if damage would bring them below a certain health threshold.

Parameters:
- Percentage: The threshold of health the target must be under to be instantly killed. (0 is 0%, 100 is 100%)
- Tick Command: A command to run every tick this event is run.
- Proc Command: A command that runs when the target is executed.

---

## Windblast

Event Call: `function carto_event:api/create_single_entity_event {event:"custom_statuses/windblast",duration:200,delay:000,parameters:{damage:4,targets:2,range:5,knockback:7,vertical_knockback:5,owner:"@p",tick_command:"",proc_command:""},merge_behavior:"custom"}`

When the event target takes damage, the effect is removed and damage is dealt to other nearby entities. Damaged entities are also knocked back.

Parameters:
- Damage: The damage dealt to other nearby entities when the effect triggers.
- Targets: The number of entities that can be dealt damage when the effect triggers.
- Range: The radius damaged entities can be from the event target.
- Knockback: The horizontal knockback inflicted on entities when they take damage.
- Vertical Knockback: The vertical knockback inflicted on entities when they take damage.
- Owner: The entity assigned as the owner for the event's damage. Additionally, mobs are pushed horizontally away from this entity.
- Tick Command: A command to run every tick this event is run.
- Proc Command: A command that runs when the effect is triggered.

---

## Slippery

Event Call: `function carto_event:api/create_single_entity_event {event:"custom_statuses/slippery",duration:1200,delay:000,parameters:{cooldown:5,scale:200,crash_range:3,crash_damage:2.0,crash_vertical_kb:4,crash_horizontal_kb:4,owner:"@p",tick_command:"",proc_command:""},merge_behavior:"custom"}`

When the event target takes damage, the knockback they would receive is amplified. Additionally, the mob takes fall damage after falling from any height.

Parameters:
- Cooldown: The number of ticks a mob has to be on the ground after this effect triggers before it can trigger again.
- Scale: The amount knockback is amplified, where 100 is 100% of the mob's normal knockback. (200% is 2x)
- Crash Range: The range which the event target deals damage to other mobs when it lands on the ground. (Cannot be 0, can be a decimal.)
- Crash Damage: The damage dealt to other mobs when the event target lands on the ground.
- Crash Vertical KB: The vertical knockback afflicted on other mobs when the event target lands on the ground.
- Crash Horizontal KB: The horizontal knockback afflicted on other mobs when the event target lands on the ground. Mobs are pushed away from the target.
- Owner: The entity that crash damage is assigned to.
- Tick Command: A command to run every tick this event is run.
- Proc Command: A command that runs when knockback is amplified.

---

## Oiled

Event Call: `function carto_event:api/create_single_entity_event {event:"custom_statuses/oiled",duration:200,delay:000,parameters:{owner:"@p",damage:1,tick_rate:18,warmup_time:20,cauterize_threshold:100,cauterize_percent:50,wildfire_range:4,wildfire_targets:0,wildfire_time:40,tick_command:"",proc_command:""},merge_behavior:"custom"}`

When the event target is set on fire, they will take increased damage each damage tick. Fire immune enemies will also take damage.

Oiled can also Cauterize. While ignited, if the damage reaches a specified threshold, it deals a portion of the remaining fire tick instantly as burst damage. The effect immediately ends after this happens.

Oiled can also Wildfire. When ignited and the event target takes Oiled damage, fire is set on other nearby entities.

Parameters:
- Tick Rate: The rate at which damage is dealt while ignited. This overrites normal fire tick rate. (This is offset with a forced delay of 2, so 18 -> 20.)
- Damage: The damage dealt each damage proc. This overrites normal fire tick rate. (So 1 damage is equal to normal fire damage)
- Warmup Time: The time which a mob must be on fire for Oiled to Ignite, and take over the fire's damage.
- Cauterize Threshold: The amount of damage queue required to activate Cauterizing.
- Cauterize Percent: The portion of queued Oiled damage to deal as Cauterize damage when it triggers. This is specified as a value from 0 to 100, where 0 is 0% and 100 is 100%.
- Wildfire Range: The radius from the event target in which mobs can be ignited by Wildfire.
- Wildfire Targets: The number of mobs that can be ignited by Wildfire.
- Wildfire Time: The amount of ticks that mobs are set on fire for by Wildfire.
- Owner: The entity that Oiled and Cauterize damage is assigned to.
- Tick Command: A command to run every tick this event is run.
- Proc Command: A command that runs when the target takes Oiled damage.

---

## Siphon (Speed, Strength, and Health)

Event Call: `function carto_event:api/create_single_entity_event {event:"custom_statuses/siphon/speed",duration:100,delay:000,parameters:{amount:0.3,owner:"@p",tick_command:""},merge_behavior:"custom"}`

Event Call: `function carto_event:api/create_single_entity_event {event:"custom_statuses/siphon/strength",duration:100,delay:000,parameters:{amount:0.3,owner:"@p",tick_command:""},merge_behavior:"custom"}`

Event Call: `function carto_event:api/create_single_entity_event {event:"custom_statuses/siphon/health",duration:1,delay:000,parameters:{amount:4,amplifier:1.0,owner:"@p",tick_command:""},merge_behavior:"custom"}`

The event target loses a percentage of the specified stat, and some of that is transferred to the event owner for the duration.

Siphon Speed and Strength have durations and the stats are stolen for that time.

Siphon Health is instant damage and instant healing, and does not have a duration. (The duration will always be 1.)

Parameters:
- Amount: (Speed/Strength) The amount of the stat stolen, in a percentage from 0.0 to 1.0 (1.0 is 100%)
- Amount: (Health) The amount of damage dealt to the mob.
- Amplifier: (Health) The percentage that amount is multiplied by for owner healing. (1.0 is 100%, 2.0 is 200%, 0.5 is 50%)
- Owner: The entity that deals the event's damage, and receives the event's buffs.
- Tick Command: A command to run every tick this event is run.

---

## Harvest

Event Call: `function carto_event:api/create_single_entity_event {event:"custom_statuses/harvest",duration:200,delay:000,parameters:{heal_amount:20,sat_amount:2,abs_amount:2,abs_seconds:10,abs_cap:10,time:300,treat_range:3,treat_targets:1,fail_percent:80,execute:0,visual:"minecraft:pumpkin_pie",tick_command:"",proc_command:"",treat_command_tick:"",treat_command_proc:""},merge_behavior:"custom"}`

The event target drops a treat the next time it takes damage. The treat heals the player that picks it up.

Parameters:
- Heal Amount: The amount of health restored, multiplied by 10.
- Sat Amount: The amount of saturation and hunger restored.
- Abs Amount: The amount of Absorption provided (NOT multiplied by 10.)
- Abs Seconds: The duration of any Absorption provided by Harvest.
- Abs Cap: The cap of any Absorption provided by Harvest.
- Time: The duration of the powerup before despawning.
- Treat Range: The range in which a player must be to be affected by a treat pickup.
- Treat Targets: The number of players that can be affected by a treat pickup.
- Fail Percent: The chance that a treat drops when the effect ends, if the entity has not taken damage. (0 is 0%, 100 is 100%)
- Execute: The chance that when a treat drops, the event target instantly dies. (0 is 0%, 100 is 100%)
- Owner: The Owner of this effect, used for chance calculation.
- Visual: The item visual to use for the treat.
- Tick Command: A command to run every tick this event is run.
- Proc Command: A command to run when a treat is spawned.
- Treat Command Tick: A command to run every tick a treat from Harvest exists.
- Treat Command Proc: A command to run when a treat from Harvest is picked up.

---

## Stealth (Mob)

`function carto_event:api/create_single_entity_event {event:"custom_statuses/stealth/mob",duration:200,delay:000,parameters:{reveal_range:3,keep_equipment:0,particle_density:3,particle_spread:1,tick_command:""},merge_behavior:"custom"}`

The event target is invisible and makes no noise. Additionally their armor is temporarily removed. When the entity takes damage, it is instead revealed and this effect ends early. This also happens if the entity is too close to a player.

Parameters:
- Reveal Range: The distance which causes the event target to reveal itself (if a player is within it).
- Keep Equipment: When set to 1, all equipment is kept instead of removed.
- Particle Density: The density rate of particles the mob emits while the event is active.
- Particle Spread: The spread of the particles the mob emits while the event is active.
- Tick Command: A command to run every tick this event is run.

---

## Stealth (Player)

Event Call: `function carto_event:api/create_single_entity_event {event:"custom_statuses/stealth/player",duration:100,delay:000,parameters:{visual_seconds:5,visible_range:4,tick_command:""},merge_behavior:"custom"}`

The event target is invisible, and mobs can only aggro on the target if they are within a certain range.

Parameters:
- Visual Seconds: The number of seconds the Invisibility Effect is given to the player (ideally make this equivalent to the duration of the event, 20 ticks is 1 second.)
- Visible Range: The number of blocks the event target must be within a mob for that mob to aggro on the target.
- Tick Command: A command to run every tick this event is run.

---

## Barricade (Players and Mobs)

Event Call: `function carto_event:api/create_single_entity_event {event:"custom_statuses/barricade",duration:200,delay:000,parameters:{shields:3,cap:9,tick_command:""},merge_behavior:"custom"}`

The event target blocks the damage of the next number of hits (specified by event) while active.

Parameters:
- Shields: The number of blocked hit charges added by this event call.
- Cap: The number of blocked hit charges that this event call cannot exceed.
- Tick Command: A command to run every tick this event is run.

---

## Nullify (Players and Mobs)

Event Call: `function carto_event:api/create_single_entity_event {event:"custom_statuses/nullify",duration:900,delay:000,parameters:{tick_count:0,cooldown:100,tick_command:"",proc_command:""},merge_behavior:"custom"}`

The event target blocks the damage of the next hit taken, which recharges on a cooldown.
Non-player entities reduce the damage by 60% rather than fully dodging the attack.

Parameters:
- Tick Count: An internal parameter that does nothing but needs to be specified.
- Cooldown: The number of ticks for the shield to refresh.
- Tick Command: A command to run every tick this event is run.
- Proc Command: A command to run every time this event activates.

---

## Evasion (Players and Mobs)

Event Call: `function carto_event:api/create_single_entity_event {event:"custom_statuses/evasion",duration:200,delay:000,parameters:{shields:3,cap:9,tick_command:""},merge_behavior:"custom"}`

The event target has a chance to dodge an attack, taking no damage.
Non-player entities reduce the damage by 60% rather than fully dodging the attack.

Parameters:
- Amount: The chance to dodge an attack, from 0 to 100 (where 100 is 100%)
- Tick Command: A command to run every tick this event is run.
- Proc Command: A command to run every time this event activates.

---

## Defiance

Event Call: `function carto_event:api/create_single_entity_event {event:"custom_statuses/defiance",duration:900,delay:0,parameters:{health_floor:80,immunity_time:100,bailout:0,tick_command:"",proc_command:""},merge_behavior:"custom"}`

The event target will survive a lethal hit. Then they become immune for an amount of time, and have their health set to a specified amount.

Parameters:
- Health Floor: The health the target (multiplied by 10) will be set to when they take a lethal hit.
- Immunity Time: The time (in ticks) the target will be unable to take damage for.
- Bailout: The number of mobs that must be killed while immune. If this is above 0, and the target does not kill those mobs, the target will be executed at the end of the immunity time.
- Tick Command: A command to run every tick this event is run.
- Proc Command: A command to run every time this event activates.

---

## Warding

Event Call: `function carto_event:api/create_single_entity_event {event:"custom_statuses/warding",duration:1200,delay:0,parameters:{resistance_percent:100,max_cascade:100,cascade_count:2,cascade_time:20,tick_command:"",proc_command:""},merge_behavior:"custom"}`

The event target will split all incoming damage into multiple smaller pieces over time. Only the initial partial hit and the final "cascaded" hit can be lethal.

Parameters:
- Resistance Percent: The total percentage of damage the target will take (set to 100 meaning that all damage will be split. Set to 75 will mean that 25% of damage will be resisted, and the remaining 75% will be split).
- Max Cascade: The maximum allowed cascading hits that can be queued.
- Cascade Count: The number of additional hits that will be queued to deal damage. All damage of the hit is split into these hits and the initial hit. (E.g. a Cascade Count of 2 will split the non-resisted damage into 3 equal hits, where 1 hit is the initial hit and 2 hits are the cascading hits).
- Cascade Time: The time in ticks between the cascading hits.
- Tick Command: A command to run every tick this event is run.
- Proc Command: A command to run every time this event activates.

---

## Absorption

Event Call: `function carto_event:api/create_single_entity_event {event:"custom_statuses/absorption",duration:600,delay:000,parameters:{tick_count:0,seconds:20,tick_rate:20,amount:1,cap:12,tick_command:""},merge_behavior:"custom"}`

The event target receives an amount of absorption periodically for the duration.

Parameters:
- Tick Count: Internal Parameter used for calculations, this should be set to 0.
- Seconds: The duration which absorption from this event lasts for after provided.
- Tick Rate: The number of ticks between applications of this event.
- Amount: The amount of absorption provided each proc.
- Cap: The amount of Absorption that cannot be exceeded from this event.
- Tick Command: A command to run every tick this event is run.

---

## Regeneration

Event Call: `function carto_event:api/create_single_entity_event {event:"custom_statuses/regeneration",duration:600,delay:000,parameters:{tick_count:0,tick_rate:20,amount:10,tick_command:"",run_command:""},merge_behavior:"custom"}`

The event target receives healing periodically for the duration.

Parameters:
- Tick Count: Internal Parameter used for calculations, this should be set to 0.
- Tick Rate: The number of ticks between applications of this event.
- Amount: The ammount of health applied each proc of this event, multiplied by 10. (10 is 1 health)
- Tick Command: A command to run every tick this event is run.

---

## Cleansed

Event Call: `function carto_event:api/create_single_entity_event {event:"custom_statuses/cleansed",duration:40,delay:000,parameters:{},merge_behavior:"custom"}`

The event target is immediately cleansed of all negative events and vanilla effects, and for the specified duration.

---

## Purged

Event Call: `function carto_event:api/create_single_entity_event {event:"custom_statuses/purged",duration:40,delay:000,parameters:{},merge_behavior:"custom"}`

The event target is immediately cleansed of all positive events and vanilla effects, and for the specified duration.

---

## Unstoppable

Event Call: `function carto_event:api/create_single_entity_event {event:"custom_statuses/unstoppable",duration:40,delay:000,parameters:{},merge_behavior:"custom"}`

The event target is immediately cleansed of all crowd control events and vanilla effects, and for the specified duration.
(Crowd Control is any event or effect that inhibits the mob's stats, such as Slowness, Weakness, or Stunned.)

---

## Vanilla Potion Effect

Event Call: `function carto_event:api/create_single_entity_event {event:"custom_statuses/vanilla_effect",duration:5,delay:000,parameters:{effect:"minecraft:levitation",amplifier:39,tick_command:""},merge_behavior:"none"}`

Applies the potion effect to the event target for the duration.
Merge Behavior is none, meaning multiple of these can be active at once.

Parameters:
- Effect: The potion effect applied, in "minecraft:effect" format
- Amplifier: The level of the effect applied, where 0 is Potency Level 1.
- Tick Command: A command to run every tick this event is run.

---

## Vanilla Attribute

Event Call: `function carto_event:api/create_single_entity_event {event:"custom_statuses/vanilla_attribute",duration:101,delay:000,parameters:{type:"minecraft:generic.armor",tag:"ca.test_attr",id:"event_attr_example",value:2,operation:"add_value",tick_command:""},merge_behavior:"none"}`

Applies the attribute modifier to the event target for the duration.
Merge Behavior is none, meaning multiple of these can be active at once.

Parameters:
- Type: The name of the attribute, in `minecraft:attribute` format
- Tag: The tag to apply to the entity while this event is active. **This should be a unique tag. If it is shared with another event, or left empty, the event will not apply the effect.**
- Id: The namespace ID assigned to the attribute via the attribute command while this event is active. **This should be unique, otherwise events may stack improperly.**
- Value: The value of the attribute applied.
- Operation: The operation used by the attribute command to apply the value. This should be a valid operation in the attribute command.
- Tick Command: A command to run every tick this event is run.

---

## Custom Attribute

Event Call: `function carto_event:api/create_single_entity_event {event:"custom_statuses/custom_attribute",duration:161,delay:0,parameters:{type:"ranged_damage",tag:"ca.custom_attr_test",operation:"value",amount:1.0,tick_command:""},merge_behavior:"none"}}`

Applies the attribute modifier to the event target for the duration.
Merge Behavior is none, meaning multiple of these can be active at once.

Parameters:
- Type: The name of the attribute, in `minecraft:attribute` format
- Tag: The tag to apply to the entity while this event is active. **This should be a unique tag. If it is shared with another event, or left empty, the event will not apply the effect.**
- Amount: The value of the attribute applied.
- Operation: The operation used by the attribute command to apply the value. This should be either "value" or "percent" like on a custom attribute item definition.
- Tick Command: A command to run every tick this event is run.

---

## Custom Enchantment

Event Call: `function carto_event:api/create_single_entity_event {event:"custom_statuses/custom_enchant",duration:161,delay:0,parameters:{enchant_id:"cartographer_custom_enchantments:weapon/damage/general/hex_eater",enchant_name:"hex_eater",tag:"ca.custom_ench_test",level:1,tick_command:""},merge_behavior:"none"}`

Applies the specified Enchantment to the event target for the duration. Not all enchantments work, but most weapon and passive enchantments from Cartographer will work. **Vanilla enchantments will not work.**
Merge Behavior is none, meaning multiple of these can be active at once.

If an enchantment does not work for this event, please create an issue for it. I will determine if it should work properly and behavior needs to be adjusted, or if it should join a list of banned enchantments. If/when there are banned enchantments, they will appear in this list.

Enchantments that affect specific items and their behavior (e.g. Soulbound, Repeating, Auto Charge, Scavenger, Curse of Haunting) will not work with this event.

Parameters:
- Enchant Id: The name of the enchant, used in the `/enchant` command
- Enchant Name: The name of the enchant, otherwise the last whole word of the id after a '/'.
- Tag: The tag to apply to the entity while this event is active. **This should be a unique tag. If it is shared with another event, or left empty, the event will not apply the effect.**
- Level: The level of the enchant applied.
- Tick Command: A command to run every tick this event is run.

---

# Custom Status Item Application


## Basic Syntax

Custom Statuses can be applied to entities by items the player can use. These items will automatically run set events on mobs based on the item's `custom_data` component.

The `apply_status` `custom_data` component is used to determine what effects are applied. This data structure has multiple parts.

The general structure of this data is:

`/give @p <item>[minecraft:custom_data={apply_status:{<action>:{<self|target>:[{id:"<status_name>",duration:100,amplifier:0b,conditions:{}}]}}}]`

- `<action>` The type of action a player can do, the effects contained inside are triggered when this action is performed.
- `<self|target>` Both of these can be within the action data. Any effects within each array
will be inflicted on the target of an action (target), or the user of the item (self).
- `<status_name>` The name of the status to be applied.
- `<conditions>` A list of additional parameters that must be true for this specific effect to activate.


## Coating Enchantment

In order for these effects to be checked on players, the item must have the "**Coating**" enchantment, added by Custom Statuses. A book for it can be found in the creative menu. If the item does not have Coating, the item will not be tracked for potential effects on players.

You can find this enchantment in the creative menu via searching for it, and it can also be applied via the enchant command, the id is "cartographer_custom_statuses:coating"

**_The item will not be checked for Custom Statuses without this Enchantment._**


## Status Behavior

Some statuses and actions have additional parameters that must be specified. More detail will be provided on the specific status's information call. Many status effects can work on players, but may have unintentional behavior when being used in that way.

The following status effects can be used on players.
Note that any effects that are not Vanilla Effect or Stealth (Player) will not display a remaining duration to the player:

- Vanilla Effect
- Vanilla Attribute
- Stealth (Player)
- Cleansed
- Purged
- Slowness
- Weakness
- Strength
- Speed
- Barricade
- Absorption
- Regeneration
- Wither
- Bleeding
- Execute
- Deafened
- Grounded
- Silenced
- Cleansed
- Purged
- Unstoppable
- Warding
- Defiance
- Nullify
- Evasion


## Example

The following is an example of an item created with `apply_status` custom data (More specific references to data provided below).

`/give @p stick[minecraft:custom_data={apply_status:{melee_hit:{self:[{duration:100,effect:"minecraft:strength",amplifier:1b,id:"vanilla_effect"},{duration:100,effect:"minecraft:haste",amplifier:1b,id:"vanilla_effect"}]}}}]`


## Custom Status Mobs
Mobs can use a limited selection of status actions. In order for a mob to register the custom status, it must be given the following tags when it is spawned with said item. Mobs will not be able to use custom status items when they pick up an item.

All mobs must have this tag to use statuses:

`ca.has_custom_status`

They must also have one of these depending on the item slot with the status inflict:

`ca.status_slot_head`

`ca.status_slot_body`

`ca.status_slot_legs`

`ca.status_slot_feet`

`ca.status_slot_main`

`ca.status_slot_offh`

Mobs can use the following actions (their behavior and item syntax are detailed in the Actions section below):

`melee_hit`

`ranged_hit`

`potion_throw`

`passive`

`attacked`

---

## Custom Status Item Actions
These are the following allowed actions that can be tracked to apply effects.

### Melee Hit
Data Form: `melee_hit`

An action that activates when the player lands a melee attack. The target will always be the entity hit by the melee attack.

Data Example: `{apply_status:{melee_hit:{self:[{id:"wither",duration:100,amplifier:0b}],target:[{id:"wither",duration:100,amplifier:0b}]}}}`

---

### Ranged Hit
Data Form: `ranged_hit`

An action that activates when the player lands a ranged attack with any projectile. The target will always be the entity hit by the ranged attack.

For Ranged Attacks, conditions that depend on the item user are determined when the projectile is first fired. Conditions that depend on the target are determined when the target is hit.

Arrows can be given a Ranged hit action data, and their effects will be added to any additional ones if that arrow is fired.

Data Example: `{apply_status:{ranged_hit:{self:[{id:"wither",duration:100,amplifier:0b}],target:[{id:"wither",duration:100,amplifier:0b}]}}}`

---

### Passive
Data Form: `passive`

An action that activates every 10 ticks while the item is held or worn.

For target types, 2 conditions must be specified per effect for the status to apply.
- Range `<range>` - A text value that represents the distance= parameter used to check for mobs (such as `..8` or `2..6`)
- Limit - The number of mobs allowed to be targeted by this effect.

Data Example: `{apply_status:{passive:{target:[{id:"wither",duration:100,amplifier:0b,conditions:{range:"..8",limit:3}}]}}}`

---

### Kill
Data Form: `kill`

An action that activates when the user kills an entity.

For target types, 2 conditions must be specified per effect for the status to apply.
- Range `<range>` - A text value that represents the distance= parameter used to check for mobs (such as `..8` or `2..6`)
- Limit - The number of mobs allowed to be targeted by this effect.

Data Example: `{apply_status:{kill:{target:[{id:"wither",duration:100,amplifier:0b,conditions:{range:"..8",limit:3}}]}}}`

---

### Jump
Data Form: `jump`

An action that activates every time the user jumps.

For target types, 2 conditions must be specified per effect for the status to apply.
- Range `<range>` - A text value that represents the distance= parameter used to check for mobs (such as `..8` or `2..6`)
- Limit - The number of mobs allowed to be targeted by this effect.

Data Example: `{apply_status:{jump:{target:[{id:"wither",duration:100,amplifier:0b,conditions:{range:"..8",limit:3}}]}}}`

---

### Break Spawner
Data Form: `passive`

An action that activates every time the user breaks a spawner.

For target types, 2 conditions must be specified per effect for the status to apply.
- Range `<range>` - A text value that represents the distance= parameter used to check for mobs (such as `..8` or `2..6`)
- Limit - The number of mobs allowed to be targeted by this effect.

Data Example: `{apply_status:{break_spawner:{target:[{id:"wither",duration:100,amplifier:0b,conditions:{range:"..8",limit:3}}]}}}`

---

### Consume
Data Form: `consume`

An action that activates every time the user eats or drinks an item.

For target types, 2 conditions must be specified per effect for the status to apply.
- Range `<range>` - A text value that represents the distance= parameter used to check for mobs (such as `..8` or `2..6`)
- Limit - The number of mobs allowed to be targeted by this effect.

Data Example: `{apply_status:{consume:{target:[{id:"wither",duration:100,amplifier:0b,conditions:{range:"..8",limit:3}}]}}}`

---

### Attacked
Data Form: `attacked`

An action that activates every time the user takes damage from a mob.

For target types, 2 conditions must be specified per effect for the status to apply.
- Range `<range>` - A text value that represents the distance= parameter used to check for mobs (such as `..8` or `2..6`)
- Limit - The number of mobs allowed to be targeted by this effect.

Data Example: `{apply_status:{attacked:{target:[{id:"wither",duration:100,amplifier:0b,conditions:{range:"..8",limit:3}}]}}}`

---

### Potion Throw
Data Form: `potion_throw`

An action that activates on potions the user throws, and affects entities near where they land.

When on a potion itself, applies to the potion when thrown. When on other items, applies to all thrown potions.

For both self and target, entities within 3 blocks are considered in range of a potion.

Self effects will apply effects to any PLAYER within range of the splash potion.
Target effects will apply effects to any HOSTILE MOB within range of the splash potion.

User/Self conditions apply when the potion is thrown. Target conditions apply to the entity when it is hit by the potion.

This condition is compatible with lingering potions, and will create a cloud that will apply the statuses with the same rules as above.

Data Example: `{apply_status:{potion_throw:{target:[{id:"wither",duration:100,amplifier:0b}]}}}`

---

### Surge
Data Form: `surge`

An action that activates when the Surge enchantment from Custom Enchantments deals damage.

Data Example: `{apply_status:{surge:{self:[{id:"wither",duration:100,amplifier:0b}],target:[{id:"wither",duration:100,amplifier:0b}]}}}`

---

### Deadeye
Data Form: `deadeye`

An action that activates when the Deadeye enchantment from Custom Enchantments deals damage.

Data Example: `{apply_status:{deadeye:{self:[{id:"wither",duration:100,amplifier:0b}],target:[{id:"wither",duration:100,amplifier:0b}]}}}`

---

### Trailblazer
Data Form: `trailblazer`

An action that activates when the Trailblazer enchantment from Custom Enchantments deals damage.

Data Example: `{apply_status:{trailblazer:{self:[{id:"wither",duration:100,amplifier:0b}],target:[{id:"wither",duration:100,amplifier:0b}]}}}`

---

### Starfall
Data Form: `starfall`

An action that activates when the Starfall enchantment from Custom Enchantments deals damage.

Data Example: `{apply_status:{starfall:{self:[{id:"wither",duration:100,amplifier:0b}],target:[{id:"wither",duration:100,amplifier:0b}]}}}`

---

### Orbit
Data Form: `orbit`

An action that activates when the Orbit enchantment from Custom Enchantments deals damage.

Data Example: `{apply_status:{orbit:{self:[{id:"wither",duration:100,amplifier:0b}],target:[{id:"wither",duration:100,amplifier:0b}]}}}`

---

### Storm
Data Form: `storm`

An action that activates when the Storm enchantment from Custom Enchantments deals damage.

Data Example: `{apply_status:{storm:{self:[{id:"wither",duration:100,amplifier:0b}],target:[{id:"wither",duration:100,amplifier:0b}]}}}`

---

### Induction
Data Form: `induction`

An action that activates when the Induction enchantment from Custom Enchantments deals damage.

Data Example: `{apply_status:{induction:{self:[{id:"wither",duration:100,amplifier:0b}],target:[{id:"wither",duration:100,amplifier:0b}]}}}`

---

### Eruption
Data Form: `eruption`

An action that activates when the Eruption enchantment from Custom Enchantments deals damage.

Data Example: `{apply_status:{eruption:{self:[{id:"wither",duration:100,amplifier:0b}],target:[{id:"wither",duration:100,amplifier:0b}]}}}`

---

### Soulfire
Data Form: `soulfire`

An action that activates when the Soulfire enchantment from Custom Enchantments deals damage.

Data Example: `{apply_status:{soulfire:{self:[{id:"wither",duration:100,amplifier:0b}],target:[{id:"wither",duration:100,amplifier:0b}]}}}`

---


### Quake
Data Form: `quake`

An action that activates when the Quake enchantment from Custom Enchantments deals damage.

Data Example: `{apply_status:{quake:{self:[{id:"wither",duration:100,amplifier:0b}],target:[{id:"wither",duration:100,amplifier:0b}]}}}`

---

### Aberration
Data Form: `aberration`

An action that activates when the Aberration enchantment from Custom Enchantments deals damage.

Data Example: `{apply_status:{aberration:{self:[{id:"wither",duration:100,amplifier:0b}],target:[{id:"wither",duration:100,amplifier:0b}]}}}`

---

### Thorns
Data Form: `thorns`

An action that activates when the Thorns enchantment from Custom Enchantments deals damage.

Data Example: `{apply_status:{thorns:{self:[{id:"wither",duration:100,amplifier:0b}],target:[{id:"wither",duration:100,amplifier:0b}]}}}`

---

### Repulsion
Data Form: `repulsion`

An action that activates when the Repulsion enchantment from Custom Enchantments deals damage.

Data Example: `{apply_status:{repulsion:{self:[{id:"wither",duration:100,amplifier:0b}],target:[{id:"wither",duration:100,amplifier:0b}]}}}`

---

### Explosive
Data Form: `explosive`

An action that activates when the Explosive enchantment from Custom Enchantments deals damage.

Data Example: `{apply_status:{explosive:{self:[{id:"wither",duration:100,amplifier:0b}],target:[{id:"wither",duration:100,amplifier:0b}]}}}`

---

### Lunging
Data Form: `lunging`

An action that activates when the Lunging enchantment from Custom Enchantments deals damage. The "self" condition activates when the user lunges.

Data Example: `{apply_status:{lunging:{self:[{id:"wither",duration:100,amplifier:0b}],target:[{id:"wither",duration:100,amplifier:0b}]}}}`

---

### Ambushing
Data Form: `ambushing`

An action that activates when the Ambushing enchantment from Custom Enchantments deals damage. The "self" condition activates when the user ambushes. The "target" condition activates on the targeted mob and all mobs knocked away by Ambushing.

Data Example: `{apply_status:{ambushing:{self:[{id:"wither",duration:100,amplifier:0b}],target:[{id:"wither",duration:100,amplifier:0b}]}}}`

---

### Riposte
Data Form: `riposte`

An action that activates when the Riposte enchantment from Custom Enchantments deals damage.

Data Example: `{apply_status:{riposte:{self:[{id:"wither",duration:100,amplifier:0b}],target:[{id:"wither",duration:100,amplifier:0b}]}}}`

---

## Custom Status Item Conditions

Conditions are additional parameters that can be placed on an individual effect to prevent them from happening. Conditions are `AND` conditional, e.g. that all conditions must be true for an effect to apply.

### Range
Format: `<range:"0..10">`

A condition that only applies for certain action types and is required for them. Sets the range at which target mobs can be affected by the action. Mobs outside of this range will not receive the effect.

Required for target type effects on Passive, Kill, Jump, and Break Spawner actions.

---

### Limit
Format: `<limit:3>`

A condition that only applies for certain action types and is required for them. Sets the number of mobs within the range that can be affected.

More mobs than the set limit will not receive the effect. Sorting is automatically done by nearest mob to the user.

Required for target type effects on Passive, Kill, Jump, and Break Spawner actions.

---

### Chance
Format: `<chance:25>`

A condition that makes a given effect have a chance of applying. The chance is specified by the number given. (Maximum chance is 100%, at value 100)

Chances have individual entropies (bad luck protection) that are assigned based on the likelihood of the effect triggering.

When the chance fails, the effect will not apply.

---

### Use Times
Format: `<use_times:3,use_times_id:"abc">`

A condition that makes an effect only apply after the action has been checked a number of times for that particular item.

An id must be specified so that different use times conditions for identical effects can be separated.

When the action has been done with the item equipped the number of times specified, the effect will apply. (E.g. a melee hit condition with this set to a use_times of 3 would happen every 3 melee hits the item is equipped)

---

### Affected Times
Format: `<affected_times:3,affected_times_id:"abc">`

A condition that makes an effect only apply after it has been attempted on an entity a number of times
An id must be specified so that different affected times conditions for identical effects can be separated.

When the mob has been attempted to be affected by this the number of required times, the effect will apply. (E.g. a melee hit condition with this set to an affected_times of 3 would happen every 3 melee hits on that mob specifically, assuming the item was equipped for all 3 hits.)

---

### Predicate User
Format: `<predicate_user:"predicate:predicate",predicate_user_bool:("if"|"unless")>`

A condition that makes an effect only apply if the user has the required predicate.

The check's If or Unless condition can be specified by the `predicate_user_bool` option, entered in lowercase. When the predicate validates as true, depending on the if/unless condition specified, the effect will apply.

---

### Predicate Target
Format: `<predicate_target:"predicate:predicate",predicate_target_bool:("if"|"unless")>`

A condition that makes an effect only apply if the target has the required predicate.

The check's If or Unless condition can be specified by the `predicate_target_bool` option, entered in lowercase. When the predicate validates as true, depending on the if/unless condition specified, the effect will apply.

---

### Tag User
Format: `<tag_user:"tag">`

A condition that makes an effect only apply if the user has the required tag.

An `!` can be placed before the tag to inverse the check.

---

### Tag Target
Format: `<tag_target:"tag">`

A condition that makes an effect only apply if the user has the required tag.

An `!` can be placed before the tag to inverse the check.

---

### Type
Format: `<type:"minecraft:zombie">`

A condition that makes an effect only apply if the target is a certain mob type.
A "#" can be placed before the type to instead use a datapack mob tag (such as #minecraft:skeletons).

When the target is the correct type, the effect will apply.

---

## Custom Status Item Effects

These are all the valid effects that can be placed into a target or self array for an action.

### Vanilla Effect

**Syntax:** `{duration:100,effect:"minecraft:strength",amplifier:1b,id:"vanilla_effect"}`

**Id:** `vanilla_effect`

**Amplifier:** Controls the amplifier of the potion effect

Additional Parameters:
- Effect `<effect>` - the vanilla potion effect, in `minecraft:effect` format

---

### Vanilla Attribute

**Syntax:** `{id:"vanilla_attribute",duration:100,attribute:"minecraft:generic.armor",value:2,operation:"add_value"}`

**Id:** `vanilla_attribute`

**Amplifier:** Controls the amplifier of the potion effect

Additional Parameters:
- Attribute `<attribute>` - the vanilla attribute, in `minecraft:attribute` format
- Value `<value>` - the value for the attribute
- Operation `<operation>` - the operation for the attribute

---

### Stealth

**Syntax:** `{id:"stealth",duration:100,amplifier:1b}`

**Id:** `stealth`

**Amplifier:** Controls the reveal range for mobs and visible range for players.
Reveal and Visible range is both (19 blocks - 3 per level).

Stealth will automatically select the proper stealth event, player for self and mob for target.

---

### Barricade

**Syntax:** `{duration:300,amplifier:1b,id:"barricade"}`

**Id:** `barricade`

**Amplifier:** Controls the amount of shields added as well as the shield cap.
Shields added is equal to the amplifier level. Cap is equal to double the amplifier level.

Applies the Barricade Event.

---

### Nullify

**Syntax:** `{duration:300,amplifier:1b,id:"nullify"}`

**Id:** `nullify`

**Amplifier:** Controls the amount of time cooldown takes.
Starts at 15 seconds, then decreases by 10% (of remaining) per additional level.

Applies the Nullify Event.

---

### Evasion

**Syntax:** `{duration:300,amplifier:1b,id:"evasion"}`

**Id:** `evasion`

**Amplifier:** Controls the chance of dodging an attack.
Chance is increased by +4% per level.

Applies the Evasion Event.

---

### Defiance

**Syntax:** `{duration:300,amplifier:1b,id:"defiance"}`

**Id:** `defiance`

**Amplifier:** Controls the amount of health set when a lethal hit occurs.
Health is +2 per level.

Applies the Defiance Event (with immunity time of 3 seconds and bailout of 0).

---

### Warding

**Syntax:** `{duration:300,amplifier:1b,id:"warding"}`

**Id:** `warding`

**Amplifier:** Controls the number of cascading hits. Cascading hits is equal to level.

Applies the Warding Event (with a time between cascading hits of 1 second, 100% of damage taken, and 100 max cascades).

---

### Absorption

**Syntax:** `{duration:400,amplifier:6b,cap:10,seconds:10,id:"absorption"}`

**Id:** `absorption`

**Amplifier:** Controls the rate Absorption is added.
Amplifier level 1 (`0b`) starts at 1 per 5 seconds, and then each additional level doubles the rate. (E.g. level 2 is 2.5 seconds).

Passive Absorption Gain similar to Regeneration. Only 1 Absorption is gained each time this procs.

Additional Parameters:
- Cap `<cap>` - The amount of absorption that cannot be exceeded from this effect.
- Seconds `<seconds>` - The time (in seconds) the Absorption will remain after the event ends.

---

### Instant Absorption

**Syntax:** `{duration:400,cap:10,amplifier:2b,id:"instant_absorption"}`

**Id:** `instant_absorption`

**Amplifier:** Controls the amount of Absorption.
Absorption gained is equal to Amplifier level.

Instant Application of Absorption similar to Instant Health. The Duration is the amount of time the Absorption is active for.

Additional Parameters:
- Cap `<cap>` - The amount of absorption that cannot be exceeded from this effect.

---

### Regeneration

**Syntax:** `{duration:400,amplifier:2b,id:"regeneration"}`

**Id:** `regeneration`

**Amplifier:** Controls the rate Health is recovered.
Amplifier level 1 (`0b`) starts at 1 per 5 seconds, and then each additional level doubles the rate. (E.g. level 2 is 2.5 seconds).

Passive Regeneration not tied to the Regeneration vanilla effect.

---

### Instant Healing

**Syntax:** `{amplifier:2b,id:"instant_healing"}`

**Id:** `instant_healing`

**Amplifier:** Controls the amount of Health recovered.
Health recovered is equal to Amplifier level.

Instant Health Recovery similar to Instant Health, but is more controllable.

---

### Instant Damage

**Syntax:** `{id:"instant_damage",amplifier:2b}`

**Id:** `instant_damage`

**Amplifier:** Controls the amount of damage.
Damage dealt is equal to Amplifier level.

Instant Application of Damage similar to Instant Damage. This damage is not counted as Magic Damage.

---

### Fire Aspect

**Syntax:** `{duration:200,id:"fire_aspect"}`

**Id:** `fire_aspect`

Applies a precise amount of fire burn time.

---

### Cleansed

**Syntax:** `{duration:40,id:"cleansed"}`

**Id:** `cleansed`

Applies the Cleansed event. Cleansed removes negative status events and vanilla potion effects.

---

### Purged

**Syntax:** `{duration:40,id:"purged"}`

**Id:** `purged`

Applies the Purged event. Purged removes positive status events and vanilla potion effects.

---

### Unstoppable

**Syntax:** `{duration:40,id:"unstoppable"}`

**Id:** `unstoppable`

Applies the Unstoppable event. Unstoppable removes all negative crowd control effects, vanilla and event.
(Crowd Control is any event or effect that inhibits the mob's stats, such as Slowness, Weakness, or Stunned.)

---

### Wither

**Syntax:** `{id:"wither",amplifier:2b,duration:200}`

**Id:** `wither`

**Amplifier:** Controls the rate of damage.
Amplifier level 1 (`0b`) starts at 1 per 2 seconds, and then each additional level doubles the rate. (E.g. level 2 is 2.5 seconds).

Applies the Wither Event at 1 damage per proc. Wither damage is not magic damage and also ignores invulnerability frames.

---

### Bleeding

**Syntax:** `{id:"bleeding",amplifier:2b}`

**Id:** `bleeding`

**Amplifier:** Controls amount of stacked damage added.
Stacked damage is added at 2 per level.

Applies the Bleeding Event at 40 ticks per proc, and with a cap of 20.

---

### Shocked

**Syntax:** `{id:"shocked",amplifier:2b,duration:200}`

**Id:** `shocked`

**Amplifier:** Controls amount of damage dealt.
Damage dealt is 1 per level.

Applies the Shocked Event at 20 ticks per proc, 2 allowed additional targets within a range of 4 blocks, with no additional chaining.

---

### Infected

**Syntax:** `{id:"infected",amplifier:2b,duration:200}`

**Id:** `infected`

**Amplifier:** Controls amount of damage dealt.
Damage dealt is 1 per level.

Applies the Infected Event at 20 ticks per proc, 2 allowed death chains within a range of 4 blocks, dealing 5 damage to new spreads.

---

### Grounded

**Syntax:** `{id:"grounded",duration:200}`

**Id:** `grounded`

Applies the Grounded Event.

---

### Silenced

**Syntax:** `{id:"silenced",duration:200}`

**Id:** `silenced`

Applies the Silenced Event.

---

### Deafened

**Syntax:** `{id:"deafened",duration:200}`

**Id:** `deafened`

Applies the Deafened Event.

---

### Slowness

**Syntax:** `{id:"slowness",amplifier:0b,duration:200}`

**Id:** `slowness`

**Amplifier:** Controls the percentage of movement speed penalty.
Penalty is 10% per level.

Applies the Slowness Event.

---

### Weakness

**Syntax:** `{id:"weakness",amplifier:0b,duration:200}`

**Id:** `weakness`

**Amplifier:** Controls the percentage of melee damage penalty.
Penalty is 10% per level.

Applies the Weakness Event.

---

### Blindness

**Syntax:** `{id:"blindness",amplifier:0b,duration:200}`

**Id:** `blindness`

**Amplifier:** Controls the percentage of follow range penalty.
Penalty is 10% per level.

Applies the Blindness Event.

---

### Armor Shred

**Syntax:** `{id:"armor_shred",amplifier:0b,duration:200}`

**Id:** `armor_shred`

**Amplifier:** Controls the percentage of armor penalty.
Penalty is 10% per level.

Applies the Armor Shred Event.

---

### Speed

**Syntax:** `{id:"speed",amplifier:0b,duration:200}`

**Id:** `speed`

**Amplifier:** Controls the percentage of movement speed bonus.
Bonus is 10% per level.

Applies the Speed Event.

---

### Strength

**Syntax:** `{id:"strength",amplifier:0b,duration:200}`

**Id:** `strength`

**Amplifier:** Controls the percentage of melee damage bonus.
Bonus is 10% per level.

Applies the Strength Event.

---

### Armor Buff

**Syntax:** `{id:"armor_buff",amplifier:0b,duration:200}`

**Id:** `armor_shred`

**Amplifier:** Controls the percentage of armor bonus.
Bonus is +1 per level.

Applies the Armor Buff Event.

---

### Exposed

**Syntax:** `{id:"exposed",amplifier:0b,duration:200}`

**Id:** `exposed`

**Amplifier:** Controls the percentage of damage increase.
Damage increase is 10% per level.

Applies the Exposed Event.

---

### Shackled

**Syntax:** `{id:"shackled",amplifier:0b,duration:200}`

**Id:** `shackled`

**Amplifier:** Controls the percentage of damage shared to other Shackled entities.
Damage shared is 10% per level.

Applies the Shackled Event with no initial bonus spreading.

---

### Evocation

**Syntax:** `{id:"evocation",amplifier:0b,duration:200}`

**Id:** `evocation`

**Amplifier:** Controls the amount of damage on effect end.
Damage is 3 per level.

Applies the Evocation Event with no grasp range or pull strength. The damage radius is set to 1 block.

---

### Brittle

**Syntax:** `{id:"brittle",amplifier:0b,duration:200}`

**Id:** `brittle`

**Amplifier:** Controls the amount of damage on trigger as well as the requirement to trigger.
Damage is 2 per level, and threshold to trigger is 3 per level.

Applies the Brittle Event with no Fail Percentage amount.

---

### Execute

**Syntax:** `{id:"execute",amplifier:0b,duration:200}`

**Id:** `execute`

**Amplifier:** Controls the percentage of health required to execute a mob.
Percentage is 5% max health per level.

Applies the Execute Event.

---

### Windblast

**Syntax:** `{id:"windblast",amplifier:0b,duration:200}`

**Id:** `windblast`

**Amplifier:** Controls the damage dealt to mobs when Windblast triggers.
Damage is 3 per level.

Applies the Windblast Event with 3 allowed targets in a 4 block range. The knockback values are set to 7 and vertical knockback is set to 5.

---

### Slippery

**Syntax:** `{id:"slippery",amplifier:0b,duration:200}`

**Id:** `slippery`

**Amplifier:** Controls the percentage of knockback increase.
Increase is +30% per level.

Applies the Slippery Event with no Crash parameters.

---

### Oiled

**Syntax:** `{id:"oiled",amplifier:0b,duration:200}`

**Id:** `oiled`

**Amplifier:** Controls the damage taken by fire while Oiled and ignited.
Increase is +1 extra damage per level. (Meaning Oiled Amplifier `0b` starts at 2 total fire damage per proc.)

Applies the Oiled Event with no Cauterize or Wildfire parameters.

---

### Siphon Speed / Siphon Strength

**Syntax:** `{id:"siphon_speed",amplifier:0b,duration:200}` | `{id:"siphon_strength",amplifier:0b,duration:200}`

**Id:** `siphon_speed` | `siphon_strength`

**Amplifier:** Controls the percentage of stat stolen and received by the user.
Increase is +10% of the stat per level.

Applies the Siphon Speed / Siphon Strength Event.

---

### Siphon Health

**Syntax:** `{id:"siphon_health",amplifier:0b}`

**Id:** `siphon_health`

**Amplifier:** Controls the damage dealth and health stolen.
Increase is +2 damage per level, and +1 health stolen per level.

Applies the Siphon Health Event with 50% Health Amplifier.

---

### Harvest

**Syntax:** `{id:"harvest",amplifier:0b,duration:200}`

**Id:** `harvest`

**Amplifier:** Controls the health of the treat pickup.
Starts at 2 Health, adding 1 Health per additional level.

Applies the Harvest event with only healing (no absorption or saturation) that targets only 1 player on pickup.
The treat lasts 15 seconds. Does not apply Fail Percent or Execute parameters.

---

### Confused

**Syntax:** `{id:"confused",duration:200}`

**Id:** `confused`

Applies the Confused Event with 4 damage on aggro, 12 block aggro range, and a 20% speed bonus to the confused mob.

Additionally, applies a Block Duration of 20 seconds before Confused can apply to this mob again.

---

### Morphed

**Syntax:** `{id:"morphed",duration:200}`

**Id:** `morphed`

Applies the Morphed Event with 100% Damage Efficiency and a Sheep bonus speed of 20%.

Additionally, applies a Block Duration of 20 seconds before Morphed can apply to this mob again.

---

### Frozen

**Syntax:** `{id:"frozen",duration:200,amplifier:0b}`

**Id:** `frozen`
Amplfier: Controls the Shatter Damage requirement to break Frozen. (The damage the mob must take while frozen to end the effect early.)
Increase is +3 Shatter Damage per level.

Applies the Frozen Event.

Additionally, applies a Block Duration of 20 seconds before Frozen can apply to this mob again.

---

### Asleep

**Syntax:** `{id:"asleep",duration:200,amplifier:0b}`

**Id:** `asleep`
Amplfier: Controls the Damage Multiplier on a hit against a sleeping mob.
Increase is +10% Damage Multiplier per level.

Applies the Asleep Event with 2 seconds of Drowsy time.
The duration must be longer than 2 seconds for the mob to fall asleep.

Additionally, applies a Block Duration of 20 seconds before Frozen can apply to this mob again.

---

### Stunned

**Syntax:** `{id:"stunned",duration:200,amplifier:0b}`

**Id:** `stunned`
Amplfier: Controls the Dazed Time on a mob recovering from Stunned.
Starts at 20 ticks of Dazed Time, then adds 5 ticks per additional level.

Applies the Stunned Event.

Additionally, applies a Block Duration of 20 seconds before Frozen can apply to this mob again.