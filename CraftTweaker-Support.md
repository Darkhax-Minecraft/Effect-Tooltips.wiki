This mod has limited support for the [CraftTweaker](https://www.curseforge.com/minecraft/mc-mods/crafttweaker) scripting framework. This support allows you to add new tooltip entries to the header, body, or footer of the tooltip. Support for more complex tooltip interactions like removing tooltips or conditional tooltips will be implemented in a future update.

## Adding Tooltips
This mod adds three new methods to [MCPotionEffect](https://docs.blamejared.com/1.16/en/vanilla/api/potions/MCPotionEffect/) that allow you to add [entries](https://docs.blamejared.com/1.16/en/vanilla/api/util/text/MCTextComponent/) to specific parts of the tooltip. 

```zs
// Effect.addTooltipHead(MCTextComponent entry);
<effect:minecraft:luck>.addTooltipHead("This line is at the top.");

// Effect.addTooltipBody(MCTextComponent entry);
<effect:minecraft:luck>.addTooltipBody("This line is in the body.");

// Effect.addTooltipFooter(MCTextComponent entry);
<effect:minecraft:luck>.addTooltipFooter("This line is at the bottom.");
```

![](https://i.imgur.com/haYqWth.png)