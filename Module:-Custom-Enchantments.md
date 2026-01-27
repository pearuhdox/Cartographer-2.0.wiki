
# Vanilla Changes

## Base Changes

Custom Enchantments make changes to most vanilla enchantments. In order to update vanilla enchant behavior, you will likely need to merge Cartographer Custom Enchantments' definition with your modified definition, depending on the enchant.

Thorns, Unbreaking, and Infinity have modified behavior that needs to be combined with any changes you make. The changes are as follows:

**Thorns:** Removed Durability Penalty when activating. Damage chance increased to 100% at all levels and is set to 1 damage per level. Increased the max level per item to 10.

**Unbreaking:** Changed the formula for armor calculation to match the formula for tool calculation. Increased the max level per item to 10.

**Infinity:** Added new tick behavior for consumable item support. Infinity will now allow block items or usable items with counts (food, potions, snowballs) to be infinite. See its definition below in Enchantments for information on what items are supported.

Additionally - all vanilla enchantments have been set to having a weight of 1, aka the weight of Infinity. This makes every enchantment equally as likely from the enchanting table. This choice is made by default as all Cartographer Custom Enchantments have a weight of 1. This ensures that Vanilla enchantments such as Infinity can still appear on items in the enchanting table.

All Cartographer Enchantments and Curses are added to their relevant tags but are not added to the `non_treasure.json` or `treasure.json` tags. They can appear in the enchanting table, as loot, or from villagers equivalent to existing enchantment categories.

---

## Custom Attributes Changes

The following changes are made in Custom Attributes instead of Custom Enchantments:

Aqua Affinity, Blast Protection, Depth Strider, Feather Falling, Fire Protection, Projectile Protection, Respiration, Soul Speed, and Swift Speed have the following changes:
- These enchantments now apply in all slots.
- These enchantments use a Cartographer handler to apply attributes
- These enchantments do not apply their effects if the enchanted item is armor and held in either hand.
- Enchant weights are set to 1 in the enchanting table.
- When relevant, the max levels of these enchantments has been increased to 10. (Swift Sneak, Soul Speed, Respiration)

---

## Enchantment Rework Changes

The additional optional pack, Cartographer Enchantment Rework - makes a couple of additional vanilla enchantment changes that are documented below.

- Protection is classified as a treasure enchantment, rather than being available in the Enchanting Table.
- Fire Protection, Projectile Protection, and Blast Protection are no longer obtainable, due to new replacements for them being introduced instead.
- Frost Walker, Soul Speed, and Swift Sneak are no longer treasure enchantments, and are instead non_treasure enchantments.

Cartographer - Enchantment Rework - does make modifications to the `treasure.json` and `non_treasure.json` files that will need to be combined with other datapacks for compatability.

---

# Enchantments

Custom Enchantments are added by multiple packs and need to be enabled or disabled based on their individual packs. Individual tag configs are modified in each pack. By changing the tags, you can modify what is allowed to appear in enchant tables, loot, or villager trades. This section will detail which enchants are added by which packs as well as what enchantments will do.

Most enchantments will work on mobs, with some exceptions. All enchantments can be applied via the enchantment command, or via an enchanted book. Most enchantments will combine up to level 10 on one item, with some scaling their effects infinitely if worn on multiple items. Some enchants have level restrictions based on functionality.

Enchantments are added by 4 of Cartographer's Datapacks. Custom Attributes, Custom Enchantments, Custom Statuses, and Enchantment Rework all add enchantments with individual tag configs.

---

## Cartographer Enchant Rework

<details>
<summary>(Click for All Enchants)</summary>

### Hazard Protection

**Max Level:** 10
**Allowed On Mobs:** Yes
**Enchant Id:** `cartographer_enchantment_rework:hazard_protection`

Provides the wearer with [4% * level] fire, explosion, and magic damage resistance. Like Protection, damage resistance from all enchantments is additive and caps at 80% regardless of source.

---

### Melee Protection

**Max Level:** 10
**Allowed On Mobs:** Yes
**Enchant Id:** `cartographer_enchantment_rework:melee_protection`

Provides the wearer with [4% * level] melee damage resistance. Like Protection, damage resistance from all enchantments is additive and caps at 80% regardless of source.

---

### Ranged Protection

**Max Level:** 10
**Allowed On Mobs:** Yes
**Enchant Id:** `cartographer_enchantment_rework:ranged_protection`

Provides the wearer with [4% * level] projectile damage resistance. Like Protection, damage resistance from all enchantments is additive and caps at 80% regardless of source.

</details>

---

## Cartographer Custom Attributes

Custom Attributes enchantments use the directory `vanilla` or `custom` depending on the attribute they modify. If they modify a vanilla attribute, they are in the `vanilla` directory. If they modify a custom attribute, they are in the `custom` directory.

All Custom Attributes Enchantments add attributes to the player. It is not recommended to use these enchantments in combination with items that directly modify attributes, and if you are not using these enchantments, to disable their appearance by modifying the tag files in Custom Attributes.

---

### Vanilla Attribute Enchantments

<details>
<summary>(Click for Vanilla Attribute Enchants)</summary>

#### Agility

**Max Level:** 3
**Allowed On Mobs:** Yes
**Enchant Id:** `cartographer_custom_attributes:vanilla/agility`

Provides the wearer with +1 Block of Jump Strength attribute per level.

---

#### Celerity

**Max Level:** 10
**Allowed On Mobs:** Yes
**Enchant Id:** `cartographer_custom_attributes:vanilla/celerity`

Provides the wearer with [4% * level] Movement Speed attribute.

---

#### Dexterity

**Max Level:** 10
**Allowed On Mobs:** Yes
**Enchant Id:** `cartographer_custom_attributes:vanilla/dexterity`

Provides the wearer with [10% * level] Attack Speed attribute.

---

#### Extended

**Max Level:** 10
**Allowed On Mobs:** No
**Enchant Id:** `cartographer_custom_attributes:vanilla/extended`

Provides the user with [0.25 * level] Block and Entity Interaction Range Attribute.

---

#### Finesse

**Max Level:** 10
**Allowed On Mobs:** Yes
**Enchant Id:** `cartographer_custom_attributes:vanilla/finesse`

Provides the user with [5% * level] Attack Damage Attribute.

---

#### Handling

**Max Level:** 10
**Allowed On Mobs:** No
**Enchant Id:** `cartographer_custom_attributes:vanilla/handling`

Provides the user with [3 * level] Mining Efficiency Attribute.

---

#### Immovable

**Max Level:** 10
**Allowed On Mobs:** Yes
**Enchant Id:** `cartographer_custom_attributes:vanilla/immovable`

