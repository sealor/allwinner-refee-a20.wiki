# Ubuntu on Allwinner Refee A20

This manual describes how to install ARM-Ubuntu 18.04 on the System-On-Board "Allwinner Refee A20".
The following shell commands can be executed on Ubuntu 18.04.

## Install prerequisites

```python
sudo apt install -y git make gcc-arm-linux-gnueabihf bison flex swig \
                    python-dev u-boot-tools debootstrap qemu-user-static \
                    libncurses-dev libssl-dev
```

## Compile u-boot bootloader

```
git clone git://git.denx.de/u-boot.git
cd u-boot/

# checkout the latest stable version (currently v2018.11)
TAG="$(git tag | grep '^v[0-9]*\.[0-9]*$' | sort | tail -n1)"
git checkout "${TAG}"

# available u-boot configurations in (u-boot/configs/*_defconfig)
DEFCONFIG="A20-Olimex-SOM204-EVB-eMMC_defconfig"
make clean
make CROSS_COMPILE=arm-linux-gnueabihf- ${DEFCONFIG}
make CROSS_COMPILE=arm-linux-gnueabihf-
cd ..
```