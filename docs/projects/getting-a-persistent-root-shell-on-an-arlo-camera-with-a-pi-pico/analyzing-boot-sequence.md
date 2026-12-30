# Analyzing Boot Sequence

Now that we have the root filesystem, the next step is usually to follow the boot sequence and identify which services start on the device.

## Boot Sequence

_Note: You may skip directly to the Linux init.d section, if you are only interested in what happens on the application side of the device._

We already know a lot about the boot process from the UART log, but with the firmware in hand I was able to trace every step the ARLO camera takes during bootup and, importantly, which integrity checks are performed. The following graph shows the process from when the device starts until the first application launches.

<figure><img src="/assets/arlo_boot_integrity_flow.png" alt=""><figcaption><p>Boot sequence</p></figcaption></figure>

Let's explain each boot step:

### _<mark style="color:var(--md-primary-fg-color);">**1) BootROM → idblock/SPL**</mark>_

The BootROM is a tiny program built into the processor. It runs immediately when power is applied and cannot be changed. It reads the first piece of firmware from flash (the idblock) and checks it.  
The idblock is a secure package. It starts with the marker RKSS (Rockchip Secure Storage), which identifies Rockchip’s secure-boot container. Inside its header are RSA signature blocks and a fingerprint of the public key. The actual SPL code begins after that header.  
If secure boot is enabled, the BootROM compares the public-key fingerprint in the image with a value stored in one-time programmable memory, often called OTP or eFuse. If the fingerprint matches and the signature is valid, the BootROM runs the SPL.  
The boot log reports `fuse.programmed=1` ,which is consistent with the secure-boot fuse being set. The firmware also contains Rockchip OTP/RSA verification code.  
The SPL is `U-Boot SPL 2017.09`. It is a small first-stage bootloader: it initializes the main RAM (DDR) and the SPI-NAND flash interface, then loads the next stage.

### _<mark style="color:var(--md-primary-fg-color);">**2) SPL → OP-TEE / U-Boot**</mark>_

The SPL loads the uboot partition, which is a FIT image (Flattened uImage Tree). It contains three things:

* U-Boot, the main bootloader
* OP-TEE, a small secure-world operating system that runs in the processor’s protected mode
* the U-Boot device tree, a map of the board’s hardware. The package is signed with sha256,rsa2048:dev: an RSA-2048 signature using the key named dev. The signature covers the firmware, the loadable images, and the device tree. The SPL checks the signature and the SHA-256 fingerprints of U-Boot, OP-TEE, and the device tree. The boot log confirms:

```
## Verified-boot: 1
## Checking optee ... + OK
## Checking uboot ... + OK
## Checking fdt ... + OK
Jumping to U-Boot(0x00200000) via OP-TEE(0x03E00000)
```

In plain terms: before any of these three pieces runs, the SPL checks the integrity of all of them. Once everything is checked, OP-TEE starts first, sets up the secure side of the processor, and then enters U-Boot in the normal world.

### _<mark style="color:var(--md-primary-fg-color);">**3)**</mark>_<mark style="color:var(--md-primary-fg-color);">** **</mark><mark style="color:var(--md-primary-fg-color);">**U-Boot → kernel**</mark>

U-Boot does three things here. 

First, it looks at the environment (env). This is a small settings store containing things like the partition layout and boot arguments. It has a CRC32 checksum — a simple integrity check. CRC32 catches accidental corruption, but it is not a signature (an attacker can recalculate it). I did not investigate whether modifying the U-Boot environment could alter the boot flow or enable rkdm\_dbg. That could be a separate attack path and is outside the scope of this article.

Second, U-Boot looks at the A/B bootstrap metadata (bootstrap). This is a small record that says which firmware slot is active and how many boot retries remain. In this boot, it says slot A is active (activeSlot: 0, retry: 4), and the kernel command line contains fota\_slot\_a. The record has a CRC32 checksum, not a signature. Changing it could make the camera boot the wrong slot or get stuck retrying, but it cannot make tampered firmware trusted, because the actual boot images are still signature-checked.

Third, it loads and verifies the boot FIT (boot). This is the signed package for slot A. It contains:

* the Linux kernel,
* the initramfs (the temporary setup system),
* the device tree (hardware description),
* a resource image.

U-Boot checks the package signature and the SHA-256 fingerprints of the kernel, initramfs, device tree, and resource. 

