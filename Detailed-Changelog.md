## V1.2.3 (Planned)

This version will add/update some language files, as well as fix any bugs.

Planning to update the following language files:
- ru_ru  
- uk_ua  
- zh_cn

***

## V1.2.2

### 1.20.1 & 1.21.1

Release for Minecraft 1.21.1!

### Added

- Punch Bowl Dispenser Interaction
  - Punch can be added from a dispenser

### Changed

- Made more food items compostable
  - Slime-Apple, Wither Berry Cookie, Slime-Apple Cookie, Slimeball Cookie, Cobweb Cookie, Ghast Tear Cookie
- Origin's tags updated
  - added to "meat"
    - Slimeball Kebab, Slime-Apple Kebab, Slimeball Cookie, Slime-Apple Cookie, Slimeball Soup,
      Slime-Apple Soup, Slime-Apple Cider
  - added to "ignores_diet"
    - Ghast Tear Kebab, Cobweb Kebab, Ghast Tear Cookie, Cobweb Cookie, Ghast Tear Soup, Cobweb Soup,
      Ghast Tear Soup, Cobweb Punch
- Soul Berries chance to spawn bastion chests adjusted

### Fixed(1.21.1)

- Cooking and Cutting recipes and recipe advancements have been moved to the correct folder
  - This may cause players that update from 1.20.1 -> 1.21.1 to unlock the recipe advancements again

### Fixed(1.20.1 - Forge Only)
- Soul & Wither Berry Bushes can no longer be planted on dirt and farmland

***

## V1.2.1

Bug fix!

### Changed

- Minor ru_ru translation update

### Fixed

- Fix server crash on Soul Berry Bush Generation

***

## V1.2.0
Spooky season snuck up, and so did the new content!

### Added

- Config Options
  - Punch Bowl Bubble Particles
  - Punch Consume Sound
  - Punch Consume Chance
- Items
  - Ingredients
    - Bone Shard
  - Food Items
    - Cookie → Wither Berry Cookie, Slimeball Cookie, Slime-Apple Cookie, Cobweb Cookie, Ghast Tear Cookie
    - Soup → Soul Berry Soup, Wither Berry Soup, Cobweb Soup, Ghast Tear Soup, Slime-Apple Soup
    - Punch → Rotten Flesh Punch, Cobweb Punch
    - Punch Bowl -> Rotten Flesh Punch Bowl, Cobweb Punch Bowl
    - Bone Kebab → Rotten Flesh Kebab, Spider Eye Kebab, Soul Berry Kebab, Wither Berry Kebab, Slime-Apple Kebab, Slimeball Kebab, Ghast Tear Kebab
- Blocks
  - Unique particles for each Punch Bowl
- Entity
  - Bone Shard Entity
    - Can be thrown when right-clicked and shot out of dispensers
- Advancements
  - New Advancements for Bone Shard
  - New Items added to advancements
- Added Items to the following tags
- supplementaries:cookies
  - Wither Berry Cookie
  - Slime-Apple Cookie
  - Slimeball Cookie
  - Cobweb Cookie
  - Ghast Tear Cookie
- dehydration:hydrating_drinks
  - Rotten Flesh Punch
  - Cobweb Punch
- dehydration:hydrating_stew
  - Slime-Apple Soup
  - Cobweb Soup
  - Ghast Tear Soup
  - Soul Berry Soup
  - Wither Berry Soup
- origins:meat
  - Rotten Flesh Bone Kebab
  - Spider Eye Bone Kebab
  - Rotten Flesh Soup
  - Spider Eye Soup
  - Rotten Flesh Punch
  - Spider Eye Punch

### Changed

- Punch Bowls no longer stack (apologies, consistent with other food/drink blocks)
- Undead Kebab
  - Phantom Membrane replaced with Ghast Tear
    - Added Chills effect 65% chance
    - Replaced Stick with Bone Shard
    - Texture Updated
- Monster Mash
  - Phantom Membrane replaced with Ghast Tear
  - Added Chills effect 50% chance
  - Texture Updated
- Web On Stick
  - Replaced Stick with Bone Shard
  - Renamed to Cobweb Kebab
  - Texture Updated
- Updated Textures
  - Soul Berry, Wither Berry
  - Rotten Flesh Cookie, Spider Eye Cookie, Soul Berry Cookie
  - Rotten Flesh Soup, Spider Eye Soup, Slimeball Soup
  - Spider Eye Punch, Slime-Apple Cider, Ghast Tear Punch, Soul Berry Punch, Wither Berry Punch
  - Spider Eye Punch Bowl Block, Slime-Apple Cider Bowl Block, Ghast Tear Punch Bowl Block, Soul Berry Punch Bowl Block, Wither Berry Punch Bowl Block
- Updated Advancement "Almost Edible"
  - Now triggers when any plate, bowl, or drink food item is picked up

### Fixed