Provides the user with [0.1 * level] Knockback Resistance Attribute.

---


#### Traveling

**Max Level:** 3
**Allowed On Mobs:** Yes
**Enchant Id:** `cartographer_custom_attributes:vanilla/traveling`

Provides the user with [1 * level] Step Height Attribute.

---

#### Vitality

**Max Level:** 10
**Allowed On Mobs:** Yes
**Enchant Id:** `cartographer_custom_attributes:vanilla/vitality`

Provides the user with [5% * level] Max Health Attribute.

---

</details>

### Custom Attribute Enchantments

<details>
<summary>(Click for Custom Attribute Enchants)</summary>

#### Amplitude

**Max Level:** 10
**Allowed On Mobs:** Yes
**Enchant Id:** `cartographer_custom_attributes:custom/amplitude`

Provides the wearer with [10% * level] AoE Size Attribute, increasing the size of all AoE effects in Cartographer.

---

#### Cloudstep

**Max Level:** 1
**Allowed On Mobs:** No
**Enchant Id:** `cartographer_custom_attributes:custom/cloudstep`

Provides the wearer with +1 Extra Jump Count Attribute.

---

#### Echo

**Max Level:** 10
**Allowed On Mobs:** Yes
**Enchant Id:** `cartographer_custom_attributes:custom/echo`

Provides the holder with +1 Restrike Hit attribute per level. Additionally, provides a guaranteed Restrike Hit regardless of level. Additionally, provides -1 Restrike Hit Rate every 2 additional levels.

In short, provides the holder with +1 Restrike Hit with this weapon per level, increasing in restrike speed with additional levels.

---

#### Invigorated

**Max Level:** 10
**Allowed On Mobs:** No
**Enchant Id:** `cartographer_custom_attributes:custom/invigorated`

Provides the user with [10% * level] Healing Power Attribute.

---

#### Lifesteal

**Max Level:** 10
**Allowed On Mobs:** Yes
**Enchant Id:** `cartographer_custom_attributes:custom/lifesteal`

Provides the user with [5% * level] Life Drain Chance Attribute. Additionally provides the user with +1 Life Drain Amount Attribute regardless of level.

In short, provides the user a 5% chance per level to restore 2 health on attacking.

---

#### Lucky

**Max Level:** 10
**Allowed On Mobs:** Yes
**Enchant Id:** `cartographer_custom_attributes:custom/lucky`

Provides the user with [0.2 * level] Combat Luck Attribute.

In short, a 20% chance per level to reroll negative RNG for a more favorable outcome. Past Level 5, guarantees one roll and adds a 20% chance per additional level for another reroll.

---

#### Precision

**Max Level:** 10
**Allowed On Mobs:** Yes
**Enchant Id:** `cartographer_custom_attributes:custom/precision`

Provides the user with [5% * level] Ranged Damage Attribute.

Precision will not affect bows or crossbows that are not using Custom Ranged Damage. This enchant should not be used unless you are using the Ranged Damage Attribute on weapons.

---

#### Resonance

**Max Level:** 10
**Allowed On Mobs:** Yes
**Enchant Id:** `cartographer_custom_attributes:custom/resonance`

Provides the user with [10% * level] AoE Damage Attribute, increasing the damage of all AoE effects in Cartographer.

---

#### Reverb

**Max Level:** 10
**Allowed On Mobs:** No
**Enchant Id:** `cartographer_custom_attributes:custom/reverb`

Provides the holder with +1 Chaining Amount attribute per level. Additionally, provides a guaranteed Chaining Hit regardless of level.

In short, provides the holder with +1 Chaining Hit with this weapon per level, with chains doing 25% of the weapon's damage.

---

#### Technique

**Max Level:** 10
**Allowed On Mobs:** Yes
**Enchant Id:** `cartographer_custom_attributes:custom/technique`

Provides the holder with [10% per level] Precise Hit Chance Attribute.

---

#### Windborn

**Max Level:** 1
**Allowed On Mobs:** No
**Enchant Id:** `cartographer_custom_attributes:custom/windborn`

Provides the user with +1 Airdash Attribute.

</details>

---

## Cartographer Custom Statuses

Custom Statuses enchantments use the directory `kill` or `passive` depending on their behavior. Effects that trigger on player kills are in the `kill` directory, whereas passive effects are in the `passive` directory.

Kill enchantments will also trigger when the user breaks a spawner, if the enchantment is on the pickaxe used to destroy the spawner. Only the level on the pickaxe will be used for this application.

---

### On Kill Enchantments

<details>
<summary>(Click for On Kill Enchants)</summary>

#### Bracing

**Max Level:** 10
**Allowed On Mobs:** No
**Enchant Id:** `cartographer_custom_statuses:kill/bracing`

When the user kills an entity, they gain +1 Barricade Custom Status for 15 seconds. The user can store up to (level) Barricade charges.

*The user gains 1 shield every kill that blocks the next instance of damage, and can store up to (level) shields.*

When equipped to a mob, if the mob sees a nearby mob die within 16 blocks, the enchant activates for the equipped mob.

---

#### Hastiness

**Max Level:** 10
**Allowed On Mobs:** No
**Enchant Id:** `cartographer_custom_statuses:kill/hastiness`

When the user kills an entity, they gain a (10% * level) increase to Attack Speed and Mining Speed. This bonus lasts for 10 seconds.

---

#### Lifeblood

**Max Level:** 10
**Allowed On Mobs:** No
**Enchant Id:** `cartographer_custom_statuses:kill/lifeblood`

When the user kills an entity, they gain (1 * level) Absorption Health that lasts for 15 seconds. This can be stacked up to (4 * level) Absorption Health.

When equipped to a mob, if the mob sees a nearby mob die within 16 blocks, the enchant activates for the equipped mob.

---

#### Mightiness

**Max Level:** 10
**Allowed On Mobs:** No
**Enchant Id:** `cartographer_custom_statuses:kill/mightiness`

When the user kills an entity, they gain a (10% * level) increase to Attack Damage. This bonus lasts for 10 seconds.

When equipped to a mob, if the mob sees a nearby mob die within 16 blocks, the enchant activates for the equipped mob.

---

#### Sapper

**Max Level:** 10
**Allowed On Mobs:** No
**Enchant Id:** `cartographer_custom_statuses:kill/sapper`

When the user kills an entity, the user receives an instant heal of (1 * level) Health.

When equipped to a mob, if the mob sees a nearby mob die within 16 blocks, the enchant activates for the equipped mob.

---

#### Stealthiness

**Max Level:** 5
**Allowed On Mobs:** No
**Enchant Id:** `cartographer_custom_statuses:kill/stealthiness`

