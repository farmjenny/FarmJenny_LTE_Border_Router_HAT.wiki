# Programming the nRF52 firmware on your Farm Jenny LTE Border Router HAT
NOTE: The Farm Jenny LTE Border Router HAT comes pre-programmed with OpenThread RCP. Follow these steps to re-program the board, if needed.
## Equipment Required
* [J-Link Debug Probe](https://www.segger.com/products/debug-probes/j-link/) with [6-pin needle adapter](https://www.segger.com/products/debug-probes/j-link/accessories/adapters/6-pin-needle-adapter/)
* (or) Nordic nRF52 Development Kit (DK) (PCA 10040 or PCA10056 suggested) with [TC2030-CTX 6-Pin Cable for ARM Cortex](https://www.tag-connect.com/product/tc2030-ctx-6-pin-cable-for-arm-cortex)
## Procedure
1. Connect the J-Link or Dev Board (Debug Out connector) to the Farm Jenny LTE Border Router HAT (J7) using the appropriate Tag-Connect cable
2. Download the desired pre-build .hex image below:
     * (default) Radio Co-Processor (RCP) using SPI
     * Network Co-Processor (NCP) using SPI
3. Install Nordic Semiconductor's _______ tools from ________
4. Open a command line at the same location as you saved the .hex file
5. Run the appropriate command below:
     * 
     *