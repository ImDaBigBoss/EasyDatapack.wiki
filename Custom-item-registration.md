# Generic custom item

This is the most basic setup for an item that you can have:

```java
EasyDatapackAPI.registerCustomAdder(adder -> {
    try {
        CustomItem item = new CustomItem.Builder(1, "my-item", "My Item", Material.CLOCK).build();
        adder.register(item);
    } catch (EasyDatapackException e) {
        e.printStackTrace();
    }
});
```

But it's boring! That item does nothing! Well you're right, that' why there are some modifiers for the builder which you can find [here](https://github.com/ImDaBigBoss/EasyDatapack/blob/master/api/src/main/java/com/github/imdabigboss/easydatapack/api/items/CustomItem.java) inside the sub-class `Builder`.

## Examples

<details><summary>Fireball</summary>
<p>

```java
EasyDatapackAPI.registerCustomAdder(adder -> {
    try {
        CustomItem item = new CustomItem.Builder(1, "fireball", "Fireball", Material.FIRE_CHARGE)
                .itemUseEvent(event -> {
                    event.getItem().setAmount(event.getItem().getAmount() - 1);

                    Player player = event.getPlayer();
                    for (Player tmp : this.getServer().getOnlinePlayers()) {
                        tmp.playSound(player.getLocation(), Sound.ITEM_FIRECHARGE_USE, 1, 1);
                    }

                    Location eye = player.getEyeLocation();
                    Location loc = eye.add(eye.getDirection().multiply(1.2));
                    Fireball fireball = (Fireball) loc.getWorld().spawnEntity(loc, EntityType.FIREBALL);
                fireball.setVelocity(loc.getDirection().normalize().multiply(2));
                        fireball.setShooter(player);
                })
                .lore("Right click to shoot")
                .build();

        adder.register(item);
    } catch (EasyDatapackException e) {
        e.printStackTrace();
    }
});
```

</p>
</details>

<details><summary>Quick bow</summary>
<p>

```java
EasyDatapackAPI.registerCustomAdder(adder -> {
    try {
        CustomItem item = new CustomItem.Builder(1, "quick_bow", "Quick Bow", Material.CLOCK)
                .itemUseEvent(event -> {
                    Player player = event.getPlayer();
                    if (!AmmunitionUtil.usePlayerAmo(player, Material.ARROW)) {
                        return;
                    }

                    for (Player tmp : this.getServer().getOnlinePlayers()) {
                        tmp.playSound(player.getLocation(), Sound.ENTITY_ARROW_SHOOT, 1, 1);
                    }

                    Location eye = player.getEyeLocation();
                    Location loc = eye.add(eye.getDirection().multiply(1.2));
                    Arrow arrow = (Arrow) loc.getWorld().spawnEntity(loc, EntityType.ARROW);
                    arrow.setVelocity(loc.getDirection().normalize().multiply(2));
                    arrow.setShooter(player);
                    arrow.setGravity(true);
                })
                .lore("Shoots arrows with no", "recharge time!")
                .hideFlags(true)
                .build();
        
        adder.register(item);
    } catch (EasyDatapackException e) {
        e.printStackTrace();
    }
});
```

</p>
</details>

# Custom tools

This is the most basic tool setup:

```java
EasyDatapackAPI.registerCustomAdder(adder -> {
    try {
        CustomItem item = new CustomToolItem.Builder(1, "my_tool", "My Tool", Material.CLOCK, 10, 1).build();
        adder.register(item);
    } catch (EasyDatapackException e) {
        e.printStackTrace();
    }
});
```

All the tool modifiers can be found [here](https://github.com/ImDaBigBoss/EasyDatapack/blob/master/api/src/main/java/com/github/imdabigboss/easydatapack/api/items/CustomToolItem.java) inside the sub-class `Builder`. Most of them are the same as the generic custom item modifiers.

## Examples

<details><summary>Thunder hammer</summary>
<p>

```java
EasyDatapackAPI.registerCustomAdder(adder -> {
    try {
        CustomItem item = new CustomToolItem.Builder(1, "thunder_hammer", "Thunder Hammer", Material.CLOCK, 35, 0.5)
                .playerHitEntityEvent(event -> {
                    for (Player player : this.getServer().getOnlinePlayers()) {
                        player.playSound(event.getEntity().getLocation(), Sound.ENTITY_LIGHTNING_BOLT_THUNDER, 1, 1);
                    }
                })
                .lore("Show off", "- Slow but strong", "- Knockback 5")
                .enchantment(Enchantment.KNOCKBACK, 5)
                .unbreakable(true)
                .hideFlags(true)
                .build();

        adder.register(item);
    } catch (EasyDatapackException e) {
        e.printStackTrace();
    }
});
```

</p>
</details>

<details><summary>Super Hammer</summary>
<p>

```java
List<Location> blocksToProcessLoc = new ArrayList<>();
        
EasyDatapackAPI.registerCustomAdder(adder -> {
    try {
        CustomItem item = new CustomToolItem.Builder(1, "super_hammer", "Super Hammer", Material.NETHERITE_PICKAXE, 5, 1)
                .playerBreakBlockEvent(event -> {
                    if (blocksToProcessLoc.contains(event.getBlock().getLocation())) {
                        blocksToProcessLoc.remove(event.getBlock().getLocation());
                        return;
                    }

                    Player player = event.getPlayer();
                    ItemStack handItem = player.getInventory().getItemInMainHand();

                    Location location = event.getBlock().getLocation();
                    for (int x = location.getBlockX() - 1; x <= location.getBlockX() + 1; x++) {
                        for (int y = location.getBlockY() - 1; y <= location.getBlockY() + 1; y++) {
                            for (int z = location.getBlockZ() - 1; z <= location.getBlockZ() + 1; z++) {
                                Block block = location.getWorld().getBlockAt(x, y, z);
                                Location blockLocation = block.getLocation();
                                if (blockLocation.equals(location)) {
                                    continue;
                                }

                                if (block.isLiquid() || BlockUtil.UNBREAKABLE_BLOCKS.contains(block.getType())) {
                                    continue;
                                }

                                blocksToProcessLoc.add(blockLocation);
                                BlockUtil.breakBlock(this.getServer(), player, block, handItem);
                            }
                        }
                    }
                })
                .lore("Break a 3x3x3 area of blocks")
                .hideFlags(true)
                .unbreakable(true)
                .enchantment(Enchantment.KNOCKBACK, 2)
                .build();

        adder.register(item);
    } catch (EasyDatapackException e) {
        e.printStackTrace();
    }
});
```

</p>
</details>

# Custom hats

Custom hats are just like generic custom items, but they have a few extra features under the hood that allow you to wear them. They have exactly the same builder modifiers as generic custom items.

```java
EasyDatapackAPI.registerCustomAdder(adder -> {
    try {
        CustomItem item = new CustomHatItem.Builder(1, "my_hat", "My Hat", Material.CLOCK).build();
        adder.register(item);
    } catch (EasyDatapackException e) {
        e.printStackTrace();
    }
});
```

## Examples

<details><summary>Party Hat</summary>
<p>

```java
EasyDatapackAPI.registerCustomAdder(adder -> {
    try {
        CustomItem item = new CustomHatItem.Builder(1, "party_hat", "Party Hat", Material.CLOCK)
                .lore("It's party time!")
                .build();

        adder.register(item);
    } catch (EasyDatapackException e) {
        e.printStackTrace();
    }
});
```

</p>
</details>