When the user kills an entity, the user gains a Stealth Custom Status for 6 seconds. The Visibility Range of this effect is [18 - (3 * level)] blocks.

*When the user kills an entity, they become Invisible to all mobs for 6 seconds, except for mobs within 18 - (3 * level) blocks. This effect ends early if the user attacks an entity or takes damage.*

When equipped to a mob, if the mob sees a nearby mob die within 16 blocks, the enchant activates for the equipped mob.

---

#### Swiftness

**Max Level:** 10
**Allowed On Mobs:** No
**Enchant Id:** `cartographer_custom_statuses:kill/swiftness`

When the user kills an entity, they gain a (10% * level) increase to Movement Speed. This bonus lasts for 10 seconds.

When equipped to a mob, if the mob sees a nearby mob die within 16 blocks, the enchant activates for the equipped mob.

---

</details>

### Passive Enchantments

<details>
<summary>(Click for Passive Enchants)</summary>

#### Evasion

**Max Level:** 10
**Allowed On Mobs:** Yes
**Enchant Id:** `cartographer_custom_statuses:passive/evasion`

The user passively gains a [4% per level] Evasion Custom Status.

*The user has a (4% per level) to dodge a hit.*

---

#### Nullifying

**Max Level:** 10
**Allowed On Mobs:** Yes
**Enchant Id:** `cartographer_custom_statuses:passive/nullifying`

The user passively gains a Nullifying Custom Status. The recharge time of this status is 15 seconds at level 1, reducing by 10% remaining duration per level.

*The user negates the next instance of damage. This effect recharges in 15 seconds, reduced by additional levels.*

---

#### Regeneration

**Max Level:** 10
**Allowed On Mobs:** Yes
**Enchant Id:** `cartographer_custom_statuses:passive/regeneration`

The user passively gains a Regeneration Custom Status. This heals them at a rate of 1 health per 5 seconds at level 1, reducing by 10% remaining time per level.

*The user heals over time 1 health every 5 seconds, quickened by additional levels.*

---

#### Shielding

**Max Level:** 10
**Allowed On Mobs:** Yes
**Enchant Id:** `cartographer_custom_statuses:passive/shielding`

The user passively gains an Absorption Custom Status when out of combat. This status recharges 1 Absorption every 3 seconds, reducing by 15% remaining time per level. Additionally, the cap of Absorption starts at 6, and increases by 2 per additional level, to a max of 12.

The effect will pause for 8 seconds if the user takes damage but has Absorption remaining, and will pause for 16 seconds if the user exhausts all of their Absorption.

*The user will generate an Absorption when they have not recently taken damage, the potency of which improves per level. The effect pauses when damage is taken.*

</details>

---

## Cartographer Custom Enchantments

Custom Enchantments features the bulk of enchantments offered by Cartographer. The pack features passive, tool, and weapon based enchantments of various types. They are split into their various categories with all information below.

---

### Passive Defense Enchantments

<details>
<summary>(Click for Passive Defense Enchants)</summary>

#### Adrenaline

**Max Level:** 10
**Allowed On Mobs:** Yes
**Enchant Id:** `cartographer_custom_enchantments:passive/adrenaline`

When you take direct damage, gain (2% * level) Movement Speed for 8 seconds, stacking up to 5 times.

---

#### Bulwark

**Max Level:** 10
**Allowed On Mobs:** Yes
**Enchant Id:** `cartographer_custom_enchantments:passive/bulwark`

Receive (8% * level) enchantment resistance from repeated attacks within the last 3 seconds. Like Protection, damage resistance from all enchantments is additive and caps at 80% regardless of source.

---

#### Courageous

**Max Level:** 10
**Allowed On Mobs:** No
**Enchant Id:** `cartographer_custom_enchantments:passive/courageous`

Receive (2% * level) enchantment resistance for every hostile mob targeting you. This caps at 4 mobs targeting you. Like Protection, damage resistance from all enchantments is additive and caps at 80% regardless of source.

---

#### Diversion

**Max Level:** 10
**Allowed On Mobs:** No
**Enchant Id:** `cartographer_custom_enchantments:passive/diversion`

After taking damage from a mob, you have a (3% * level) chance to create a device that distracts enemies. The device will last for 6 seconds before expiring, and will pull aggro of all entities targeting you at the time of creation. Entities can attack the device and destroy it early.

After triggering, Diversion will be placed on a soft cooldown for the next 10 hits before it can apply again.

When placed on a hostile mob, instead this enchant has a 25% chance per time they are attacked to release (level) clones of the entity. These clones disappear after 10 seconds and spawn with half the HP stat of the original entity, but are otherwise identical.

This behavior can be modified with two tags:

`ca.diversion_first_hit` - Diversion will always trigger after the first direct hit to this mob.

`ca.diversion_half_health` - Diversion will always trigger when the mob has lost 50% of its Max Health.

After using the enchantment this way once, mobs with these tags will lose the tag, and use the enchantment as normal.

---

#### Ethereal

**Max Level:** 10
**Allowed On Mobs:** Yes
**Enchant Id:** `cartographer_custom_enchantments:passive/ethereal`

After taking damage from an entity, the user gains an additional (3 * level) ticks of invulnerability frames.

---

#### Frenzy

**Max Level:** 10
**Allowed On Mobs:** Yes
**Enchant Id:** `cartographer_custom_enchantments:passive/frenzy`

When you take direct damage, gain (2% * level) Attack Damage for 8 seconds, stacking up to 5 times.

---

#### Hardened

**Max Level:** 10
**Allowed On Mobs:** Yes
**Enchant Id:** `cartographer_custom_enchantments:passive/hardened`

Receive (8% * level) enchantment resistance to damage if its type is identical to the last type of damage you took. Like Protection, damage resistance from all enchantments is additive and caps at 80% regardless of source.

---

#### Inertia

**Max Level:** 10
**Allowed On Mobs:** Yes
**Enchant Id:** `cartographer_custom_enchantments:passive/inertia`

Gain Inertia Stacks from moving, sprinting, and attacking. When the user take direct damage from an entity, consume Inertia Stacks to take (8% * level) reduced damage. Like Protection, damage resistance from all enchantments is additive and caps at 80% regardless of source.

---

#### Poise

**Max Level:** 10
**Allowed On Mobs:** Yes
**Enchant Id:** `cartographer_custom_enchantments:passive/poise`

Receive (8% * level) enchantment resistance if you are above 50% of your Max Health. Like Protection, damage resistance from all enchantments is additive and caps at 80% regardless of source.

---

#### Sidestep

**Max Level:** 10
**Allowed On Mobs:** Yes
**Enchant Id:** `cartographer_custom_enchantments:passive/sidestep`

