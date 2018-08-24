# Contiki installation

## Fetching latest contiki repository with wolfssl support

get the latest contiki source from this repository:

```
git clone https://github.com/danielinux/contiki.git
```

Switch to the wolfssl branch:

```
cd contiki
git checkout wolfssl
```

Retrieve and update git submodules for third party components:

```
git submodule init
git submodule update
```

## Compiling the examples

If the repository is in place, it is now possible to compile any of the examples available in the `examples/` directory.

To compile a hello world example for the native (emulated) target, do:

```
cd examples/hello-world
make TARGET=native
```

If the compilation succeeds, you should be able to run the example on the host machine emulating a mote device, by invoking:

```
./hello-world.native
```

Extra command line argument can be passed to the `make` command from the command line, e.g. the name of the target in multiple-target example directories, or additional variable assignments required while compiling.