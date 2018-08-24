# Hardware requirements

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

## Compiling examples for nRF52

In order to compile contiki examples for nRF52 platform, the following variable assignments must be added when invoking `make`:

```
make TARGET=nrf52dk NRF52_SDK_ROOT=/path/to/nRF5x_SDK_0.9/
```

Contiki examples using BLE as 6LoWPAN physical layer assumes that the [softdevice](../softdevice) binary blob is installed on the target. See the wiki page for more information about the softdevice installation.

