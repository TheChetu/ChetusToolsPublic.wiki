# Current Version
## Version 49 -- 2025/08/11
- Enabled locking on Grinders, Forge, Cloner, Reincarnater, Capture Ball Storage, Replicator, and Magic Mushroom.
- Enabled Automatic Crop Sorting via INI option AutomatedCropPlots=true. This is false by default.
  - This will sort full crops into the CT Freezer for things that spoil and the CT Vault for things that don't spoil.
  - Can be toggled on/off per crop plot by radial wheel. Or in the Crop Plot Inventory.
  - Sorting happens when the crop plot has >200 "fruits", or >80% of its max fruits.
- Added Radial Wheel option to enable/disable all crop sorting to the Spoil and Crafter. Only shows if Automated Crop Plots is enabled.
  - Toggle also shows in Spoil and Crafter Inventory.
- Added Fertilizer sorting toggle in Spoil and Crafter Inventory.

# Previous Versions
## Version 48 -- 2025/08/10
- Unreleased test version. Minor bugs fixed in Version 49.

## Version 47 -- 2025/07/31
- New INI Option Added: GrinderReturnBlockedResources=false
   - If set to true, the Advanced Grinder will give resources that are normally blocked, such as Element.
- New Structure added CT Cloner. Works the same way as the reincarnater but requires a dino in a Capture Ball. 
   - Costs Element to clone. Default cost is 1 element per dino level.
   - Cloning cooldown is 24 hours.
- New INI Option Added: CloningCostMultiplier=1.0
   - Default cloning cost is 1 element per dino level; this can be a range of 0.0 to 100.0, if set to 0, cloning is free.
- Small Name and bug fixes.
- Dark Altar spoil time increase added to Map and Key Storage
   - Can be disabled via INI Option AltarStorage=false, default is true.
- Removed crafting sounds from Forge.
- Removed running sounds from Tek Replicator and Grinder.
- Updated Super Growth Formula to fully heal and give full food upon making an adult.
- Fixed Rockarrot Seed Craft to use Rockarrot instead of Rockarrot Veggie instead of Seeds.
- Added CT Steroids
   - Gives Triple Damage for 2 minutes.
   - Increases Movespeed.
   - Increases Stamina Regen.
   - Massively increases stamina consumption for 1 minute after.
- Add small cactus harvesting to Sickle, yields the same as normal bushes.
- Added Element Dust to Element craft, normal rates but skips the unstable part.
- Prevented Pickup Relic from being put in the Freezer.
- Added Automatic CT Super Fertilizer distribution to crop plots. On by default, can be turned off from the Radial Wheel.
- Fixed MaxFruits INI options. Keep in mind when using this that the CT Crop Plot multiplies max fruits by 2x, and with the Bob's Tall Tales DLC there can be an extra 20% from using the shovel. So the formula is MaxFruits x 2.4 for the CT Crop Plot. This means that a max fruits of 300 yields 720, 200 yields 480, 100 yields 240, etc.
- Added BeeHiveSlotCount INI option to increase the number of slots in the Bee Hive.
- Enabled default locking on Crop Plot, Freezer, Stove, and Vault.
- Added DisableDrawbacks INI option. If set to true, this will disable the debuff from the Super Stim and Steroids; false by default.

## Version 46 -- 2025/07/26
- Added CT Tag to Level Up Counter
- Changed Freezer to not allow cryopods, capture balls, or structures.
- Added CT Potion Crafter
   - This is for anyone who wants only the potions/elixirs and consumables from the mod. Please refer to the wiki for configuration options to streamline this process.
- Added Basic and Advanced Grinders
   - Basic returns 15% of materials and a maximum of 250 items per grinded item by default, configurable by INI.
      - No fuel requirement.
   - Advanced returns 50% of materials and a maximum of 2500 items per ground item by default, configurable by INI.
      - Uses Gasoline or Power.