- Wandering Trader trade xp and maxTrades corrected
- Chance of sound while consuming Punch now works properly
- Missing Recipe Advancement
  - Undead Kebab

### Translation Information

- **Updated**
    - frightsdelight.subtitles.block_drinkable_feast.bubble → frightsdelight.subtitles.block_drinkable_feast_slimeapple.bubble
- **New**
    - A good amount, see language files [here](). They have been updated with the missing entries.

***

## V1.1.0
This version will add/update some language files, as well as fix any bugs.

Planning to add the following language files pending some updates

ru_ru

***

## V1.1.0-beta-1

This is a preview of upcoming changes, the changes are not final and may changed for release.

This version features a file restructure to match more closely to the Original Farmer’s Delight and is rewritten using Parchment mappings to allow for better multi-platform compatibility. 

A Forge version will be released with this update.

### Added

- Soul Berry Bush Natural Spawning
    - Spawning on Soul Sand/Soil they are rare, but best found in Soul Sand Valley’s
    - Spawning chance, whitelisted/allowed and blacklisted/denied biomes can also be configured(details here)
    - Fabric
        - chance configuration: data/frightsdelight/worldgen/placed_feature
        - see: data/frightsdelight/tags/worldgen/biome
        - whitelist: #minecraft:is_nether
        - blacklist: #minecraft:is_overworld
    - Forge
        - chance configuration: data/frightsdelight/worldgen/placed_feature
        - see: data/frightsdelight/forge/biome_modifier
        - allowed_biomes: #minecraft:is_nether
        - denied_biomes: #minecraft:is_overworld
- Configuration
- Implemented Presence Footsteps Support with Built-in Resource Pack (must be enabled)
- Some food items are now compostable
- Villager and Wandering Trader Trades
    - Wandering Trader
        - 1 Emerald for 1 Soul Berry
    - Butcher (Level 3)
        - 10 Soul Berries for 1 Emerald
        - 10 Wither Berries for 2 Emeralds
- Recipe Viewer Integrations
    - Just Enough Items, Just Enough Effect Descriptions
    - EMI, EMIffect
- WTHIT/WAILA Integration
    - Soul and Wither Berry Bushes
        - Growth Progress
        - Growth Requirement
        - Transform Requirement (Soul Berry)
            - Only visible at max age
    - Punch Bowls
        - Servings
- Food Item Tooltip Effect Chance added (configurable)
    - Item's now show the chance the effect will be applied upon consumption
- Added Fright’s Delight Items/Blocks tags
    - Minecraft
        - minecraft:sword_efficient, minecraft:mineable/axe, minecraft:fall_damage_resetting
    - Create: Craft’s and Additions
        - plant_foods
- Added uk_ua translation (Thank you unroman!)

### Changed

- Punch Bowl’s drops changed loot table (can be adjusted with datapacks)
- Soul Berry Loot Table adjusted (more rare)
- Effects Updated
    - Overlay’s Added to all Effects
        - These are applied over the food bar while the effect is active
        - They can be individually enabled/disabled in the configuration
        - Farmer’s Delight overlays will always display if present
    - Undead Hunger
        - Removed Zombie Reinforcement effect
    - Slime Walk
        - New custom subtitle
- Effects, Effect durations, and the chance to be applied has been adjusted on most items. Now following a set of rules, detailed changes [here](https://github.com/ChefMooon/frights-delight/wiki/Item-Details).
- Soul and Wither Berry Bush
    - When using Bone Meal the light requirement is ignored, however the block requirement is still needed
    - Checks for growCondition on place instead of first random tick
    - Wither Berry bush will only display smoke if required brightness and growCondition are met, previously only used the growCondition
- Updated zh_cn translation (Thank you QiuShui!)

***

### Fixed

- Cookies now consumed “fast” same as other cookies

***

## V1.0.4

### Fixed:

- Slime-Apple not finishing in cooking pot (Only [Deprecated] Farmer’s Delight Fabric)

***

## V1.0.3

### Added:

- Russian translation added (Tkhakiro)

### Fixed:

- Slime, Spider Eye, and Rotten Flesh soup recipe tags fixed

***

## V1.0.2

### Added:

- Now compatible with [Farmer's Delight Refabricated](https://modrinth.com/mod/farmers-delight-refabricated)
    - Farmers Delight Refabricated V2.0.10 and above
- zh_cn translation (Qui_Shui)
- Mod Compatibility
    - Dehydration: hydrating_drinks, hydrating_stew
    - Origins: origins_meat

### Changed:

- Update delight_version 1.4.3
- Punchbowls
    - Drinks can now be added back
    - Stack size 1(same as feast’s)
- Monster Mash recipe: added spider eye to make it different from Undead Kebab
    - 1x Rotten Flesh, 1x Phantom Membrane, 2x Spider Eye, 1x Bowl (Container) (Cooking Pot - Bowl) → 1x Monster Mash

### Fixed:

- Missing block translation added
    - Soul Berry Bush, Wither Berry Bush