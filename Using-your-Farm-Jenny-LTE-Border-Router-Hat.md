# Thank you for purchasing a Farm Jenny LTE Border Router HAT!
This wiki will help you make the most of your purchase and help you prepare to deploy your own LTE-connected Thread Border Router.  Of course, there are many other things you can do with this HAT -- this is just a starting point or example.

# Background
## What is a Border Router
Think of a Thread Border router like the WiFi Router in your home, but instead of allowing WiFi devices (phones, laptops, appliances) to access the internet, it allows Thread device (sensors, switches, etc.) to access the internet.  Just like your home WiFi Router, most Thread Border Routers connect to the _internet_ using an existing Ethernet (or WiFi) connection.  Our Thread Border Router will use a cellular connection instead, making it suitable for your backyard, farm, other far-flung places (camps, marinas, etc.), or even mobile applications.  Finally, like your home WiFi router, a Thread Border Router doesn't care what Thread devices you want to connect, or what you want to do with them.  Thread is an open standard and is becoming the defacto choice for low power devices using IP connectivity.  You'll only need one Thread Border Router in your network, no matter how many devices or different vendors' hardware you use.  You _can_ add multiple Border Routers to the same network for redundancy or fall-back protection and they'll play nicely together. 

## OTBR
We are following a procedure adapted from the OpenThread [Border Router Build Procedure](https://openthread.io/guides/border-router/build).  While the same steps can, in many cases, be followed on any number of Linux Single Board Computers (SBC), we use a Raspberry Pi Model 3B/3B+ because using this platform will result in a [Thread Certified](https://www.threadgroup.org/What-is-Thread#certifiedproducts) **Component** and set you up for the least-onerous path to achieving full **Built on Thread** certification of your end product.
## Cellular Modem
In this example
## Cellular Service

# Getting Started
## Step 1: Prepare the Raspberry Pi

## Step 2: Install the HAT
NOTE:  Your Farm Jenny LTE Border Router HAT came pre-programmed as an OpenThread Radio Co-Processor (RCP) for OpenThread.  If you need to reprogram this firmware, please see [Programming](https://github.com/farmjenny/FarmJenny_LTE_Border_Router_Hat/wiki/Programming-the-nRF52-Radio)
