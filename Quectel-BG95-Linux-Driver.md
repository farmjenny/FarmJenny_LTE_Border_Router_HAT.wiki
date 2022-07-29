# Installing a Linux Driver for the Quectel BG95 Modem
Farm Jenny LLC, 14 July 2021

DISCLAIMER: This information is believed to be accurate as of the date above. Please do not perform the steps below if you cannot affort to lose the os image on your SD card.  We're embedded experts, not Linux guru's, so there might be a more elegant way to do achieve this same result, but at least we wrote our steps down in laymen's terms ;-)  Please submit an [Issue](https://github.com/farmjenny/FarmJenny_LTE_Border_Router_HAT/issues) and we'll try to do better.

## Background
Many embedded modems for Linux use internal USB-serial converters to expose one or more ports to the host (Linux) system.  These typically show up as /dev/ttyUSB0, /dev/ttyUSB1, etc. if the modem is properly recognized by Linux and the corresponding driver is loaded and you'll see something like this:
```
$ ls /dev/ttyUSB*
/dev/ttyUSB0  /dev/ttyUSB1  /dev/ttyUSB2  /dev/ttyUSB3
```

The most common drivers for these types of devices are 'cdc_acm' and a reduced ACM driver called 'option', described as "USB Driver for GSM modems." Linux knows which driver to use for a particular USB device by checking to see if the USB Vendor ID (VID) & Product ID (PID) are registered with any of the installed drivers.  Yes, these VIDs & PIDs are actually included in the driver's source code, for example, have a look at https://github.com/torvalds/linux/blob/master/drivers/usb/serial/option.c and see all the modems listed in the mainline Linux option driver.

For example, using a Quectel BG95 modem connected to a RPi3B+, we see ...
```
$ lsusb
Bus 001 Device 004: ID 2c7c:0700 Quectel Wireless Solutions Co., Ltd.
Bus 001 Device 003: ID 0424:ec00 Standard Microsystems Corp. SMSC9512/9514 Fast Ethernet Adapter
Bus 001 Device 002: ID 0424:9514 Standard Microsystems Corp. SMC9514 Hub
Bus 001 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
```
... shows our modem is using VID '2c7c' and PID '0070'.

Looking at mainline Linux option driver, we see the Quectel VID is listed, but the BG95 modem's PID isn't listed.  As a result, a stock mainline linux kernel isn't going to recognize this modem.
```
from option.c:
........
#define QUECTEL_VENDOR_ID			0x2c7c
/* These Quectel products use Quectel's vendor ID */
#define QUECTEL_PRODUCT_EC21			0x0121
#define QUECTEL_PRODUCT_EC25			0x0125
#define QUECTEL_PRODUCT_EG95			0x0195
#define QUECTEL_PRODUCT_BG96			0x0296
#define QUECTEL_PRODUCT_EP06			0x0306
#define QUECTEL_PRODUCT_EM12			0x0512
#define QUECTEL_PRODUCT_RM500Q			0x0800
#define QUECTEL_PRODUCT_EC200T			0x6026
........
```
Unfortunately, we're going to have to modify the driver, as is sort of described in the Quectel Linux Driver guide [REF1](#REF1).  Read on for *this* idiot's guide to doing just that.

At this point, if you're as frustrated as I was, shoot off a sternly-worded email to your local Quectel FAE and ask them why they haven't submitted a PR to the linux kernel for this modem.

## A Runtime (temporary) Solution to a Missing Option Driver
(OPTIONal, pun intended): Before you go to all the trouble of modifying your drivers/kernel, you can do a relatively quick test to confirm that this process will work by adding a temporary entry to the option driver's lookup;
```
$ sudo modprobe option
$ echo {your VID & PID in 'xxxx xxxx' format} | sudo tee /sys/bus/usb-serial/drivers/option1/new_id
```
The first command tells the system that you're going to modify the option driver.  The second command inserts the missing VID & PID into the driver's lookup table.