Receive (8% * level) enchantment resistance if you have not taken a direct attack within the last 3 seconds. Receive (6% * level) enchantment resistance if you have not taken a direct attack within the last 1.5 seconds. Like Protection, damage resistance from all enchantments is additive and caps at 80% regardless of source.

---

#### Steadfast

**Max Level:** 10
**Allowed On Mobs:** Yes
**Enchant Id:** `cartographer_custom_enchantments:passive/steadfast`

Receive (8% * level) enchantment resistance if you are below 50% of your Max Health. Like Protection, damage resistance from all enchantments is additive and caps at 80% regardless of source.

---

#### Tenacity

**Max Level:** 10
**Allowed On Mobs:** Yes
**Enchant Id:** `cartographer_custom_enchantments:passive/tenacity`

Receive 1 stack of Tenacity every time you regenerate 10% of your Max HP, maxing at 4 stacks. Each stack of Tenacity lasts 5 seconds, and each stack grants (2% * level) damage resistance. Like Protection, damage resistance from all enchantments is additive and caps at 80% regardless of source.

---

#### Unseen

**Max Level:** 10
**Allowed On Mobs:** No
**Enchant Id:** `cartographer_custom_enchantments:passive/unseen`

Receive (8% * level) enchantment resistance when only being targeted by 1 mob. This value is reduced by (3% * level) for every hostile mob targeting you. Like Protection, damage resistance from all enchantments is additive and caps at 80% regardless of source.

---

</details>

### Passive Offense Enchants

<details>
<summary>(Click for Passive Offense Enchants)</summary>

#### Aberration

**Max Level:** 10
**Allowed On Mobs:** Yes
**Enchant Id:** `cartographer_custom_enchantments:passive/aberration`

On kill, create an explosive slime that attacks nearby entities, exploding after 6 seconds. Slimes deal damage based on your weapon damage and explode after time ends.

Slimes have a 50% chance to split on explosion, up to 2 times. Slimes deal (20% hit damage per level / 2) damage, whichever is higher.

When equipped by mobs, their death creates a hostile Aberration instead.

When placed on a pickaxe, this enchantment activates when you break a spawner, using the level on the pickaxe.

---

#### Deadeye

**Max Level:** 10
**Allowed On Mobs:** Yes
**Enchant Id:** `cartographer_custom_enchantments:passive/deadeye`

While sprinting, fire projectiles at nearby entities. A projectile is fired every half second dealing (2 * level) damage. The same mob cannot be targeted by Deadeye for 1.5 seconds after being targeted.

When worn by a mob, Deadeye fires arrows at proportional damage strength instead at the nearest player. Mobs have a chance every second to start "sprinting" for a short time, which activates Deadeye.

---

#### Eruption

**Max Level:** 10
**Allowed On Mobs:** Yes
**Enchant Id:** `cartographer_custom_enchantments:passive/eruption`

Hitting an entity for the first time with any damage will create an explosion centered on that entity. The explosion deals damage based on weapon damage. (Eruption can reoccur on a mob after 15 seconds.) Eruption cannot damage players through blocks.

Eruption deals (20% hit damage per level / 2) damage, whichever is higher.

Damage from Eruption and Soulfire cannot activate Eruption.

When placed on a pickaxe, this enchantment activates when you begin to break a spawner, using the level on the pickaxe.

---

#### Gravity

**Max Level:** 10
**Allowed On Mobs:** Yes
**Enchant Id:** `cartographer_custom_enchantments:passive/gravity`

Hitting an entity while falling (not flying) deals an additional +2 damage to the entity and knocks all other entities away from the primary target.

Mobs retain the bonus for 1.5 seconds after landing from their fall, in which they can inflict the bonus damage.

---

#### Induction

**Max Level:** 10
**Allowed On Mobs:** Yes
**Enchant Id:** `cartographer_custom_enchantments:passive/induction`

Moving and attacking charges up Induction. When fully charged, your next attack will unleash a spark of chain lightning that damages nearby entities. The spark's damage is based on level and based on the weapon used.

Induction deals (40% hit damage per level / 3) damage, whichever is higher.


When placed on a pickaxe, this enchantment charges when breaking spawners and moving, and will activate when fully charged.

---

#### Momentum

**Max Level:** 10
**Allowed On Mobs:** Yes
**Enchant Id:** `cartographer_custom_enchantments:passive/momentum`

Moving and attacking builds stacks of Momentum. When fully stacked, your next Melee attack deals +2 damage per level and knocks other nearby enemies away from the target. Using the full charge resets all stacks of Momentum.

---

#### Orbit

**Max Level:** 10
**Allowed On Mobs:** Yes
**Enchant Id:** `cartographer_custom_enchantments:passive/orbit`

Attacking an entity has a chance to create a planetoid projectile that orbits you. The projectile deals damage to enemies it contacts based on your attacking weapon, and hits up to 4 entities before being destroyed.

Orbit deals (15% hit damage per level / 2) damage, whichever is higher.

Mob owned planetoids only last for 2 hits instead and move slower.

When placed on a pickaxe, this enchantment activates when you begin to break a spawner, using the level on the pickaxe.

---

#### Quake

**Max Level:** 10
**Allowed On Mobs:** Yes
**Enchant Id:** `cartographer_custom_enchantments:passive/quake`

On kill, create a tremor at the enemy's position that deals damage to enemies within it. The tremor can be jumped over and pillared over. Additional levels increase the tremor damage.

Quake deals (20% hit damage per level / 3) damage, whichever is higher.

When equipped by mobs, their death creates a tremor instead.

When placed on a pickaxe, this enchantment activates when you break a spawner, using the level on the pickaxe.

---

#### Soulfire

**Max Level:** 10
**Allowed On Mobs:** Yes
**Enchant Id:** `cartographer_custom_enchantments:passive/soulfire`

Hitting an entity for the first time with any damage will create a wisp that attacks the nearest 4 entities after a short delay. Additional levels increase projectile damage. (Soulfire can reoccur on a mob after 15 seconds.) Soulfire cannot target players through blocks.

Soulfire deals (20% hit damage per level / 3) damage, whichever is higher.

Damage from Soulfire and Eruption cannot activate Soulfire.

When equipped by mobs, Soulfire wisps will instead launch Blaze fireballs at nearby players. The number of fireballs launched is (2 + level).

When placed on a pickaxe, this enchantment activates when you begin to break a spawner, using the level on the pickaxe.

---

#### Starfall

**Max Level:** 10
**Allowed On Mobs:** Yes
**Enchant Id:** `cartographer_custom_enchantments:passive/starfall`

