# Documentation for Mob Utilities for Minecraft 1.21

Mob Utilities adds various small modifications for mob behavior and AI using special tags that can be applied to mobs.

# Mob Tags

## Behavior Changing Tags

### No Effects
Tag: `ca.no_effects`

Example Summon: `summon cave_spider ~ ~ ~ {Tags:["ca.no_effects"]}`

When applied to a mob, the mob will not be able to inflict any effects it is normally able to in vanilla. (E.g. Cave Spiders will be unable to apply Poison on contact. Wardens will not be able to inflict Darkness passively.)

---

### No Fangs
Tag: `ca.no_fangs`

Example Summon: `summon evoker ~ ~ ~ {Tags:["ca.no_fangs"]}`

When applied to an evoker, it will not be able to create Evoker Fangs.

---

### No Sonic
Tag: `ca.no_sonic`

Example Summon: `summon warden ~ ~ ~ {Tags:["ca.no_sonic"],Brain:{memories:{"minecraft:dig_cooldown":{value:{},ttl:1200L}}}}`

When applied to a warden, it will not be able to use its Sonic boom attack. When this happens, it will aggro onto the player it is closest to instead of firing the Sonic boom attack.

---

### No Splitting
Tag: `ca.no_splitting`

Example Summon: `summon slime ~ ~ ~ {Tags:["ca.no_splitting"],Size:3}`

When applied to a slime or magma cube, it will not be able to split on death.

---

### No Summons
Tag: `ca.no_summon`

Example Summon: `summon evoker ~ ~ ~ {Tags:["ca.no_summon"]}`

When applied to an evoker, it will not be able to create Vexes.

---

### Perma Stinger
Tag: `ca.perma_stinger`

Example Summon: `summon bee ~ ~ ~ {Tags:["ca.perma_stinger"]}`

When applied to a bee, it will be always angry, and will also not lose its stinger when it attacks an entity.

---

## Custom Evoker Tags

### Custom Fangs
Tag: `ca.custom_fangs`

Example Summon: `summon minecraft:evoker ~ ~ ~ {Tags:["ca.custom_fangs"],data:{fangs:{id:"evoker_fangs",Warmup:5}}}`

When the following tag and data is applied to an evoker with the specified data, this evoker will replace Evoker Fangs with the specified entity.

Passable Data:

- fangs: The entity to be summoned instead of Evoker Fangs. This should be formatted like a data entry for a spawn potentials in a spawner.

---

### Custom Summon
Tag: `ca.custom_summon`

Example Summon: `summon minecraft:evoker ~ ~ ~ {Tags:["ca.custom_summon"],data:{summon:{id:"minecraft:zombie",Health:10f}}}`

When the following tag and data is applied to an evoker with the specified data, this evoker will replace Vexes with the specified entity.

Passable Data:

- summon: The entity to be summoned instead of Vexes. This should be formatted like a data entry for a spawn potentials in a spawner.

---

## Custom Explosion Tags

### Creeper
Tag: `ca.custom_explosion`

Example Summon: `summon creeper ~ ~ ~ {Tags:["ca.custom_explosion"],data:{command:"",type:"cartographer_mob_utils:fake_explosion",range:6,damage:40,falloff:1}}`

When the following tag and data is applied to a creeper, this creeper has a custom explosion. The vanilla Explosion Radius of the creeper will be copied to the explosion.

Passable Data:
- type: the damage type to use for this explosion (when not specified, it will be "cartographer_mob_utils:fake_explosion", which is included in the "#minecraft:is_explosion" damage type tag.)

- range: the total range of the explosion damage (when not specified, it will be 6)

- falloff: the range at which explosion damage falloff starts (when not specified, it will be 1)

- damage: the total maximum damage of the explosion (when not specified, it will be 40)

- command: a fully written command to run when the explosion detonates (when not specified, this value is empty)

---

## Custom Stacking Tags
The following tags are used for custom stacking behavior. These tags modify the behavior of stacked entities.

### Separated AI
Tags: `ca.custom_stacking`, `ca.stack_separate`

Example Summon: `summon minecraft:zombie ~ ~ ~ {Tags:["ca.custom_stacking","ca.stack_separate"],Passengers:[{id:"minecraft:zombie"}]}`

When the following tags are applied to the bottom entity of the stack, all mobs in the stack will have separated AIs (they will be able to attack and target players separately).

---

### Linked Stack
Tags: `ca.custom_stacking`, `ca.stack_linked`

Example Summon: `summon minecraft:zombie ~ ~ ~ {Tags:["ca.custom_stacking","ca.stack_linked"],Passengers:[{id:"minecraft:zombie"}]}`

When the following tags are applied to the bottom entity of the stack, all mobs in the stack will be despawned when any mob in the stack dies.

---

### Drop Splash Potion
Tags: `ca.custom_stacking` (bottom entity only), `ca.drop_splash_potion` (particular item display entity)

Example Summon: `summon minecraft:zombie ~ ~ ~ {Tags:["ca.custom_stacking"],Passengers:[{id:"minecraft:item_display",billboard:"vertical",Tags:["ca.drop_splash_potion"],item:{id:"minecraft:splash_potion",count:1}}]}`

