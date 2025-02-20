
# Item Formats

Custom Attributes can be applied to items via two different syntaxes. Quick Format is a format in custom data designed for easy readability and quick mapping. This format is the recommended format for maps not running many extra complicated datapacks and are just running Cartographer. Verbose Format uses an item's attribute modifiers nbt to add an attribute with less inventory checks. While both systems do have a performance load on inventory swap, Verbose will save a couple tps over Quick format.

Quick Format also cannot specify the precise slot in which the attribute will activate. It will activate in whatever slot is valid for that item. For held items this will include mainhand and offhand. For armor items, it is restricted to the slot in which they are allowed to be equipped. (Armor items will not work in either hand.)

Verbose Format will allow the precise specification of which slot an attribute activates in.

Quick Format can be disabled with the following command to regain performance. Setting this value to 0 instead of 1 will re-enable quick format:
`scoreboard players set $disable_custom_attr_syntax ca.gamerule 1`

## Quick Format Example

The following is a lime dye item that will give 5 Flat Ranged Damage whenever it is held.
`/give @p minecraft:lime_dye[minecraft:custom_data={custom_attributes:{ranged_damage:{value:{amount:5.0},percent:{amount:0.0}}}}]`

The following is a lime dye item that will give 100% Percent Additional Ranged Damage whenever it is held.
`/give @p minecraft:lime_dye[minecraft:custom_data={custom_attributes:{ranged_damage:{value:{amount:0.0},percent:{amount:1.0}}}}]`

In both formats, an amount of 1.0 represents a percentage of 100% for percentage values. A decimal value will represent the percentage increase less than 100%. Negative values are allowed for decreases.

## Verbose Format Example

The following is a diamond item that will give 5 Flat Ranged Damage whenever it is in the user's offhand.
`/give @p diamond[attribute_modifiers=[{**Id:**"ca.attr_ranged_damage_offh_value",type:"minecraft:oxygen_bonus",amount:0.0000000005,operation:"add_value",slot:"offhand"}]]`

The following is a diamond item that will give 100% Percent Additional Ranged Damage whenever it is in the user's offhand.
`/give @p diamond[attribute_modifiers=[{**Id:**"ca.attr_ranged_damage_offh_percent",type:"minecraft:oxygen_bonus",amount:0.0000000001,operation:"add_value",slot:"offhand"}]]`

In Verbose Format, all custom attributes are a very small value of the "Oxygen Bonus" attribute. The type specified in attribute modifiers must be "minecraft:oxygen_bonus"

The slot is specified to determine which slots this attribute is applied and is thus active in.

The amount must always be a value multiplied by `0.0000000001`. For example, `0.0000000005` represents an amount of 5.0 in Quick Format. For percentages, a value of 1.0 represents 100%. Negative values are allowed, and are specified by adding a negative sign before the amount, such as `-0.0000000001`.

The operation must remain as an "add_value" operation.

Finally, the id must remain as one of a limited set of ids for that attribute. The following is a list of acceptable ids, substituting "name" with the name of the attribute specified on this documentation. The id will control whether the custom attribute is a value (adds a flat amount) or a percent (multiplies the total value by a percent).

`ca.attr_name_main_value`
`ca.attr_name_main_percent`
`ca.attr_name_offh_value`
`ca.attr_name_offh_percent`
`ca.attr_name_head_value`
`ca.attr_name_head_percent`
`ca.attr_name_body_value`
`ca.attr_name_body_percent`
`ca.attr_name_legs_value`
`ca.attr_name_legs_percent`
`ca.attr_name_feet_value`
`ca.attr_name_feet_percent`

# Item Use

Player Custom Attributes are checked every time the player updates their inventory.
Mob Custom Attributes are only checked when the mob has specific tags to read their inventory. Mobs must be given the following tags to read attributes:

`ca.has_custom_attr` - for reading any attribute in any slot

Then one of these tags must be given based on which items the datapack needs to read on the mob.
`ca.attr_slot_head`
`ca.attr_slot_body`
`ca.attr_slot_legs`
`ca.attr_slot_feet`
`ca.attr_slot_main`
`ca.attr_slot_offh`

Without these tags, custom attributes will not be read properly on mobs and unintended behavior may occur.

# Custom Attributes

This is a list of every custom attribute added by Cartographer - Custom Attributes.

`Id` is the value substituted into the id for a verbose attribute.

## Ranged Damage

**Id:** 'ranged_damage'

Controls the damage of projectiles the user fires or throws, such as arrows, tridents, snowballs, or potions.

---

## Ranged Velocity

**Id:** 'ranged_velocity'

