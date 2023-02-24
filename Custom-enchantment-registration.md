# Basic enchantment

To register a custom enchantment, you can use the following builder to setup a basic enchantment:
```java
EasyDatapackAPI.registerCustomAdder(adder -> {
    try {
        CustomEnchantment enchantment = new CustomEnchantment.Builder("My Enchantment", "my_enchantment", item -> item.getType().name().contains("SWORD"), EnchantmentTarget.WEAPON)
                .build();
        adder.register(enchantment);
    } catch (EasyDatapackException e) {
        e.printStackTrace();
    }
});
```
The specifications for that builder can be found [here](https://imdabigboss.github.io/EasyDatapack/javadoc/com/github/imdabigboss/easydatapack/api/enchantments/CustomEnchantment.Builder.html#constructor.summary).<br>
That enchantment won't do anything though, so you can change some extra things with the other modifiers of the builder. All that information is [here](https://imdabigboss.github.io/EasyDatapack/javadoc/com/github/imdabigboss/easydatapack/api/enchantments/CustomEnchantment.Builder.html#method.summary).

## Examples

<details><summary>Telekinesis</summary>
<p>

```java
EasyDatapackAPI.registerCustomAdder(adder -> {
    try {
        CustomEnchantment enchantment = new CustomEnchantment.Builder("Telekinesis", "telekinesis", item -> { String name = item.getType().toString(); return name.endsWith("_SHOVEL") || name.endsWith("_PICKAXE") || name.endsWith("_AXE"); }, EnchantmentTarget.TOOL)
                .anvilMergeCost(level -> 10 * level)
                .tradeCost(level -> 10 * level)
                .tradeable(false)
                .discoverable(false)
                .rarity(EnchantmentRarity.VERY_RARE)
                .eventListener(TelekinesisEnchantment.class) //Class for this can be found below
                .build();
        
        adder.register(enchantment);
    } catch (EasyDatapackException e) {
        e.printStackTrace();
    }
});
```
```java
public class TelekinesisEnchantment implements Listener {
    private final CustomEnchantment enchantment;

    public TelekinesisEnchantment(CustomEnchantment enchantment) {
        this.enchantment = enchantment;
    }

    @EventHandler
    public void onBlockBreak(BlockBreakEvent event) {
        if (event.getBlock().getState() instanceof Container) {
            return;
        }

        Player player = event.getPlayer();
        if (player.getGameMode() == GameMode.CREATIVE || player.getGameMode() == GameMode.SPECTATOR) {
            return;
        }
        if (player.getInventory().firstEmpty() == -1) {
            return;
        }

        ItemStack item = player.getInventory().getItemInMainHand();
        if (!this.enchantment.hasEnchantment(item)) {
            return;
        }

        event.setDropItems(false);
        for (ItemStack drop : event.getBlock().getDrops(item)) {
            player.getInventory().addItem(drop);
        }
    }
}
```

</p>
</details>