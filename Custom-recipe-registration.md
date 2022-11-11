Recipes are very simple to add, they are just the default Spigot API recipes, you are just given a simple way to add them with items. Usage of this API for it is optional.

```java
EasyDatapackAPI.registerCustomAdder(adder -> {
    try {
        Recipe recipe = ...
        adder.register(recipe);
    } catch (EasyDatapackException e) {
        e.printStackTrace();
    }
});
```