### <mark style="color:var(--md-primary-fg-color);">**4) Kernel → initramfs**</mark>

In this step Linux starts, prepares the rootfs device, and runs the temporary setup system.  
The Linux kernel finds MTD5, the raw flash partition that contains the root filesystem. A layer called UBI manages that flash partition, and ubiblock creates a read-only block device named /dev/ubiblock0\_0. That device behaves like a normal disk containing the root filesystem.  
At the same time, the kernel unpacks the initramfs from the boot package. The initramfs is a tiny Linux filesystem that lives in RAM. It is not the real root filesystem; it is the setup environment used during boot.  
The kernel runs the initramfs /init program. The kernel itself and the initramfs were already verified by U-Boot. The real root filesystem has not been verified yet — that happens in the next step.

### _<mark style="color:var(--md-primary-fg-color);">**5) initramfs → dm-verity rootfs**</mark>_

As the root filesystem is the heart of every device and holds most of its logic, we need to understand how the integrity of its files is checked. Let's cover this section in a bit more detail.

To verify how the integrity of the rootfs is checked, we first have to extract the initramfs. An initramfs (short for initial RAM filesystem) is a temporary filesystem unpacked into memory during the early Linux boot process to help the kernel find, prepare, and mount the real root filesystem.

These are the steps to unpack the initramfs:

```
1) Extract the image from the dump                                                                                                                                                                                                              
┌──(kali㉿kali)-[~/Desktop/HardBreak/ARLO] 
└─$ dd if=dump_clean.bin of=boot.img bs=128K skip=16 count=56 status=progress
56+0 records in
56+0 records out
7340032 bytes (7.3 MB, 7.0 MiB) copied, 0.0175675 s, 418 MB/s

2) Next, we inspect the image. We are interested in the ramdisk, which is usually at position 2                                                                                                                                                                                                               
┌──(kali㉿kali)-[~/Desktop/HardBreak/ARLO]
└─$ dumpimage -l boot.img
 Image 2 (ramdisk)
  Description:  unavailable
  Created:      Fri Oct 16 08:48:48 2026
  Type:         RAMDisk Image
  Compression:  uncompressed
  Data Size:    3231926 Bytes = 3156.18 KiB = 3.08 MiB
  Architecture: ARM
  OS:           Linux
  Load Address: 0x00e00000
  Entry Point:  unavailable
  Hash algo:    sha256
  Hash value:   386252378acd98f0a941513b2ed6a93fdf167878d3c760aa5ee5eb63feed55b9
                                                                                                                                                                                                               
3) After confirming this, we can extract the ramdisk from the boot image
┌──(kali㉿kali)-[~/Desktop/HardBreak/ARLO]
└─$ dumpimage -T flat_dt -p 2 -o ramdisk.gz boot.img
Extracted:
 Image 2 (ramdisk)
  Description:  unavailable
  Created:      Fri Oct 16 08:48:48 2026
  Type:         RAMDisk Image
  Compression:  uncompressed
  Data Size:    3231926 Bytes = 3156.18 KiB = 3.08 MiB
  Architecture: ARM
  OS:           Linux
  Load Address: 0x00e00000
  Entry Point:  unavailable
  Hash algo:    sha256
  Hash value:   386252378acd98f0a941513b2ed6a93fdf167878d3c760aa5ee5eb63feed55b9
                                                                                                                                                                                                               
4) Now we can extract it into a directory                                                                                                                                                                
┌──(kali㉿kali)-[~/Desktop/HardBreak/ARLO]
└─$ mkdir -p initramfs_extracted
                                                                                                                                                                                                               
┌──(kali㉿kali)-[~/Desktop/HardBreak/ARLO]
└─$ cd initramfs_extracted
                                                                                                                                                                                                               
┌──(kali㉿kali)-[~/Desktop/HardBreak/ARLO/initramfs_extracted]
└─$ gzip -dc ../ramdisk.gz | cpio -idm
15523 blocks

```

Now we can finally inspect the initramfs `/init` script. There are some interesting sections.

```
if [ "$rkdm_dbg" == "1" ];then
        exec /sbin/init "$@"
fi
```

First, it checks whether the `rkdm\_dbg` variable is set to 1. If it is, the entire script is skipped and it goes directly to `/sbin/init`, without checking anything.

If not, it continues booting and sets up various symlinks for the partitions:

