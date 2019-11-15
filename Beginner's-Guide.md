**Never ran a script before? Scared of the Terminal?** No problem. This document will guide you through the entire eGPU setup process. The entire process is very straightforward. This guide aims to go through the majority of the steps required for setting up the system correctly. Before moving forward, I suggest opening up this guide on a phone or tablet as the steps will require rebooting your Mac as you go along.

## Step 1: Disable System Integrity Protection
Before doing anything with the script, we need to prepare your Mac for system modifications and patches. For this, we need to disable [System Integrity Protection](./Glossary), commonly known as SIP. To do this:
1. Power off your Mac.
2. Power on your Mac while pressing **⌘R** until you see the **Apple logo and boot progress bar**. This will boot you into **macOS Recovery**.
3. For **macOS Catalina or newer**, you may have to login using your credentials before moving forward.
4. Once you are in, go to **Utilities > Terminal** from the menu bar.
5. Type in the following command in **Terminal**:
   ```bash
   csrutil disable
   ```
6. Reboot the system normally.

SIP is now disabled, and we are ready to patch.

### Step 2: Installing PurgeWrangler
Todo.

![](https://github.com/mayankk2308/purge-wrangler/blob/master/resources/setup-egpu.gif)