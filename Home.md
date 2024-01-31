# Welcome to the LM_Items wiki!

## What is LM Items?
It is intended to be used with the [LevelledMobs](https://www.spigotmc.org/resources/levelledmobs.74304/) plugin as a bridge to allow 3rd party custom items to be used directly in custom drops.

NOTE: LevelledMobs v3.5.0 b632 or newer is required.

**Currently Supported Plugins:** <br>
[MMOItems](https://www.spigotmc.org/resources/mmoitems-premium.39267/) <br>
[Coins](https://www.spigotmc.org/resources/coins.33382/) <br>
[ExecutableItems](https://www.spigotmc.org/resources/custom-items-free-executable-items.77578/) <br>
[EcoArmor](https://www.spigotmc.org/resources/ecoarmor-%E2%AD%95-create-custom-armor-%E2%9C%85-premade-sets-%E2%9C%A8-upgrades-crafting-custom-textures.88246/) <br>
[EcoCrates](https://www.spigotmc.org/resources/ecocrates-%E2%AD%95-create-crates-easily-%E2%9C%85-custom-item-support-%E2%9C%A8-import-crates.100855/) <br>
[EcoItems](https://www.spigotmc.org/resources/ecoitems-%E2%AD%95-create-custom-items-and-recipes-%E2%9C%85-premade-items-%E2%9C%A8-effects-fuels-textures.94601/) <br>
[Reforges](https://www.spigotmc.org/resources/reforges-%E2%AD%95-create-custom-reforges-%E2%9C%85-item-modfiers-%E2%9C%A8-reforge-stones-gui-npc-support.95273/) <br>
[Talismans](https://www.spigotmc.org/resources/talismans-%E2%AD%95-create-custom-talismans-%E2%9C%85-powerful-passive-effects-%E2%9C%A8-levels-and-crafting.87377/) <br>
[ItemsAdder](https://www.spigotmc.org/resources/%E2%9C%A8itemsadder%E2%AD%90emotes-mobs-items-armors-hud-gui-emojis-blocks-wings-hats-liquids.73355/) <br>
[CustomItems](https://polymart.org/resource/custom-items.1) <br>
[MagicHealth](https://www.spigotmc.org/resources/magichealth.97199/) <br>
[CustomCrafting](https://www.spigotmc.org/resources/customcrafting-advanced-custom-recipe-plugin-1-16-1-19-free.55883/) <br>
[ExcellentCrates](https://www.spigotmc.org/resources/excellentcrates-advanced-custom-crates.48732/) <br>

## How to use custom items in LevelledMobs with LM Items:
In customdrops.yml, you'll reference any item with the syntax: "- PluginName:ItemName:"

For example:
```yml
all_hostile_mobs:
  - ExecutableItems:SomeCoolItem:
      chance: 1.0
```

There are two additional fields available. Not all plugins will utilize them:
**external-amount**: internally sets the amount of the item.
**type:** the type of the item. Currently only used by MMOItems.

Example below. Note that for many plugins the names and types are case-sensitive.

```yml
all_hostile_mobs:
  - MMOItems:LONG_SWORD:
      chance: 1.0
      type: SWORD
      extras:
        ItemLevel: '%mob-lvl%' # uses the mob's level

```

## Multiple Item Support
This is a new feature as of 1.3.0. Currently only supported with MMOItems.
Also required is LevelledMobs 3.15 b824 or newer.
Instead of specifying a singular item you can return an entire number of items of the same type.
For example you can return all types of sword and one of them will be randomly chosen:
```yml
  - MMOItems:-: # item type must be -
      chance: 1
      type: SWORD
      # optional fields below
      min-items: 2
      max-items: 4
      # the lists support wildcards ( * )
      allowed-list: [] 
      excluded-list: []
```

**Would you like to see a specific plugin made compatible?** <br>
Ping me in discord or send me a message in spigot. Ideally it is a open-source, free plugin.

Join the Discord Arcane Plugins: https://www.discord.io/arcaneplugins