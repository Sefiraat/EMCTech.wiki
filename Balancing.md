## The following is very important.

**_This plugin could very well ruin your economy if you install without reading_**

EMC lets your players turn items into other items. This can be problematic for servers that have a high focus on their economy. 
But everything will be fine if the EMC values are looked at and amended correctly.
In the `config.yml`, server owners have the power to change almost everything about these values.

To start with, you should know the way EMC is calculated.

## Base Items
All items in the `config.yml` are considered BASE. These items are all, by default, uncraftable in minecraft.
You can change the BASE values in the config.
Setting a BASE item in the config to 0 will mean it cannot be condensed or synthesized

**_DO NOT REMOVE ITEMS FROM THE CONFIG FILE - SET THEM TO 0!_**

## Derived Items
All items that are **NOT** in `config.yml` are calculated using the EMC values of their ingredients. If any ingredient at any point in the chain is not EMC-able, then neither will the final product. For example, if you set `DIAMOND:0` then `DIAMOND_BLOCK` would not be in the EMC Dictionary.

If a recipe has multiple ways of crafting the end result, the lowest EMC value is the one that is considered.

If you have a need for a derrived item to have a different value, or to not be EMC-able, you can add the material name to the bottom of the relevant (vanilla or Slimefun) `emc-values` list with with value you want or to 0. 

For example, many servers limit hoppers by making them not craftable. To stop hoppers being added, you can add `HOPPER: 0` to the list. 
If you allow the purchase of hoppers, but at an inflated value as a gating mechanism, you can add `HOPPER: 50000`.

For a list of valid material names, please see [this link](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html)

## EMC Loss

A value of EMC loss is built into the calculation of EMC values.

Everytime a crafting step is required within the process of making an item, the EMC value of that item, and all leading up to it, is increased by 10%. For recipes that have multiple crafting steps, this is a cumulative process which can cause a big difference between (Incoming) and (Outgoing) EMC values.

This has been done to simulate a difference between a 'buying' and 'selling' price as well as to make players pause before simply withdrawing mass amounts of items without thought knowing they could just put them all back in without loss.

## Special Notes
Nearly all custom crafts this plugin adds are directly tied to the EMC cost of Coal. If you want the cost of EMCTech's items to be lowered (they get quite high as part of the progression) then you may want to lower the cost of coal.

## Summary
Take care and make sure you are happy with the EMC values and rates **BEFORE** putting this into a live environment. Ultimately the choice for the EMC base rates and which items are EMC-able are down to you as the server owner.
