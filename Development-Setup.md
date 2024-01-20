# Development notes

The firmware for the fluxharmonium was designed for the RP2040 microcontroller in the Pimoroni Tiny2040 form factor.

The firmware is written in C and uses the PIO capabilities of the RP2040 to update the SPI connected DAC values. 

# Development Environment Setup

https://github.com/raspberrypi/pico-setup-windows/blob/master/docs/tutorial.md

# Debugging

https://www.raspberrypi.com/documentation/microcontrollers/debug-probe.html

To avoid unnecessary stress, use a standard RPI Pico and download the [latest build of picoprobe](https://github.com/raspberrypi/picoprobe/releases/latest/download/picoprobe.uf2)