- Added Quality/Rating to Dino Armor (allows use of Upgrade Station or similar tool to increase the armor rating, maximum armor of 500)
- Admin Tek Shirt now causes Pegomastax, Ichthyornis, Thylacoleo, Purlovia, and Microraptors to ignore the player.
- Added base vegetable seed crafts.
- Added Stove
   - Early cooking structure.
   - Cheaper to make than the Industrial Grill.
   - Uses Gas, Wood, Charcoal, or Power.
   - Cooks meat very quickly.
   - Increases the spoil time of meats to preserve them while cooking.
- Added Reincarnater
   - A structure that can reincarnate your dinos.
   - To use, place your dino's Death Essence in the structure, hold the activate button to use the wheel and go to "Reincarnate Dino". Hold the wheel select over the dino you want to reincarnate until it turns green, and click to reincarnate it. Access the inventory, and there will be a Capture Ball with your revived dino in it. Release it and heal it back up. Dino starts at 1 HP because it was technically dead.
   - 1 hour cooldown on resurrecting dinos.
   - Can hold 10 essences at a time.
   - Will prevent stored essences from expiring (10000x increased duration), in case you want to save your friend for later.

## Version 45 -- 2025/07/22
- Fixed Mutating Elixir, now gives notifications on the result of use. Only applies to the dino that consumes it rather than globally. This also means that any that have had it applied in the past will need to have it used on it again.
- Updated Beer Barrel to give 3 beer per craft (3 hours).
- Added Dino Oxygen Tank
  - Is your favorite dino a mouth breather? Do you want to go for a swim but that best friend of yours can't breathe? Look no further, the Dino Oxygen Tank has you covered. Equip your bud with this and they won't have to worry about that pesky breathing thing.
  - Uses Costume slot.
- Added Tek Barrier
  - A shield generator which can use the TekGen for power or Element.
  - 50% smaller structure than base game Shield/Forcefield.
  - Powers up in 5 seconds instead of 5 minutes.
  - More scaling options. Increases at 0.1 or 0.5 radius up to the same maximum as the base game.
- Added Dino Super Growth Formula
  - Instantly makes any baby dino an adult.
- Added Super Stim
  - Gives you or your dino unlimited stamina for 2 minutes but then massively increases your stamina consumption for 1 minute after.
  - Will apply to your dino if used when riding.
- Magic Mushroom has been slightly reduced in size
- Added Map and Key Storage
  - Extends the spoil time of maps and keys by 10x.
- Fixed Capture Balls restoring buffs on release; this was broken due to base-game functionality.
- Added CT Tek Armor
  - Buffed Tek Armor for Admins
  - This can only be spawned by using cheat commands.
  - High Hypothermal Insulation
  - High Hyperthermal Insulation
  - High Durability
  - No Element Requirement
  - Can rocket forward while flying/hovering.

## Version 44 -- 2025/07/05
- Fixed Magic Water Mushroom so that it does not require placement in water.
- Added CT Fertilizer Quick Crafts. These require double the resources but can be crafted almost instantly!
- Added CT Industrial Forge, more slots than the base game version, can use wood or charcoal for fuel in addition to standard fuels, unlockable at level 35. Half the size. Will burn wood to charcoal. Cooks metal at twice the base game rate.
- Wireless crafting is functional on Spoil and Crafter and Freezer.
- Added CT Vault, 1000 slots, half the cost, half the size, unlockable at level 30!
- Fixed some GCM Elixir checks.
- Enabled the Engram Reset so it can be learned/used.
- Reduced Conversion speed of Fertilizer -> CT Super Fertilizer from 10 minutes to 1 minute.
- Added some additional checks for various edge cases causing issues.
- All Ascension Items have been given Engrams, learned at level 50. This allows Admins to use Crafting Overrides to change the resource requirements so they can be used on any map with any requirements.
- Added CT Tek Replication. A smaller Replicator, 1/4th of the base game version. 
- Added Dino Armor Costume. A costume that can be equipped on any dino to give them a little extra armor.

