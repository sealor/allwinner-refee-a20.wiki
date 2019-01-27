# Ubuntu on Allwinner Refee A20

This manual describes how to install ARM-Ubuntu 18.04 on SD-card for System-On-Board "Allwinner Refee A20".  
The following shell commands can be executed on Ubuntu 18.04.

## Install prerequisites

```bash
sudo apt install -y git make gcc-arm-linux-gnueabihf bison flex swig \
                    python-dev u-boot-tools debootstrap qemu-user-static \
                    libncurses-dev libssl-dev
```

## Compile u-boot bootloader

```bash
git clone git://git.denx.de/u-boot.git
cd u-boot/

# checkout the latest stable version (currently v2018.11)
TAG="$(git tag | grep '^v[0-9]*\.[0-9]*$' | sort | tail -n1)"
git checkout "${TAG}"

# available u-boot configurations in (u-boot/configs/*_defconfig)
DEFCONFIG="A20-Olimex-SOM204-EVB-eMMC_defconfig"
make clean
make CROSS_COMPILE=arm-linux-gnueabihf- A20-OLinuXino_MICRO_defconfig
make CROSS_COMPILE=arm-linux-gnueabihf-
cd ..
```

## Compile Linux kernel

```bash
# current tag v4.20-rc6
git clone https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git --depth=1
cd linux/

# prepare env
export ARCH=arm
export CROSS_COMPILE=arm-linux-gnueabihf-

# prepare config
make clean
make sunxi_defconfig
cat > allwinner-config <<- 'EOF'
	CONFIG_R8188EU=m
	CONFIG_STAGING=y
	CONFIG_WLAN=y
	CONFIG_CFG80211=y

	CONFIG_USB_RTL8150=m

	CONFIG_MTD=y
	CONFIG_MTD_NAND=y
	CONFIG_MTD_NAND_SUNXI=m

	CONFIG_STAGING_MEDIA=y
	CONFIG_VIDEO_SUNXI=y
EOF
./scripts/kconfig/merge_config.sh .config allwinner-config

# compilation runs for 5-10 minutes
make -j4 zImage modules dtbs
cd ..

# env clean up
unset ARCH
unset CROSS_COMPILE
```

## Prepare boot script

```bash
cat > boot.cmd <<- 'EOF'
	setenv bootargs console=ttyS0,115200 root=/dev/mmcblk0p2 rootwait panic=30
	setenv video-mode sunxi:1024x768-24@60,monitor=hdmi,hpd=0,edid=0

	load mmc 0:1 0x43000000 sun7i-a20-olimex-som204-evb-emmc.dtb
	load mmc 0:1 0x42000000 zImage
	bootz 0x42000000 - 0x43000000
EOF

mkimage -C none -A arm -T script -d boot.cmd boot.scr
```

## Re-create partitions and install boot system on SD card (as root)

Please read the following commands carefully before executing.  
Depending on your hardware the following script **could be wrong and wipe all your personal data!**

```bash
sudo su <<- 'EOR'
	set -x -e -o pipefail
	LANG=C
	CARD=mmcblk0
	umount /dev/${CARD}* || true
	test -b /dev/${CARD}

	# erase partition table
	dd if=/dev/zero of=/dev/${CARD} bs=1M count=32

	# install u-boot boot loader
	dd if=u-boot/u-boot-sunxi-with-spl.bin of=/dev/${CARD} bs=1024 seek=8

	# create partition table
	# INFO: if you have problems with "Start sector 2048 out of range" restart your operating system
	cat <<- EOT | sfdisk /dev/${CARD}
		1M,16M,c
		,,L
	EOT

	mkfs.vfat /dev/${CARD}p1
	mkfs.ext4 /dev/${CARD}p2

	# copy all needed files to boot partition
	mkdir /mnt/sun7i-boot/
	mount /dev/${CARD}p1 /mnt/sun7i-boot/

	cp boot.* /mnt/sun7i-boot/
	cp linux/arch/arm/boot/zImage /mnt/sun7i-boot/
	cp linux/arch/arm/boot/dts/sun7i-a20-olimex-som204-evb-emmc.dtb /mnt/sun7i-boot/

	umount /mnt/sun7i-boot/
	rmdir /mnt/sun7i-boot/

	# copy all kernel modules to root partition
	mkdir /mnt/sun7i-root/
	mount /dev/${CARD}p2 /mnt/sun7i-root/

	cd linux
	make INSTALL_MOD_PATH="/mnt/sun7i-root" modules_install
	cd ..
	
	umount /mnt/sun7i-root/
	rmdir /mnt/sun7i-root/
EOR
```

Now it's time to check whether your SD card is booting or not!

## Install Ubuntu on SD card (as root)

```bash
sudo su <<- 'EOR'
	set -x -e -o pipefail
	LANG=C
	CARD=mmcblk0
	umount /dev/${CARD}* || true
	test -b /dev/${CARD}
	rmdir /mnt/sun7i-root/ || true

	mkdir /mnt/sun7i-root/
	mount /dev/${CARD}p2 /mnt/sun7i-root/

	# bootstrap first stage with x86 (~2 minutes)
	debootstrap --arch=armhf --foreign bionic /mnt/sun7i-root/

	# bootstrap second stage with ARM qemu (~5 minutes)
	cp /usr/bin/qemu-arm-static /mnt/sun7i-root/usr/bin/

	chroot /mnt/sun7i-root/ /usr/bin/qemu-arm-static /bin/sh -i <<- EOT
		set -x -e
		/debootstrap/debootstrap --second-stage

		echo "Allwinner-A20" > /etc/hostname
		echo "root:password" | chpasswd
		echo "/dev/${CARD}p2 / ext4 errors=remount-ro,discard 0 1" > /etc/fstab

		locale-gen de_DE.utf8
		update-locale LANG=de_DE.utf8

		echo "Europe/Berlin" > /etc/timezone
		ln -sf "/usr/share/zoneinfo/$(cat /etc/timezone)" /etc/localtime
	EOT

	umount /mnt/sun7i-root/
	rmdir /mnt/sun7i-root/
EOR
```