When the following tag is applied to an item display in a custom stack (the custom stacking tag must be applied to the bottom entity of the stack) the item display will turn into a splash potion entity that drops when its passenger dies.

---

### Drop Lingering Potion
Tags: `ca.custom_stacking` (bottom entity only), `ca.drop_lingering_potion` (particular item display entity)

Example Summon: `summon minecraft:zombie ~ ~ ~ {Tags:["ca.custom_stacking"],Passengers:[{id:"minecraft:item_display",billboard:"vertical",Tags:["ca.drop_lingering_potion"],item:{id:"minecraft:lingering_potion",count:1}}]}`

When the following tag is applied to an item display in a custom stack (the custom stacking tag must be applied to the bottom entity of the stack) the item display will turn into a lingering potion entity that drops when its passenger dies.

---

### Drop Ominous Item
Tags: `ca.custom_stacking` (bottom entity only), `ca.drop_ominous_item` (particular item display entity)

Example Summon: `summon minecraft:zombie ~ ~ ~ {Tags:["ca.custom_stacking"],Passengers:[{id:"minecraft:item_display",billboard:"vertical",Tags:["ca.drop_ominous_item"],item:{id:"minecraft:splash_potion",count:1}}]}`

When the following tag is applied to an item display in a custom stack (the custom stacking tag must be applied to the bottom entity of the stack) the item display will turn into an ominous item entity that drops near the stack when its passenger dies.

---

## Listener Tags

Listener tags are tags that can allow a mob to run a function when the tag is specified with custom data also on the mob.

### Attack Listener
Tags: `ca.listen_attack`

Example Summon: `summon minecraft:zombie ~ ~ ~ {Tags:["ca.listen_attack"],data:{listen_attack:"say test"}}`

When the following tag is applied to a mob, the corresponding command will be run whenever the mob deals damage to a player.

---

### Attacked Listener
Tags: `ca.listen_attacked`

Example Summon: `summon minecraft:zombie ~ ~ ~ {Tags:["ca.listen_attacked"],data:{listen_attacked:"say test"}}`

When the following tag is applied to a mob, the corresponding command will be run whenever the mob takes damage from a player.

---

### Created Listener
Tags: `ca.listen_created`

Example Summon: `summon minecraft:zombie ~ ~ ~ {Tags:["ca.listen_created"],data:{listen_created:"say test"}}`

When the following tag is applied to a mob, the corresponding command will be run whenever the mob is created.

---

### Death Listener
Tags: `ca.listen_death`

Example Summon: `summon minecraft:zombie ~ ~ ~ {Tags:["ca.listen_death"],data:{listen_death:"say test"}}`

When the following tag is applied to a mob, the corresponding command will be run whenever the mob dies.

---

### Fangs Listener
Tags: `ca.listen_fangs`

Example Summon: `summon minecraft:evoker ~ ~ ~ {Tags:["ca.listen_fangs"],data:{listen_fangs:"say test"}}`

When the following tag is applied to a mob, the corresponding command will be run whenever the mob would summon evoker fangs.

---

### Projectile Listener
Tags: `ca.listen_projectile`

Example Summon: `summon minecraft:blaze ~ ~ ~ {Tags:["ca.listen_projectile"],data:{listen_projectile:"say test"}}`

When the following tag is applied to a mob, the corresponding command will be run whenever the mob creates a projectile _(executed as and at the source mob)_.

---

### On Projectile Listener
Tags: `ca.listen_on_projectile`

Example Summon: `summon minecraft:blaze ~ ~ ~ {Tags:["ca.listen_on_projectile"],data:{listen_on_projectile:"say test"}}`

When the following tag is applied to a mob, the corresponding command will be run whenever the mob creates a projectile _(executed as and at the projectile)_.

---

### Sonic Listener
Tags: `ca.listen_sonic`

Example Summon: `summon minecraft:warden ~ ~ ~ {Tags:["ca.listen_sonic"],data:{listen_sonic:"say test"},Brain:{memories:{"minecraft:dig_cooldown":{value:{},ttl:1200L}}}}`

When the following tag is applied to a mob, the corresponding command will be run whenever the mob would fire a sonic boom.

---

### Summon Listener
Tags: `ca.listen_summon`

Example Summon: `summon minecraft:evoker ~ ~ ~ {Tags:["ca.listen_summon"],data:{listen_summon:"say test"}}`

When the following tag is applied to a mob, the corresponding command will be run whenever the mob would summon vexes.

---

### Timer Listener
Tags: `ca.listen_timer`

Example Summon: `summon minecraft:zombie ~ ~ ~ {Tags:["ca.listen_timer"],data:{listen_timer:"say test",listen_timer_chance:50,listen_timer_count:20}}`

When the following tag is applied to a mob, it will attempt to run this listener function every interval of time. This will run unless the mob is given the tag `ca.stop_listen_timer` at any time, which will instantly cancel the queued event for this timer.

Additional Parameters:

- listen_timer_chance: the chance that this listener will activate each interval. When unset (0) it defaults to 100% chance.

- listen_timer_count: the number of ticks this takes to activate.

---