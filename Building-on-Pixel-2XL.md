Building and flashing AOSP on the Pixel 2 XL (codenamed `taimen`), especially for the very first time, might not be trouble-free depending on your OS configuration. This page serves to list all common gotchas so that others may follow.

## Important information

- Branch: `android-8.1.0_r1`
- Build number: `OPM1.171019.011`
- Supported devices: Pixel 2 XL, Pixel 2, Pixel XL, Pixel, Pixel C, Nexus 6P, Nexus 5X

**Note**: Although, below instructions are for Pixel 2XL, it is easy to modify them for any of the above supported devices by updating device-specific steps. 

## Unlocking the phone

These are just the high-level items you need to do. See the "Unlocking the Bootloader" section of the [AOSP build guide](https://source.android.com/setup/build/running#unlocking-the-bootloader) for more detailed steps.

1. Enable USB debugging.
2. Enable OEM unlocking.
3. While the phone is in the bootloader mode, run `fastboot flashing unlock` and `fastboot flashing unlock_critical`. You will need to physically interact with the screen to confirm that you want to unlock the device.

## Building AOSP 8.1 with GAPPS and vendor binaries

Because of some Pixel 2XL quirks, it is not trivial to build AOSP and then install a GApps package such as 
[OpenGApps](https://opengapps.org/). An easier solution is to build AOSP with GApps bundled. The following demonstrates how:

1. First, follow the official AOSP [guide](https://source.android.com/setup/build/downloading) to download 
the source (for branch `android-8.1.0_r1`). Proceed to step 2 after you finish the `repo sync`.

2. Now, you will integrate OpenGApps into AOSP.

    First, follow the **first three** steps in the README.md file of the [opengapps aosp_build] 
   (https://github.com/opengapps/aosp_build) git repository.
      * Add the opengapps projects to the default manifest file in `${ANDROID_BUILD_TOP}/.repo/manifests/default.xml`.
      * Modify the `${ANDROID_BUILD_TOP}/device/google/taimen/device.mk` file to set the desired OpenGApps variant 
    (recommended option: `GAPPS_VARIANT :=  nano`).
      * Include the opengapps-packages.mk file by adding the following line in `${ANDROID_BUILD_TOP}/device/google/taimen/device.mk` 

      > $(call inherit-product, vendor/opengapps/build/opengapps-packages.mk)

    Next, in the `${ANDROID_BUILD_TOP}/device/google/taimen/aosp_taimen.mk` file, change the existing `PRODUCT_RESTRICT_VENDOR_FILES` variable to `false` (i.e., `PRODUCT_RESTRICT_VENDOR_FILES := false`) to address a known [issue](https://github.com/opengapps/aosp_build/issues/146).

    Finally, do another `repo sync`. This will pull all the OpenGApps binaries into your AOSP directory.

3. Now you need to get all the vendor binaries. **Do not** follow the instructions in the official AOSP build. Instead, use the [aosp-prepare-vendor](https://github.com/anestisb/android-prepare-vendor) repository.

    First, clone the repository into your local machine.

    Second, assuming you're on Linux, scroll past the commands below to read the notes, and then run the commands within the cloned repository directory.

       $ mkdir tmp && mkdir out
       $ export TMPDIR=tmp
       $ sudo -E ./execute-all.sh -d taimen -b "OPM1.171019.011" -o out --full --yes
       $ sudo chown -R $USER:$USER out/taimen
       $ cp -R out/taimen/opm1.171019.011/vendor <ROOT_AOSP_DIR>

     **Note**: It is not recommended practice to run scripts with `sudo`, especially those downloaded from the Internet. In this case, it's done so that the scripts can use the loopback interface  to mount the factory images (i.e., `mount -o loop`) and extract all the proprietary blobs. If you run it without `sudo`, the script will try to use FUSE tools such as `ext4fuse` and that might work for you (it didn't for me). You assume all responsibility if something goes wrong.

     The `execute-all.sh` command downloads the factory binaries, processes them, and produces a `vendor` directory in `out/taimen/opm1.171019.011`. The `cp` command above copies that into root AOSP directory.

4. Now you are ready to build AOSP. Either follow the rest of the official AOSP [guide](https://source.android.com/setup/build/building) or if you have already set up your build environment, simply run a `make -j4`.

## Installing TWRP recovery

Download TWRP for Pixel 2 and follow instruction given [here](https://twrp.me/google/googlepixel2.html).
1. Download both img and zip file.
2. `fastboot boot path/to/twrp.img`
3. `adb push path/to/twrp.zip /sdcard/`

## Wiping your device

1. Download TWRP (version 3.2.3, at the time of writing.)
2. Reboot your device to the boot loader.
3. Boot to TWRP: `fastboot boot twrp-3.2.3-0-taimen.img`
4. Go to Wipe --> Advanced Wipe, and wipe "Dalvik / ART Cache", "System", and "Data".
5. Reboot to bootloader.
6. Flash a clean version of AOSP: `fastboot flashall`

## Troubleshooting common errors

### Build fails due to "flex-2.5.39: loadlocale.c:130: _nl_intern_locale_data: Assertion failed"

According to posts such as [this one](https://stackoverflow.com/questions/49301627/android-7-1-2-armv7), this may be fixed by doing `export LC_ALL=C` before running `make`. 

This did **not** work for me. Instead, I had to use a prebuilt version of flex from the [master branch](https://android.googlesource.com/platform/prebuilts/build-tools/+/959ea284c41b1be5283f9eca421f1124c1ff5100/linux-x86/bin/) of AOSP (see [this](https://groups.google.com/forum/#!topic/android-building/0kzPnw3akxg) discussion for more info). To use this new flex binary, do the following:

1. In your root AOSP directory, go to `prebuilts/misc/linux-x86/flex` and backup the existing `flex-2.5.39` binary by renaming it to `flex-2.5.39.old`.
2. Download the flex binary from the master branch linked earlier. (For convenience, it's also attached here: [flex](/uploads/c5a7bbe5f7dec7d76682c43e69defedc/flex)).
3. Move this flex binary into `prebuilts/misc/linux-x86/flex` and rename it to `flex-2.5.39`.

Re-run `make` and the build should proceed normally.

### Unable to flash AOSP with GApps because of bootloader version error.

When you try flash AOSP, it might fail with the error:

```
Device version-bootloader is 'TMZ20j'.
Update requires 'TMZ12g'.
```

To resolve this:

1. Make sure your device is unlocked.
1. Flash the `OPM1.171019.011` [factory images](https://dl.google.com/dl/android/aosp/taimen-opm1.171019.011-factory-2df1c1cb.zip) on your device. This will downgrade the bootloader to the required version.
2. Wipe your device (see instructions above).
3. Flash AOSP.

### Permission issue when connecting through ADB

If you get the following error when running `adb devices` command, a likely problem is the missing udev rules for android. Follow the steps specified in [this repo](https://github.com/M0Rf30/android-udev-rules) to create appropriate udev rules.

```
no permissions (user in plugdev group; are your udev rules wrong?); see [http://developer.android.com/tools/device.html]
```

### Phone setup screen frozen/does not proceed/keeps looping

If during the phone setup (first start) the phone setup screen keeps looping (does not proceed to the next step), you may need to disable verity by running the following commands in your terminal with phone connected.

```
adb root
adb disable-verity
adb reboot
```