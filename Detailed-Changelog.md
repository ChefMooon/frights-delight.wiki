## V1.1.0

This is a preview of upcoming changes, the changes are not final and may change for release.

This version features a file restructure to match more closely to the Original Farmer’s Delight and is rewritten using Parchment mappings to allow for better multi-platform compatibility. 

A Forge version will be released with this update.

### Added

- Soul Berry Bush Natural Spawning
- Configuration
- Food items now compostable
- Villager and Wandering Trader Trades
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
- Added Fright’s Delight Items/Blocks tags
    - Minecraft
        - minecraft:sword_efficient, minecraft:mineable/axe, minecraft:fall_damage_resetting
    - Create: Craft’s and Additions
        - plant_foods

### Changed

- Punch Bowl’s drops changed loot table (can be adjusted with datapacks)
- Soul Berry Loot Table adjusted (more rare)
- Effects Updated
    - Overlay’s Added
    - These are applied over the food bar while the effect is active
    - overlays are meant to give priority to FD overlays
        - Undead Hunger
        - Fortified Mind
        - Slime Walk
        - Cobwebbed
        - Infected
    - Slime Walk
        - New custom subtitle
- Soul and Wither Berry Bush
    - Using Bone Meal the bush can grow without required light level and growCondition
    - Checks for growthCondition on place instead of first random tick
    - Wither Berry bush will only display smoke if required brightness is met, previously only used the growthCondition
- Effects, Effect durations, and the chance to be applied have been adjusted on most items. Now following a set of rules, detailed changes [here](https://github.com/ChefMooon/frights-delight/wiki/Item-Details).

### Depecrated

- 

### Removed

- 

### Fixed

- 
- Slime soup Comfort duration matches other soup
- Cookies now consumed “fast” same as other cookies
- Soul/Wither Berry Punch Effect Duration 30s -> 3min

### Security

- 




### Notes

- 

## V1.0.4

### Fixed:

- Slime-Apple not finishing in cooking pot (Only [Deprecated] Farmer’s Delight Fabric)

## V1.0.3

### Added:

- Russian translation added (Tkhakiro)

### Fixed:

- Slime, Spider Eye, and Rotten Flesh soup recipe tags fixed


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