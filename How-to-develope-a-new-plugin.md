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
This is one of the simplest plugin possible:  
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

// Lets replace FSOpenFile
DECL_FUNCTION(int, FSOpenFile, FSClient *pClient, FSCmdBlock *pCmd, const char *path, const char *mode, int *handle, int error) {
    int result = real_FSOpenFile(pClient, pCmd, path, mode, handle, error);

    log_printf("FSOpenFile called for folder %s! Result %d\n",path,result);
    return result;
}

// Replace it.
WUPS_MUST_REPLACE(FSOpenFile, WUPS_LOADER_LIBRARY_COREINIT, FSOpenFile);
```
This code does serval things. At first it includes the wups header `<wups.>` which is needed to use any WUPS related functions / macros. 
 
### Meta information
After that, multiple macros will define the meta information of the plugin. These are **mandatory**.All macros take string as an argument. Here is an overview over all meta information macros:

|  Macro | Description |
|---|---|
| WUPS_PLUGIN_NAME | Name of the plugin |
| WUPS_PLUGIN_DESCRIPTION  | Short description of the plugin |
| WUPS_PLUGIN_VERSION  | Plugin version |
| WUPS_PLUGIN_AUTHOR | Author(s) of the plugin |
| WUPS_PLUGIN_LICENSE | The license of the plugin |

The plugin also stores some "hidden" meta information that will be generated automatically. More information can be found: here (TODO)

## Hooks
The plugin system provides serveral hooks the plugin can use.
An overview of all hooks can be found here:

------
### ON_APP_STATUS_CHANGED(status)
**Arguments:**
- wups_loader_app_status_t: the current status of the application.  

**Gets called when:**  

This hook gets called whenever the status of the running application changes.  

**Notes:**  

A list of possible values for the arguement can be found here:

| Value | Description |
|---|---|
| WUPS_APP_STATUS_FOREGROUND | App is now running in foreground | 
| WUPS_APP_STATUS_BACKGROUND | App is now running in background  (e.g. the home menu has been called)|
| WUPS_APP_STATUS_CLOSED | App is going to be closed  |
| WUPS_APP_STATUS_UNKNOWN | Unknown status. |

------
### INITIALIZE_PLUGIN()
**Arguments:**
- none

**Gets called when:**  

The plugin was successfully loaded by the plugin loader and the loader is going to exit.

**Notes:**  

Everytime the loader gets opened, existing plugins get unloaded. This means it's possible that the hook is called more than once during the console runtime. Effectivly the hook is called when the loader exists and the plugin is active.

------
### DEINITIALIZE_PLUGIN()
**Arguments:**
- none

**Gets called when:**  

The plugin was active and the loader gets re-opened.

**Notes:**  

Everytime the loader gets opened, existing plugins get unloaded. Before the actual unloading, this hook gets called.

------
### ON_APPLICATION_START(myargs)
**Arguments:**
- wups_loader_app_started_args_t: arguments provided by the loader.

**Gets called when:**  

Gets called when a application was started, but **before** the function were patched. The given arguments provides some extra information. Check the notes for detailed information.

**Notes:**  
If you want to hook into the application start, but **after** the function were patched, use the _ON_FUNCTIONS_PATCHED_ hook. Both hook, together with the actual function patching will be done by plugin. This means other plugin may have already patched functions which interfer function results.  

wups_loader_app_started_args_t is a struct with the following elements:  
``` C
typedef struct wups_loader_app_started_args_t {
     bool sd_mounted;    // is true when an sd card was mounted.
     bool usb_mounted;   // is true when an usb device was mounted.
} wups_loader_app_started_args_t;
```
Make sure to use the FS_Access() macro to actually get access to the sd/usb device. Read the following page for detailed information: TODO

------
### ON_APPLICATION_START()
**Arguments:**
- none

**Gets called when:**  

Gets called when a application was started, but **after** the function were patched.

**Notes:**  
If you want to hook into the application start, but **before** the function were patched, use the _ON_FUNCTIONS_PATCHED_ hook. Both hook, together with the actual function patching will be done by plugin. This means other plugin may have already patched functions which interfer function results.  


------
### ON_APPLICATION_ENDING()
**Arguments:**
- none

**Gets called when:**  

Gets called when the application is ending.

**Notes:**  
This hook gets called whenever the console uses ___PPCExit()_. This may be too late for some applications. As an alternative you could also use the __ON_APP_STATUS_CHANGED__ hook and check for the _WUPS_APP_STATUS_CLOSED_ status. This indicates the request of closing the running application. For more information check the _ON_APP_STATUS_CHANGED_ hook.



------
### ON_VYSNC()
**Arguments:**
- none

**Gets called when:**  

Gets called when the console is waiting for VSync, which is on each (rendered) frame.

**Notes:**  
This hook gets called **before** the console actually calls _GX2WaitForVsync_.



## Function replacing