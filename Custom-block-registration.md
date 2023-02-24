# Registration

Here is the most basic registration possible:
```java
EasyDatapackAPI.registerCustomAdder(adder -> {
    try {
        CustomBlock block = new CustomBlock.Builder("My Block", "my_block", 123456, false, false, false, false, false, true, CustomBlock.Parent.MUSHROOM_STEM)
                .build();
        adder.register(block);
    } catch (EasyDatapackException e) {
        e.printStackTrace();
    }
});
```
All those booleans compose the different faces of the selected block state to override. You have [3 base blocks](https://imdabigboss.github.io/EasyDatapack/javadoc/com/github/imdabigboss/easydatapack/api/blocks/CustomBlock.Parent.html#enum.constant.detail) to choose from.<br>
You can find all the different modifiers to further customise your block [here](https://imdabigboss.github.io/EasyDatapack/javadoc/com/github/imdabigboss/easydatapack/api/blocks/CustomBlock.Builder.html#method.summary)

# Where can I get a list of block states I can use?

You could have a look at [this pack](https://www.planetminecraft.com/texture-pack/bonus-mushroomblocks) to find them all.