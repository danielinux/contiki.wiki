# Running the example applications

Examples are provided in this repository under the `examples/` directory.

To compile an example using the `nrf52dk` contiki target run:

`$ make TARGET=nrf52dk NRF52_SDK_ROOT=/path/to/nRF5x_SDK_0.9`

For more information about the SDK and other prerequisites, see the [Hardware and SDK requirements](nrf52_hw_requirements) wiki page.

The `ssl-server` example is located under `examples/ssl-server`.

The `make` command will produce the `ssl-server.nrf52dk` executable as output of the build, which can be flashed to the device using:

`make TARGET=nrf52dk NRF52_SDK_ROOT=/path/to/nRF5x_SDK_0.9 ssl-server.flash`

To test the HTTPS server, point your browser to the node's site-local address:

`https://[fd00::211:22ff:fe33:4455]/`