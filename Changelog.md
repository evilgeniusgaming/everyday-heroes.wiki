# Everyday Heroes System
## [0.5.1]
- [#231]: NPC sheets with reload weapons should now render properly
- System updates should work properly again

## [0.5.0]
- [#76]: Actors can now have multiple places in initiative
- [#90], [#177]: Active effects interface will now display information on targeted field, validate user input, and support custom inputs where required
- [#92]: New `[[/damage]]` enricher has been added
- [#149]: Dropped support for v10
- [#150]: Active effects targeting formulas now have custom handling for more intuitive behavior
- [#186]: Weapon modes should now display icon when no type is selected
- [#189]: Initiative configuration interface allows for easy customization of bonus and turn counts
- [#190]: Rolling API has been updated to better support multiple rolls
- [#191]: Token image should now match portrait image on creation of new actor
- [#193]: Initiative should now take minimum ability check proficiency into account
- [#194]: Missing NPCs and equipment from Quickstart Guide added
- [#208]: Resources can now count up from zero, rather than down from max
- [#210]: Quickstart Guide content now uses new damage enricher
- [#211], [#212]: Backported `@Embed` enricher from Foundry v12
- [#213]: Compendiums are now grouped into folders & so are their contents
- [#214]: `@FallbackUUID` enricher should now work with embedded documents
- [#215]: Sleuth and Mastermind multiclassing feats should now adjust resources properly
- [#216]: Created new save & skill enricher format
- [#219]: Resource die counts can now be defined using formulas
- [#220]: Abilities will now display source value in editing mode
- [#221]: Module subtypes should now be able to define categories
- [#224]: Weapons can now require multiple actions to reload
- [#225]: Critical hit thresholds on weapons & ammunition can now use formulas
- [#226]: Defense ability should now be overridable using `system.overrides.ability.defense`
- [#227]: Feat categories can now specify whether they are major, minor, or either
- [#229]: Compendium ordering should now properly be stripped for items added through advancement
- [#230]: Attack bonus should no longer be added to weapons twice

## [0.4.9]
- [#222]: Fixed issue with bringing up initiative dialog

## [0.4.8]
- [#209]: Roll configuration dialog can now be replaced on a per-roll basis
- Fixed some bugs with conditions
- Allow `_pre` socket event handlers to cancel document modifications
- Weapon ranges will now have default units
- Modules can now force the titanic scale option to be enabled if required for the module
- Armor can now use the "restricted" property and vehicles can now have the "special" property

## [0.4.7]
- [#202]: Alternate damage types should no longer disappear
- [#203]: Compendium content should be back
- Actor sheets now get base actor type as class on module types
- Flag added for compendiums to customize name displayed in Table of Contents

## [0.4.6]
- [#192]: Hot reload is now supported during development
- [#199]: Skills should not long disappear when moused over in Chrome
- [#200]: Rolls can now be overridden by custom module types
- [#201]: Build process now uses PostCSS to support CSS nesting during development

## [0.4.5]
- [#195]: Plans should no longer show up on details tab of NPC sheets

## [0.4.4]
- [#183]: Max HP should now increase when hit dice denomination is changed through an active effect
- [#184]: Tag inputs will now properly save on items
- [#185]: Long lists of `ItemGrant` advancements on item sheets will now wrap rather than overflowing
- [#187]: NPC weapons that have a chat description but no damage will now display `Hit:` between to hit section and chat message

## [0.4.3]
- [#133]: Driver's link to vehicle will be removed when duplicating driver
- [#176]: Effect icons on conditions will now change when condition icon is changed
- [#179]: Tracking `attributes.defense` in combat tracker will no longer display bad value for heroes
- [#180]: Death saves can be rolled again
- [#181]: Defeated condition will no longer pile up on actor when using the button in the combat tracker
- [#182]: Failing three death saves on heroes or going to 0 hp on NPCs will automatically set defeated status

## [0.4.2]
- [#173]: Status IDs should not be properly added to effects on custom Condition items
- [#174]: Auto-generated condition effects should now have proper names with levels
- [#175]: Newly created Condition items should now auto-generate an effect

## [0.4.1]
- [#171]: Weapons should now display attack & damage buttons
- [#172]: Suppressive fire template should now be placeable in v10

## [0.4.0]
- [#94]: Core status effects have been replaced with system-specific conditions
- [#95]: Conditions can now be added, removed, and viewed on character sheets
- [#96], [#109]: New item type representing conditions added which automatically applies active effects to actor when condition is set
- [#117]: Cinematic actions have been added to NPCs
- [#131], [#132]: Max hit points & movement multiplier fields added to be targeted by active effects
- [#153], [#154]: Issues with item properties on module items & item variants fixed
- [#163], [#164]: Per round and per encounter limited uses added and they now track properly during combat
- [#165]: Convenience controls for adding features to NPCs have been added when in editing mode
- [#166], [#168]: NPC weapons & explosives can now have limited number of uses
- [#167]: Items can now consume uses of another item
- [#169]: Turn/Round/Encounter recovery periods can no longer be used for resource recovery
- [#170]: Weapons added to titanic NPCs will now have their range & reach properly converted

## [0.3.2]
- [#146]: Plan & Trick limit effects changed to "add" to avoid conflict with multi-class feats
- [#144], [#145], [#147]: Adding advancements should no longer trigger a race condition
- [#148]: `ItemGrantFlow` should no longer throw a deprecation warning

## [0.3.1]
- [#40]: Suppressive fire templates can now be easily placed when used
- [#134]: Vehicle damage saves can be rolled from the context menu of damage chat messages
- [#136]: Vehicle Damage table icon is more legible
- [#137]: Weapon modes can be selected once more
- [#138]: "Attempt Medical Care" button in short rest dialog now functions
- [#139]: Scale values once again present in roll data
- [#140]: Dragging unowned character to vehicle should no longer throw permissions error
- [#141]: Skill rolls will properly handle additional roll configuration options
- [#142]: Vehicles will no longer throw error when they roll initiative
- [#143]: Vehicles will now be proper scale upon creation

## [0.3.0]
- [#1]: Vehicle actor types & sheets
- [#93]: Item type for clothing added
- [#97]: Vehicle modifications added
- [#100]: Actors are now grouped into categories in the creation dialog
- [#104]: Hit die denomination can now be changed by active effects
- [#115]: Build tooling rebuilt into the new [Everyday Heroes Command Line Tool](https://github.com/evilgeniusgaming/tools)
- [#116]: Titanic scale option added
- [#118]: NPC weapons use "spaces" for range rather than "feet" on titanic monsters
- [#119]: NPC weapons can now set their activation type (action or bonus action)
- [#121]: Ammunition will no long default to having a -4 denomination modification
- [#122]: Hit dice recovered now properly rounds up instead of down
- [#124]: Rural Family background description now has line break in correct spot
- [#125]: Length units now are properly displayed on item details tab
- [#126]: NPC weapons will now be equipped properly when added
- [#127], [#128]: `DocumentContextField` & `LocalDocumentField` added to improve internal data usability
- [#130]: Active effects on v10 will no longer display "Unknown" source or throw a compatibility warning on v11

## [0.2.5]
- [#114]: Can now perform inventory actions on unlocked sheets

## [0.2.4]
- [#54]: Add initiative roll dialog to allow rolling with advantage or disadvantage
- [#103]: Disable invalid links on locked actor sheets
- [#110]: Advancements will no longer re-applied on character import
- [#111]: Defense bonus will no longer be applied twice in v11
- [#112]: Attack & recharge rolls will no longer be attributed to the wrong actor if a token is selected

## [0.2.3]
- [#105]: Adjust language of `TraitAdvancement` to remove reference to languages
- [#106]: Move `validItemTypes` in advancements into config to support custom module types
- [#107]: Fix bug causing sheets with multiple uncategorized types to fail to not load
- [#108]: Implement custom Table of Contents compendium style for rules

## [0.2.2]
- [#29]: Display plan & trick limit on Hero sheets, add limit data to archetype talents & multiclass feats
- [#74]: Support changing HP on actor sheets using deltas (`-4` will subtract 4 hit points from current value)
- [#87]: Only display relevant classes in list on plan & trick sheets
- [#98]: Add background to default icons & add a bunch of generic icons for weapons, armor, & explosives
- [#99]: Prepare system to support module sub-types in v11
- [#101]: Pass HP changes on actor sheet through `applyDamage` method, support direct changes to `Total DMG`
- [#102]: Add underlines & tooltips to rollable headers on actor sheets

## [0.2.1]
- [#62]: Fix issue with Expect the Unexpected adding to defense bonus, not overriding it
- [#73]: Add alternate ability lists for skills to provide alternatives by features like "Cross Training", "Renaissance Thinking", or "Bad Ass"
- [#77]: Implement compendium categories for v11
- [#78]: Add tooltips to equipment properties with hint on their meanings
- [#84]: Use item icon by default when creating active effects
- [#85]: Don't automatically add ability modifier to Blinding or Stunning weapons
- [#89]: Fix `TraitAdvancement` displaying `Skill Proficiency` rather than `Skill Expertise` when appropriate
- [#88]: Fix bug preventing healing from HP field on token
- [#91]: Fix bug causing NPC HP to reduce to 0 when any damage is applied

## [0.2.0]
- [#24]: Add targeting information to NPC weapons
- [#37]: Add hints to "Aquatic" and "Shot" weapon properties on NPCs
- [#43]: Add support for multiple damage types
- [#50]: Support additional damage groups & display them properly on NPC sheets
- [#56]: Add custom `@FallbackUUID` enricher that will display plain text if link isn't found
- [#58]: Ensure registered items maintain alphabetical order
- [#59]: Improve formatting of damage cards in chat to make damage types & penetration value clear
- [#60]: Improve styling of roll configuration dialogs & update them dynamically when configuration changes are made
- [#61]: Make it so ability can be chosen when rolling a skill check
- [#63]: Fix incorrect temp HP values in "When a plan comes together"
- [#64]: Add ability to associate tags with movements speeds such as "Hover"
- [#65]: Fix broken compendium headers, add manual sorting option
- [#66]: Fix awkward speed reduction displaying "without armor" when the origin is a shield
- [#67]: Add "per turn" feature use period
- [#68]: Fix error with creating weapons directly on NPC sheets
- [#69]: Add ability for damage to ignore armor
- [#70]: Fix explosives on NPC sheets missing properties list
- [#71]: Journals can now specify a custom CSS class using flags
- [#75]: Fix swarm damage not being reduced to `1` when base damage only has a single die
- [#79]: Fix items with "Attack Action" activation not appearing on NPC sheets
- [#80]: Swap talent & special feature icons
- [#81]: Reorder fields on physical items details tab into more logical groupings
- [#82]: Fix damage application to properly take damage reduction and immunity into account
- [#83]: Move actor sheet section definitions into `CONFIG` to allow modules to define how custom items appear

## [0.1.5]
- [#25]: Auto-adjust NPC token sizes based on actor size changes
- [#28]: Add Hit Dice as valid consumption target
- [#31]: Allow classes & archetypes to be associated with classes, plans, and tricks
- [#48]: Add button to damage/repair armor
- [#53]: Add central canonical item list based on item identifiers
- [#55]: Move type-specific _pre socket handler logic into system data models

## [0.1.4]
- [#38]: Fix bug with belt-fed weapons being unable to use suppressive fire
- [#39]: Improve compendium support in v11
- [#41]: Add missing effect to add wisdom initiative ability to Sixth Sense
- [#42]: Fix advancement name for trades
- [#44]: Fix issue with display SVG images without explicit widths or heights for items
- [#45]: Fix issue with persona entries not being saves

## [0.1.3]
- [#34]: Add archetypes sections to free rules
- [#35]: Don't show first weapon mode hint in NPC weapon descriptions
- [#36]: Improve spacing & list styling in NPC weapon descriptions
- Fix layout with health config control on Chrome
- Remove links to Core Rulebook content from free classes

## [0.1.2]
- [#8]: Fix editor select dropdown being locked on locked sheets
- [#12]: Add ability override for damage on items & "No Ability" option for attacks
- [#19], [#30]: Add special movement types
- [#20]: Fix incorrect display of weapons with no damage on NPC sheets
- [#21]: Allow dice to be stepped beneath lowest denomination
- [#22]: Display half damage for swarm attacks
- [#23]: Add ability to override ability used with explosive attacks
- [#26]: Add ability to roll more than one influence die on tricks & add bonuses
- [#27]: Plans & tricks automatically set up resource consumption
- [#32]: Disable editing mode control on locked actor sheets
- Improve artwork for plans & tricks
- Add save DCs for plans & tricks

## [0.1.1]
- [#7]: Fix issue with sheets not rendering if invalid units are provided
- [#9]: Remove long range on weapons when in burst mode
- [#10]: Add support minimum values on hit dice rolls
- [#13]: Add support for special senses on NPCs 
- [#13]: Add ability to remove equipment from equipment list
- [#13]: Fix issue with damage mod not showing all applicable bonuses
- [#13]: Improve layout of biography editor
- [#14]: Add support for recharge features on NPCs
- [#15]: Improve how thrown weapons display on NPC sheets
- [#15]: Add proper explosive display on NPC sheets
- [#15]: Fix bug preventing ammunition from being selected on NPC weapons
- [#17]: Add speed reduction when wearing awkward armor
- [#18]: Add support for formulas in DCs for inline enrichers

## 0.1.0
- Initial release of Everyday Heroes system


# Core Rulebook
## 1.7 (in progress)
- [#76]: Certain NPCs (such as God From Beyond) will now support multiple places in initiative
- [#210]: Core Rulebook content now uses new damage enricher
- [#212]: Rules now use embeds to include content
- [#213]: Compendiums are now grouped into folders & so are their contents
- [#215]: Sleuth and Mastermind multiclassing feats should now adjust resources properly

## 1.6
- [#136]: Vehicle Damage table icon is more legible
- [#146]: Plan & Trick limit effects changed to "add" to avoid conflict with multi-class feats
- [#151]: NPC token names should now match their actor names
- [#168]: NPC explosives should now have proper limited uses
- [#196]: NPC plan icons now match those in the compendium

## 1.5
- [#1]: Add vehicles
- [#120]: Master now displays correct talents at level 3
- [#123]: Technophile background now offers Mechanics rather than Medicine
- [#124]: Rural Family background description now has line break in correct spot

## 1.4
- [#29]: Add plan & trick limits to talents & feats
- [#49]: Add missing Equipment Proficiency to "Raised by Assassins"
- [#62]: Fix issue with Expect the Unexpected adding to defense bonus, not overriding it
- [#73]: Add skill ability alternates
- [#85]: Remove damage ability override for stunning weapons
- [#98]: Make use of new weapon & armor icons
- [#108]: Implement custom Table of Contents compendium
- Add individual class descriptions to rules

## 1.3
- [#24]: Adjust NPC weapons with proper targeting information (see "Bull", "Mammoth", swarms, vampires, & zombies)
- [#28]: Add hit dice recovery to "Great Cook"
- [#37]: Remove unnecessary weapon hints for weapons with "Aquatic" & "Shot" properties
- [#47]: Fix issue with "Jack of All Trades" not being applied properly
- [#50]: Switch from using bonus damage fields to supplemental damage groups for certain NPCs
- [#63]: Fix incorrect temp HP values in "When a plan comes together"
- [#64]: Add "Hover" movement tag to drones
- [#65]: Organize NPCs into categories
- [#67]: Add per-turn uses to NPC features
- [#69]: Update NPCs & "Molotov Cocktail" to ignore armor
- [#80]: Swap talent & special feature icons

## 1.2
- Add v11 banner images for packs
- Fix ability score increase on Misfit
- [#41]: Add effect to Sixth Sense to allow Wisdom to be used for initiative
- [#42]: Add missing advancement for profession special features

## 1.1
- Copy free content from system into Core Rulebook compendiums
- Hide system compendiums by default, add system setting to unhide them

## 1.0
- Initial release of core rulebook


# The Crow
## 1.2 (in progress)
- [#76]: Vee now has two turns during a round
- [#210]: Crow content now uses new damage enricher
- [#213]: Compendiums are now grouped into folders & so are their contents

## 1.1
- Initial release of The Crow


# Escape from New York
## 1.0
- Initial release of Escape from New York


# Kong: Skull Island
## 1.1 (in progress)
- [#210]: Kong content now uses new damage enricher

## 1.0
- Initial release of Kong: Skull Island


# Pacific Rim
## 1.0
- Initial release of Pacific Rim


# Total Recall
## 1.0
- Initial release of Total Recall


[0.1.1]: https://github.com/evilgeniusgaming/everyday-heroes/compare/release-0.1.0...release-0.1.1
[0.1.2]: https://github.com/evilgeniusgaming/everyday-heroes/compare/release-0.1.1...release-0.1.2
[0.1.3]: https://github.com/evilgeniusgaming/everyday-heroes/compare/release-0.1.2...release-0.1.3
[0.1.4]: https://github.com/evilgeniusgaming/everyday-heroes/compare/release-0.1.3...release-0.1.4
[0.1.5]: https://github.com/evilgeniusgaming/everyday-heroes/compare/release-0.1.4...release-0.1.5
[0.2.0]: https://github.com/evilgeniusgaming/everyday-heroes/compare/release-0.1.5...release-0.2.0
[0.2.1]: https://github.com/evilgeniusgaming/everyday-heroes/compare/release-0.2.0...release-0.2.1
[0.2.2]: https://github.com/evilgeniusgaming/everyday-heroes/compare/release-0.2.1...release-0.2.2
[0.2.3]: https://github.com/evilgeniusgaming/everyday-heroes/compare/release-0.2.2...release-0.2.3
[0.2.4]: https://github.com/evilgeniusgaming/everyday-heroes/compare/release-0.2.3...release-0.2.4
[0.2.5]: https://github.com/evilgeniusgaming/everyday-heroes/compare/release-0.2.4...release-0.2.5
[0.3.0]: https://github.com/evilgeniusgaming/everyday-heroes/compare/release-0.2.5...release-0.3.0
[0.3.1]: https://github.com/evilgeniusgaming/everyday-heroes/compare/release-0.3.0...release-0.3.1
[0.3.2]: https://github.com/evilgeniusgaming/everyday-heroes/compare/release-0.3.1...release-0.3.2
[0.4.0]: https://github.com/evilgeniusgaming/everyday-heroes/compare/release-0.3.2...release-0.4.0
[0.4.1]: https://github.com/evilgeniusgaming/everyday-heroes/compare/release-0.4.0...release-0.4.1
[0.4.2]: https://github.com/evilgeniusgaming/everyday-heroes/compare/release-0.4.1...release-0.4.2
[0.4.3]: https://github.com/evilgeniusgaming/everyday-heroes/compare/release-0.4.2...release-0.4.3
[0.4.4]: https://github.com/evilgeniusgaming/everyday-heroes/compare/release-0.4.3...release-0.4.4
[0.4.5]: https://github.com/evilgeniusgaming/everyday-heroes/compare/release-0.4.4...release-0.4.5
[0.4.6]: https://github.com/evilgeniusgaming/everyday-heroes/compare/release-0.4.5...release-0.4.6
[0.4.7]: https://github.com/evilgeniusgaming/everyday-heroes/compare/release-0.4.6...release-0.4.7
[0.4.8]: https://github.com/evilgeniusgaming/everyday-heroes/compare/release-0.4.7...release-0.4.8
[0.4.9]: https://github.com/evilgeniusgaming/everyday-heroes/compare/release-0.4.8...release-0.4.9
[0.5.0]: https://github.com/evilgeniusgaming/everyday-heroes/compare/release-0.4.9...release-0.5.0
[0.5.1]: https://github.com/evilgeniusgaming/everyday-heroes/compare/release-0.5.0...release-0.5.1

[#1]: https://github.com/evilgeniusgaming/everyday-heroes/issues/1
[#7]: https://github.com/evilgeniusgaming/everyday-heroes/issues/7
[#8]: https://github.com/evilgeniusgaming/everyday-heroes/issues/8
[#9]: https://github.com/evilgeniusgaming/everyday-heroes/issues/9
[#10]: https://github.com/evilgeniusgaming/everyday-heroes/issues/10
[#12]: https://github.com/evilgeniusgaming/everyday-heroes/issues/12
[#13]: https://github.com/evilgeniusgaming/everyday-heroes/issues/13
[#14]: https://github.com/evilgeniusgaming/everyday-heroes/issues/14
[#15]: https://github.com/evilgeniusgaming/everyday-heroes/issues/15
[#17]: https://github.com/evilgeniusgaming/everyday-heroes/issues/17
[#18]: https://github.com/evilgeniusgaming/everyday-heroes/issues/18
[#19]: https://github.com/evilgeniusgaming/everyday-heroes/issues/19
[#20]: https://github.com/evilgeniusgaming/everyday-heroes/issues/20
[#21]: https://github.com/evilgeniusgaming/everyday-heroes/issues/21
[#22]: https://github.com/evilgeniusgaming/everyday-heroes/issues/22
[#23]: https://github.com/evilgeniusgaming/everyday-heroes/issues/23
[#24]: https://github.com/evilgeniusgaming/everyday-heroes/issues/24
[#25]: https://github.com/evilgeniusgaming/everyday-heroes/issues/25
[#26]: https://github.com/evilgeniusgaming/everyday-heroes/issues/26
[#27]: https://github.com/evilgeniusgaming/everyday-heroes/issues/27
[#28]: https://github.com/evilgeniusgaming/everyday-heroes/issues/28
[#29]: https://github.com/evilgeniusgaming/everyday-heroes/issues/29
[#30]: https://github.com/evilgeniusgaming/everyday-heroes/issues/30
[#31]: https://github.com/evilgeniusgaming/everyday-heroes/issues/31
[#32]: https://github.com/evilgeniusgaming/everyday-heroes/issues/32
[#34]: https://github.com/evilgeniusgaming/everyday-heroes/issues/34
[#35]: https://github.com/evilgeniusgaming/everyday-heroes/issues/35
[#36]: https://github.com/evilgeniusgaming/everyday-heroes/issues/36
[#37]: https://github.com/evilgeniusgaming/everyday-heroes/issues/37
[#38]: https://github.com/evilgeniusgaming/everyday-heroes/issues/38
[#39]: https://github.com/evilgeniusgaming/everyday-heroes/issues/39
[#40]: https://github.com/evilgeniusgaming/everyday-heroes/issues/40
[#41]: https://github.com/evilgeniusgaming/everyday-heroes/issues/41
[#42]: https://github.com/evilgeniusgaming/everyday-heroes/issues/42
[#43]: https://github.com/evilgeniusgaming/everyday-heroes/issues/43
[#44]: https://github.com/evilgeniusgaming/everyday-heroes/issues/44
[#45]: https://github.com/evilgeniusgaming/everyday-heroes/issues/45
[#47]: https://github.com/evilgeniusgaming/everyday-heroes/issues/47
[#48]: https://github.com/evilgeniusgaming/everyday-heroes/issues/48
[#49]: https://github.com/evilgeniusgaming/everyday-heroes/issues/49
[#50]: https://github.com/evilgeniusgaming/everyday-heroes/issues/50
[#53]: https://github.com/evilgeniusgaming/everyday-heroes/issues/53
[#54]: https://github.com/evilgeniusgaming/everyday-heroes/issues/54
[#55]: https://github.com/evilgeniusgaming/everyday-heroes/issues/55
[#56]: https://github.com/evilgeniusgaming/everyday-heroes/issues/56
[#58]: https://github.com/evilgeniusgaming/everyday-heroes/issues/58
[#59]: https://github.com/evilgeniusgaming/everyday-heroes/issues/59
[#60]: https://github.com/evilgeniusgaming/everyday-heroes/issues/60
[#61]: https://github.com/evilgeniusgaming/everyday-heroes/issues/61
[#62]: https://github.com/evilgeniusgaming/everyday-heroes/issues/62
[#63]: https://github.com/evilgeniusgaming/everyday-heroes/issues/63
[#64]: https://github.com/evilgeniusgaming/everyday-heroes/issues/64
[#65]: https://github.com/evilgeniusgaming/everyday-heroes/issues/65
[#66]: https://github.com/evilgeniusgaming/everyday-heroes/issues/66
[#67]: https://github.com/evilgeniusgaming/everyday-heroes/issues/67
[#68]: https://github.com/evilgeniusgaming/everyday-heroes/issues/68
[#69]: https://github.com/evilgeniusgaming/everyday-heroes/issues/69
[#70]: https://github.com/evilgeniusgaming/everyday-heroes/issues/70
[#71]: https://github.com/evilgeniusgaming/everyday-heroes/issues/71
[#72]: https://github.com/evilgeniusgaming/everyday-heroes/issues/72
[#73]: https://github.com/evilgeniusgaming/everyday-heroes/issues/73
[#74]: https://github.com/evilgeniusgaming/everyday-heroes/issues/74
[#75]: https://github.com/evilgeniusgaming/everyday-heroes/issues/75
[#76]: https://github.com/evilgeniusgaming/everyday-heroes/issues/76
[#77]: https://github.com/evilgeniusgaming/everyday-heroes/issues/77
[#78]: https://github.com/evilgeniusgaming/everyday-heroes/issues/78
[#79]: https://github.com/evilgeniusgaming/everyday-heroes/issues/79
[#80]: https://github.com/evilgeniusgaming/everyday-heroes/issues/80
[#81]: https://github.com/evilgeniusgaming/everyday-heroes/issues/81
[#82]: https://github.com/evilgeniusgaming/everyday-heroes/issues/82
[#83]: https://github.com/evilgeniusgaming/everyday-heroes/issues/83
[#84]: https://github.com/evilgeniusgaming/everyday-heroes/issues/84
[#85]: https://github.com/evilgeniusgaming/everyday-heroes/issues/85
[#87]: https://github.com/evilgeniusgaming/everyday-heroes/issues/87
[#88]: https://github.com/evilgeniusgaming/everyday-heroes/issues/88
[#89]: https://github.com/evilgeniusgaming/everyday-heroes/issues/89
[#90]: https://github.com/evilgeniusgaming/everyday-heroes/issues/90
[#91]: https://github.com/evilgeniusgaming/everyday-heroes/issues/91
[#92]: https://github.com/evilgeniusgaming/everyday-heroes/issues/92
[#93]: https://github.com/evilgeniusgaming/everyday-heroes/issues/93
[#94]: https://github.com/evilgeniusgaming/everyday-heroes/issues/94
[#95]: https://github.com/evilgeniusgaming/everyday-heroes/issues/95
[#96]: https://github.com/evilgeniusgaming/everyday-heroes/issues/96
[#97]: https://github.com/evilgeniusgaming/everyday-heroes/issues/97
[#98]: https://github.com/evilgeniusgaming/everyday-heroes/issues/98
[#99]: https://github.com/evilgeniusgaming/everyday-heroes/issues/99
[#100]: https://github.com/evilgeniusgaming/everyday-heroes/issues/100
[#101]: https://github.com/evilgeniusgaming/everyday-heroes/issues/101
[#102]: https://github.com/evilgeniusgaming/everyday-heroes/issues/102
[#103]: https://github.com/evilgeniusgaming/everyday-heroes/issues/103
[#104]: https://github.com/evilgeniusgaming/everyday-heroes/issues/104
[#105]: https://github.com/evilgeniusgaming/everyday-heroes/issues/105
[#106]: https://github.com/evilgeniusgaming/everyday-heroes/issues/106
[#107]: https://github.com/evilgeniusgaming/everyday-heroes/issues/107
[#108]: https://github.com/evilgeniusgaming/everyday-heroes/issues/108
[#109]: https://github.com/evilgeniusgaming/everyday-heroes/issues/109
[#110]: https://github.com/evilgeniusgaming/everyday-heroes/issues/110
[#111]: https://github.com/evilgeniusgaming/everyday-heroes/issues/111
[#112]: https://github.com/evilgeniusgaming/everyday-heroes/issues/112
[#114]: https://github.com/evilgeniusgaming/everyday-heroes/issues/114
[#115]: https://github.com/evilgeniusgaming/everyday-heroes/issues/115
[#116]: https://github.com/evilgeniusgaming/everyday-heroes/issues/116
[#117]: https://github.com/evilgeniusgaming/everyday-heroes/issues/117
[#118]: https://github.com/evilgeniusgaming/everyday-heroes/issues/118
[#119]: https://github.com/evilgeniusgaming/everyday-heroes/issues/119
[#120]: https://github.com/evilgeniusgaming/everyday-heroes/issues/120
[#121]: https://github.com/evilgeniusgaming/everyday-heroes/issues/121
[#122]: https://github.com/evilgeniusgaming/everyday-heroes/issues/122
[#123]: https://github.com/evilgeniusgaming/everyday-heroes/issues/123
[#124]: https://github.com/evilgeniusgaming/everyday-heroes/issues/124
[#125]: https://github.com/evilgeniusgaming/everyday-heroes/issues/125
[#126]: https://github.com/evilgeniusgaming/everyday-heroes/issues/126
[#127]: https://github.com/evilgeniusgaming/everyday-heroes/issues/127
[#128]: https://github.com/evilgeniusgaming/everyday-heroes/issues/128
[#130]: https://github.com/evilgeniusgaming/everyday-heroes/issues/130
[#131]: https://github.com/evilgeniusgaming/everyday-heroes/issues/131
[#132]: https://github.com/evilgeniusgaming/everyday-heroes/issues/132
[#133]: https://github.com/evilgeniusgaming/everyday-heroes/issues/133
[#134]: https://github.com/evilgeniusgaming/everyday-heroes/issues/134
[#136]: https://github.com/evilgeniusgaming/everyday-heroes/issues/136
[#137]: https://github.com/evilgeniusgaming/everyday-heroes/issues/137
[#138]: https://github.com/evilgeniusgaming/everyday-heroes/issues/138
[#139]: https://github.com/evilgeniusgaming/everyday-heroes/issues/139
[#140]: https://github.com/evilgeniusgaming/everyday-heroes/issues/140
[#141]: https://github.com/evilgeniusgaming/everyday-heroes/issues/141
[#142]: https://github.com/evilgeniusgaming/everyday-heroes/issues/142
[#143]: https://github.com/evilgeniusgaming/everyday-heroes/issues/143
[#144]: https://github.com/evilgeniusgaming/everyday-heroes/issues/144
[#145]: https://github.com/evilgeniusgaming/everyday-heroes/issues/145
[#146]: https://github.com/evilgeniusgaming/everyday-heroes/issues/146
[#147]: https://github.com/evilgeniusgaming/everyday-heroes/issues/147
[#148]: https://github.com/evilgeniusgaming/everyday-heroes/issues/148
[#149]: https://github.com/evilgeniusgaming/everyday-heroes/issues/149
[#150]: https://github.com/evilgeniusgaming/everyday-heroes/issues/150
[#151]: https://github.com/evilgeniusgaming/everyday-heroes/issues/151
[#153]: https://github.com/evilgeniusgaming/everyday-heroes/issues/153
[#154]: https://github.com/evilgeniusgaming/everyday-heroes/issues/154
[#163]: https://github.com/evilgeniusgaming/everyday-heroes/issues/163
[#164]: https://github.com/evilgeniusgaming/everyday-heroes/issues/164
[#165]: https://github.com/evilgeniusgaming/everyday-heroes/issues/165
[#166]: https://github.com/evilgeniusgaming/everyday-heroes/issues/166
[#167]: https://github.com/evilgeniusgaming/everyday-heroes/issues/167
[#168]: https://github.com/evilgeniusgaming/everyday-heroes/issues/168
[#169]: https://github.com/evilgeniusgaming/everyday-heroes/issues/169
[#170]: https://github.com/evilgeniusgaming/everyday-heroes/issues/170
[#171]: https://github.com/evilgeniusgaming/everyday-heroes/issues/171
[#172]: https://github.com/evilgeniusgaming/everyday-heroes/issues/172
[#173]: https://github.com/evilgeniusgaming/everyday-heroes/issues/173
[#174]: https://github.com/evilgeniusgaming/everyday-heroes/issues/174
[#175]: https://github.com/evilgeniusgaming/everyday-heroes/issues/175
[#176]: https://github.com/evilgeniusgaming/everyday-heroes/issues/176
[#177]: https://github.com/evilgeniusgaming/everyday-heroes/issues/177
[#179]: https://github.com/evilgeniusgaming/everyday-heroes/issues/179
[#180]: https://github.com/evilgeniusgaming/everyday-heroes/issues/180
[#181]: https://github.com/evilgeniusgaming/everyday-heroes/issues/181
[#182]: https://github.com/evilgeniusgaming/everyday-heroes/issues/182
[#183]: https://github.com/evilgeniusgaming/everyday-heroes/issues/183
[#184]: https://github.com/evilgeniusgaming/everyday-heroes/issues/184
[#185]: https://github.com/evilgeniusgaming/everyday-heroes/issues/185
[#186]: https://github.com/evilgeniusgaming/everyday-heroes/issues/186
[#187]: https://github.com/evilgeniusgaming/everyday-heroes/issues/187
[#189]: https://github.com/evilgeniusgaming/everyday-heroes/issues/189
[#190]: https://github.com/evilgeniusgaming/everyday-heroes/issues/190
[#191]: https://github.com/evilgeniusgaming/everyday-heroes/issues/191
[#192]: https://github.com/evilgeniusgaming/everyday-heroes/issues/192
[#193]: https://github.com/evilgeniusgaming/everyday-heroes/issues/193
[#194]: https://github.com/evilgeniusgaming/everyday-heroes/issues/194
[#195]: https://github.com/evilgeniusgaming/everyday-heroes/issues/195
[#196]: https://github.com/evilgeniusgaming/everyday-heroes/issues/196
[#199]: https://github.com/evilgeniusgaming/everyday-heroes/issues/199
[#200]: https://github.com/evilgeniusgaming/everyday-heroes/issues/200
[#201]: https://github.com/evilgeniusgaming/everyday-heroes/issues/201
[#202]: https://github.com/evilgeniusgaming/everyday-heroes/issues/202
[#203]: https://github.com/evilgeniusgaming/everyday-heroes/issues/203
[#208]: https://github.com/evilgeniusgaming/everyday-heroes/issues/208
[#209]: https://github.com/evilgeniusgaming/everyday-heroes/issues/209
[#210]: https://github.com/evilgeniusgaming/everyday-heroes/issues/210
[#211]: https://github.com/evilgeniusgaming/everyday-heroes/issues/211
[#212]: https://github.com/evilgeniusgaming/everyday-heroes/issues/212
[#213]: https://github.com/evilgeniusgaming/everyday-heroes/issues/213
[#214]: https://github.com/evilgeniusgaming/everyday-heroes/issues/214
[#215]: https://github.com/evilgeniusgaming/everyday-heroes/issues/215
[#216]: https://github.com/evilgeniusgaming/everyday-heroes/issues/216
[#219]: https://github.com/evilgeniusgaming/everyday-heroes/issues/219
[#220]: https://github.com/evilgeniusgaming/everyday-heroes/issues/220
[#221]: https://github.com/evilgeniusgaming/everyday-heroes/issues/221
[#222]: https://github.com/evilgeniusgaming/everyday-heroes/issues/222
[#224]: https://github.com/evilgeniusgaming/everyday-heroes/issues/224
[#225]: https://github.com/evilgeniusgaming/everyday-heroes/issues/225
[#226]: https://github.com/evilgeniusgaming/everyday-heroes/issues/226
[#227]: https://github.com/evilgeniusgaming/everyday-heroes/issues/227
[#229]: https://github.com/evilgeniusgaming/everyday-heroes/issues/229
[#230]: https://github.com/evilgeniusgaming/everyday-heroes/issues/230
[#231]: https://github.com/evilgeniusgaming/everyday-heroes/issues/231
