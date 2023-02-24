## Prerequisites

* Before you can do anything, you need a basic PaperMC plugin setup. If you need help with that, read [the PaperMC](https://docs.papermc.io/paper/dev/project-setup) and [the Spigot](https://www.spigotmc.org/wiki/spigot-plugin-development/) documentation.
* Download the latest version of the backend plugin from the [releases page](https://github.com/ImDaBigBoss/EasyDatapack/releases) and add it to your server.

## Adding the API as a dependency

First of all, you're going to need to add the API to your Maven pom or Gradle files:

```xml
<dependency>
  <groupId>com.github.imdabigboss.easydatapack</groupId>
  <artifactId>api</artifactId>
  <version>1.1</version>
  <scope>provided</scope>
</dependency>
```
Please note that the version will probably not be up to date. You can check the [the releases page](https://github.com/ImDaBigBoss/EasyDatapack/releases) to get the current version number.

Next comes setting the backend as a dependency for your plugin, add `depend: [EasyDatapack]` to your plugin's `plugin.yml` file.

## Custom component registration

Custom component registration happens **before** your plugin's `onEnabled` function is called, meaning that your plugin won't be initialized. Therefore, you will need to register a function to be called when the backend is ready like this:

```java
@Override
public void onLoad() {
    EasyDatapackAPI.registerCustomAdder((adder) -> {

    });
}
```

**Make sure to put this inside the `onLoad` function!**

You can call any of the functions in the `CustomAdder` class passed as a variable to your function. Refer to the other wiki pages for more specific information about actual components.