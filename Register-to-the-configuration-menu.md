# Overview
Plugins can register add their configuration to the configuration menu. This menu can be opened during gameplay to configure plugins.

# Register configuration
To register a configuration to the plugin loader, the plugin need use the `WUPS_GET_CONFIG` macro. **This macro does only work in a C++ Context**.  
Usage:
```C++
#include <wups/config.h>

WUPS_GET_CONFIG() {
    WUPSConfig* config = new WUPSConfig("Example plugin");

    // setting up the the config

    return config;
}
```
The macro needs to return a **heap pointer** to a [WUPSConfig](https://github.com/Maschell/WiiUPluginSystem/blob/master/wups_include/wups/config/WUPSConfig.h) object. The loader will take of deleting the object.

## Structure of a `WUPSConfig`
A `WUPSConfig` is the top-level object which contains all information needed to created a configuration menu for a plugin. It contains __categories__ which themself contain the actual __items__. The structure is illustrated in the following:
```
WUPSConfig ("HID to VPAD")
    |
    |--> WUPSConfigCategory ("Main")
    |            |
    |            |--> WUPSConfigItem ("Enable rumble")
    |            |--> WUPSConfigItem ("Enable network client")
    |
    |--> WUPSConfigCategory ("Controller Mapping")
                 |
                 |--> WUPSConfigItem ("Gamepad mapping")
                 |--> WUPSConfigItem ("Pro controller 1 mapping")
   [...]
```
A detailed documentation of all functions of a `WUPSConfig` can be found in the [header](https://github.com/Maschell/WiiUPluginSystem/blob/master/wups_include/wups/config/WUPSConfig.h).  
## Adding a category - WUPSConfigCategory
As said before, the `WUPSConfig` contains one or more categories. To create a category, you simply use the `WUPSConfigCategory * addCategory(std::string categoryName)` on a `WUPSConfig` object.
```C++
#include <wups/config.h>

WUPS_GET_CONFIG() {
    WUPSConfig* config = new WUPSConfig("Example plugin");
    //Create a new category
    WUPSConfigCategory* catOther = config->addCategory("Other");
    // setting up the the config

    return config;
}
```
It's also possible to add an existing `WUPSConfigCategory` using `WUPSConfigCategory * addCategory(WUPSConfigCategory * category)`. A detailed documentation of all functions can be found in the [header](https://github.com/Maschell/WiiUPluginSystem/blob/master/wups_include/wups/config/WUPSConfigCategory.h).  
You don't have to take care of deleting the created `WUPSConfigCategory`, the plugin loader will do that for you.
