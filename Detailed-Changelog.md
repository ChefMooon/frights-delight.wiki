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