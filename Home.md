# MVME3100 simulation

## Completeness

This simulation does not model

* Second PCI-to-PCI bridge
* USB host controller
* SATA controller

Differences

* Host bridge actually for mpc8544
* Extra SMP "spin" region

## BIOS

In place of MOTLoad, a stub bootloader is required to run guest images.
Images are loaded and executated as with the 'go' MOTLoad command.
This bootloader can be compiled using any GCC/powerpc toolchain.

```sh
git clone --branch tomload https://github.com/mdavidsaver/baremetal.git tomload
cd tomload
make CROSS_COMPILE=powerpc-linux-gnu-
```

This produces the bootloader binary 'tomload.bin'.

It also produces a very simple guest image 'investigate.bin'.

## Running

```sh
qemu-system-ppc \
-M mvme3100-1152 \
-no-reboot \
-serial stdio \
-net nic -net user,tftp=$PWD,smb=$HOME \
-bios /path/to/tomload.bin
-kernel /path/to/investigate.bin
```