For example, for our Quectel BG95 modem:
```
$ sudo modprobe option
$ echo 2c7c 0700 | sudo tee /sys/bus/usb-serial/drivers/option1/new_id
```
After this process, the modem’s ports should show up correctly and AT commands work until a power cycle.  This confirms the modem works and after you go thru all the trouble to rebuild the kernel's option driver (below), it will recognize the Quectel modem every time.  Quectel also wants you to make additional option driver changes for Zero Packet Mechanism and Reset-resume -- I'm not sure what these do, but they sound important so we'll get that done as well.

If you're modem didn't show up after this runtime process, you might want to look for another problem -- bad cable, modem not powered on, board defect, etc.  Don't bother rebuilding your kernel as its probably not going to help.

## Rebuilding the 'option' Driver
These instructions walk through the process of getting the correct version of your kernel's source, editing it, and rebuilding the complete kernel for your Raspberry Pi. Technically, it is possible to rebuild just the option driver and install it into your existing kernel.  This would compile a LOT faster, but is more prone to compatibility issues/errors, so I opted to just rebuild the whole thing.  Also note that we'll walk thru the process of building a single variant of the kernel -- if you plan to move your SD card between Pi models that use different kernel variants, you're going to need to do some more steps which are out of scope of these instructions.

NOTE:  These instructions are based heavily on documentation from the Raspberry Pi Foundation [REF3](#REF3) and Quectel [REF1](#REF1).

### Step 1: Prerequisites
1. First, make sure your system is up to date:
    ```
    $ sudo apt-get update
    $ sudo apt-get upgrade
    ```

2. Install the prerequsites using
    ```sudo apt install git bc bison flex libssl-dev make```

### Step 2: Get the Source
1. Assuming you're otherwise happy with your kernel, and want to make the bare minimum changes, figure out what kernel you are currently using:
    ```
    $ uname -a
    Linux raspberrypi 5.10.17-v7+ #1414 SMP Fri Apr 30 13:18:35 BST 2021 armv7l GNU/Linux
    ```

2. So this system is running the Raspberry Pi OS (previously Raspbian, based on Debian).  Source for this free OS is located at https://github.com/raspberrypi/linux  We're running 5.10.17, so we want the 'rpi-5.10.y' branch.  Let's put it into the folder '/usr/src'

    ```
    $ cd /usr/src
    $ sudo git clone --depth=1 --branch rpi-5.10.y https://github.com/raspberrypi/linux
    ```

### Step 3: Make your Changes
In this step, we're following the instructions from Quectel [REF1](#REF1) to modify the source code of the usb driver called 'option'.

1. Open the option.c file for editing:
    ```
    $ sudo nano linux/drivers/usb/serial/option.c
    ```
2. Use CTRL-W to find "option_ids[]"  This is the top of the struct holding VID & PID entries.
3. Insert the missing VID/PID pair:
    ```
    static const struct usb_device_id option_ids[] = {
    #if 1 //Added by Farm Jenny LLC for BG95
    { USB_DEVICE(0x2C7C, 0x0700) }, /* Quectel BG95/BG77/BG600L-M3/BC69 */
    #endif
    .....

    ```
4. In the same file, use CTRL-W to find "usb_wwan_suspend"
5. Add the .reset_resume below per Quectel:
    ```
    .....
    #ifdef CONFIG_PM
            .suspend           = usb_wwan_suspend,
            .resume            = usb_wwan_resume,
            #if 1 //Added by Farm Jenny LLC for Quectel modem
            .reset_resume = usb_wwan_resume,
            #endif
    #endif
    };
    ```
6. Save the file using CTRL-O, enter to accept existing name.
7. Exit this file using CTRL-X
8. Open the usb_wwan.c file for editing:
    ```
    $ sudo nano linux/drivers/usb/serial/usb_wwan.c
    ```
9. Use CTRL-W to find "usb_wwan_setup_urb" and add the Zero Packet Mechanism, per Quectel, just above the line "return urb;"
    ```
    {
    ……
    #if 1 //Added by Farm Jenny LLC per Quectel for zero packet
    if (dir == USB_DIR_OUT) {
    struct usb_device_descriptor *desc = &serial->dev->descriptor;
    if (desc->idVendor == cpu_to_le16(0x2C7C))
    urb->transfer_flags |= URB_ZERO_PACKET;
    }
    #endif
    return urb;
    }
    ```
10. Save the file using CTRL-O, enter to accept existing name.
11. Exit this file using CTRL-X

### Step 4: Build and Install the Modified Kernel
Note, we're just going to build one of the kernel variants used with certain Raspberry Pi models.  We're doing a local build (on the target hardware).  You can cross-compile instead, but this is out of scope for these instructions.

1. These steps should all be run as root, so run:
   ```
   $ sudo su
   (root@...# prompt appears)
   ```
2. First, prepare the default configuration by running the following commands, depending on your Raspberry Pi version:

    Raspberry Pi 1, Pi Zero, Pi Zero W, and Compute Module default build configuration
    ```
    # cd linux
    # KERNEL=kernel
    # make bcmrpi_defconfig
    ```

    Raspberry Pi 2, Pi 3, Pi 3+, and Compute Module 3 default build configuration
    ```
    # cd linux
    # KERNEL=kernel7
    # make bcm2709_defconfig
    ```
    Raspberry Pi 4 default build configuration
    ```
    # cd linux
    # KERNEL=kernel7l
    # make bcm2711_defconfig
    ```
    Raspberry Pi 4 CM4 default build configuration
    ```
    # cd linux
    # KERNEL=kernel8
    # make bcm2711_defconfig
    ```

3. Build and install the kernel, modules, and Device Tree blobs; this step will take a *LONG* time depending on the Pi model in use.  On a Raspberry Pi 2/3/4, the -j4 flag splits the work between all four cores, speeding up compilation significantly.    
    ```
    # make -j4 zImage modules dtbs
    # make modules_install
    # cp arch/arm/boot/dts/*.dtb /boot/
    # cp arch/arm/boot/dts/overlays/*.dtb* /boot/overlays/
    # cp arch/arm/boot/dts/overlays/README /boot/overlays/
    # cp arch/arm/boot/zImage /boot/$KERNEL.img
    ```   
    NOTE: If you are using a RPi4 running the 64-bit RaspberryPi OS, follow these steps instead:
    ```    
    $ make -j4 Image modules dtbs
    $ make modules_install
    $ cp arch/arm64/boot/dts/*.dtb /boot/
    $ cp arch/arm64/boot/dts/overlays/*.dtb* /boot/overlays/
    $ cp arch/arm64/boot/dts/overlays/README /boot/overlays/
    $ cp arch/arm64/boot/Image /boot/$KERNEL.img
    ```
4. Confirm you were successful by looking at the date of your kernel files:
    ```
    # ls -l /boot/
    ```
    You should see that your modified kernel image file (e.g., kernel7.img) has a newer timestamp than the other kernal variants in this folder.
5. Reboot the pi
6. Power on the modem.  If you're using the Farm Jenny Cellular library, use:
   ```
   $ sudo /usr/local/bin/farmjenny/modem_on.py
   ```
7. Confirm the modem has enumerated the ports:
   ```
   $ ls /dev/ttyUSB*
    /dev/ttyUSB0  /dev/ttyUSB1  /dev/ttyUSB2  /dev/ttyUSB3
   ```
   Behold! A list of usb serial ports for your modem!  You deserve a beer!
## If you're still stuck
If you need more help with a cellular modem used with one of our products, please email support@farmjenny.com

## References
* <a name="REF1"></a>REF1 - Quectel's instructions for adding linux driver support -- https://sixfab.com/wp-content/uploads/2020/12/Quectel_LTE5G_Linux_USB_Driver_User_Guide_V2.0.pdf
* <a name="REF2"></a>REF2 - USB Driver Installation Guide for LTE Devices, Multitech -- https://www.multitech.com/documents/publications/manuals/s000616.pdf
* <a name="REF3"></a>REF3 - Kernel building, Raspberry Pi Foundation -- https://www.raspberrypi.org/documentation/linux/kernel/building.md