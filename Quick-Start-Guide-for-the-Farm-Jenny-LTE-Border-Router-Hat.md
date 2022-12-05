# Thank you for purchasing a Farm Jenny LTE Border Router HAT!
This wiki will help you make the most of your purchase and help you prepare to deploy your own LTE-connected Thread Border Router.  Of course, there are many other things you can do with this HAT -- this is just a starting point or example.

# Background
## What is a Border Router
Think of a Thread Border router like the WiFi Router in your home, but instead of allowing WiFi devices (phones, laptops, appliances) to access the internet, it allows Thread device (sensors, switches, etc.) to access the internet.  Just like your home WiFi Router, _most_ Thread Border Routers connect to the _internet_ using an existing Ethernet (or WiFi) connection.  _This _Thread Border Router will instead use a cellular connection instead, making it suitable for your backyard, farm, other far-flung places (camps, marinas, etc.), or even mobile applications.  

Like your home WiFi router, a Thread Border Router doesn't care what Thread devices you want to connect, or what you want to do with them.  Thread is an open standard and is becoming the defacto choice for low power devices using IP connectivity.  You'll only need one Thread Border Router in your network, no matter how many devices or different vendors' hardware you use.  You _can_ add multiple Border Routers to the same network for redundancy or fall-back protection and they'll play nicely together.

Our Border Router will connect a Thread Network to the internet using a cellular modem and cellular service.  The Thread network interface is provided by the on-board nRF52-based 802.15.4/BLE radio.  The HAT supports your choice of a pluggable modem using an Xbee form factor and interface.  The modem will typically include one or more SIM-cards or SIM-card slots providing the modem with credentials needed to access one or more cellular network(s).  We use a pluggable modem so that you can choose a model with the features and carrier approvals best-suited to your application.

These instructions assume you are generally familiar with how cellular modems work.  If not, don't despair -- the cellular modem in a Farm Jenny Thread Border Router HAT is connected just like it would be on the modem vendor's own development boards for Linux-based systems.  You can follow most of their tutorials without issue.