Attacking an entity has a chance to create a meteor projectile that will land near the attacked entity. The meteor deals damage based the attacking weapon when it lands, and increases with enchantment level.

Starfall deals (15% hit damage per level / 3 per level) damage, whichever is higher.

When placed on a pickaxe, this enchantment activates when you begin to break a spawner, using the level on the pickaxe.

---

#### Storm

**Max Level:** 10
**Allowed On Mobs:** Yes
**Enchant Id:** `cartographer_custom_enchantments:passive/storm`

Moving and attacking charges up Storm. When fully charged, your next attack will unleash a storm that deals damage based on your attacking weapon over time. The storm's duration will be increased by 1.5 seconds per level of Storm. (Lasts for 6 seconds at level 1).

Storms deal (15% hit damage per level / 2) damage, whichever is higher.

When placed on a pickaxe, this enchantment charges when breaking spawners and moving, and will activate when fully charged.

---

#### Surge

**Max Level:** 10
**Allowed On Mobs:** Yes
**Enchant Id:** `cartographer_custom_enchantments:passive/surge`

When you stop sprinting, fire a shockwave in front of where you are looking at, which hits close nearby entities. The shockwave deals (2 * level) damage and knocks entities hit straight upwards.

Mobs have a chance every second to start "sprinting" for a short time, which activates Surge.

---

#### Trailblazer

**Max Level:** 10
**Allowed On Mobs:** Yes
**Enchant Id:** `cartographer_custom_enchantments:passive/trailblazer`

While you are sprinting, create a trail behind you that deals (1 * level) damage to any entity that stands within it. This damage is dealt every second.

Mobs have a chance every second to start "sprinting" for a short time, which activates Trailblazer.

---

#### Vengeance

**Max Level:** 10
**Allowed On Mobs:** Yes
**Enchant Id:** `cartographer_custom_enchantments:passive/vengeance`

When you take direct damage, your next attack within 8 seconds deals an additional (3 * level) damage.

---

</details>

### Passive Other Enchantments

<details>
<summary>(Click for Passive Other Enchants)</summary>

#### Reconstruction

**Max Level:** 20
**Allowed On Mobs:** No
**Enchant Id:** `cartographer_custom_enchantments:passive/reconstruction`

This item has a (15% * level) chance to regain 1 durability every 5 seconds. When chance exceeds 100% / 200%, 1 / 2 durability is restored every 5 seconds, and the percentage leftover is the chance of restoring an additional durability point.

---

#### Soulbound

**Max Level:** 1
**Allowed On Mobs:** No
**Enchant Id:** `cartographer_custom_enchantments:passive/soulbound`

When you die, this item reappears in your inventory when you respawn.

---

#### Spurs

**Max Level:** 1
**Allowed On Mobs:** Yes
**Enchant Id:** `cartographer_custom_enchantments:passive/spurs`

While worn or held, break all nearby cobwebs and other hazardous plants near you.

---

</details>


### Tool Enchantments

<details>
<summary>(Click for Tool Enchants)</summary>

#### Drilling

**Max Level:** 10
**Allowed On Mobs:** No
**Enchant Id:** `cartographer_custom_enchantments:tool/drilling`

When you begin to break a block with this tool, it has a (5% * level) chance of being instantly destroyed. Then Drilling can be used again once you have broken a block.

---

#### Excavator

**Max Level:** 1
**Allowed On Mobs:** No
**Enchant Id:** `cartographer_custom_enchantments:tool/excavator`

When you break an ore block or spawner with this tool, all neighboring identical blocks are also broken. The list of blocks that are affected by Excavator is defined by the tag `sensitive_to_excavator.json`. When given to a mob, it will instead break blocks in a 3x3x3, aiming the breaking at a target player within 6 blocks.

---

#### Lightborn

**Max Level:** 1
**Allowed On Mobs:** No
**Enchant Id:** `cartographer_custom_enchantments:tool/lightborn`

When you left click a block with this tool, place a torch from your inventory on the block clicked.

---

#### Multitool

**Max Level:** 1
**Allowed On Mobs:** No
**Enchant Id:** `cartographer_custom_enchantments:tool/multitool`

This tool can break blocks from other tool categories at 75% effectiveness.

---

</details>

### General Weapon Damage Enchantments

<details>
<summary>(Click for Weapon Damage Enchants)</summary>

#### Chaotic

**Max Level:** 10
**Allowed On Mobs:** Yes
**Enchant Id:** `cartographer_custom_enchantments:weapon/damage/general/chaotic`

This weapon deals (0.5 to 2) extra damage for the first level, then (0.25 to 1) extra damage for every additional level.

---

#### Concentration

**Max Level:** 10
**Allowed On Mobs:** Yes
**Enchant Id:** `cartographer_custom_enchantments:weapon/damage/general/concentration`

This weapon deals (2 * level) extra damage if the attack is released at the precise time it is ready. (For melee weapons this is when your cooldown finishes, and for ranged weapons this is when the drawing animation finishes).

This enchantment does not work on mobs.

---

#### Duelist

**Max Level:** 10
**Allowed On Mobs:** No
**Enchant Id:** `cartographer_custom_enchantments:weapon/damage/general/duelist`

This weapon deals (2 * level) extra damage if the attack hits a humanoid entity.

---

#### First Strike

**Max Level:** 10
**Allowed On Mobs:** Yes
**Enchant Id:** `cartographer_custom_enchantments:weapon/damage/general/first_strike`

This weapon deals (2 * level) extra damage if it has not yet damaged this entity. This effect resets after 3 seconds.

---

#### Focus

**Max Level:** 10
**Allowed On Mobs:** Yes
**Enchant Id:** `cartographer_custom_enchantments:weapon/damage/general/focus`

Gain a stack of Focus for each enemy hit with this weapon, up to a max of 4. Gain (0.5 * level) extra damage per stack of Focus on Focus weapons.

---

#### Follow Up

**Max Level:** 10
**Allowed On Mobs:** Yes
**Enchant Id:** `cartographer_custom_enchantments:weapon/damage/general/follow_up`

This weapon deals (2 * level) extra damage if the entity was attacked in the last 3 seconds by a Follow Up weapon.

---

#### Hex Eater

**Max Level:** 10
**Allowed On Mobs:** Yes
**Enchant Id:** `cartographer_custom_enchantments:weapon/damage/general/hex_eater`

This weapon deals (2 * level) extra damage if the target has 2 or more debuffs or other negative conditions.

---

#### Hunter

**Max Level:** 10
**Allowed On Mobs:** No
**Enchant Id:** `cartographer_custom_enchantments:weapon/damage/general/hunter`

This weapon deals (2 * level) extra damage if the attack hits a non-humanoid entity.