## Version 43 -- 2025/07/01
- Cactus Seed Engram level changed to level 15.
- Reduced Sulfur Plant Size by 90%.
- Removed meshes for blueberry, blackberry, and raspberry plants. Replaced with base game mesh. Reduces mod bloat and fixes the colorization issues.
- Fixed Typo in Mating Elixirs description.
- Fixed Capture Ball Description when filled.
- Added CT Standing Torch. Stronger Standing Torch that requires no fuel.
- WIP Enabled Wireless Crafting in Spoil and Crafter (not functioning yet).
- WIP Enabled Freezer to provide a source for Wireless Crafting (not functioning yet).
- Added Infinite Spray Painter. Apply a color and go to town! Never runs out of coloring.
- Changed some folder definitions around to consolidate some things for Folder View.
- Fixed the deployment of old dinos. These were broken due to data corruption across ASA versions. Implemented a workaround. New captures do not have this issue. If you run into a dino that will not deploy without a specific reason, please let me know so I can fix it if possible.

## Version 42 -- 2025/06/28
- Change Cactus Plant to a cactus model and enabled.
- Cactus seed can be crafted with Cactus Sap or Sap.
- Sulfur seed added.
- Added new craft to convert poop into Sulfur.
- Added new craft to convert Cactus Sap into Sap.
- Added DLC check to Capture Ball.
- Add support for pets, gear, and hats to Capture Ball storage to bring it in line with Cryopods.
- Fix for Pick Up Relic and Capture Ball Functionality, including Therizinosaur and Moschops Harvesting Levels.
  - Old dinos cannot deploy yet.

## Version 39 -- 2024/04/24
- Super Taming Food Release
- Superior Kibble Fix

## Version 37 -- 2023/12/22
- Removed auto crafting from kibble

## Version 36 -- 2023/12/07
- Engram Reset - In case you don't want to use the engram unlocker on your playthrough/server this is a mini-mindwipe that only resets your engrams and just costs 50 berries by default.
- Flight Elixir - By default works only on PvE servers but has an ini option to work on PvP servers also, gives you flight for a configurable amount of time via ini options, 60 seconds by default.
- GCM Elixir - By default is disabled. Needs to be enabled to work via ini settings, further needs to be enabled for PvP servers just in case. Configurable amount of time via ini options, 3 minutes by default.
- Custom Resource Berries (blackberries, blueberries, and raspberries) used in crafting elixirs, can be gathered by the CT Sickle or grown in crop plots with a crafted seed.
- Includes the CT Crop Plot, Baby Mutating Elixir, and CT Egg Incubator from the previous version for Crossplay.
- Kibble Paste and Kibble Recipes - Uses dino eggs to create Kibble Paste and can create Kibble from the paste and the custom berries. Cost depends on the tier of kibble.

## Version 35 -- 2023/11/28
- Added CT Crop Plot, 25% the size of a large crop plot but can crop large crops so it can fit 4 in a single foundation. Produces double the maximum fruits and has increased greenhouse effect.
- Added Egg Incubator with 30 slots.
- Added Baby Mutating Elixir, which causes parents to give birth to mutated babies.
- Removed custom tranq arrow textures to reduce size. Recolored instead.

## Version 34 -- 2023/11/28
- Add baby mutating elixir - in-testing.

## Version 30 -- 2023/11/24
- New Structures!
- Tek Generator - Costs less to make and uses oil only to provide power 30 minutes per oil at normal rates.
- Freezer - A better refrigerator with longer spoil times, can also increase spoil time of wyvern milk, nameless venom, leech blood, etc.
- Charcoal Maker - Converts Wood to Charcoal at fast rates!
- Stronger tranquilizer arrows at various powers, 2x, 4x, 10x, 20x, 50x, 100x!
- Config options for the Bonus Sickle to change the yield of berries and extra items.

## Version 26 -- 2023/11/17
- Added Dino Mind Wipe Elixir, resets tamed points on dino including harvesting levels on Therizino and Moschops.

## Version 25 -- 2023/11/16
- Fixed Engram unlocker functionality for Tek Engrams.

