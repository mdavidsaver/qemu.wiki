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

## Set Additional GEVs

The MOTLoad "Global Environment Variable" area is simulated with some default parameters.
More can be added with ```-append "var1=val var2=val2"```.

## RTEMS guest image

RTEMS builds from the mvme3100 BSP produce ```.boot``` files which can be given to ```-kernel```.

## Linux guest image

This is experimental!

```sh
git clone https://github.com/mdavidsaver/linux.git
cd linux
make ARCH=powerpc CROSS_COMPILE=powerpc-linux-gnu- mvme3100_defconfig
cat <<EOF >>.config
CONFIG_INITRAMFS_SOURCE="myinitrd.cpio"
EOF
make silentoldconfig
make
```

Procure a statically linked ```busybox``` executable for powerpc32 (eg. http://http.us.debian.org/debian/pool/main/b/busybox/busybox-static_1.22.0-9+deb8u1_powerpc.deb).
Copy/extract into linux/ as ```busybox.ppc```.

Now create some files:

```sh
cat <<EOF2 >initrd.txt
dir /dev 0755 0 0
nod /dev/console 0600 0 0 c 5 1

dir /dev/shm 1777 0 0
dir /dev/pts 0755 0 0

dir /proc 0755 0 0
dir /sys 0755 0 0

dir /root 0700 0 0

dir /sbin 0755 0 0
dir /usr 0755 0 0
dir /usr/bin 0755 0 0
dir /usr/sbin 0755 0 0

slink /init /bin/busybox 0777 0 0

dir /bin 0755 0 0
file /bin/busybox busybox.ppc 0755 0 0

slink /bin/sh /bin/busybox 0755 0 0

dir /etc 0755 0 0
file /etc/rcS rcS 0755 0 0
file /etc/inittab inittab 0644 0 0

dir /etc/udhcpc 0775 0 0
file /etc/udhcpc/default.script udhcpc.sh 0755 0 0
EOF2
cat <<EOF2 > inittab
::sysinit:/etc/rcS

::askfirst:-/bin/sh

::restart:/sbin/init
EOF2
cat <<EOF2 > rcS
#!/bin/sh
set -e -x

/bin/busybox --install -s

cat<<EOF > /etc/hosts
127.0.0.1  localhost
10.0.2.15  self
10.0.2.2   host
10.0.2.4   server
EOF

mount -t proc proc /proc
mount -t sysfs sysfs /sys
mount -t devpts devpts /dev/pts
#mount -t debugfs debugfs /sys/kernel/debug

ln -s ../proc/self/mounts /etc/mtab

echo "/sbin/mdev" > /proc/sys/kernel/hotplug
mdev -s

ifconfig lo 127.0.0.1 netmask 255.255.255.0 up

# we don't have a MAC at powerup
# TODO: look in eeprom
ifconfig eth0 hw ether 54:52:00:12:34:56

#ifconfig eth0 10.0.2.15 netmask 255.255.255.0 up
udhcpc -i eth0 -b

echo "Running"
EOF2
cat <<EOF2 >udhcpc.sh
#!/bin/sh
# install as /usr/share/udhcpc/default.script

case "$1" in
deconfig)
  route del default

  ifconfig $interface 0.0.0.0

  ;;
bound)
  cat <<EOF > /etc/resolv.conf
nameserver $dns
EOF

  ifconfig $interface $ip netmask $subnet up

  [ "$router" ] && route add default gw $router

  ;;
esac
EOF2
```

Then build the initramfs image:

```sh
./usr/gen_init_cpio initrd.txt > myinitrd.cpio
```

Finally build the kernel

```sh
make ARCH=powerpc CROSS_COMPILE=powerpc-linux-gnu- mvme3100_defconfig
make ARCH=powerpc CROSS_COMPILE=powerpc-linux-gnu- simpleImage.mvme3100
```

This will produce ```arch/powerpc/boot/simpleImage.mvme3100``` which can be passed to ```-kernel```.

## Extras

The QEMU machine has two special options ```load-address``` and ```entry-address```
which provide manual control over where the guest image is placed, and the address
of the first instruction executed.
As with MOTLoad, the default is not defined and guests must behave accordingly.

```sh
qemu-system-ppc -M mvme3100-1152,?
```

Changes to the VPD EEPROM (including GEVs) can be persisted as with a disk image.

```
dd if=/dev/zero of=eeprom.img bs=65535 count=1
```

Then run with ```-pflash eeprom.img```.
When first run, the bootloader will populated with defaults.
Subsequent runs will use the image contents instead of defaults (ignoring ```-append```).