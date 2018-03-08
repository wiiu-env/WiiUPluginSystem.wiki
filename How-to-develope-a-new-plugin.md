# Requirements:

Before you can develope a plugin, you need to set up your envrionment:  
* **Required:** [Setting up the Toolchain](https://github.com/Maschell/WiiUPluginSystem/wiki/Setting-up-the-Toolchain)
* **Required:** [Installing the required libraries](https://github.com/Maschell/WiiUPluginSystem/wiki/Installing-the-required-libraries)
* _Optional:_   [Setting up an IDE](https://github.com/Maschell/WiiUPluginSystem/wiki/Setting-up-an-IDE)

# Templates /  Examples

An example plugin can be found here:  
https://github.com/Maschell/WiiUPluginSystem/tree/master/plugins/example_plugin
A template for Code::Blocks can be found here:  
https://github.com/Maschell/WiiUPluginSystem/wiki/Using-project-templates-in-Code::Blocks

Both ways provide a Makefile that is compatible with the plugin system.

## Tweaking the Makefile

### Adding more source / include / data folder
TODO
### Adding libraries
TODO

# Simple example
This is on of the simplest plugin possible:  
``` C
#include <wups.h> 

// Mandatory plugin information.
WUPS_PLUGIN_NAME("Plugin template");
WUPS_PLUGIN_DESCRIPTION("Description");
WUPS_PLUGIN_VERSION("v1.0");
WUPS_PLUGIN_AUTHOR("USERNAME");
WUPS_PLUGIN_LICENSE("BSD");

// Gets called once the loader exists.
ON_APPLICATION_START(){
    InitOSFunctionPointers();
    InitSocketFunctionPointers();

    log_init();
    DEBUG_FUNCTION_LINE("ON_APPLICATION_PLUGIN\n");
}
```
