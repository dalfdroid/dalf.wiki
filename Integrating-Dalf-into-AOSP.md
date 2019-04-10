We need to fork some of the repositories in AOSP to build Dalf. At the moment, we have the following forks:

**Note:** The main (stable) branch in all of the below repositories is `heimdall-v0.1-android-8.1.0_r1`. All the development should be done in a separate (feature) branch and then merged into the main branch after basic testing.

- [**[SEE ADDITIONAL STEPS](#additional-steps-for-frameworksbase)**] `platform/frameworks/base`: [fork](https://github.com/dalfdroid/platform_frameworks_base), [original](https://android.googlesource.com/platform/frameworks/base.git/+/android-8.1.0_r1)
- `platform/packages/apps/Settings`: [fork](https://github.com/dalfdroid/platform_packages_apps_settings), [original](https://android.googlesource.com/platform/packages/apps/Settings.git/+/android-8.1.0_r1)
- `platform/packages/apps/PermissionsPluginController`: [fork](https://github.com/dalfdroid/platform_packages_apps_permissionsplugincontroller)
- `platform/build/target`: [fork](https://github.com/dalfdroid/platform_build_target), [original](https://android.googlesource.com/platform/build/+/master/target/)
- `platform/frameworks/av`: [fork](https://github.com/dalfdroid/platform_frameworks_av), [original](https://android.googlesource.com/platform/frameworks/av/+/android-cts-8.1_r1)
- `platform/system/sepolicy`: [fork](https://github.com/dalfdroid/platform_system_sepolicy), [original](https://android.googlesource.com/platform/system/sepolicy/+/android-8.1.0_r1)

If you are building AOSP from scratch, see the "using repo" instructions below. Otherwise, if you already have the AOSP set up, you can choose the manual integration instructions below.

## Using repo to integrate forked repositories into AOSP

1. Create the `.repo/local_manifests` directory in your root AOSP directory:

    $ mkdir -p .repo/local_manifests

2. Create a new `001-dalf.xml` file in the newly created `local_manifests` directory:

    $ cd .repo/local_manifests
    $ touch 001-dalf.xml

3. Open the newly created `001-dalf.xml` in a text editor and add the following contents to the file:

    ```xml
    <manifest>
      <remote name="github" fetch="ssh://git@github.com" />

      <remove-project name="platform/frameworks/base" />
      <project path="frameworks/base" name="dalfdroid/platform_frameworks_base"
           revision="heimdall-v0.1-android-8.1.0_r1" remote="github" groups="pdk-cw-fs,pdk-fs" />

      <remove-project name="platform/frameworks/av" />
      <project path="frameworks/frameworks/av" name="dalfdroid/platform_frameworks_av"
           revision="heimdall-v0.1-android-8.1.0_r1" remote="github" groups="pdk" />

      <remove-project name="platform/packages/apps/Settings" />
      <project path="packages/apps/Settings" name="dalfdroid/platform_packages_apps_settings"
           revision="heimdall-v0.1-android-8.1.0_r1" remote="github" groups="pdk-fs" />

      <remove-project name="platform/system/policy" />
      <project path="system/sepolicy" name="dalfdroid/platform_system_sepolicy" 
           revision="heimdall-v0.1-android-8.1.0_r1" remote="github" groups="pdk" />

      <project path="packages/apps/PermissionsPluginController" name="dalfdroid/platform_packages_apps_permissionsplugincontroller"
           revision="heimdall-v0.1-android-8.1.0_r1" remote="github" />

    </manifest>
    ```

4. Run `repo --force-sync`

5. Update the branches used in the forked projects:

    ```bash
    $ repo forall frameworks/base packages/apps/Settings packages/apps/PermissionsPluginController -c 'git checkout -b heimdall-v0.1-android-8.1.0_r1 --track github/heimdall-v0.1-android-8.1.0_r1 && git pull'
    ```

6. Rebuild AOSP and make sure it works.

## Manual integration instructions

1. Navigate to the project folder you want to manually integrate in your AOSP root. For example, if you wanted to integrate `platform/packages/apps/Settings`:

    $ cd packages/apps/Settings

2. While in the project folder, add the github repository. To continue the previous example:

    $ git remote add github https://github.com/dalfdroid/platform_packages_apps_settings.git

3. While still in the project folder, switch to the heimdall branch. To continue the previous example:

    $ git checkout -b heimdall-v0.1-android-8.1.0_r1 --track github/heimdall-v0.1-android-8.1.0_r1
    $ git pull
     
    **Note:** Separate fetch and checkout steps as shown below, if you get the error: "Cannot update paths and switch to branch 'heimdall-v0.1-android-8.1.0_r1' at the same time".

    $ git fetch github heimdall-v0.1-android-8.1.0_r1
    $ git checkout heimdall-v0.1-android-8.1.0_r1
    $ git pull


4. Rebuild AOSP and make sure it works.

## Additional steps for `frameworks/base`

These additional steps are required to compile the dependency libraries for plugins.

1. Install `gradle` in your machine.
2. Install the Android SDK (API version 27).
3. Set the `ANDROID_HOME` environment variable to point to your SDK location. You can do it in your shell script, or just in the shell environment where you compile AOSP. For example:

    $ export ANDROID_HOME=~/Android/Sdk

4. Now try running the following commands. It should complete without any errors and the build outputs should be in `build/libs/PermissionsPluginLibrary-baseAPI.jar`.

    $ cd $ANDROID_BUILD_TOP/frameworks/base/packages/PermissionsPluginHelper
    $ gradle -b libraries.gradle --rerun-tasks buildAllLibraries