Controls the speed of projectiles the user fires or throws, such as arrows, tridents, snowballs, or potions. The speed is a hyperbolic function capping at 200% additional projectile speed, where speed gained per +1.0 amount of this attribute is lessened over additional points. This also applies in reverse, approaching a speed of 0% when applied negatively.

---

## Combat Luck

**Id:** 'combat_luck'

Controls the outcome of combat based chance effects in Attributes and in other Cartographer datapacks. When above 1, every +1 amount is an extra roll of a random event (for a positive result). When below 1, every -1 amount is an extra roll of a random event (for a negative result). Values that are a decimal above or below are a chance to reroll an additional time (for the result based on total value).

---

## Potion Size

**Id:** 'potion_size'

Controls the size of a splash potion thrown by the player for afflicting custom effects (such as damage or statuses) in Cartographer. Does not affect the range of vanilla splash potions and their vanilla effects.

---

## AoE Size

**Id:** 'aoe_size'

Controls the size of various AoE effects in Cartographer datapacks, as well as splash potion sizes. Like Potion Size, does not affect the range of vanilla splash potions and their vanilla effects. When specified as a flat value, this stat is added to the default size of a given AoE. When specified as a percentage, this stat multiplies any flat additions plus the default size of the AoE.

---

## AoE Damage

**Id:** 'aoe_damage'

Controls the damage of various AoE effects in Cartographer datapacks, as well as splash potions. When specified as a flat value, this stat is added to the default damage of a given AoE. When specified as a percentage, this stat multiplies any flat additions plus the default damage of the AoE.

---

## Status Inflict Damage

**Id:** 'status_inflict_damage'

Controls the damage of status effects from Cartographer - Custom Statuses, when applied *from the user to a target*. When specified as a flat value, this stat is added to the default damage of a given status. When specified as a percentage, this stat multiplies any flat additions plus the default damage of the status.

Status Inflict Attributes do not affect Vanilla Potion Effects.

---

## Status Inflict Duration

**Id:** 'status_inflict_duration'

Controls the duration of status effects from Cartographer - Custom Statuses, when applied *from the user to a target*. When specified as a flat value, this stat is added to the default duration of a given status. When specified as a percentage, this stat multiplies any flat additions plus the default duration of the status. (Duration cannot have a decimal value and will be rounded down.)

Status Inflict Attributes do not affect Vanilla Potion Effects.

---

## Status Inflict Potency

**Id:** 'status_inflict_potency'

Controls the potency of status effects from Cartographer - Custom Statuses, when applied *from the user to a target*. When specified as a flat value, this stat is added to the default potency of a given status. When specified as a percentage, this stat multiplies any flat additions plus the default potency of the status. (Potency cannot be a decimal value and will be rounded down.)

Status Inflict Attributes do not affect Vanilla Potion Effects.

---

## Status Apply Duration

**Id:** 'status_apply_duration'

Controls the potency of status effects from Cartographer - Custom Statuses, when applied *to* the user. When specified as a flat value, this stat is added to the default potency of a given status. When specified as a percentage, this stat multiplies any flat additions plus the default potency of the status. (Potency cannot be a decimal value and will be rounded down.)

Status Apply Attributes do not affect Vanilla Potion Effects.

---

## Status Apply Potency

**Id:** 'status_apply_potency'

Controls the potency of status effects from Cartographer - Custom Statuses, when applied *to* the user. When specified as a flat value, this stat is added to the default potency of a given status. When specified as a percentage, this stat multiplies any flat additions plus the default potency of the status. (Potency cannot be a decimal value and will be rounded down.)

Status Apply Attributes do not affect Vanilla Potion Effects.

---

## Healing Power

**Id:** 'healing_power'

Controls the potency of any healing added to the player from any source. When applied as a flat value, it directly adds this to each time healing is applied to the player (with a 1 tick cooldown between events). When applied as a percentage, it multiplies the healing the player receives from all events, including flat healing from this attribute.

When negative, instead this healing is reduced from each healing event, reducing healing to 0 (but never doing damage). Healing is reduced in the same formula as it as added for flat and percentage healing.

---

## Lucky Hit Chance

**Id:** 'lucky_hit_chance'

Controls the chance of which any direct attack from the user is a "lucky hit" dealing additional damage. By default with no Lucky Hit Damage attribute specified, a lucky hit will deal 25% additional melee/ranged damage (based on the source of damage). Ranged weapons that are not using ranged damage cannot utilize Lucky Hit. The chance of this occuring is slightly reduced on ranged attacks. Flat Values and Percentages will add to this chance at an equal level. Values above 100% will make the reduced chance on alternate types of attacks less impactful.

---

## Lucky Hit Damage

