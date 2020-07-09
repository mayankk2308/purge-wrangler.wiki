This document is the official script guide and guarantees accuracy. There are many articles and video tutorials in many languages across the web and **many are not accurate or outdated**. This document will guide you through the entire eGPU setup process. If you started by clicking the **Clone or download** button on the main page, then you've already started wrong. This guide aims to go through the majority of the steps required for setting up the system correctly.

Before moving forward, I suggest **opening up this guide on a phone or tablet** as the steps will require rebooting your Mac as you go along. If you have any trouble, make sure to check out the footnotes for the specific section, marked by superscript numbers - like this example<sup>footnote</sup>.

> ⚠️ **macOS Big Sur (11.0)** is currently not supported. Please wait for script **v6.3.0**. To test early support, see the [Advanced Handbook](https://github.com/mayankk2308/purge-wrangler/wiki/Advanced-Handbook). Testing is only encouraged for advanced users with technical background and familiarity with system components in macOS. 

## Disclaimer
This script moves core system files associated with macOS. While any of the potential issues with its application are recoverable, please use this script at your discretion. I will not be liable for any damages to your system. By using this script, you adhere to its [license terms](https://github.com/mayankk2308/purge-wrangler/wiki/License).

## Preparations
A system backup is always recommended before using patches on macOS. I suggest using [Time Machine](https://support.apple.com/en-us/HT201250). An internet connection is required for downloading some patches.

> ⚠️ Legacy Macs running unsupported macOS versions via **dosdude** patches are not supported. However, Macs that natively supported **macOS Catalina** could possibly work.

## Step 1: Hardware
Ensure that you have the right hardware and it is assembled correctly. Quick checklist:
- Connect all of the GPU's power connections.
- Ensure GPU is slotted perfectly into the PCIe slot.
- Disconnect all Thunderbolt peripherals from your Mac (except displays if required, such as with Mac mini).

> ⚠️ If you are planning to use an **NVIDIA GPU**, please note the [restrictions](https://github.com/mayankk2308/purge-wrangler/wiki/FAQ#are-maxwell-or-newer-nvidia-gpus-supported-on-macos). Kepler GPUs may work with limited support.

## Step 2A: Disable System Integrity Protection
Before doing anything with the script, we need to prepare your Mac for system modifications and patches. For this, we need to disable [System Integrity Protection](./Glossary), commonly known as SIP. To do this:
1. Restart your Mac while pressing **⌘R** until you see the **Apple logo and boot progress bar**. This will boot you into **macOS Recovery**.
3. For **macOS Catalina or newer**, you may have to login using your credentials before moving forward.
4. Once you are in, go to **Utilities > Terminal** from the menu bar.
5. Type in the following command in **Terminal**:
   ```bash
   csrutil disable
   ```
6. If running **macOS 11** or newer, you must also disable **ART**:
   ```bash
   csrutil authenticated-root disable
   ```
   > ⚠️ As of macOS 11 Beta 1, **FileVault** must be disabled to change ART preferences.
7. If you have a [Mac with the **T2** chip](https://support.apple.com/HT208862), skip to [Step 2B](./Beginner's-Guide#step-1b-disabling-secure-boot). Otherwise reboot the system normally.

SIP and ART are now disabled, and we are ready to install the script. **DO NOT RE-ENABLE SIP/ART AFTER USING THE SCRIPT**.

## Step 2B: Disabling Secure Boot
This step is only applicable if your Mac has the **T2** chip. To do this:
1. Get into Recovery as described previously. If you are following this guide, you are already in Recovery.
2. Launch **Utilities > Startup Security Utility** from the menu bar. You might need to provide administrator access.
3. Choose **No Security** to completely disable **Secure Boot** for macOS.
4. Reboot your system.

## Step 3: Installing PurgeWrangler
Now that you are back into macOS, we can proceed to install **PurgeWrangler**. To do this, launch **Terminal**. You can search for it in Spotlight, or find it in **/Applications/Utilities/**. Then copy-paste the following command:
```bash
curl -qLs $(curl -qLs https://bit.ly/2WtIESm | grep '"browser_download_url":' | cut -d'"' -f4) > purge-wrangler.sh; sh purge-wrangler.sh; rm purge-wrangler.sh
```

The latest version of the script will automatically<sup>**F1**</sup> install. After installation succeeds, you should see the **PurgeWrangler** menu. You will require your **administrator account password**.

## Step 4: Patching macOS
With **PurgeWrangler** ready to go, we can begin patching. Before moving forward, ensure that you have your external GPU assembled and ready to connect, and disconnect all other Thunderbolt devices. The script will detect the eGPU configuration and automatically<sup>**F2**</sup> apply patches for you.
1. Assemble the eGPU.
2. In the script menu, choose **"Setup eGPU"** by pressing **1**.
3. Connect your eGPU to your Mac.

> ⚠️ The AMD 5X00 series (Navi) GPUs can crash Thunderbolt 1 & 2 systems when plugging in. This is a macOS bug. Skip **Step 3** and instead use [Manual Setup](./Beginner's-Guide#manual-setup).

The script will now execute. You will see something like this happen:
![](https://github.com/mayankk2308/purge-wrangler/blob/master/resources/setup-egpu.gif)

Once the script completes installing patches, you will have the option to reboot the system. Rebooting is required for the patches to take effect. If you are working on something critical and do not wish to reboot now, press **N**. Otherwise press **Y** to reboot and apply patches. If the system crashes during patch, see footnote **F2**.

To use the script again, you can simply type the following in Terminal:
```
purge-wrangler
```

### Manual Setup
You can also set up eGPU support without plugging in your eGPU. In this scenario, you will have to provide additional information.
1. **Ti82 Support**: This is for old-generation Thunderbolt 3 devices only. One example is the **Razer Core V1**. To find out if you need this patch, connect your eGFX enclosure to macOS, go to **About This Mac > System Report... > Thunderbolt**, and check to see if the device reports as "Unsupported". If so, you need this patch. Otherwise not.
   > ⚠️ **macOS Big Sur** currently does not support the Ti82 patch.
2. **eGPU Vendor**: If you are using AMD GPUs, choose AMD. For NVIDIA, choose NVIDIA. Trivial.
3. **Legacy AMD Support**: If you are using any GPU not listed in Apple's [eGPU support document](https://support.apple.com/en-us/HT208544), you need this.
4. **NVIDIA Web Drivers**: Required for any Maxwell (9xx, 750 Ti) or newer NVIDIA GPU.
   > ⚠️ **macOS Mojave** and later do not have web drivers available.


## Uninstall
If you do need wish to use the script further, or don't need it anymore, choose the **Uninstall** option from the menu. This will clear out any system modifications and restore any modified kernel extensions to a clean state.

## Recovery
If you are unable to boot into macOS, boot while pressing **⌘R** into recovery mode. Login as needed, then launch **Terminal** via the Utilities menu. Before moving forward, you need to know the name of your boot volume. By default, this is usually **Macintosh HD**. In my case, for example, I have it renamed to **macOS**, so in my commands, I would enter "macOS". The instructions use the default boot disk name: **Macintosh HD**. The recovery process is different for **macOS 11+**.

### Recovery Process on macOS 11+
```sh
# If you have FileVault enabled:
diskutil apfs unlockVolume "Macintosh HD"
# Type in your password for the account/disk (you won't see it as you type).

# Mount your volume as writable:
mount -uw /Volumes/Macintosh\ HD

# List all APFS system snapshots:
diskutil apfs listsnapshots /Volumes/Macintosh\ HD

# You will see snapshots created by this script. Restore to a previously working one.
# For example, if after patching, the newest broken snapshot is 
# "PurgeWrangler Fri Jun 26 20:39:56 PDT 2020", copy an older one.
# Let's say we have an older snapshot "PurgeWrangler Fri Jun 26 20:20:50 PDT 2020" 
# where system was working after that time. Choose that snapshot and copy it's name.
# Tag the older snapshot for booting as follows:
/System/Library/Filesystems/apfs.fs/Contents/Resources/apfs_systemsnapshot \
-r "PurgeWrangler Fri Jun 26 20:20:50 PDT 2020" \
-v /Volumes/Macintosh\ HD
# Paste the snapshot's name (in quotes) for the -r argument, as demonstrated above.

# Reboot on older snapshot.
reboot
# Your system should be functional again. Use script's uninstall option to fix your live volume too.
```

### Recovery Process on macOS 10
```sh
# Step 1 - Mount Boot Volume

# If you have FileVault enabled:
diskutil apfs unlockVolume "Macintosh HD"
# Type in your password for the account/disk (you won't see it as you type).

# If you don't have FileVault enabled:
diskutil apfs mount "Macintosh HD"

# Step 2 - Recovering Kexts

# Make sure to use your volume name here. Press TAB to autocomplete names in Terminal:
cd /Volumes/Macintosh\ HD

# Overwrite the patched kexts with clean copies:
usr/bin/rsync -a Library/Application\ Support/Purge-Wrangler/Kexts/* System/Library/Extensions/

# If legacy support for AMD GPUs was installed, remove that kext as well:
rm -rf Library/Extensions/AMDLegacySupport.kext

# Fix permissions and rebuild kernel cache:
chmod -R 755 System/Library/Extensions/
chown -R root:wheel System/Library/Extensions/
kextcache -i /Volumes/Macintosh\ HD

# Make sure you don't see any errors. Once everything is complete,
# you will see something like this in Terminal:
KernelCache ID: ...
# Which indicates a cache being built.

# Step 3 - Reboot
reboot
```
This will restore your system to a clean state.

## Footnotes
<sup>**F1**</sup>In rare cases, the installation command will fail because downloads via Github API, which the command uses, are limited per hour. To bypass this:
1. Download the script from [releases](https://github.com/mayankk2308/purge-wrangler/releases).
2. Launch Terminal. Type `sh` followed by a space.
3. Drag the downloaded script file into Terminal. Your Terminal window will look similar to this:
   ![](https://github.com/mayankk2308/purge-wrangler/blob/master/resources/altern-install.png)
4. Press **Enter** to execute and enter your **administrator password**.

<sup>**F2**</sup>The script cannot automatically apply patches if the eGPU enclosure you are using is marked unsupported by macOS. In this scenario, the Ti82 patch will be automatically applied, but you will have to provide more information about the GPU vendor. Patching will proceed as normal after. For detailed information, see the [FAQ](https://github.com/mayankk2308/purge-wrangler/wiki/FAQ). In another scenario, it may be possible that script auto-detection may cause a crash. This is an issue with Navi GPUs currently ([#44](https://github.com/mayankk2308/purge-wrangler/issues/44)). Just set up the eGPU without connecting it to the Mac. Once patching completes and system is rebooted, the eGPU should work as expected.