## Version 24 -- 2023/11/16
- Cleaned up icons. Added CT tags to a few things that were missing them.
- XP Elixirs changed to craftable using variations of meat and apex drops (alpha and large dinos).
- Element crafting recipe added, requires level 100 to learn/craft.
- Mutagen Elixir to apply Mutagen to dino.

## Version 22 -- 2023/11/14
- Added CT Beer Barrel, increased Beer Barrel capacity to put more Water Jars and berries in to make/hold your beer. Crafting speed doubled by default and can be further increased by ini settings.
- Fixed Imprinting Elixir infinite pooping issue.
- Possibly fixed server crash issue with xp elixir egg laying issue on base game.
- Added Re-Imprinting Elixir. Allows you to imprint a dino you messed up the imprint on or imprint a tamed wild dino.

## Version 21 -- 2023/11/13
- Fixed Pick Up Relic to actually pick up dinos on dedicated servers!
- This will still show "Tracking" as the default option instead of ride when pressing E on a Pickup Enabled Dino, this appears to be a base-game limitation currently. Use the wheel to ride or pickup.
- Added BeeHive. This will generate 3 honey every 180 seconds by default, can be increased by ini settings.
- Added Quick Mating Elixir, use on a female dino currently on mating cooldown to instantly allow it to mate again. This has a 1 hour cooldown by default, configurable by ini settings.

## Version 20 -- 2023/11/06
- Fixed some scaling issues.
- Cactus seed and sap-to-seed conversion disabled (set to require level 999) as it is currently not available in the game or at least not allowed on The Island.

## Version 19 -- 2023/11/06
- Added Redwood Seed and Cactus Seed.
- Can now convert Fertilizer to Super Fertilizer (requires 2 Fertilizer and 3 Spoiled Meat).
- Added INI options for configuring the maximum amount of fruits in the crop plot (500 is default for all).

## Version 18 -- 2023/11/06
- More seeds! Now we have an Angler Gel seed, a Crystal seed, and Pearls (one craft for both silica and black pearls).
- Added an Imprinting Elixir to use on your baby dinos to give 100% imprint quality, this will apply to the person who uses it on the dino.
- Super fertilizer! Crafts in the Spoil and Crafter in half the time as normal fertilizer, uses spoiled meat and a little more feces and thatch but provides more than double the power of normal fertilizer!

## Version 17 -- 2023/11/05
- Added Capture Ball Storage, an indestructible storage for your capture balls, just looks like a normal vault for now. Default capacity is 10, configurable through ini settings.
- Added Healing Potions in various sizes (small, medium, large, extra large, and max).
- Added Craftable Seeds for Organic Polymer, Oil, Rare Flowers, and Rare Mushrooms.

## Version 16 -- 2023/11/04
- Added "Capture Ball" which is a Cryopod without a duration, no cryosickness/cooldown or nerf. Quicker capture time and different construction cost.
- Added Wakeup Elixir, immediately removes all torpor from dinos.
- Added "Super Food" which can be used on dinos to instantly give full food stat.
- Added Engram Unlocker which can be used to unlock all available engrams, by default does not unlock Tek but there is a server option to allow Tek engrams to be unlocked also.

## Version 15 -- 2023/11/02
- Added Greenhouse Metal structures, this is by no means a replacement for the old S+ Glass structures (no tinting) but they are metal versions of the Greenhouse structures.
- Added a Magic Mushroom Tree which can be placed anywhere and provides water for your drinking and growing needs.

## Version 14 -- 2023/11/01
- Fixed Cementing Paste on Spoil and Crafter.
- Added Taming Potion (reduces food to zero and maxes torpidity on dinos when used in their inventory).
- Fixed XP Potions not spawning from dino egg laying.

## Version 6 -- 2023/10/30
- Add ascension items, XP potions (dino laying only), bola and tranq bola.
  - No JugBugs, as the AI is missing from the base game.

## Version 5 -- 2023/10/30
- Initial Public Release