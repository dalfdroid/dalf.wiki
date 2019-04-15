A plugin is an Android application and it consists of a **service**. Similar to Android apps, it runs as a separate process in the background and is subject to the same protection system as the rest of Android. For instance, it may not access location data without requesting permissions from the user.

A plugin will register its interest to perturb certain classes of data. In response, Dalf will invoke the plugin via IPC to perform the perturbation whenever necessary.

## High-level steps

At a high-level, writing a plugin involves the following steps:

1. Writing an Android service app.

2. Defining the main service class and the data interposers.

3. Defining a manifest file that identifies the app as a plugin and sets various plugin configuration information.

## Example

Take a look at the [GeoIndPlugin](https://github.com/dalfdroid/plugin_geoind) repository to look at an example of a plugin. It may be easier to follow this plugin while consulting the [Permissions Plugin API](https://github.com/dalfdroid/dalf/wiki/Permissions-Plugin-API) page

- The manifest file is located [here](https://https://github.com/dalfdroid/plugin_geoind/blob/master/app/src/main/assets/PermissionsPlugin.json).
- The libraries that the plugin depends on are located [here](https://https://github.com/dalfdroid/plugin_geoind/tree/master/app/libs).
- The code in the plugin that interposes and modifies location data may be viewed [here](https://https://github.com/dalfdroid/plugin_geoind/blob/master/app/src/main/java/blind/al/geoindplugin/PluginLocationInterposer.java).