```
mkdir -p /dev/block/by-name
ln -sf /dev/mtd0 /dev/block/by-name/env
ln -sf /dev/mtd1 /dev/block/by-name/idblock
ln -sf /dev/mtd2 /dev/block/by-name/uboot
ln -sf /dev/mtd3 /dev/block/by-name/bootstrap
ln -sf /dev/mtd4 /dev/block/by-name/boot
ln -sf /dev/ubiblock0_0 /dev/block/by-name/rootfs
ln -sf /dev/mtd6 /dev/block/by-name/boot_b
ln -sf /dev/mtd7 /dev/block/by-name/rootfs_b
ln -sf /dev/mtd8 /dev/block/by-name/data
ln -sf /dev/mtd9 /dev/block/by-name/factory
```

Next, some variables are set:

```
STORGE_DEV=/dev/ubiblock0_0
CIPHER=
OFFSET=19922944
HASH=45085e9dbfba5688a54b1fc5f4b039e12339fbad1320d92007170863668506ac
ENC_EN=
```

These variables are then used in the actual check. Note: The encryption and cipher variables are not set, hence there is no encryption used.

```
if [ -n "${HASH}" ]; then
        veritysetup --hash-offset=${OFFSET} create vroot \
            ${STORGE_DEV} ${STORGE_DEV} ${HASH} > /dev/null 2>&1
fi
```

When the check is successful, the rootfs is mounted as read-only and `/sbin/init` is started.

```
mount -o ro /dev/mapper/vroot /root

echo ""
echo "###DM:info init[$INIT] dm goto ${STORGE_DEV}"

if [ "$$" == "1" ]; then
        exec busybox switch_root /root ${INIT}
        exec /sbin/init "$@"
fi

```

What does that mean for us? The rootfs is checked against a hardcoded hash, which is stored inside the integrity-checked initramfs. Hence, any changes will be detected:

* Changing the rootfs causes the initramfs dm-verity check to detect it and stop the boot process.
* Changing the hash in the initramfs alters the initramfs image and fails the signed boot FIT.

### _<mark style="color:var(--md-primary-fg-color);">**6) rootfs → /etc/init.d**</mark>_

  
Now we know `/sbin/init` starts on every camera boot and is used to start all its applications.

```
┌──(kali㉿kali)-[~/Desktop/HardBreak/ARLO/rootfs_extracted]
└─$ file sbin/init 
sbin/init: symbolic link to ../bin/busybox
```

We can see that in our case `/sbin/init` is just a symbolic link to BusyBox. BusyBox contains a built-in init applet that executes when invoked as `/sbin/init` and reads `/etc/inittab`, a text file that lists startup actions.

```
└─$ cat etc/inittab 
::sysinit:/bin/mount -t proc proc /proc
# ::sysinit:/bin/mount -o remount,rw /
::sysinit:/bin/mkdir -p /dev/pts
::sysinit:/bin/mkdir -p /dev/shm
::sysinit:/bin/mount -a 2>/dev/null
::sysinit:/bin/hostname -F /etc/hostname
# now run any rc scripts
# ::respawn:-/bin/sh
::sysinit:/etc/init.d/rcS
# Put a getty on the serial port
ttyFIQ0::respawn:/sbin/getty -L  ttyFIQ0 0 vt100 # GENERIC_SERIAL
# Stuff to do for the 3-finger salute
#::ctrlaltdel:/sbin/reboot

# Stuff to do before rebooting
::shutdown:/etc/init.d/rcK
::shutdown:/sbin/swapoff -a
::shutdown:/bin/umount -a -r

```

We see that during initialization, several mounts are performed and the hostname is set. Then `::sysinit:/etc/init.d/rcS` is called. This script's only purpose is to run every `/etc/init.d/S??*` script in numeric order:

```
for i in /etc/init.d/S??* ;do
[ ! -f "$i" ] && continue
$i start
done
```

Until now, we saw a well thought-out boot process. The boot-critical images were verified, so I could not modify the kernel, initramfs, or root filesystem without breaking the chain. (Let's leave out the env partition for now, as we may cover it in a separate article.) At this point, we have no way to change files or add new files to the rootfs and inject code to obtain a root shell on the device.

In the next section ([Getting the root shell](/projects/getting-a-persistent-root-shell-on-an-arlo-camera-with-a-pi-pico/getting-the-root-shell/)), we will finally come to the juicy part, where I show you which flaw I abused to obtain a root shell nevertheless.