**Id:** 'lucky_hit_damage'

Controls the damage of any lucky hit. Any flat damage added is in addition to the 25% of the original hit. Any percentage damage is scaled off the 25% + the flat as an additive multiplier. Damage Formula is: ([(Base Damage * 0.25) + Flat Value] * [1 + Percentage Value])

---

## Chaining Hit Chance

**Id:** 'chaining_hit_chance'

Controls the chance of which any direct attack from the user is a "chaining attack" spreading its damage to another nearby target. With no other relevant attributes specified, the attack will chain to 1 nearby enemy (nearby is 8 blocks, increased by AoE Size) and deal 25% of the original hit as the same damage type. The chance of this occuring is slightly reduced on ranged attacks. Flat Values and Percentages will add to this chance at an equal level. Values above 100% will make the reduced chance on alternate types of attacks less impactful.

As a note, mobs cannot use Chaining Hits.

---

## Chaining Hit Damage

**Id:** 'chaining_hit_damage'

Controls the damage of a user's "chaining attacks". Any flat damage added is in addition to the 25% of the original hit. Any percentage damage is scaled off the 25% + the flat as an additive multiplier. Damage Formula is: ([(Base Damage * 0.25) + Flat Value] * [1 + Percentage Value])

---

## Chaining Hit Amount

**Id:** 'chaining_hit_amount'

Controls the chain count of a user's "chaining attacks". Any additional +1 value to this attribute will increase the chained entity count by 1. Percentage values will increase the chained hit count, but decimal values will always be rounded down to the nearest whole number.

---

## Restrike Hit Chance

**Id:** 'restrike_hit_chance'

Controls the chance of which any direct attack from the user is a "restrike attack" repeating echoes of its damage rapidly on the target. With no other relevant attributes specified, the attack will restrike one time and deal 25% of the original hit as the same damage type. The repeat hit will occur 7 ticks after the original hit, and Restrike damage bypasses invulnerability frames unless they are provided by Enchantments such as Ethereal. The chance of this occuring is slightly reduced on ranged attacks. Flat Values and Percentages will add to this chance at an equal level. Values above 100% will make the reduced chance on alternate types of attacks less impactful.

---

## Restrike Hit Damage

**Id:** 'restrike_hit_damage'

Controls the damage of a user's "restrike attacks". Any flat damage added is in addition to the 25% of the original hit. Any percentage damage is scaled off the 25% + the flat as an additive multiplier. Damage Formula is: ([(Base Damage * 0.25) + Flat Value] * [1 + Percentage Value]) All Restrike Hits gain this damage bonus.

---

## Restrike Hit Amount

**Id:** 'restrike_hit_amount'

Controls the restrike count of a user's "restrike attacks". Any additional +1 value to this attribute will increase the number of repeat hits by 1. Percentage values will increase the repeat hit count, but decimal values will always be rounded down to the nearest whole number.

---

## Restrike Hit Rate

**Id:** 'restrike_hit_rate'

Controls the time between a user's "restrike attacks". The value of this attribute will be added to the time between repeat hits of a restrike attack, whether positive or negative. Percentage values will increase/decrease the time but decimal values will always be rounded down to the nearest whole number. Additionally, the time between repeat hits can never be less than 1 tick.

---

## Life Drain Chance

**Id:** 'life_drain_chance'

Controls the chance of any attack from the user restoring 1 health to the user. The chance of this is reduced internally based on the type of attack, with ranged and non weapon based attacks working on reduced chance to activate. Flat Values and Percentages will add to this chance at an equal level. Values above 100% will make the reduced chance on alternate types of attacks less impactful.

---

## Life Drain Amount

**Id:** 'life_drain_amount'

Controls the health restored from Life Drain activation. Flat values will add to the default +1 from Life Drain, whereas additive values will multiply over the total of all flat bonuses. The total healing value cannot be below 0.

---

## Extra Jump Count

**Id:** 'extra_jump_count'

Controls the number of extra jumps the player gets to make while airborne before touching the ground again. Every +1 of the attribute will add 1 additional airborne jump, with decimals being rounded down to the nearest whole number. The number of extra jumps can never be below 0. Extra jumps can be activated by pressing the jump key while airborne.

Mobs cannot utilize extra jumps.

---

## Airdash Count

**Id:** 'airdash_count'

Controls the number of airdashes the player gets to make while airborne before touching the ground again. Every +1 of the attribute will add 1 additional airdash, with decimals being rounded down to the nearest whole number. The number of airdashes can never be below 0. Airdashes are activated by pressing the Sprint button while airborne, and will propel the player forward rather than upwards.

Mobs cannot utilize airdashes.

---