---

</details>

### Melee Weapon Damage Enchantments

<details>
<summary>(Click for Melee Weapon Damage Enchants)</summary>

#### Leverage

**Max Level:** 10
**Allowed On Mobs:** No
**Enchant Id:** `cartographer_custom_enchantments:weapon/damage/melee/leverage`

This weapon deals (2 * level) extra damage if the attack was a critical hit.

---

#### Rushdown

**Max Level:** 10
**Allowed On Mobs:** No
**Enchant Id:** `cartographer_custom_enchantments:weapon/damage/melee/rushdown`

This weapon deals (2 * level) extra damage if the attack was a sprint hit.

---

</details>

### Ranged Weapon Damage Enchantments

<details>
<summary>(Click for Ranged Weapon Damage Enchants)</summary>

#### Overcharge

**Max Level:** 10
**Allowed On Mobs:** No
**Enchant Id:** `cartographer_custom_enchantments:weapon/damage/ranged/overcharge`

This weapon deals (2 * level) extra damage if ranged weapon is drawn for an extra second.

---

#### Point Blank

**Max Level:** 10
**Allowed On Mobs:** Yes
**Enchant Id:** `cartographer_custom_enchantments:weapon/damage/ranged/point_blank`

This weapon deals (2 * level) extra damage if the target is within 8 blocks.

---

#### Sharpshot

**Max Level:** 10
**Allowed On Mobs:** Yes
**Enchant Id:** `cartographer_custom_enchantments:weapon/damage/ranged/sharpshot`

This weapon deals (2 * level) extra damage if the target is further than 12 blocks away.

---

</details>

### Unique Weapon General Enchantments

<details>
<summary>(Click for Unique Weapon General Enchants)</summary>

#### Explosive

**Max Level:** 10
**Allowed On Mobs:** Yes
**Enchant Id:** `cartographer_custom_enchantments:weapon/unique/general/explosive`

Attacks from this weapon create a small explosion where they occur. The explosion deals damage based off the weapon and based off the level of the enchantment. Additionally the size of the explosion increases per level of enchantment.

---

#### Pulling

**Max Level:** 10
**Allowed On Mobs:** Yes
**Enchant Id:** `cartographer_custom_enchantments:weapon/unique/general/pulling`

Attacks from this weapon pull the target towards the user. The pull strength is equivalent to Knockback's push strength per level. [(3 * level) blocks]

---

#### Recoil

**Max Level:** 10
**Allowed On Mobs:** Yes
**Enchant Id:** `cartographer_custom_enchantments:weapon/unique/general/recoil`

Attacks from this weapon knock the user back away from the direction they are looking. The strength of knockback is based on the level of enchantment, averaging at (1 * level) blocks of distance.

The tag `recoil_block:1b` can be added to the item's custom data to allow a pickaxe or any tool to activate Recoil when you left click a block.

---

#### Repulsion

**Max Level:** 10
**Allowed On Mobs:** Yes
**Enchant Id:** `cartographer_custom_enchantments:weapon/unique/general/repulsion`

When using a melee weapon or charging an ranged item, create a blast around you that deals (2 * level) damage.

This also activates when using any enchant that charges/channels the item, such as Riposte.

---

</details>

### Unique Weapon Melee Enchantments

<details>
<summary>(Click for Unique Weapon Melee Enchants)</summary>

#### Ambushing

**Max Level:** 10
**Allowed On Mobs:** Yes
**Enchant Id:** `cartographer_custom_enchantments:weapon/unique/melee/ambushing`

Holding right click with this melee weapon will charge a teleport. Releasing will teleport the player in front of a mob that they are aiming at with a quick animation. The mob must be within 24 blocks to teleport, and must be actively aimed at.

The enchantment will go on cooldown for [24 - (2 * level)] seconds when used.

Mobs will occasionally use this enchantment when not close to the player. They will warp to their target with a short animation, dealing damage in an area around them when they arrive. The cooldown on mobs starts at 28 seconds base rather than 24.

Additionally, the item can be given the following tags to modify its behavior:

`ambushing_spawner:1b` Use this instead to aim at spawners, rather than mobs.

---

#### Cleaving

**Max Level:** 1
**Allowed On Mobs:** Yes
**Enchant Id:** `cartographer_custom_enchantments:weapon/unique/melee/cleaving`

Attacks from this weapon deal damage in an area in front of the user. The damage dealt to other entities is 80% of the weapon's attack damage.

When used by a mob, this will create a cleaving custom attack that replaces normal mob attack behavior. The damage of the attack is equal to the mob's attack damage attribute.

---

#### Lunging

**Max Level:** 10
**Allowed On Mobs:** Yes
**Enchant Id:** `cartographer_custom_enchantments:weapon/unique/melee/lunging`

Holding right click with this melee weapon will charge a lunge. Releasing will launch the player in the direction they are looking, dealing 50% of the weapon's attack damage attribute to any mob they pass through. While lunging, players are immune to taking damage.

The enchantment will launch the user (2 * level) blocks forward, approximately.

Mobs will occasionally use this enchantment when far enough away from the player. They can be attacked during the lunge and will only deal contact damage.

---

#### Quick Strike

**Max Level:** 10
**Allowed On Mobs:** No
**Enchant Id:** `cartographer_custom_enchantments:weapon/unique/melee/quick_strike`

When this weapon attacks and deals damage, this weapon gains instant attack speed for the next (1 * level) hits.

These hits can be used for up to (level + 1) seconds.

When Quick Strike is used, it goes on cooldown for (level + 11) seconds, starting at the same time as the instant attack speed.

---

#### Riposte

**Max Level:** 10
**Allowed On Mobs:** Yes
**Enchant Id:** `cartographer_custom_enchantments:weapon/unique/melee/riposte`

Holding right click with this melee weapon will block for up to 2 seconds. Blocking reduces damage taken by 40%, and reflects damage based on the melee weapon's attack damage attribute back at an attacker.

Mobs will occasionally use this enchantment to block damage briefly after taking damage. This behavior can be modified with two tags:

`ca.riposte_first_hit` - Riposte will always trigger after the first direct hit to this mob.

`ca.riposte_half_health` - Riposte will always trigger when the mob has lost 50% of its Max Health.

After using the enchantment this way once, mobs with these tags will lose the tag, and use the enchantment as normal.

---

#### Slamming

**Max Level:** 1
**Allowed On Mobs:** Yes
**Enchant Id:** `cartographer_custom_enchantments:weapon/unique/melee/slamming`

Critical Attacks from this weapon deal damage in an area around the target. The damage dealt to other entities is 80% of the weapon's attack damage.

