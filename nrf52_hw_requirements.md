# Hardware and SDK requirements

## nRF52 development kit

The wolfSSL contiki port has been tested using [Nordic nRF52832 development kit](https://www.nordicsemi.com/eng/Products/Bluetooth-low-energy/nRF52-DK)

To create a standalone 6LoWPAN Gateway, an additional embedded Linux target can be set up as router among two or more different link technologies.

A Raspberry Pi running [Raspbian](https://www.raspbian.org/) is a reasonable choice for this purpose. Alternatively, a laptop with a BLE interface can be used to connect to the nRF52 node.

## nRF52 installation

Get the nordic SDK for nRF52 v0.9.0, which is the one that is currently compatible with contiki.

```
wget https://developer.nordicsemi.com/nRF5_IoT_SDK/nRF5_IoT_SDK_v0.9.x/nrf5_iot_sdk_3288530.zip
unzip nrf5_iot_sdk_3288530.zip -d /path/to/sdk
export NRF52_SDK_ROOT=/path/to/sdk
```

More generic tools are needed to compile, flash and debug on the nRF52dk target. For the full list of prerequisites please see the [Readme file for the nRF52DK port](https://github.com/danielinux/contiki/tree/wolfssl/platform/nrf52dk/README.md)


## Compiling examples for nRF52

In order to compile contiki examples for nRF52 platform, the following variable assignments must be added when invoking `make`:

```
make TARGET=nrf52dk NRF52_SDK_ROOT=/path/to/nRF5x_SDK_0.9/
```

## Softdevice

Contiki examples using BLE as 6LoWPAN physical layer assumes that the softdevice binary blob is installed on the target. To install the *softdevice* package on the target, use the following target from any examples directory:

```
make TARGET=nrf52dk NRF52_SDK_ROOT=/path/to/nRF5x_SDK_0.9/ softdevice.flash
```

The command will retrieve the binary firmware from the nRF52 SDK and flash it to its dedicated partition on the target

## Flashing the firmware

To flash the example firmware to the nRF52 flash partition, use the target name and the `.flash` suffix as makefile target:

```
make TARGET=nrf52dk NRF52_SDK_ROOT=/path/to/nRF5x_SDK_0.9/ hello-world.flash
```

## Running the firmware

Once the firmware is uploaded and running on the nRF52 device, it should be possible to access a console using the built-in USB-ACM bridge. When the nRF52DK board is connected to the host using the microUSB port, it is possible to access the serial console from `/dev/ttyACM0`. The console serial settings are baudrate=38400, 8 bit for symbols, no parity, one stop bit.

