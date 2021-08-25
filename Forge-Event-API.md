This mod adds two new events that are used to collect tooltip information for the hovered status effects. Due to how effects stack in the HUD it is possible for the user to hover over more than one effect. For this reason the process is split into two events, `EffectTooltipEvent.SpecificEffect` is used to collect entries for an individual effect while `EffectTooltipEvent.AllEffects` is used to modify the entire tooltip at once.

## SpecificEffect
This event is used to collect tooltip entries for an individual status effect. Cancelling the event will prevent all entries for the effect from being added to the tooltip. 

### Info Priority
Line order is determined by insertion order into the tooltip list. You can use event priority to insert higher or lower into the tooltip.

| Priority | Intended Use | Default Usage                                             |
|----------|--------------|-----------------------------------------------------------|
| HIGHEST  | Above Title  | Nothing.                                                  |
| HIGH     | Title        | Effect name, level/amplifier, remaining duration.         |
| NORMAL   | Body         | Nothing.                                                  |
| LOW      | Footer       | Name of the mod that added the effect, debug registry ID. |
| LOWEST   | Below Footer | Nothing.                                                  |

### Example

```java
    @SubscribeEvent
    public static void collectEffectTooltips(EffectTooltipEvent.SpecificEffect event) {
        
        if (event.getEffectInstance().getEffect() == Effects.POISON) {
            
            event.getTooltips().add(new StringTextComponent("This is a new tooltip! It is added between the title and the footer."));
        }
    }
```

## AllEffects
This event is used to handle tooltip entries for all the effects being hovered as one combined list. This is fired after each of the individual effects have been collected using the SpecificEffect event. Cancelling the event will prevent the entire tooltip from being displayed.

### Example
```java
    @SubscribeEvent
    public static void collectEffectTooltips(EffectTooltipEvent.AllEffects event) {
        
        event.getTooltips().clear(); // Removes all existing tooltip entries.
        event.getTooltips().add(new StringTextComponent("Hello world"));
    }
```