When used by a mob, this will create a slamming custom attack that replaces normal mob attack behavior. The damage of the attack is equal to the mob's attack damage attribute.

---

#### Throwable

**Max Level:** 10
**Allowed On Mobs:** Yes
**Enchant Id:** `cartographer_custom_enchantments:weapon/unique/melee/throwable`

Holding right click with this melee weapon aims the weapon, after which releasing it will throw a copy of the weapon in the direction you are aiming. The weapon deals damage equal to its attack damage attribute or ranged damage attribute, whichever is higher. Throwable weapons will trigger applicable Ranged Enchantments on the weapon when thrown, and will not trigger applicable melee exclusive enchantments when thrown.

When Throwable is combined with Loyalty, it will return to the player, dealing damage to entities on the return trip.

Throwable has a cooldown of 11 seconds, reduced by (1 * level) seconds. The cooldown cannot be less than 1 second.

Mobs will occasionally throw a Throwable item if provided one in their main hand.

Throwable has the following custom data tags:

`throwable_item_model` - formatted like a vanilla item model component. This is the item model that will displayed on the thrown projectile. Otherwise it defaults to the base item model.

---

#### Thrusting

**Max Level:** 1
**Allowed On Mobs:** Yes
**Enchant Id:** `cartographer_custom_enchantments:weapon/unique/melee/thrusting`

Sprint Attacks from this weapon deal damage in a narrow line in front of the user. The damage dealt to other entities is 80% of the weapon's attack damage.

When used by a mob, this will create a thrusting custom attack that replaces normal mob attack behavior. The damage of the attack is equal to the mob's attack damage attribute.

---

</details>

### Unique Weapon Ranged Enchantments

<details>
<summary>(Click for Unique Weapon Ranged Enchants)</summary>

#### Barbed

**Max Level:** 10
**Allowed On Mobs:** Yes
**Enchant Id:** `cartographer_custom_enchantments:weapon/unique/ranged/barbed`

Projectiles from this ranged weapon stick into enemies when hit. When projectiles are stuck, the victim takes (1 * level) damage every 2 blocks they move. Additional projectiles give 50% of the moving damage of the first. Melee attacks knock out 1 projectile per hit.

---

#### Barrage

**Max Level:** 10
**Allowed On Mobs:** Yes
**Enchant Id:** `cartographer_custom_enchantments:weapon/unique/ranged/barrage`

When this weapon creates a projectile, it creates an additional (1 * level) projectiles shortly after. The additional projectiles cannot be picked up and mimic the original projectile. They travel in identical path and direction to the original projectile.

---

#### Collapse

**Max Level:** 1
**Allowed On Mobs:** Yes
**Enchant Id:** `cartographer_custom_enchantments:weapon/unique/ranged/collapse`

Projectiles from this ranged weapon that hit blocks will attempt to break them. By default, a block takes 3 seconds to break. The time is improved by Efficiency, and other tool based enchantments can apply. Spawners take twice the time to break as other blocks.

---

#### Correction

**Max Level:** 1
**Allowed On Mobs:** Yes
**Enchant Id:** `cartographer_custom_enchantments:weapon/unique/ranged/correction`

Projectiles from this ranged weapon will redirect towards entities that are within 7 blocks of them. From a player, projectiles auto direct towards hostile mobs. From a hostile mob, projectiles auto direct towards players.

---

#### Dodgeroll

**Max Level:** 1
**Allowed On Mobs:** Yes
**Enchant Id:** `cartographer_custom_enchantments:weapon/unique/ranged/dodgeroll`

When charging this ranged weapon, the user will dash in the direction they were moving.

This also activates when using any enchant that charges/channels the item, such as Riposte.

When on mobs, the mob will dash in the direction it is moving every 5 seconds.

---

#### Fleetfoot

**Max Level:** 1
**Allowed On Mobs:** Yes
**Enchant Id:** `cartographer_custom_enchantments:weapon/unique/ranged/fleetfoot`

When charging this ranged weapon, shield, or other usable item, your movement speed is reduced by 10% less per level.
---

#### Grappling

**Max Level:** 10
**Allowed On Mobs:** Yes
**Enchant Id:** `cartographer_custom_enchantments:weapon/unique/ranged/grappling`

Projectiles from this ranged weapon will launcher the user towards them when they land. The launch power is based on the level of Grappling.

---

#### Ricochet

**Max Level:** 10
**Allowed On Mobs:** Yes
**Enchant Id:** `cartographer_custom_enchantments:weapon/unique/ranged/ricochet`

Projectiles from this ranged weapon will bounce off blocks (1 * level) times.

---

#### Ripper

**Max Level:** 10
**Allowed On Mobs:** Yes
**Enchant Id:** `cartographer_custom_enchantments:weapon/unique/ranged/ripper`

Projectiles from this ranged weapon stick into enemies when hit. Melee attacks deal an extra (2 * level) damage per projectile, knocking out 1 projectile per hit. Additional projectiles give 50% of the melee damage of the first.

---

#### Shrapnel

**Max Level:** 10
**Allowed On Mobs:** Yes
**Enchant Id:** `cartographer_custom_enchantments:weapon/unique/ranged/shrapnel`

Projectiles from this ranged weapon that hit enemies will burst into shrapnel. Shrapnel creates 3 hitscan bullets that fire in a cone behind the entity, dealing 50% of the weapon's total ranged damage. Each additional level of Shrapnel adds 2 more bullets, widening the cone.

---

</details>

### Other Enchantments

<details>
<summary>(Click for Other Enchants)</summary>

#### Auto Charge

**Max Level:** 1
**Allowed On Mobs:** No
**Enchant Id:** `cartographer_custom_enchantments:weapon/unique/other/auto_charge`

This Crossbow or Consumable reloads automatically after 10 seconds.

The following tags can be applied for additional control in the custom data component.

`auto_charge_seconds` - Sets the number of seconds this item takes to reload.

`auto_charge_arrows_per_reload` - Sets the number of arrows this Crossbow regains from Auto Charge (only works with Repeating)

`auto_charge_uses_per_reload` - Sets the number of uses this consumable regains from Auto Charge (only works with Consumable Items)

---

#### Infinity

**Max Level:** 1
**Allowed On Mobs:** Yes - Crossbows Only
**Enchant Id:** `minecraft:infinity`

Additionally, including its standard behavior, Infinity will make any consumable item or block an infinite item.

These are the following valid items:
- Any Block
- Any Food or Consumable Item
- Snowballs, Eggs, Ender Pearls, Bottles of Enchanting
- Potions, Splash Potions, Lingering Potions
- Wind Charges
- Ominous Bottles

---

#### Repeating

