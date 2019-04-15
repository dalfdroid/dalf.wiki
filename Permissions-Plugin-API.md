The plugin API is defined by a main service class and data interposers. It may be easier to follow the details below while observing how the [GeoIndPlugin](https://github.com/dalfdroid/plugin_geoind), a location plugin for Dalf, is implemented in practice.

### Building the API library

When developing a plugin using Android Studio, you need the API libraries. If you have cloned the [frameworks/base](https://github.com/dalfdroid/platform_frameworks_base) repository, you may build it as follows:

```
$ cd frameworks/base
$ cd packages/PermissionsPluginHelper
$ gradle -b libraries.gradle buildAllLibraries
```

If the build was successful, you should see the output `.jar` files in `build/libs`.

### Defining the plugin manifest

The plugin's manifest is a `PermissionsPlugin.json` file located in the `src/main/assets` directory of the plugin app. The following is an example:

```json
{
  "permissionsplugin": {
    "supportsPkg": ["*"],
    "interposesOn": ["location"],
    "activateOnInstall" : false
  }
}
```

The table below describes the fields in the manifest file.

| Key | Type | Description |
|-|-|-|
| `supportsPkg` | string array | The packages that are supported by the plugin. Use an asterix to indicate it supports all packages.
| `interposesOn` | string array | The APIs that the plugin will interpose on.
| `activateOnInstall` | boolean | Activate the plugin on install and apply it to all supported packages and all supported APIs.

### Defining the main service class

The main service class in the plugin must return a binder object of the type [`PluginService`](https://github.com/dalfdroid/platform_frameworks_base/blob/heimdall-v0.1-android-8.1.0_r1/core/java/android/os/PluginService.java). It must also return valid data interposers for each of the APIs it is hooking. Here's a simple example:

```java
package blind.al.simpleplugin;

import android.app.Service;
import android.content.Intent;
import android.os.IBinder;
import android.os.IPluginLocationInterposer;
import android.os.PluginService;
import android.os.RemoteException;

public class PluginMain extends Service {

    PluginLocationInterposer locationInterposer = new PluginLocationInterposer();

    @Override
    public IBinder onBind(Intent intent) {
        return mBinder;
    }

    private final PluginService mBinder = new PluginService() {
        @Override
        public IPluginLocationInterposer getLocationInterposer() throws RemoteException {
            return locationInterposer;
        }
    };
}

```

### Defining the Android manifest file

After creating the main service class, you have to define it in the Android manifest file. For example:

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="blind.al.simpleplugin">

    <application android:allowBackup="true">
        <service android:enabled="true" android:name=".PluginMain" android:exported="true" android:process=":remote">

            <intent-filter>
                <action android:name="blind.al.simpleplugin.PluginMain"></action>
            </intent-filter>
        </service>
    </application>

</manifest>
```

1. You need to define the `<service>` with the name of your service class (prepended with a `.`), and also define the properties that make it an exported service that runs in a separate process. 

2. You also need to specify an intent filter with an action that consists of a fully-qualified name to your plugin. This intent will be used by the framework to bind to your plugin.

3. Since this service will be like a regular android service, you may request permissions to access other data types, start the service on boot, and use other services, as per your plugin requirements.

### Supported interposers

The table below summarizes the kinds of data that may be interposed by a plugin. This table is subject to change as Dalf's development continues. The **Class** column indicates the class that plugin must extend when defining the corresponding data interposer.

| **Data type** | **API name** | **Class to extend** | **API** |
|-|-|-|-|
| Location | `location` | `IPluginLocationInterposer.Stub` | [`IPluginLocationInterposer`](https://github.com/dalfdroid/platform_frameworks_base/blob/heimdall-v0.1-android-8.1.0_r1/core/java/android/os/IPluginLocationInterposer.aidl) |
| Contacts | `contacts` | `IPluginContactsInterposer.Stub` | [`IPluginContactsInterposer`](https://github.com/dalfdroid/platform_frameworks_base/blob/heimdall-v0.1-android-8.1.0_r1/core/java/android/os/IPluginContactsInterposer.aidl) |
| Calendar | `calendar` | `IPluginCalendarInterposer.Stub` | [`IPluginCalendarInterposer`](https://github.com/dalfdroid/platform_frameworks_base/blob/heimdall-v0.1-android-8.1.0_r1/core/java/android/os/IPluginCalendarInterposer.aidl)
| Image frames from the camera | `camera` | `PluginCameraInterposer` | [`IPluginCameraInterposer`](https://github.com/dalfdroid/platform_frameworks_base/blob/heimdall-v0.1-android-8.1.0_r1/core/java/android/os/IPluginCameraInterposer.java) |
| Access to files on the external storage | `storage` | `IPluginStorageInterposer.Stub` | [`IPluginStorageInterposer`](https://github.com/dalfdroid/platform_frameworks_base/blob/heimdall-v0.1-android-8.1.0_r1/core/java/android/os/IPluginStorageInterposer.aidl)