## OTBR
Part of the procedure below is adapted from the OpenThread [Border Router Build Procedure](https://openthread.io/guides/border-router/build).  While the same steps can, in many cases, be followed on any number of Linux Single Board Computers (SBC), we use a Raspberry Pi Model 3B/3B+ because using this platform will result in a [Thread Certified](https://www.threadgroup.org/What-is-Thread#certifiedproducts) **Component** and set you up for the least-onerous path to achieving full **Built on Thread** certification of your end product.

## Cellular Modem
Farm Jenny's software supports several modems from Nimbelink (e.g., [NL-SW-LTE-QBG96](https://nimbelink.com/products/4g-lte-m-global-quectel/), [NL-SW-LTE-QBG95](https://nimbelink.com/products/quectel-bg95-4g-lte-m-embedded-modem/), and [NL-SW-LTE-TC4NAG](https://nimbelink.com/products/4g-lte-cat-4-north-america/).  Most modems are very similar, but sometimes requiring slight modifications to the AT command scripts to properly configure and/or "dial" the modem.  If you are interested in another Nimbelink modem, please enter an [Issue](https://github.com/farmjenny/FarmJenny_LTE_Border_Router_HAT/issues) and we'll see what we can do to add it.

For a given modem to work with your Linux computer, your Linux operating system needs to know what driver to use. Typically, the modem module vendor (e.g., Quectel, Telit, etc.) will handle this by contributing a Pull Request (PR) to the Linux github project, and your modem will just work when plugged in and powered.  Unfortunately, this isn't always the case.  If the modem isn't recognized by Linux, you may need to "install" the driver.  See [[Quectel-BG95-Linux-Driver]] for an example.

## Cellular Service
The cellular modem is useless unless a carrier's tower is in range and will let you connect.  You may choose to procure a SIM card from a local carrier (a Network Operator).  Alternately you may choose to purchase a "roaming" SIM from a reseller (MVNO, or Mobile _Virtual_ Network Operator).  Finally, when you purchased the cellular modem, it may have come with a physical (removable) SIM card or a solder-down SIM card.

# Prerequisites
## Equipment
* Farm Jenny Border Router HAT (with accessories: USB cable, stacking header, 2.4GHz u.FL antenna)
* Raspberry Pi 3B or 3B+ with suitable 2.5A or higher power supply
* Compatible Cellular Modem (e.g., Nimbelink NL-SW-LTE-QBG96)
* 16GB or larger micro-SD card
* Ethernet cable
* Active Ethernet port with internet connectivity (sorry, WiFi alone won't currently work)
* Keyboard and monitor (for the Pi)
* Development workstation (PC/Linux/Mac) with a micro-SD card slot (or external reader/writer)
## Software
* Raspberry Pi Imager (from https://www.raspberrypi.org/downloads/)
## Other
* Active Ethernet port or Wifi Network with access to the internet

# Getting Started
## Step 1: Prepare the Raspberry Pi
As explained above, we're going to prepare a base image for your Raspberry Pi using a specific distribution of Linux.  
### Install the Linux OS
1. On the development workstation, install the Raspberry Pi Imager utility from https://www.raspberrypi.org/downloads/
2. Download the desired image.  We recommend a lite image (for best OpenThread Border Router compatibility) and have tested with the following images:
    * Raspbian Buster Lite from http://downloads.raspberrypi.org/raspios_lite_armhf/images/raspios_lite_armhf-2020-05-28/2020-05-27-raspios-buster-lite-armhf.zip
    * Raspbian Stretch Lite from http://downloads.raspberrypi.org/raspbian_lite/images/raspbian_lite-2019-04-09/2019-04-08-raspbian-stretch-lite.zip
3.  Open your desired image or select the image file using Raspberry Pi Imager GUI.
4.  Insert the micro-SD card into the development workstation.
5.  Choose the correct SD Card in Raspberry Pi Imager. If the card has been used previously, erase it.
5.5 (optional) Select the Gear icon in Imager and configure the settings as described in the next section.  This saves you the trouble of connecting a mouse and keyboard.
6.  Select 'WRITE' (this will take a couple of minutes and will write and verify the image, making the card bootable)
### Configure the Pi's settings:
1.  Insert the SD card in your Pi.
2.  Connect a monitor and keyboard to the Pi.
3.  Connect power to the Pi, observe the booting screen.  If all goes well, you'll end up at the "raspberrypi login:".
4.  Login with the default credentials: "pi" (enter) and "raspberry" (enter)
5.  Unless you already did so in Imager (above), take care of some housekeeping first (setting up regional settings, ssh interfaces, etc.) using raspi-config:
    * type "sudo raspi-config"
    * Select Option S3 to enter a new password.  NEVER leave the default password!
    * Select option S1 and change the WIFI settings as follows:
         * WIFI Country - select your country.  This enables the Wifi interface and sets channels accordingly.
         * We're not going to setup Wifi now, so select Cancel when asked for an SSID.
    * Select Option 5 to setup locatization (timezone, keyboard layout, etc.):
         * Set locale (for me it is “en_US.UTF-8 UTF-8”), select the same as the default locale if prompted
         * Set timezone (for me it is US/Eastern)
         * Set keyboard layout (for me it is "Generic 104-key PC", then "other", then "English(US)", "The default for the keyboard layout", "No compose key")
    * Select Option 3 for interfaces:
         * Select P2 SSH, 'Yes', 'Ok' to enable SSH
         * Select Option 5 again, this time select P4 SPI (we'll be using it later), 'Yes', 'Ok' to enable SPI
         * Select Option 5 one more time, this time select P6 Serial (in case you want to use the serial connector P1), 'Yes', 'Ok' to enable.
    * Select 'Finish' to exit raspi-config
6.  Plug in an Ethernet cable now and confirm the lights are flashing.  If in doubt, type "sudo ping google.com -c 1" and confirm you get a response.  "Give me a ping, Vasili. One ping only, please."
7.  Now that we're connected to the internet, update the operating system as follows:
    * type "sudo apt-get update" (this figures out what needs to be updated)
    * type "sudo apt-get upgrade" (this actually downloads and installs the update, it may ask you for confirmation and will take awhile)
8.  Type "sudo shutdown -h now" to powerdown the Pi.  We're really good people and wouldn't dream of plugging something in hot, right!?!
## Step 2: Install the HAT
NOTE:  Your Farm Jenny LTE Border Router HAT came pre-programmed as an OpenThread Radio Co-Processor (RCP) for OpenThread.  If you need to reprogram this firmware, please see [Programming](https://github.com/farmjenny/FarmJenny_LTE_Border_Router_Hat/wiki/Programming-the-nRF52-Radio)
1.  Unplug the power cable from the Pi (we're being really careful after all)
2.  Install the included stacking header into the HAT (from the bottom), just until the pins protrude above the top of the pass-thru housing
3.  Install the included 2.4GHz antenna to the BLE/Thread module's u.FL port
4.  NOTE: Don't install the cellular modem just yet.  Patience!
5.  Plug the HAT assembly into the 40-pin header on the Pi.  
6.  Plug the power cable back into the Pi.  The Red light on the HAT will light immediately, followed by the Green light on the HAT.
7.  Login using the credentials you set up previously.
8.  (Optional) connect to the Pi using an ssh terminal (e.g., Putty) or serial connection using an adapter connected to P1.  It will save you typing the commands below individually.  Instead you can copy/paste.

## Step 3: Install OTBR and Farm Jenny Software
This section will install the the OpenThread Border Router software and configure it properly to use the Thread radio present on the HAT.  While we're at it, we'll install the utilities needed to manage the cell modem as well.
1. Install the software:
    * Go to the home directory by typing "cd ~"
    * Download the installer:
    "wget --backups=1 https://raw.githubusercontent.com/farmjenny/Farm_Jenny_Installer/master/installer/install.sh"
    * Change the permissions on the script to make it executable using "sudo chmod +x install.sh"
    * Run the script using "sudo ./install.sh"
    * After confirming your system is up to date and downloading some dependencies, the script will prompt you for some information about your HAT, modem, and cellular service.  The script will also ask if you want to install the OpenThread border router software -- answer 'yes'.
    * At the end, you'll be asked to reboot. The script will clean up after itself but will leave a record of the install at /home/pi/farmjenny/logs useful for troubleshooting installation issues.
## Step 4: Test the Border Router (while we're still connected on Ethernet).
1. Log in again
2. At the prompt, type "sudo ot-ctl state". If all went well, it will return "disabled" then "Done".  This confirms the otbr-agent started successfully and found the 802.15.4 radio on the HAT.  Typing "sudo ot-ctl rcp version" will show you that there is an nRF52840 radio attached and will list the version of OpenThread included in the radio firmware.
4. Type "ifconfig" to list all of your network addresses and then open a web browser at the eth0 address.  The OpenThread Border Router management interface will open.  Remember, you are currently accessing this thru the wired ethernet connection.  Next, let's try this again, this time using the Access Point built into OBBR.
5. Type "sudo shutdown -h now" to shut down the pi.
6. Disconnect the ethernet cable
7. Unplug/plug power to the Pi to boot
8. Connect your development workstation (or phone) to the "BorderRouter-AP" WiFi access point using the key "12345678" (the OpenThread default)
9. Open a new web browser at 10.42.0.1.  The OpenThread Border Router management interface should open again (this time using the WiFi/AP interface).
10. Now is probably a good time to change the Access Point credentials used.  The access point uses Network Manager, so you can change the setting in a number of ways. Using the graphical tool "nmtui" or the command line "nmcli".  If you just want to change the password, the command is:
sudo nmcli c modify BorderRouter-AP wifi-sec.psk "{your new password}"
## Step 5: Connect using Cellular PPP
Now, to the real reason you bought a Farm Jenny Cellular HAT.  Lets connect to the internet using cellular.
1. Shut down the pi with "sudo shutdown -h now"
2. Install an activated SIM card in the modem (for example, one from hologram.io)
3. Install the modem onto the Farm Jenny HAT
4. Connect the cellular and GPS/GNSS (if applicable) antenna(s)
5. Install the provided USB-A to USB-micro connector between one of the Pi's USB ports and J2 on the HAT.
5. Boot the pi and login
6. Type "sudo /usr/local/bin/farmjenny/modem_on.py"  This will bring up the modem in a controlled sequence and output identifying information about your modem.  The Blue LED should illuminate indicating the modem is powered.  At this point the modem may or may not be connected to the cellular network.
7. Now type "sudo pon" to initiate a ppp connection using the cellular modem.  If all goes well, you'll see that you have been issued a local IP address by the cellular network. For a newly-activated SIM or device, it can sometimes take up to an hour for the networks to recognize your SIM and allow a connection.
8.  To test it, type "ping google.com -c 1" and you should get a response (latency on the order of 200-1000mS is typical on cellular networks).
9.  Congratulations!  You now have a Thread Border router connected to the internet using cellular.  Any Thread devices you commission on the network will be able to access the internet.
10.  Note: any devices connected to the BorderRouter-AP access point will also have internet access.  If you are using a low speed modem (2G, 3G, or CAT-M1, etc.), it may seem painfully slow.  Remember that all of these devices are using cellular data!  Don't get surprised by a big bill.
10. When you're done using cellular, disconnect ppp first using "sudo poff"
11. To powerdown the modem, type "sudo /usr/local/bin/farmjenny/modem_off.py"
## Step 6: Grab a Beer ... you deserve it!  Please raise an issue if you have difficulties, it'll help others in the future.

