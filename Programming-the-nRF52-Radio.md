# Programming the nRF52 firmware on your Farm Jenny LTE Border Router HAT
NOTE: The Farm Jenny LTE Border Router HAT comes pre-programmed with OpenThread RCP. Follow these steps to re-program the board, if needed.
## Equipment Required
* [J-Link Debug Probe](https://www.segger.com/products/debug-probes/j-link/) with [6-pin needle adapter](https://www.segger.com/products/debug-probes/j-link/accessories/adapters/6-pin-needle-adapter/)
* (or) Nordic nRF52 Development Kit (DK) (PCA 10040 or PCA10056 suggested) with [TC2030-CTX 6-Pin Cable for ARM Cortex](https://www.tag-connect.com/product/tc2030-ctx-6-pin-cable-for-arm-cortex)
* Development machine (PC, MAC, Linux) with nRF Connect for Desktop - install at [https://www.nordicsemi.com/Software-and-tools/Development-Tools/nRF-Connect-for-desktop](https://www.nordicsemi.com/Software-and-tools/Development-Tools/nRF-Connect-for-desktop)
## Procedure
1. Connect the J-Link or Dev Board (Debug Out connector) to the Farm Jenny LTE Border Router HAT (J7) using the appropriate Tag-Connect cable and to your development machine (PC, MAC, Linux)
2. Download the pre-built (.hex) image below (right click and select "Save link as ..."):
     * (default) [Radio Co-Processor (RCP) using SPI](https://raw.githubusercontent.com/farmjenny/FarmJenny_LTE_Border_Router_HAT/master/firmware/thread_ncp_radio_spi_3000121XE.hex)
     * [Radio Co-Processor (RCP) using SPI](https://github.com/farmjenny/openthread/releases/download/3000133-v1.0.0/3000133-v1_0_0-3cce146.hex )
3. Open nRF Connect for Desktop and select the Programmer App
4. Use the pulldown to select the connected programmer/board (check the serial number if in doubt)
5. Click "Add HEX file" and select the pre-built image downloaded previously
6. Click "Erase all" (Important:  you must erase the part to be sure all old network settings are removed)
7. Click "Write"
8. The Device and File memory layouts should now appear the same (press "Read" if necessary).
9. Disconnect the HAT.  Its ready for use again.