**Max Level:** 50
**Allowed On Mobs:** Yes - Crossbows Only
**Enchant Id:** `cartographer_custom_enchantments:weapon/unique/other/repeating`

This Crossbow or Consumable can store extra arrows or charges, and uses them in succession before needing to reload or breaking.

When on a Crossbow, reloading will add one arrow to the chamber every 0.25 seconds, up to (1 * level) additional arrows.
Sneak Left Clicking the ground on a partially loaded Repeating Crossbow will load 1 arrow from your inventory into the crossbow.

The following tags can be applied for additional control in the custom data component.

`repeating_no_partial_reload:1b` - Disables Partial Reloading

`repeating_load_tick_time` - Sets the number of ticks between arrow reloads on this crossbow - defaults to 5

`repeating_arrows_per_reload` - Sets the number of arrows reloaded in a single click - defaults to 1

`repeating_arrows_per_partial_reload` - Sets the number of arrows reloaded in a partial reload - defaults to 1


---

#### Scavenger

**Max Level:** 1
**Allowed On Mobs:** No
**Enchant Id:** `cartographer_custom_enchantments:weapon/unique/other/scavenger`

This Crossbow or Consumable reloads automatically after 1 kill.

The following tags can be applied for additional control in the custom data component.

`scavenger_kills` - Sets the number of kills this item takes to reload.

`scavenger_arrows_per_reload` - Sets the number of arrows this Crossbow regains from Scavenger (only works with Repeating)

`scavenger_uses_per_reload` - Sets the number of uses this consumable regains from Scavenger (only works with Consumable Items)


---

</details>

### Curses

<details>
<summary>(Click for Curse Enchants)</summary>

#### Clumsiness

**Max Level:** 10
**Allowed On Mobs:** Yes
**Enchant Id:** `cartographer_custom_enchantments:curse/clumsiness`

The user takes (1 * level) additional damage when falling. Additionally, the user cannot sneak on the edge of blocks without falling off.

---

#### Corruption

**Max Level:** 2
**Allowed On Mobs:** Yes
**Enchant Id:** `cartographer_custom_enchantments:curse/corruption`

The item's enchantments are disabled when the user is suffering from a status condition. At level 2, all item stats are disabled instead.

---

#### Crippling

**Max Level:** 2
**Allowed On Mobs:** Yes
**Enchant Id:** `cartographer_custom_enchantments:curse/crippling`

The item's enchantments are disabled for 4 seconds when the user takes direct damage from an entity. At level 2, all item stats are disabled instead.

---

#### Crumbling

**Max Level:** 10
**Allowed On Mobs:** No
**Enchant Id:** `cartographer_custom_enchantments:curse/crumbling`

The item has a 5% chance per level to lose 1 durability every 5 seconds. This effect stops when the item has less than 10% max durability.

---

#### Encumbering

**Max Level:** 1
**Allowed On Mobs:** No
**Enchant Id:** `cartographer_custom_enchantments:curse/encumbering`

This melee weapon deals normal damage on critical hits.

---

#### Gluttony

**Max Level:** 10
**Allowed On Mobs:** No
**Enchant Id:** `cartographer_custom_enchantments:curse/gluttony`

The item drains (1 * level) hunger/saturation from the user each time it is used. For tools, using is whenever durability is lost. For consumables, using is when the item is consumed.

---

#### Haunting

**Max Level:** 1
**Allowed On Mobs:** Yes
**Enchant Id:** `cartographer_custom_enchantments:curse/haunting`

When the holder dies, the item drops on death as an entity that attacks players. The item can be retrieved by slaying the entity.

Haunting has tags that alter the behavior of the enchantment. These can be added to its custom data:

`haunt_vanish:1b` - When added to the item, the item receives Vanishing when it becomes an entity, and can no longer be retrieved.

---

#### Heaviness

**Max Level:** 10
**Allowed On Mobs:** Yes
**Enchant Id:** `cartographer_custom_enchantments:curse/heaviness`

Crossbows with Heaviness take (0.5 * level) additional seconds to load.

---

#### Instability

**Max Level:** 1
**Allowed On Mobs:** Yes
**Enchant Id:** `cartographer_custom_enchantments:curse/instability`

The damage type the wearer takes from direct entities is changed from their original types to Melee Damage, Projectile Damage, Explosion Damage, and then Fall Damage. When the wearer takes damage from an entity, Instability rotates the damage type to the next in the list, looping back around when at the end of it.

*Instability specifically only affects other damage resistance enchantments or curses added in Cartographer or vanilla enchantments. It also will not interfere with environmental damage. As an example, Feather Falling will block mob damage if it is the current Instability damage type. Curse of Clumsiness will also increase the damage players take from that hit.*

---

#### Jamming

**Max Level:** 1
**Allowed On Mobs:** Yes
**Enchant Id:** `cartographer_custom_enchantments:curse/jamming`

Crossbows with Jamming cannot be loaded without Auto Charge or Scavenger.

---

#### Melee Fragility

**Max Level:** 10
**Allowed On Mobs:** Yes
**Enchant Id:** `cartographer_custom_enchantments:curse/melee_fragility`

When the wearer receives Melee damage, they will take (1 * level) Melee damage as a separate instance of damage, bypassing invulnerability frames.

---

#### Pride

**Max Level:** 2
**Allowed On Mobs:** Yes
**Enchant Id:** `cartographer_custom_enchantments:curse/pride`

When the wearer is using more than 1 item with this Curse, both items will disable their enchantments. At level 2, both items will disable all stats instead.

---

#### Projectile Fragility

**Max Level:** 10
**Allowed On Mobs:** Yes
**Enchant Id:** `cartographer_custom_enchantments:curse/projectile_fragility`

When the wearer receives Projectile damage, they will take (1 * level) Projectile damage as a separate instance of damage, bypassing invulnerability frames.

---

#### Regret

**Max Level:** 10
**Allowed On Mobs:** Yes
**Enchant Id:** `cartographer_custom_enchantments:curse/regret`

The item deals an instance of (1 * level) damage a short time after it is used. For tools, using is whenever durability is lost. For consumables, using is when the item is consumed.

This enchantment does not work on mobs.

---

#### Shattering

**Max Level:** 1
**Allowed On Mobs:** No
**Enchant Id:** `cartographer_custom_enchantments:curse/shattering`

When the holder dies, the item loses 33% of its remaining durability.

---

#### Two Handed

**Max Level:** 2
**Allowed On Mobs:** Yes
**Enchant Id:** `cartographer_custom_enchantments:curse/two_handed`

When the holder is holding an item with two handed and an item in their other hand slot, the Two Handed item will disable all of its enchantments. At level 2, all stats are disabled instead.

---

</details>