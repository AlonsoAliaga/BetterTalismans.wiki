# ⚠️ Some feature are available since 0.7-BETA ⚠️
### ❗❗❗❗ Make sure you read the whole configuration file before creating talismans! ❗❗❗❗

> [!IMPORTANT]
> Test our new talisman generator powered by Gemini using AI 💡\
> [https://alonsoaliaga.com/BetterTalismans-Generator](https://alonsoaliaga.com/BetterTalismans-Generator)

```yaml
#TEST ALL TALISMANS BEFORE ALLOWING PLAYERS TO CRAFT THEM TO MAKE SURE THEY WORK AS YOU WANT.
#REMEMBER YOU CAN CREATE AS MANY TALISMANS AS YOU WANT. HOWEVER IF MODIFIERS ARE NOT AVAILABLE IN YOUR VERSION, THEY WONT WORK.
#IF YOU USE INVALID MODIFIERS FOR YOUR VERSION IN A TALISMAN. IT WILL BE DISABLED AND ONLY TALISMAN WITH AT LEAST ONE VALID MODIFIER
#WILL BE LOADED.
Talismans: #This already exists. Do not copy!!!!!!
  #Choose a name to be used internally. It must be unique.
  Life-talisman:
    Item:
      #You can use any item you want, if you want a CUSTOM textured head. you need to use: "CUSTOM_HEAD" and specify a value in "Texture"
      #You can get textures from website https://minecraft-heads.com/custom-heads
      #Choose one and use "Value" value.
      Material: "MAGMA_CREAM"
      #Only available if Material is "CUSTOM_HEAD"
      Texture: "ewogICJ0aW1lc3RhbXAiIDogMTU5NDQ0NjkyMDI5NiwKICAicHJvZmlsZUlkIiA6ICJlMWMxYTE5NDdlODY0MTRmODZiYjQyZDgyYTIxY2ZiOCIsCiAgInByb2ZpbGVOYW1lIiA6ICJBbG9uc29BbGlhZ2EiLAogICJ0ZXh0dXJlcyIgOiB7CiAgICAiU0tJTiIgOiB7CiAgICAgICJ1cmwiIDogImh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvMTY4YWE3NGNjODg1NzgwNjBkMGZlM2JkOTA4YjM0ZjY5ZjEyZTA3ZjFmODljNWRkYzE1ZTZiZjYwZjA0Y2NjNiIKICAgIH0KICB9Cn0="
      #This option adds enchantment to talisman to make it glow.
      Glow: true
      #Recommended to leave this enabled if equip slots in "Modifiers" list is more than 1.
      #If you disable this, i recommend you to remove {ATTRIBUTES} lines from lore as it will be duplicated.
      #Disabling this will display attributes in vanilla style.
      Hide-attributes: true
      #Item flags that will be added. Add "ALL" to hide all infrmation.
      #More item flags here: https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/inventory/ItemFlag.html
      #Set to Item-flags: [] to disable all flags.
      Item-flags:
      - "ALL"
      #Should item have unbreakable tag?
      Unbreakable: true
      #This option adds custom model in case you wanna make a texture for it.
      #Set it to 0 to disable. This option is only available in 1.14 and newer, will not apply if Material is "CUSTOM_HEAD"
      CustomModelData: 0
      #This is the uuid of the head, this uuid is generated automatically if absent.
      #This is required in order to keep the items the same on server restarts.
      Head-uuid: "9b77c0e1-b2b3-4aa1-98d1-23803e36f882"
      Displayname: "&c&lHealth Talisman"
      Lore:
      # {ATTRIBUTES} will be replaced with ALL modifiers defined in "Modifiers" section.
      #You can always remove that placeholder and add your own lore.
      - "{ATTRIBUTES}"
      - " "
      - "&7Ancient talisman that gives to"
      - "&7the owner more health to keep"
      - "&7fighting to defeat enemies."
      Enchantments:
      - "ADD_ENCHANTMENTS_HERE,LEVEL"
      - "ANOTHER_ENCHANTMENT_HERE,LEVEL"
    #This is the list of modifiers. Keep in mind some modifiers are not compatible with others.
    Modifiers:
    # Follow the format: MODIFIER_NAME|AMOUNT
    # It can be used also a format to specify slots where the modifier takes effect, otherwise it will available only for main hand and off hand (if available)
    # Example: "HEALTH_BOOST|10|MAIN_HAND,OFF_HAND,HEAD,CHEST,LEGS,FEET" or "HEALTH_BOOST|10|MAIN_HAND,OFF_HAND"
    # Modifiers won't work in version below 1.9, please read all this file before using the plugin to know which boosts work in which versions.
    - "HEALTH_BOOST|10|MAIN_HAND,OFF_HAND"
    Recipe:
      #Should the talisman be craftable?
      #When modifying this, restart the server. Reloading will NOT update recipes.
      #When modifying this, restart the server. Reloading will NOT update recipes.
      #When modifying this, restart the server. Reloading will NOT update recipes.
      #When modifying this, restart the server. Reloading will NOT update recipes.
      Enabled: true
      #Title of the recipe inventory.
      Title: "&8Life Talisman recipe"
      #Permission to craft this talisman. If removed or "none", then no permission will be required.
      #This permission is also used to show players recipes for talismans using /bettertalismans talismans
      #NOTE: This permission is NOT TO BE ABLE TO USE THE TALISMAN. All players can use all talismans if they have the item.
      Recipe-permission: "bettertalismans.recipe.life-talisman"
      #What's the recipe? USE "AIR" or "none" if no item is needed in that slot.
      #Remember it requires a 3x3 pattern.
      Shape:
      - "EMERALD,MAGMA_CREAM,EMERALD"
      - "DIAMOND,DIAMOND_BLOCK,DIAMOND"
      - "EMERALD,MAGMA_CREAM,EMERALD"
```

# ⚠️ Some feature are available since 0.7-BETA ⚠️ 