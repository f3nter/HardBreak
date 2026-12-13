---
icon: play
---

# Getting a Persistent Root Shell on an Arlo Camera with a Pi Pico

_TL;DR: I got a persistent root shell on an Arlo Essential 3 2K PTZ Indoor Camera (model VMC3073, firmware 5.3.7) using a €6 Raspberry Pi Pico. The camera verifies its kernel and root filesystem, but then executes /userdata/setup.sh from a writable UBI volume without checking it. I added my own script, started Telnet, and still had root after a factory reset. The latest firmware 6.0.25 released in November 2026 addresses the issue. This is the full process, from finding UART to modifying and reflashing the NAND._

## Enumeration

I recently purchased a used Arlo Essential 3 2K PTZ Indoor Camera (model VMC3073) on eBay for about €20. I wanted a hardware-hacking project, and its cloud backend made it an interesting target. Arlo was spun off from Netgear, so I expected a reasonable security baseline rather than the exposed UART root shells found on many inexpensive cameras.

<figure><img src="../../.gitbook/assets/image (97).png" alt="Arlo Essential 3 2K PTZ Indoor Camera" width="231"><figcaption><p>Arlo Essential 3 2K PTZ Indoor Camera</p></figcaption></figure>

The camera uses standard screws, so disassembly was straightforward. It contains two PCBs joined by several cables. I focused on the main PCB because it contains the SoC and storage.

<figure><img src="../../.gitbook/assets/image (120).png" alt="" width="308"><figcaption><p>Camera internals</p></figcaption></figure>

Removing the metal shield exposed the components on both sides of the board.

<figure><img src="../../.gitbook/assets/image (118).png" alt="" width="314"><figcaption><p>Front of the Arlo PCB</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (119).png" alt="" width="314"><figcaption><p>Back of the Arlo PCB</p></figcaption></figure>

I was able to identify the following components:

* **Main SoC — Rockchip RV1103B:** Runs Linux, the image signal processor, H.264/H.265 encoding, and the on-chip NPU.
* **Wi-Fi and Bluetooth — AltoBeam ATBM6132:** Provides dual-band Wi-Fi and Bluetooth LE for initial setup.
* **SPI NAND flash — Macronix MX35LF2GE4AD:** Stores the bootloader, Linux kernel, root filesystems, and configuration/user data.
* **Motor driver — BORN BE2803LV:** Drives the pan and tilt motors.
* **Antenna connector — u.FL:** Connects the Wi-Fi chip to the antenna.

There were no obvious debug test points, such as a four-pin UART header or a ten-pin JTAG footprint. I used the Rockchip SoC pinout to identify pins that could expose UART or other debug interfaces.

<figure><img src="../../.gitbook/assets/image (91).png" alt="Potential UART pins on the Rockchip SoC" width="375"><figcaption><p>Potential UART pins on the Rockchip SoC</p></figcaption></figure>

The pins are small enough to make direct soldering risky. I used PCBite probes instead. They place needle-style probes on the required pins without modifying the board.

<figure><img src="../../.gitbook/assets/image (92).png" alt="PCBite probes connected to pins 2 and 3" width="266"><figcaption><p>PCBite probes connected to pins 2 and 3</p></figcaption></figure>

I used a standard UART-to-TTL adapter to monitor the serial interface. Rockchip serial consoles often use `1500000` baud rather than `115200`. Booting the camera produced a complete boot log.

<details>

<summary>UART Boot log</summary>

```
#Note: serial numbers and personal information are redacted
└─$ sudo minicom -D /dev/ttyUSB0 -b 1500000
Welcome to minicom 2.9

OPTIONS: I18n 
Port /dev/ttyUSB0, 17:51:39

Press CTRL-A Z for help on special keys

����`8>�8�DDR a0d2414c29 cym 24/10/14-16:17:47,fwver: v1.05
4xS93P1
160,160,80,0-40,0
50,50
0,0,0
0x50a050c
0x16-0x30-0x4a
0xd-0x2d-0x4e
DDR3, 924MHz
BW=16 Col=10 Bk=8 CS0 Row=13 CS=1 Size=128MB
out
U-Boot SPL board init
U-Boot SPL 2017.09 (Dec 05 2025 - 02:28:41)
SPL Hotkey: ctrl+`
sfc cmd=03H(6BH-x4)
SPI Nand ID c2 26 3
unrecognized JEDEC id bytes: ff, c2, 26
Trying to boot from MTD1
ENVF: Primary 0x00000000 - 0x00040000
Trying fit image at 0x600 sector
## Verified-boot: 1
sha256,rsa2048:dev## Verified-boot: 1
+ 
## Checking optee 0x03e00000 (lzma @0x04000000) ... sha256(61d5731469...) + sha256(57533129ae...) + OK
## Checking uboot 0x00200000 (lzma @0x00400000) ... sha256(35784c69bb...) + sha256(c56b470a94...) + OK
## Checking fdt 0x002895f8 ... sha256(d7514cb5d2...) + OK
Jumping to U-Boot(0x00200000) via OP-TEE(0x03e00000)
Total: 517.294/587.462 ms

I/TC: 
I/TC: Next entry point address: 0x00200000
I/TC: OP-TEE version: 3.13.0-914-g6b118d039-dev #hisping.lin (gcc version 10.2.1 20201103 (GNU Toolchain for the A-profile Architecture 10.2-2020.11 (arm-10.16))) #4 Tue Dec 17 09:59:53 CST 2024 arm, fwver: 
I/TC: OP-TEE memory size: TEEOS 0xc0000 TA 0x20000 SHM 0x20000
I/TC: Primary CPU initializing
I/TC: Primary CPU switching to normal world boot


U-Boot 2017.09 (Dec 05 2025 - 02:28:41 +0000), fwver: jenkins-VMC3073-release-MR4-40

Model: Rockchip RV1103B EVB1 Board
MPIDR: 0xf00
PreSerial: 0, raw, 0x20540000
DRAM:  127 MiB
Sysmem: init
Relocation Offset: 07b59000
Relocation fdt: 06bfa3d8 - 06bfede0
CR: M/C/I
Using default environment

SPI Nand ID c2 26 3
Bootdev(atags): mtd 1
ENVF: Primary 0x00000000 - 0x00040000
PartType: ENV
[TL_FotaInitBootstrap,32] TONLY_ARLO_AB: validateding and init bootstrap
[GetPartInfo,72] blockSize: 128KB, blockNum: 6
[TL_BootstrapValidate,317] TL_Bootstrap size: 200
[TL_BootstrapValidate,354] [0] ver: 0x00000001, activeSlot: 0, updateFlag: 0, updateSlot: 0, state: 0 0, retry: 4 4
[TL_BootstrapValidate,354] [1] ver: 0x00000001, activeSlot: 0, updateFlag: 0, updateSlot: 0, state: 0 0, retry: 4 4
[TL_BootstrapValidate,362] main is valid
[TL_FotaDecreaseRetryTimes,52] TONLY_ARLO_AB: slot a, state: bootup success, current retryTimes: 4
[TL_FotaDecreaseRetryTimes,56] TONLY_ARLO_AB: slot a status is bootup success, continue to bootup
[TL_BootstrapWrite,428] [0-1] ver: 0x00000001, activeSlot: 0, updateFlag: 0, updateSlot: 0, state: 0 0, retry: 4 4
optee api revision: 2.0
DM: v2
conf: sha256,rsa2048:dev+ 
RESC: 'boot', blk@0x00003bf5
resource: sha256+
FIT: signed, conf required
DTB: rk-kernel.dtb
HASH(c): OK
Model: Rockchip RV1103B EVB1 V10 Board
No misc partition
boot mode: None
CLK: (arm clk use pvtpll, rate = 1200M)
  gpll 1188000 KHz
  aclk_peri_src 480000 KHz
  lsclk_peri_src 200000 KHz
  pclk_peri_root 100000 KHz
  pclk_top_root 99000 KHz
  lsclk_pmu_root 24000 KHz
Net:   Hit key to stop autoboot('CTRL+C'):  0 
## Booting FIT Image at 0x647a980 with size 0x0057ea00
Fdt Ramdisk skip relocation
No misc partition
## Loading kernel from FIT Image at 0647a980 ...
   Using 'conf' configuration
## Verified-boot: 1
   Verifying Hash Integrity ... sha256,rsa2048:dev+ OK
   Trying 'kernel' kernel subimage
     Description:  unavailable
     Type:         Kernel Image
     Compression:  uncompressed
     Data Start:   0x06484d80
     Data Size:    2487112 Bytes = 2.4 MiB
     Architecture: ARM
     OS:           Linux
     Load Address: 0x00008000
     Entry Point:  0x00008000
     Hash algo:    sha256
     Hash value:   03424f0623a7ce408723fa86e27c37894bc3959546b719668e03b1f9d877a07b
   Verifying Hash Integrity ... sha256+ OK
## Loading ramdisk from FIT Image at 0647a980 ...
   Using 'conf' configuration
   Trying 'ramdisk' ramdisk subimage
     Description:  unavailable
     Type:         RAMDisk Image
     Compression:  uncompressed
     Data Start:   0x066e4180
     Data Size:    3231926 Bytes = 3.1 MiB
     Architecture: ARM
     OS:           Linux
     Load Address: 0x00e00000
     Entry Point:  unavailable
     Hash algo:    sha256
     Hash value:   386252378acd98f0a941513b2ed6a93fdf167878d3c760aa5ee5eb63feed55b9
   Verifying Hash Integrity ... sha256+ OK
   Loading ramdisk from 0x066e4180 to 0x00e00000
## Loading fdt from FIT Image at 0647a980 ...
   Using 'conf' configuration
   Trying 'fdt' fdt subimage
     Description:  unavailable
     Type:         Flat Device Tree
     Compression:  uncompressed
     Data Start:   0x0647bb80
     Data Size:    37114 Bytes = 36.2 KiB
     Architecture: ARM
     Load Address: 0x00c00000
     Hash algo:    sha256
     Hash value:   969d048e36ed50bf63fa76c7a522eb16e9d14a6c619d6743a7392649be1619b4
   Verifying Hash Integrity ... sha256+ OK
   Loading fdt from 0x00c00000 to 0x00c00000
   Booting using the fdt blob at 0x00c00000
   Loading Kernel Image from 0x06484d80 to 0x00008000 ... OK
   kernel loaded at 0x00008000, end = 0x00267348
   Using Device Tree in place at 00c00000, end 00c0c0f9
Adding bank: 0x00000000 - 0x03e00000 (size: 0x03e00000)
Adding bank: 0x03f08000 - 0x08000000 (size: 0x040f8000)
Total: 965.171/1561.340 ms

Starting kernel ...

[    2.336338] Booting Linux on physical CPU 0x0
[    2.336354] Linux version 5.10.209 (root@harnessci-civmc3073-87smjnk5) (arm-rockchip831-linux-uclibcgnueabihf-gcc (crosstool-NG 1.24.0 - v1.0.50) 8.3.0, GNU ld (crosstool-NG 1.24.0 - v1.0.50) 2.32) #1 Fr6
[    2.336365] CPU: ARMv7 Processor [410fc075] revision 5 (ARMv7), cr=50c53c7d
[    2.336372] CPU: div instructions available: patching division code
[    2.336380] CPU: PIPT / VIPT nonaliasing data cache, VIPT aliasing instruction cache
[    2.336629] OF: fdt: Machine model: Rockchip RV1103B EVB1 V10 Board
[    2.339364] Memory policy: Data cache writeback
[    2.340120] cma: Reserved 58368 KiB at 0x04700000
[    2.340468] Zone ranges:
[    2.340481]   Normal   [mem 0x0000000000000000-0x0000000007ffffff]
[    2.340491] Movable zone start for each node
[    2.340495] Early memory node ranges
[    2.340500]   node   0: [mem 0x0000000000000000-0x0000000003dfffff]
[    2.340506]   node   0: [mem 0x0000000003f08000-0x0000000007ffffff]
[    2.340512] Initmem setup node 0 [mem 0x0000000000000000-0x0000000007ffffff]
[    2.343215] On node 0, zone Normal: 8 pages in unavailable ranges
[    2.347786] psci: probing for conduit method from DT.
[    2.347803] psci: PSCIv1.0 detected in firmware.
[    2.347807] psci: Using standard PSCI v0.2 function IDs
[    2.347814] psci: SMC Calling Convention v1.1
[    2.347819] CPU: All CPU(s) started in SVC mode.
[    2.347907] Built 1 zonelists, mobility grouping on.  Total pages: 32248
[    2.347920] Kernel command line: user_debug=31 storagemedia=mtd androidboot.storagemedia=mtd androidboot.mode=normal  fuse.programmed=1 fota_slot_a rootwait earlycon=uart8250,mmio32,0x20540000 console=tt0
[    2.348402] Dentry cache hash table entries: 16384 (order: 4, 65536 bytes, linear)
[    2.348425] Inode-cache hash table entries: 8192 (order: 3, 32768 bytes, linear)
[    2.348432] mem auto-init: stack:off, heap alloc:off, heap free:off
[    2.350622] Memory: 61772K/130016K available (3154K kernel code, 265K rwdata, 1420K rodata, 144K init, 186K bss, 9876K reserved, 58368K cma-reserved)
[    2.350759] SLUB: HWalign=64, Order=0-3, MinObjects=0, CPUs=1, Nodes=1
[    2.350896] NR_IRQS: 16, nr_irqs: 16, preallocated irqs: 16
[    2.354734] arch_timer: cp15 timer(s) running at 24.00MHz (phys).
[    2.354754] clocksource: arch_sys_counter: mask: 0xffffffffffffff max_cycles: 0x588fe9dc0, max_idle_ns: 440795202592 ns
[    2.354767] sched_clock: 56 bits at 24MHz, resolution 41ns, wraps every 4398046511097ns
[    2.354776] Switching to timer-based delay loop, resolution 41ns
[    2.355081] Calibrating delay loop (skipped), value calculated using timer frequency.. 48.00 BogoMIPS (lpj=240000)
[    2.355095] CPU: Testing write buffer coherency: ok
[    2.355128] pid_max: default: 4096 minimum: 301
[    2.355237] Mount-cache hash table entries: 1024 (order: 0, 4096 bytes, linear)
[    2.355246] Mountpoint-cache hash table entries: 1024 (order: 0, 4096 bytes, linear)
[    2.356056] Setting up static identity map for 0x81c0 - 0x8214
[    2.356355] devtmpfs: initialized
[    2.361540] VFP support v0.3: implementor 41 architecture 2 part 30 variant 7 rev 5
[    2.361656] clocksource: jiffies: mask: 0xffffffff max_cycles: 0xffffffff, max_idle_ns: 19112604462750000 ns
[    2.361671] futex hash table entries: 16 (order: -5, 192 bytes, linear)
[    2.361735] pinctrl core: initialized pinctrl subsystem
[    2.362498] NET: Registered protocol family 16
[    2.362853] DMA: preallocated 32 KiB pool for atomic coherent allocations
[    2.363226] Registered FIQ tty driver
[    2.363376] thermal_sys: Registered thermal governor 'step_wise'
[    2.363380] thermal_sys: Registered thermal governor 'user_space'
[    2.363550] cpuidle: using governor menu
[    2.372531] rockchip-gpio 20520000.gpio: probed /pinctrl/gpio@20520000
[    2.373059] rockchip-gpio 20d80000.gpio: probed /pinctrl/gpio@20d80000
[    2.373546] rockchip-gpio 20840000.gpio: probed /pinctrl/gpio@20840000
[    2.373602] rockchip-pinctrl pinctrl: probed pinctrl
[    2.380323] fiq_debugger fiq_debugger.0: IRQ fiq not found
[    2.380348] fiq_debugger fiq_debugger.0: IRQ wakeup not found
[    2.380358] fiq_debugger_probe: could not install nmi irq handler
[    2.380569] printk: console [ttyFIQ0] enabled
[    2.380694] Registered fiq debugger ttyFIQ0
[    2.381237] vcc_1v8: supplied by vcc_sys
[    2.381395] vcc_3v3: supplied by vcc_sys
[    2.381562] vcc_0v9: supplied by vcc_sys
[    2.381714] vcc_0v9: supplied by vcc_sys
[    2.382154] usbcore: registered new interface driver usbfs
[    2.382202] usbcore: registered new interface driver hub
[    2.382234] usbcore: registered new device driver usb
[    2.382383] mc: Linux media interface: v0.10
[    2.382413] videodev: Linux video capture interface: v2.00
[    2.383181] Advanced Linux Sound Architecture Driver Initialized.
[    2.383718] rockchip-cpuinfo cpuinfo: SoC            : 11030000
[    2.383734] rockchip-cpuinfo cpuinfo: Serial         : REDACTED
[    2.384408] clocksource: Switched to clocksource arch_sys_counter
[    2.385448] NET: Registered protocol family 2
[    2.385602] IP idents hash table entries: 2048 (order: 2, 16384 bytes, linear)
[    2.385924] tcp_listen_portaddr_hash hash table entries: 512 (order: 0, 4096 bytes, linear)
[    2.385948] TCP established hash table entries: 1024 (order: 0, 4096 bytes, linear)
[    2.385961] TCP bind hash table entries: 1024 (order: 0, 4096 bytes, linear)
[    2.385974] TCP: Hash tables configured (established 1024 bind 1024)
[    2.386043] UDP hash table entries: 256 (order: 0, 4096 bytes, linear)
[    2.386061] UDP-Lite hash table entries: 256 (order: 0, 4096 bytes, linear)
[    2.386162] NET: Registered protocol family 1
[    2.386614] RPC: Registered named UNIX socket transport module.
[    2.386630] RPC: Registered udp transport module.
[    2.386635] RPC: Registered tcp transport module.
[    2.386640] RPC: Registered tcp NFSv4.1 backchannel transport module.
[    2.386791] Unpacking initramfs...
[    2.552154] Freeing initrd memory: 3160K
[    2.552910] rockchip-thermal 209b0000.tsadc: tsadc is probed successfully!
[    2.554020] Initialise system trusted keyrings
[    2.554221] workingset: timestamp_bits=30 max_order=14 bucket_order=0
[    2.560080] squashfs: version 4.0 (2009/01/31) Phillip Lougher
[    2.560679] NFS: Registering the id_resolver key type
[    2.560773] Key type id_resolver registered
[    2.560780] Key type id_legacy registered
[    2.561067] NET: Registered protocol family 38
[    2.561084] Key type asymmetric registered
[    2.561091] Asymmetric key parser 'x509' registered
[    2.561103] io scheduler mq-deadline registered
[    2.564635] rk-dma 20740000.dma-controller: NR_LCH-16 NR_PCH-2 AXI_SIZE-8Bytes AXI_LEN-16 V1.0
[    2.565642] rockchip-system-monitor rockchip-system-monitor: system monitor probe
[    2.566120] Serial: 8250/16550 driver, 6 ports, IRQ sharing disabled
[    2.570153] random: crng init done
[    2.570890] loop: module loaded
[    2.571269] zram: Added device: zram0
[    2.572117] rockchip-spi 20850000.spi: no high_speed pinctrl state
[    2.572855] rockchip-spi 20850000.spi: probed, poll=0, rsd=0, cs-inactive=0, ready=0
[    2.573834] spi-nand spi1.0: Macronix SPI NAND was found.
[    2.573852] spi-nand spi1.0: 256 MiB, block size: 128 KiB, page size: 2048, OOB size: 64
[    2.576340] 10 cmdlinepart partitions found on MTD device spi-nand0
[    2.576351] Creating 10 MTD partitions on "spi-nand0":
[    2.576361] 0x000000000000-0x000000040000 : "env"
[    2.577551] 0x000000040000-0x0000000c0000 : "idblock"
[    2.578669] 0x0000000c0000-0x000000140000 : "uboot"
[    2.579711] 0x000000140000-0x000000200000 : "bootstrap"
[    2.580779] 0x000000200000-0x000000900000 : "boot"
[    2.581889] 0x000000900000-0x000002900000 : "rootfs"
[    2.583108] 0x000002900000-0x000003000000 : "boot_b"
[    2.584200] 0x000003000000-0x000005000000 : "rootfs_b"
[    2.585434] 0x000005000000-0x00000ff00000 : "data"
[    2.587320] 0x00000ff00000-0x00000ff80000 : "factory"
[    2.589174] usbcore: registered new device driver r8152-cfgselector
[    2.589231] usbcore: registered new interface driver r8152
[    2.592840] i2c /dev entries driver
[    2.595245] i2c i2c-4: 1 i2c clients have been registered at 0x30
[    2.595483] i2c i2c-4: 2 i2c clients have been registered at 0x30
[    2.596095] i2c i2c-4: 3 i2c clients have been registered at 0x30
[    2.598388] device-mapper: ioctl: 4.44.0-ioctl (2021-02-01) initialised: dm-devel@redhat.com
[    2.598783] Synopsys Designware Multimedia Card Interface Driver
[    2.599611] dwmmc_rockchip 20650000.mmc: No normal pinctrl state
[    2.599627] dwmmc_rockchip 20650000.mmc: No idle pinctrl state
[    2.599751] dwmmc_rockchip 20650000.mmc: IDMAC supports 32-bit address mode.
[    2.599794] dwmmc_rockchip 20650000.mmc: Using internal DMA controller.
[    2.599808] dwmmc_rockchip 20650000.mmc: Version ID is 270a
[    2.599841] dwmmc_rockchip 20650000.mmc: DW MMC controller at irq 23,32 bit host data width,256 deep fifo
[    2.599931] mmc_host mmc2: card is non-removable.
[    2.600075] rk-crypto 20680000.crypto: invalid resource
[    2.600533] dwmmc_rockchip 20d30000.mmc: IDMAC supports 32-bit address mode.
[    2.600568] dwmmc_rockchip 20d30000.mmc: Using internal DMA controller.
[    2.600581] dwmmc_rockchip 20d30000.mmc: Version ID is 270a
[    2.600613] dwmmc_rockchip 20d30000.mmc: DW MMC controller at irq 39,32 bit host data width,256 deep fifo
[    2.600690] mmc_host mmc0: card is non-removable.
[    2.602090] rk-crypto 20680000.crypto: register to cryptodev ok!
[    2.602117] rk-crypto 20680000.crypto: CRYPTO V3.0.0.0 multi Accelerator successfully registered
[    2.602578] cryptodev: driver 1.12 loaded.
[    2.603636] optee: probing for conduit method.
[    2.603663] optee: revision 3.13 (6b118d03)
[    2.604100] optee: initialized driver
[    2.604786] rv1106-acodec 20e20000.acodec: current soc_id: rv1103b
[    2.604839] rv1106-acodec 20e20000.acodec: No use pa_ctl_gpio and pa_ctl_delay_ms: 0
[    2.605891] NET: Registered protocol family 17
[    2.605971] Key type dns_resolver registered
[    2.606748] Loading compiled-in X.509 certificates
[    2.610393] mmc_host mmc2: Bus speed (slot 0) = 400000Hz (slot req 400000Hz, actual 400000HZ div = 0)
[    2.610966] mmc_host mmc0: Bus speed (slot 0) = 400000Hz (slot req 400000Hz, actual 400000HZ div = 0)
[    2.637075] mmc_host mmc2: Bus speed (slot 0) = 49500000Hz (slot req 50000000Hz, actual 49500000HZ div = 0)
[    2.637667] mmc2: new high speed SDIO card at address 0001
[    2.641858] mmc_host mmc0: Bus speed (slot 0) = 300000Hz (slot req 300000Hz, actual 300000HZ div = 0)
[    2.673603] mmc_host mmc0: Bus speed (slot 0) = 200000Hz (slot req 200000Hz, actual 200000HZ div = 0)
[    2.705690] ubi0: attaching mtd5
[    2.723881] mmc_host mmc0: Bus speed (slot 0) = 100000Hz (slot req 100000Hz, actual 100000HZ div = 0)
[    2.855272] ubi0: scanning is finished
[    2.862792] ubi0: attached mtd5 (name "rootfs", size 32 MiB)
[    2.862810] ubi0: PEB size: 131072 bytes (128 KiB), LEB size: 126976 bytes
[    2.862818] ubi0: min./max. I/O unit sizes: 2048/2048, sub-page size 2048
[    2.862826] ubi0: VID header offset: 2048 (aligned 2048), data offset: 4096
[    2.862833] ubi0: good PEBs: 256, bad PEBs: 0, corrupted PEBs: 0
[    2.862840] ubi0: user volume: 1, internal volumes: 1, max. volumes count: 128
[    2.862849] ubi0: max/mean erase counter: 1/0, WL threshold: 4096, image sequence number: 1649856730
[    2.862856] ubi0: available PEBs: 0, total reserved PEBs: 256, PEBs reserved for bad PEB handling: 40
[    2.863049] ubi0: background thread "ubi_bgt0d" started, PID 92
[    5.891686] block ubiblock0_0: created from ubi0:0(rootfs)
[    5.892330] ALSA device list:
[    5.892346]   #0: rv1103b-acodec
[    5.892632] Freeing unused kernel memory: 144K
[    5.892643] Kernel memory protection not selected by kernel config.
[    5.892666] Run /init as init process
DM:info: 20261016.064422
[    5.942978] device-mapper: verity: sha256 using implementation "sha256-asm"

###DM:info init[/init] dm goto /dev/ubiblock0_0
Populating /dev using udev: [    6.450856] udevd[123]: starting version 3.2.7
[    6.481776] udevd[123]: specified group 'input' unknown
[    6.482667] udevd[123]: specified group 'kvm' unknown
[    6.498042] udevd[124]: starting eudev-3.2.7
done
read-only file system detected...done
/etc/init.d/S50usbdevice: Cannot find .usb_config
[    7.140400] rk_dvbm rkdvbm: probe start
[    7.140426] rk_dvbm rkdvbm: probe success
[    7.154143] os03b10 4-003c: driver version: 00.01.03
[    7.176543] os03b10 4-003c: Detected OV005303 sensor
[    7.236486] rkcifhw 20d10000.rkcif: no iommu attached, using non-iommu buffers
[    7.236512] rkcifhw 20d10000.rkcif: No reserved memory region assign to CIF
[    7.236597] rkcif rkcif-mipi-lvds: rkcif driver version: v00.02.00
[    7.236689] rkcif rkcif-mipi-lvds: attach to cif hw node
[    7.236700] rkcif rkcif-mipi-lvds: rkcif wait line 0
[    7.236708] rkcif rkcif-mipi-lvds: rkcif fastboot reserve bufs num 3
[    7.236724] : terminal subdev does not exist
[    7.236732] : terminal subdev does not exist
[    7.236738] : terminal subdev does not exist
[    7.236745] : terminal subdev does not exist
[    7.240146] rkcif rkcif-mipi-lvds: No memory-region-thunderboot specified
[    7.240945] rockchip-mipi-csi2-hw 20d90000.mipi-csi2-hw: enter mipi csi2 hw probe!
[    7.241082] rockchip-mipi-csi2-hw 20d90000.mipi-csi2-hw: probe success, v4l2_dev:mipi-csi2-hw!
[    7.241182] rockchip-mipi-csi2-hw 20da0000.mipi-csi2-hw: enter mipi csi2 hw probe!
[    7.241265] rockchip-mipi-csi2-hw 20da0000.mipi-csi2-hw: probe success, v4l2_dev:mipi-csi2-hw!
[    7.241477] rockchip-mipi-csi2 mipi0-csi2: attach to csi2 hw node
[    7.241524] rkcif rkcif-mipi-lvds: Entity type for entity rockchip-mipi-csi2 was not initialized!
[    7.241538] rockchip-mipi-csi2: Async registered subdev
[    7.241548] rockchip-mipi-csi2: probe success, v4l2_dev:rkcif-mipi-lvds!
[    7.303012] rkisp_hw 20d00000.rkisp: is_thunderboot: 0
[    7.303040] rkisp_hw 20d00000.rkisp: Missing rockchip,grf property
[    7.303074] rkisp_hw 20d00000.rkisp: max input:0x0@0fps
[    7.303469] rkisp rkisp-vir0: rkisp driver version: v02.08.00
[    7.304348] rkisp rkisp-vir0: Entity type for entity rkisp-isp-subdev was not initialized!
[    7.313178] rockchip-csi2-dphy-hw 20db0000.csi2-dphy-hw: csi2 dphy hw probe successfully!
[    7.317864] rockchip-csi2-dphy csi2-dphy1: dphy1 matches m00_b_os03b10 4-003c:bus type 5
[    7.317894] rockchip-csi2-dphy csi2-dphy1: csi2 dphy1 probe successfully!
[    7.319607] rkcif rkcif-mipi-lvds: clear unready subdev num: 6
[    7.320904] rkcif-mipi-lvds: Async subdev notifier completed
[    7.321909] rkisp-vir0: Async subdev notifier completed
[    7.322547] rkisp rkisp-vir0: clear unready subdev num: 0
[    7.354683] rga2 20640000.rga: probe successfully, irq = 22, hw_version:3.f.23690
[    7.354946] rga_iommu: IOMMU binding successfully, default mapping core[0x4]
[    7.355784] rga: Module initialized. v1.3.4
[    7.454143] mpp_vcodec: loading out-of-tree module taints kernel.
[    7.464698] mpp_vcodec: init new
[    7.464817] mpp_service mpp-srv: f6f0b31d author: timkingh.huang 2025-06-23 feat[smt]: Add real time bitrate
[    7.464827] mpp_service mpp-srv: probe start
[    7.465813] mpp_rkvenc_500 20e80000.rkvenc: probing start
[    7.465998] mpp_rkvenc_500 20e80000.rkvenc: probing finish
[    7.466171] mpp_service mpp-srv: probe success
[    7.473412] RKNPU 20f00000.npu: RKNPU: rknpu iommu device-tree entry not found!, using non-iommu mode
[    7.473790] RKNPU 20f00000.npu: RKNPU: Initialized RKNPU driver: v0.9.8 for 20240828
[    7.473899] RKNPU 20f00000.npu: dev_pm_opp_set_regulators: no regulator (rknpu) found: -19
[    7.533901] rockit_load start
[    7.538562] rockit_load end
[    7.542060] Module loaded with secureboot_state.major number 241
***********/dev/ubi8 not exist***********
[    7.612809] ubi8: attaching mtd8
[    8.444840] ubi8: scanning is finished
[    8.471622] ubi8: attached mtd8 (name "data", size 175 MiB)
[    8.471643] ubi8: PEB size: 131072 bytes (128 KiB), LEB size: 126976 bytes
UBI device number 8, total 1400 LEBs (177766400 bytes, 169.5 MiB), available 0 LEBs (0 bytes), LEB size 126976 bytes (124.0 KiB)
[    8.471650] ubi8: min./max. I/O unit sizes: 2048/2048, sub-page size 2048
[    8.471658] ubi8: VID header offset: 2048 (aligned 2048), data offset: 4096
[    8.471666] ubi8: good PEBs: 1400, bad PEBs: 0, corrupted PEBs: 0
[    8.471673] ubi8: user volume: 2, internal volumes: 1, max. volumes count: 128
[    8.471681] ubi8: max/mean erase counter: 73/48, WL threshold: 4096, image sequence number: 1052303159
[    8.471689] ubi8: available PEBs: 0, total reserved PEBs: 1400, PEBs reserved for bad PEB handling: 40
[    8.473965] ubi8: background thread "ubi_bgt8d" started, PID 217
[    8.520331] UBIFS (ubi8:1): Mounting in unauthenticated mode
[    8.530145] UBIFS (ubi8:1): background thread "ubifs_bgt8_1" started, PID 229
[    8.532147] UBIFS (ubi8:0): Mounting in unauthenticated mode
[    8.541407] UBIFS (ubi8:0): background thread "ubifs_bgt8_0" started, PID 230
[    8.609598] UBIFS (ubi8:1): recovery needed
[    8.631108] UBIFS (ubi8:0): recovery needed
[    8.834775] UBIFS (ubi8:0): recovery completed
[    8.834799] UBIFS (ubi8:0): UBIFS: mounted UBI device 8, volume 0, name "resource"
[    8.834809] UBIFS (ubi8:0): LEB size: 126976 bytes (124 KiB), min./max. I/O unit sizes: 2048 bytes/2048 bytes
[    8.834819] UBIFS (ubi8:0): FS size: 28188672 bytes (26 MiB, 222 LEBs), journal size 1396736 bytes (1 MiB, 11 LEBs)
[    8.834827] UBIFS (ubi8:0): reserved for root: 1331420 bytes (1300 KiB)
[    8.834837] UBIFS (ubi8:0): media format: w5/r0 (latest is w5/r0), UUID E2FADF2B-9B2E-4A80-9805-AF0717DD6A81, small LPT model
[    8.840792] UBIFS (ubi8:1): recovery completed
[    8.840808] UBIFS (ubi8:1): UBIFS: mounted UBI device 8, volume 1, name "userdata"
[    8.840816] UBIFS (ubi8:1): LEB size: 126976 bytes (124 KiB), min./max. I/O unit sizes: 2048 bytes/2048 bytes
[    8.840827] UBIFS (ubi8:1): FS size: 141324288 bytes (134 MiB, 1113 LEBs), journal size 7110656 bytes (6 MiB, 56 LEBs)
[    8.840834] UBIFS (ubi8:1): reserved for root: 4952683 bytes (4836 KiB)
[    8.840844] UBIFS (ubi8:1): media format: w5/r0 (latest is w5/r0), UUID D0A6C88E-C1D1-406D-993C-93569DF53FBE, small LPT model
/dev/ubi8_1 on /userdata type ubifs (rw,relatime,assert=read-only,ubi=8,vol=1)
app.sh end!
[    9.168748] mmc2: card 0001 removed
[    9.379798] dwmmc_rockchip 20650000.mmc: No normal pinctrl state
[    9.379824] dwmmc_rockchip 20650000.mmc: No idle pinctrl state
[    9.379951] dwmmc_rockchip 20650000.mmc: IDMAC supports 32-bit address mode.
[    9.379984] dwmmc_rockchip 20650000.mmc: Using internal DMA controller.
[    9.379996] dwmmc_rockchip 20650000.mmc: Version ID is 270a
[    9.380026] dwmmc_rockchip 20650000.mmc: DW MMC controller at irq 23,32 bit host data width,256 deep fifo
[    9.380110] mmc_host mmc2: card is non-removable.
[    9.392820] mmc_host mmc2: Bus speed (slot 0) = 400000Hz (slot req 400000Hz, actual 400000HZ div = 0)
[    9.461127] mmc_host mmc2: Bus speed (slot 0) = 49500000Hz (slot req 50000000Hz, actual 49500000HZ div = 0)
[    9.461810] mmc2: new high speed SDIO card at address 0001
SDIO_ID=007A:6011
[    9.731700] cfg80211: Loading compiled-in X.509 certificates for regulatory database
[    9.736945] cfg80211: Loaded X.509 cert 'sforshee: 00b28ddf47aef9cea7'
[    9.739115] cfg80211: Loaded X.509 cert 'wens: 61c038651aabdcf94bd0ac7ff06c7248db18c600'
[   10.035287] [atbm_log]:platform_init(239)
[   10.035358] [atbm_log]:SVN_VER=4515,DPLL_CLOCK=24,BUILD_TIME=[===== =====]
[   10.035367] [atbm_log]: ======>>>TONLY_VERSION:Atbm6132_20260623_V2.1<<<======
[   10.035373] [atbm_log]: ======>>>ATBM_FIRMWARE_VER:25506<<<======
[   10.035380] [atbm_log]: ======>>>ATBM_FIRMWARE_MD5:85bfb68ef8520820158d01427db95ab0<<<======
[   10.035386] [atbm_log]:----drvier RATEPOLCIY=OLD
[   10.037212] [atbm_log]:Probe called
[   10.037230] [atbm_log]:atbm_sdio_probe : idVendor[7a] idProduct[6011] 
[   10.037415] [atbm_log]:atbm_sdio_probe:v12
[   10.037443] [atbm_log]:ble_spin_lock init 
[   10.037455] [atbm_log]:Allocated hw_priv @ 6aa0aa21
[   10.038145] [atbm_log]:[BH] register.
[   10.041674] [atbm_log]: wait_event_interruptible from  send_prbresp_wq
[   10.041733] [atbm_log]:atbmwifi INIT_WORK enable
[   10.041984] [atbm_log]:atbmwifi INIT_WORK enable
[   10.042268] [atbm_log]:atbm_get_chiptype, chipver=0xa3, g_wifi_chip_type[14]
[   10.042279] [atbm_log]:atbm_before_load_firmware++
[   10.042359] [atbm_log]:atbm_sdio_rx_thread
[   10.042411] [atbm_log]:atbm_before_load_firmware:0xab0016c = [34800000]
[   10.042679] [atbm_log]:atbm_before_load_firmware:0xab0016c = [34800000]
[   10.043050] [atbm_log]:reset val(2)
[   10.043312] [atbm_log]:after reset(0)
[   10.043360] [atbm_log]:atbm_before_load_firmware:do not set config to smu
[   10.143484] [atbm_log]:rx timeout
[   10.143588] [atbm_log]:atbm_before_load_firmware:read [0x16100074]=[0],ret(0)
[   10.143655] [atbm_log]:atbm_before_load_firmware:write [0x16100074]=[1],ret(0)
[   10.243733] [atbm_log]:atbm_before_load_firmware:write [0x16100074]=[1],ret(0)
[   10.343754] [atbm_log]:atbm_start_load_firmware++
[   10.343761] [atbm_log]:fw [ATBM_mercu_blecomb_sdio.bin]
[   10.426310] [atbm_log]:atbm_start_load_firmware: have header,lmac version(22648) iccm_len(163840) dccm_len(40960),fwsize(230748),hdrsize(32)
[   10.426332] [atbm_log]:START DOWNLOAD ICCM=========
[   10.426341] [atbm_log]:atbm_load_firmware_generic: addr 10000: len 28000
[   10.516120] [atbm_log]:START DOWNLOAD DCCM=========
[   10.516143] [atbm_log]:atbm_load_firmware_generic: addr 800000: len a000
[   10.528387] [atbm_log]:START DOWNLOAD SRAM=========
[   10.528407] [atbm_log]:atbm_load_firmware_generic: addr 900f600: len 653c
[   10.538415] [atbm_log]:atbm_after_load_firmware++
[   10.558992] [atbm_log]:set_block_size=256
[   10.559004] [atbm_log]:mdelay wait wsm_startup_done  !!
[   10.569853] [atbm_log]:firmwareCap f189
[   10.569868] [atbm_log]:firmwareCap2 1105
[   10.569875] [atbm_log]:wsm_caps.firmwareCap 1105f189 0
[   10.569889] [atbm_log]:apollo wifi WSM init done.
[   10.569889]    Input buffers: 19 x 1648 bytes
[   10.569889]    Hardware: 7.0
[   10.569889]    WSM firmware [=MODEM=RF=Ares_AX Jun 24 2025 21:01:29], ver: 25506, build: 4146, api: 1060, cap: 0x1105F189 Config[30008]  expection 9001fdc, ep0 cmd addr 0 NumOfStations[8] NumOfInterfaces]
[   10.569900] [atbm_log]:EFUSE(8)                              [0]
[   10.569907] [atbm_log]:EFUSE(I)                                      [0]
[   10.569912] [atbm_log]:EFUSE(B)                      [0]
[   10.569919] [atbm_log]:CAPABILITIES_ATBM_PRIVATE_IE  [0]
[   10.569924] [atbm_log]:CAPABILITIES_NVR_IPC  [0]
[   10.569930] [atbm_log]:CAPABILITIES_NO_CONFIRM  [1]
[   10.569935] [atbm_log]:CAPABILITIES_SDIO_PATCH  [0]
[   10.569941] [atbm_log]:CAPABILITIES_NO_BACKOFF  [0]
[   10.569946] [atbm_log]:CAPABILITIES_CFO  [0]
[   10.569952] [atbm_log]:CAPABILITIES_AGC  [1]
[   10.569957] [atbm_log]:CAPABILITIES_TXCAL  [1]
[   10.569962] [atbm_log]:CAPABILITIES_MONITOR  [0]
[   10.569968] [atbm_log]:CAPABILITIES_CUSTOM  [0]
[   10.569973] [atbm_log]:CAPABILITIES_SMARTCONFIG  [0]
[   10.569979] [atbm_log]:CAPABILITIES_ETF  [1]
[   10.569984] [atbm_log]:CAPABILITIES_LMAC_RATECTL  [1]
[   10.569989] [atbm_log]:CAPABILITIES_LMAC_TPC  [1]
[   10.569995] [atbm_log]:CAPABILITIES_LMAC_TEMPC  [1]
[   10.570000] [atbm_log]:CAPABILITIES_CTS_BUG  [1]
[   10.570005] [atbm_log]:CAPABILITIES_USE_IPC  [0]
[   10.570011] [atbm_log]:CAPABILITIES_OUTER_PA  [0]
[   10.570017] [atbm_log]:CAPABILITIES_POWER_CONSUMPTION  [0]
[   10.570022] [atbm_log]:CAPABILITIES_RSSI_DECIDE_TXPOWER  [0]
[   10.570028] [atbm_log]:CAPABILITIES_RTS_LONG_DURATION  [0]
[   10.570034] [atbm_log]:CAPABILITIES_TX_CFO_PPM_CORRECTION  [1]
[   10.570040] [atbm_log]:CAPABILITIES_NOISE_SET_DCXO  [0]
[   10.570045] [atbm_log]:CAPABILITIES_CFO_DCXO_CORRECTION  [1]
[   10.570051] [atbm_log]:CAPABILITIES_HW_CHECKSUM  [0]
[   10.570057] [atbm_log]:CAPABILITIES_SINGLE_CHANNEL_MULTI_RX  [0]
[   10.570063] [atbm_log]:EX_CAPABILITIES_TWO_CHIP_ONE_SOC  [0]
[   10.570068] [atbm_log]:EX_CAPABILITIES_MANUAL_SET_AC  [0]
[   10.570073] [atbm_log]:EX_CAPABILITIES_LMAC_BW_CONTROL  [1]
[   10.570079] [atbm_log]:EX_CAPABILITIES_SUPPORT_TWO_ANTENNA  [0]
[   10.570085] [atbm_log]:EX_CAPABILITIES_ENABLE_STA_REMAIN_ON_CHANNEL  [0]
[   10.570091] [atbm_log]:EX_CAPABILITIES_ENABLE_PS  [1]
[   10.570096] [atbm_log]:EX_CAPABILITIES_TX_REQUEST_FIFO_LINK  [0]
[   10.570102] [atbm_log]:EX_CAPABILITIES_DRIVER_PHY_REG_INIT  [0]
[   10.570108] [atbm_log]:EX_CAPABILITIES_DRIVER_PROCESS_BA  [0]
[   10.570113] [atbm_log]:EX_CAPABILITIES_DRIVER_PHY_REG_INIT  [0]
[   10.570119] [atbm_log]:EX_CAPABILITIES_DRIVER_PROCESS_BA[1]
[   10.570124] [atbm_log]:CONFIG_PRODUCT_TEST_USE_FEATURE_ID [1]
[   10.570130] [atbm_log]:CONFIG_PRODUCT_TEST_USE_GOLDEN_LED [1]
[   10.595634] [atbm_log]:[WSM] >>> 0x0006 [MIB: 0x1006] (16)
[   10.607783] [atbm_log]:[WSM] >>> 0x0006 [MIB: 0x1024] (16)
[   10.608006] [atbm_log]:wsm_generic_confirm:status(2)
[   10.608025] [atbm_log]:[WSM] >>> 0x0005 (12)
[   10.608415] [atbm_log]:efuse data is [0x11,0x4b,0x3,0x1,0x1,0xe,0x0,0x0,REDACTED]
[   10.608428] [atbm_log]:[WSM] >>> 0x0005 (12)
[   10.610871] [atbm_log]:enable sg
[   10.610908] [atbm_log]:atbm_bss_info_changed:associated-0,changed-40000
[   10.610915] [atbm_log]:[wlan0] has been disabled
[   10.611399] [atbm_log]:enable sg
[   10.611433] [atbm_log]:atbm_bss_info_changed:associated-0,changed-40000
[   10.611441] [atbm_log]:[p2p0] has been disabled
[   10.612010] [atbm_log]:ble start
[   10.628554] [atbm_log]:[phy0-ble_recv] start
[   10.628591] [atbm_log]:ble subscribe
[   10.628868] [atbm_log]:ble_platform_probe(e78be34e)
[   10.628919] [atbm_log]:is registered as 'phy0'
[   10.628961] [atbm_log]:eco chip!!
[   10.628978] [atbm_log]:[WSM] >>> 0x0006 [MIB: 0x1058] (35)
[   10.629726] [atbm_log]:eco chip!!
[   10.629770] [atbm_log]:[WSM] >>> 0x0006 [MIB: 0x106A] (35)
[   10.631400] [atbm_log]:[WSM] >>> 0x0006 [MIB: 0x1074] (79)
[   10.652878] [atbm_log]:open_auto_cfo:ppm_buf:cfo 1 0 , buf_len:8 
[   10.652895] [atbm_log]:[WSM] >>> 0x0006 [MIB: 0x1039] (19)
[   10.653137] [atbm_log]:get chip id [24][0][0] 
[   10.653148] [atbm_log]:current chiptype 6132-BS 
[   10.653156] [atbm_log]:[atbm_wtd]:set wtd_probe = 1
[   10.656582] [atbm_log]:[phy0-ble_xmit] start
model_id: VMC3073
product: octopus
success: file 'config_aovqe.json' copied to '/tmp'
success: file 'config_aivqe.json' copied to '/tmp'
[   11.236372] motor version : 1.4.3
[   11.239438] zram0: detected capacity change from 0 to 20971520
Setting up swapspace version 1, size = 20967424 bytes
[   11.248233] Adding 20476k swap on /dev/zram0.  Priority:-2 extents:1 across:20476k SS
************Setting debug mode: AGW_STAGE=prod************
current AGW_STAGE is prod
AGW_STAGE is prod, disable debug mode.
disable uart
disable adb
ls: /sys/kernel/config/usb_gadget/rockchip/configs/b.1: No such file or directory
disable ssh
Setting up watches.
Watches established.
start dbus-daemon 0
wpa_supplicant.conf not exist, use default wpa conf
mpp[350]: arlod D-Bus logger worker thread created
mpp[350]: Logger initialized for arlod
Successfully initialized wpa_supplicant
rfkill: Cannot open RFKILL control device[   13.376942] [atbm_log]:atbm_setup_mac:addr(REDACTED)

[   13.376975] [atbm_log]:[WSM] >>> 0x0009 (32)
[   13.377623] [atbm_log]:atbm_add_interface: vif->type 2, vif->p2p 0, addr REDACTED
[   13.377637] [atbm_log]:atbm_add_interface[0],hw_queue[0]=[0]
[   13.377645] [atbm_log]:atbm_add_interface[0],hw_queue[1]=[1]
[   13.377651] [atbm_log]:atbm_add_interface[0],hw_queue[2]=[2]
[   13.377657] [atbm_log]:atbm_add_interface[0],hw_queue[3]=[3]
[   13.377664] [atbm_log]:3 !!! atbm_vif_setup_params: enabling priv
[   13.377671] [atbm_log]:[STA] ID:0,islt:0x1,type:2 added
[   13.377681] [atbm_log]:[WSM] >>> 0x0013 (52)
[   13.377996] [atbm_log]:atbm_set_uapsd_param:uapsdFlags(0)
[   13.378008] [atbm_log]:[WSM] >>> 0x0006 [MIB: 0x1013] (20)
[   13.378349] [atbm_log]:[WSM] >>> 0x0006 [MIB: 0x1009] (16)
[   13.378764] [atbm_log]:atbm_bss_info_changed:associated-0,changed-e
[   13.378782] [atbm_log]:[WSM] >>> 0x0006 [MIB: 0x0003] (16)
[   13.379305] [atbm_log]:atbm_bss_info_changed:associated-0,changed-4000
[   13.379325] [atbm_log]:br0_netdev_open()-1201: dev_get_by_name(br0)
[   13.379336] [atbm_log]:[WSM] >>> 0x0012 (20)
[   13.379904] [atbm_log]:[WSM] >>> 0x0013 (52)
[   13.380454] [atbm_log]:atbm_set_uapsd_param:uapsdFlags(0)
[   13.380467] [atbm_log]:[WSM] >>> 0x0006 [MIB: 0x1013] (20)
[   13.380867] [atbm_log]:[WSM] >>> 0x0012 (20)
[   13.381258] [atbm_log]:[WSM] >>> 0x0013 (52)
[   13.381521] [atbm_log]:atbm_set_uapsd_param:uapsdFlags(0)
[   13.381537] [atbm_log]:[WSM] >>> 0x0006 [MIB: 0x1013] (20)
[   13.382367] [atbm_log]:[WSM] >>> 0x0012 (20)
[   13.382734] [atbm_log]:[WSM] >>> 0x0013 (52)
[   13.383284] [atbm_log]:atbm_set_uapsd_param:uapsdFlags(0)
[   13.383298] [atbm_log]:[WSM] >>> 0x0006 [MIB: 0x1013] (20)
[   13.411547] [atbm_log]:[WSM] >>> 0x0012 (20)
[   13.412174] [atbm_log]:[WSM] >>> 0x0013 (52)
[   13.412585] [atbm_log]:atbm_set_uapsd_param:uapsdFlags(0)
[   13.412598] [atbm_log]:[WSM] >>> 0x0006 [MIB: 0x1013] (20)
[   13.413105] [atbm_log]:atbm_bss_info_changed:associated-0,changed-2000
I/TC: key index 3 is written!
child process /bin/sh start
I rkcrypto: [rk_crypto_init, 397]: rkcrypto api version 1.2.3
I/TC: key index 3 is written!
I rkcrypto: [rk_crypto_init, 397]: rkcrypto api version 1.2.3
config octopus io
I/TC: key index 3 is written!
I rkcrypto: [rk_crypto_init, 397]: rkcrypto api version 1.2.3
I/TC: key index 3 is written!
I rkcrypto: [rk_crypto_init, 397]: rkcrypto api version 1.2.3
I/TC: key index 3 is written!
I rkcrypto: [rk_crypto_init, 397]: rkcrypto api version 1.2.3
I/TC: key index 3 is written!
I rkcrypto: [rk_crypto_init, 397]: rkcrypto api version 1.2.3
[   13.997620] motor_create:324, motor HOR created, max=3959000, max_pps=500, max_pps_for_reset=700, min_pps=70, steps_per_degree=11377, warm_up=0, reset_gap=11377, reverse_reset_gap=17065, gap=17065, rever7
[   13.997665] motor_create:324, motor VER created, max=2047000, max_pps=500, max_pps_for_reset=500, min_pps=50, steps_per_degree=11377, warm_up=0, reset_gap=56885, reverse_reset_gap=39819, gap=22754, rever4
rockit_load start
v4l2_tx probe successv4l2_rx_probe success
rockit_load end
rockit default level 4, can use export rt_log_level=x, x=0,1,2,3,4,5,6 change
rockit log path (null), log_size = 0, can use export rt_log_path=, export rt_log_size= change
log_file = (nil) 
(null)           00:00:11-803 {read_log_level    :077} text is all=4
[00000.011] (null)(804): vrgn_thread_fn [102] dev(vrgn-13) register ok(null)           00:00:11-804 {read_log_level    :079} module is all, log_level is 4
(null)           00:00:11-805 {dump_version      :055} ---------------------------------------------------------
(null)           00:00:11-806 {dump_version      :056} rockit version: git-8fd75a764 Thu May 22 13:59:59 2025 +0800
(null)           00:00:11-806 {dump_version      :057} rockit building: built-chu 2025-05-27 14:04:41
(null)           00:00:11-806 {dump_version      :058} ---------------------------------------------------------
vsys dev open 4
(null)           00:00:11-807 {monitor_log_level :131} #Start monitor_log_level thread, arg:(nil)
load library(librga.so) in releative path
rkaiq log level ff1
XCORE:K:rk_aiq_init_lib, ISP HW ver: 33

************************** VERSION INFOS **************************
version release date: 2024-12-27
         AIQ:       AIQ v6.0x8.2_p1
git logs:
50d19c18 core_c: fix msgHdlTh stuck
44206c9e manager: add exp param result apply logic for no ready param
3dbeb5c2 blc: fix autoOB_offset compensate bug
8a998ac9 aeStat: adpated modification of blc1 blc0
e4f37136 awb: adpated modification of blc1

************************ VERSION INFOS END ************************
[   14.170717] vsys dev open 4
[   14.427645] [atbm_log]:comma=,1, input_cmd_len = 23
[   14.427677] [atbm_log]:length=26,data=set_channel_power_delta,1,strheadLen=23
[   14.427683] [atbm_log]:cmd:,1
[   14.500138] [atbm_log]:0,=-60, -60
[   14.500157] [atbm_log]:1,=-60, -60
[   14.500164] [atbm_log]:2,=-60, -60
[   14.500171] [atbm_log]:3,=-60, -60
[   14.500177] [atbm_log]:4,=-55, -55
[   14.500183] [atbm_log]:5,=-55, -55
[   14.500190] [atbm_log]:6,=-55, -55
[   14.500196] [atbm_log]:7,=-55, -55
[   14.500202] [atbm_log]:8,=-55, -55
[   14.500209] [atbm_log]:9,=-45, -45
[   14.500214] [atbm_log]:10,=-45, -45
[   14.500221] [atbm_log]:11,=-45, -45
[   14.500227] [atbm_log]:12,=-45, -45
[   14.500234] [atbm_log]:13,=0, 0
[   14.500400] [atbm_log]:0,=-40, -40
[   14.500410] [atbm_log]:1,=-40, -40
[   14.500416] [atbm_log]:2,=-40, -40
[   14.500422] [atbm_log]:3,=-40, -40
[   14.500428] [atbm_log]:4,=-35, -35
[   14.500434] [atbm_log]:5,=-35, -35
[   14.500440] [atbm_log]:6,=-35, -35
[   14.500447] [atbm_log]:7,=-35, -35
[   14.500453] [atbm_log]:8,=-35, -35
[   14.500459] [atbm_log]:9,=-25, -25
[   14.500465] [atbm_log]:10,=-25, -25
[   14.500471] [atbm_log]:11,=-25, -25
[   14.500477] [atbm_log]:12,=-25, -25
[   14.500483] [atbm_log]:13,=0, 0
[   14.500490] [atbm_log]:14,=-20, -20
[   14.500496] [atbm_log]:15,=0, 0
[   14.500503] [atbm_log]:16,=-20, -20
[   14.500509] [atbm_log]:17,=-15, -15
[   14.500515] [atbm_log]:18,=0, 0
[   14.500521] [atbm_log]:19,=-15, -15
[   14.500527] [atbm_log]:20,=-15, -15
[   14.500533] [atbm_log]:21,=0, 0
[   14.500540] [atbm_log]:22,=-15, -15
[   14.500545] [atbm_log]:23,=-15, -15
[   14.500552] [atbm_log]:24,=0, 0
[   14.500558] [atbm_log]:25,=-15, -15
[   14.500564] [atbm_log]:26,=-20, -20
[   14.500570] [atbm_log]:27,=0, 0
[   14.500576] [atbm_log]:28,=-20, -20
[   14.500582] [atbm_log]:29,=-15, -15
[   14.500588] [atbm_log]:30,=0, 0
[   14.500594] [atbm_log]:31,=-15, -15
[   14.500601] [atbm_log]:32,=-15, -15
[   14.500607] [atbm_log]:33,=0, 0
[   14.500613] [atbm_log]:34,=-15, -15
[   14.500619] [atbm_log]:35,=-15, -15
[   14.500625] [atbm_log]:36,=0, 0
[   14.500631] [atbm_log]:37,=-15, -15
[   14.500637] [atbm_log]:38,=0, 0
[   14.500643] [atbm_log]:39,=-20, -20
[   14.500650] [atbm_log]:40,=0, 0
[   14.500655] [atbm_log]:41,=-20, -20
[   14.500662] [atbm_log]:42,=-20, -20
[   14.500668] [atbm_log]:43,=0, 0
[   14.500673] [atbm_log]:44,=0, 0
[   14.500679] [atbm_log]:45,=0, 0
[   14.500686] [atbm_log]:46,=0, 0
[   14.500692] [atbm_log]:47,=0, 0
[   14.500698] [atbm_log]:48,=0, 0
[   14.500704] [atbm_log]:49,=0, 0
[   14.500710] [atbm_log]:50,=0, 0
[   14.500716] [atbm_log]:51,=0, 0
[   14.500722] [atbm_log]:52,=0, 0
[   14.500732] [atbm_log]:[WSM] >>> 0x0006 [MIB: 0x1074] (79)
[   14.501389] [atbm_log]:comma=,DE, input_cmd_len = 12
[   14.501408] [atbm_log]:length=16,data=country_code,DE,strheadLen=12
[   14.501415] [atbm_log]:atbm_dev_set_country_code:country_code = DE---------------
[   14.501424] [atbm_log]:EU,-68 dBm,-68 dBm
[   14.746768] [atbm_log]:param:
[   14.746768] delta_gain1:2
[   14.746768] delta_gain2:0
[   14.746768] delta_gain3:62
[   14.746768] delta_gain1_5g:57
[   14.746768] delta_gain2_5g:62
[   14.746768] delta_gain3_5g:63
[   14.746768] delta_gain4_5g:61
[   14.746768] delta_gain5_5g:63
[   14.746768] delta_gain6_5g:4
[   14.746768] delta_gain7_5g:57
[   14.746768] delta_gain8_5g:54
[   14.746768] delta_gain9_5g:62
[   14.746768] delta_gain10_5g:61
[   14.746768] dcxo:73
[   14.746768] b_delta_gain1:0
[   14.746768] b_delta_gain2:0
[   14.746768] b_delta_gain3:0
[   14.746768] b_delta_gain1_5g:0
[   14.746768] b_delta_gain2_5g:0
[   14.746768] b_delta_gain3_5g:0
[   14.746768] b_delta_gain4_5g:0
[   14.746768] b_delta_gain5_5g:0
[   14.746768] b_delta_gain6_5g:0
[   14.746768] b_delta_gain7_5g:0
[   14.746768] b_delta_gain8_5g:0
[   14.746768] b_delta_gain9_5g:0
[   14.746768] b_delta_gain10_5g:0
[   14.746768] gn_delta_gain1:0
[   14.746768] gn_delta_gain2:0
[   14.746768] gn_delta_gain3:0
[   14.746842] [atbm_log]:2.4G acture_len:41 , cmd: set_txpwr_and_dcxo,2,0,62,73,0,0,0,0,0,0 
[   14.746852] [atbm_log]:[WSM] >>> 0x0006 [MIB: 0x1039] (53)
[   14.747927] [atbm_log]:5G acture_len:82 , cmd: set_txpwr_5g,57,62,63,61,63,4,57,54,62,61,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0 
[   14.747944] [atbm_log]:[WSM] >>> 0x0006 [MIB: 0x1039] (94)
[   14.748902] [atbm_log]:set_rtsthr is 1999
[   14.748919] [atbm_log]:[WSM] >>> 0x0006 [MIB: 0x0007] (16)
[   14.749547] exttra = backoff 0 0 0 0 0 0 5  22
[   14.749569] [atbm_log]:exttra = backoff 0 0 0 0 0 0 5
[   14.749578] [atbm_log]:[WSM] >>> 0x0006 [MIB: 0x1039] (34)
SN: REDACTED
Model ID: VMC3073

 login: XCORE:K:Module DM: opMode:1,en:1,bypass:0,man_ptr:0x174bc1c
XCORE:K:Module BTNR: opMode:1,en:1,bypass:0,man_ptr:0x1754c98
XCORE:K:Module YNR: opMode:1,en:1,bypass:0,man_ptr:0x1756f44
XCORE:K:Module CNR: opMode:1,en:1,bypass:0,man_ptr:0x17580ac
XCORE:K:Module gamma: opMode:1,en:1,bypass:0,man_ptr:0x174ccaa
XCORE:K:Module SHARP: opMode:1,en:1,bypass:0,man_ptr:0x175a94c
XCORE:K:Module TEXEST: opMode:1,en:1,bypass:0,man_ptr:0x17555f0
XCORE:K:Module drc: opMode:1,en:1,bypass:0,man_ptr:0x174e104
XCORE:K:Module trans: opMode:2,en:1,bypass:0,man_ptr:0x174e278
[   15.242715] rkisp rkisp-vir0: first params buf queue
XCORE:K:Module BLC: opMode:1,en:1,bypass:0,man_ptr:0x1749b94
XCORE:K:Module DPC: opMode:1,en:1,bypass:0,man_ptr:0x1751a04
XCORE:K:Module GIC: opMode:1,en:1,bypass:0,man_ptr:0x174b6fc
XCORE:K:Module CAC: opMode:1,en:1,bypass:0,man_ptr:0x175b274
XCORE:K:Module LDC: opMode:1,en:0,bypass:0,man_ptr:0x1a10918
XCORE:K:Module HISTEQ: opMode:1,en:1,bypass:0,man_ptr:0x1751294
XCORE:K:Module enh: opMode:1,en:1,bypass:0,man_ptr:0x174ebac
XCORE:K:Module hsv: opMode:1,en:1,bypass:0,man_ptr:0x174edc8
XCORE:K:Module csm: opMode:2,en:1,bypass:0,man_ptr:0x175b2f4
XCORE:K:Module MERGE: opMode:1,en:0,bypass:0,man_ptr:0x174ca00
XCORE:K:Module LSC: opMode:1,en:1,bypass:0,man_ptr:0x1751e30
XCORE:K:Module cgc: opMode:2,en:1,bypass:0,man_ptr:0x175b322
XCORE:K:Module cp: opMode:2,en:1,bypass:0,man_ptr:0x1751ae2
XCORE:K:Module ie: opMode:1,en:0,bypass:0,man_ptr:0x1751aef
XCORE:K:Module gain: opMode:2,en:1,bypass:0,man_ptr:0x175b3c8
XCORE:K:Module CCM: opMode:1,en:1,bypass:0,man_ptr:0x174a42c
XCORE:K:Module postisp: opMode:1,en:1,bypass:0,man_ptr:0x175b980
XCORE:K:cid[0] rk_aiq_uapi2_sysctl_init success. iq:/home/config/rv1103b/octopus/os03b10_default_default.json
AWB:E:awb prepare: 0,gray_mode: 0
XCORE:K:CSM: 0x1a3ad69, man en:1, bypass:0
XCORE:K:CP: 0x1a3add9, man en:1, bypass:0
XCORE:K:CGC: 0x1a3af29, man en:1, bypass:0
XCORE:K:GAIN: 0x1a3b5c1, man en:1, bypass:0
XCORE:K:cid[0] rk_aiq_uapi2_sysctl_prepare success. mode:0 
CAMHW:K:cid[0] AiqCamHw_start success. isGroup:0, isOnline:1, isMultiIsp:0, init_ens:0x71fec47fc473b
XCORE:K:cid[0] rk_aiq_uapi2_sysctl_start success.
I/TC: key index 3 is written!
I rkcrypto: [rk_crypto_init, 397]: rkcrypto api version 1.2.3
[   15.301128] >>>>>> videv 0: 5f288d39, driver: rkisp-vir0
vi               00:00:12-932 {vi_set_dev_attr   :1316} VI_DEV_ATTR_S all parameter reserved
[   15.303106] rkisp queue buf done
vi               00:00:12-933 {dev_open          :992} vi dev:0 format:0 is not support, force to RK_FMT_RGB_BAYER_SBGGR_10BPP
[   15.303409] rkisp_hw 20d00000.rkisp: set isp clk = 297000000Hz
vi               00:00:12-933 {dev_open          :999} vi dev:0 memType:0 is not support, force to VI_V4L2_MEMORY_TYPE_DMABUF
[   15.303977] rkcif-mipi-lvds: stream[0] start streaming
vi               00:00:12-933 {dev_open          :1006} vi dev:0 buffCnt:0 is invaild, force to 3
[   15.304071] rockchip-mipi-csi2 mipi0-csi2: stream on, src_sd: 9dfb4acc, sd_name:rockchip-csi2-dphy1
>>>>>> videv 0: 0xa6c832dc, driver: v4l2-output
[   15.304081] rockchip-mipi-csi2 mipi0-csi2: stream ON
pipe:-1 chn:0 stream open fd:51
[   15.304126] rockchip-csi2-dphy1: dphy1, data_rate_mbps 540

[   15.304155] rockchip-csi2-dphy csi2-dphy1: csi2_dphy_s_stream stream on:1, dphy1, ret 0
>>>>>> videv 0: 0xa6c832dc, driver: v4l2-output
[   15.306677] rkisp_hw 20d00000.rkisp: rkisp_restart_monitor enter
pipe:-1 chn:3 stream open fd:52

vi               00:00:12-936 {rkViChn_setPubAttr:491} pipe:0 chn:2 run enter bChangeRes:1 !!!
vi               00:00:12-936 {rkViChn_setPubAttr:502} pipe:0 chn:2 run ctx->mStatus = 1 !!!
vi               00:00:12-936 {rkViChn_prepareRun:409} ---------------------------------------------------------
vi               00:00:12-936 {rkViChn_prepareRun:411} vi version: 1.22, name:vvi
vi               00:00:12-936 {rkViChn_prepareRun:412} rockit-ko version: vmpi:d5a5153bb751
vi               00:00:12-936 {rkViChn_prepareRun:413} rockit-ko building: -2025-05-27-14:10:31
vi               00:00:12-936 {rkViChn_prepareRun:414} ---------------------------------------------------------
vi               00:00:12-936 {rkViChn_createRunt:797} [non-WRAP MODE]: buff size = 353280
vi               00:00:12-936 {rkViChn_createRunt:875} video model type is: isp
>>>>>> videv 0: 0xa6c832dc, driver: v4l2-output
vi               00:00:12-937 {rkViChn_open      :1011} pipe:0 chn:2 video_name:/dev/video9
pipe:0 chn:2 stream open fd:57

vi               00:00:12-938 {rkViChn_open      :1033} pipe:0 chn:2 open video:/dev/video9, fd=58 ok
vi               00:00:12-938 {rkViChn_open      :1037} VVI_IOCTL_STREAM_OPEN: pipe:0, ViChn:2 ctx->mFd = 58
CAMHW:K:camId:0, _notify_isp_stream_status on
vi               00:00:12-963 {vi_enable_chn     :2112} vi pipe:0 chn:2 streamOn success
mb               00:00:12-965 {mb_create_buffer  :485} allocated buffer(this=0xa6c72720, data=0xa3f2b000, size=460800, phy=(nil), id = 19)
mb               00:00:12-966 {mb_create_buffer  :485} allocated buffer(this=0xa6c72780, data=0xa3e49000, size=460800, phy=(nil), id = 20)
cmpi             00:00:12-980 {RKAOSetVqeConfig  :1086} vqe type: 1
load library(librknnmrt.so) in releative path
CAMHW:K:blc get bay3dbuf: ds_fd is 66 ds_size is 212992 ds_address is 0xa3e14000
rockit_load start
v4l2_tx probe successv4l2_rx_probe success
rockit_load end
[00000.013] (null)(113): vrgn_thread_fn [102] dev(vrgn-13) register okrockit log path (null), log_size = 0, can use export rt_log_path=, export rt_log_size= change
log_file = (nil) 
(null)           00:00:13-113 {log_level_init    :190} 

 please use echo name=level > /tmp/rt_log_level set log level 
        name: all cmpi mb sys vdec venc rgn vpss vgs tde avs wbc vo vi ai ao aenc adec
        log_level: 0 1 2 3 4 5 6 

(null)           00:00:13-114 {read_log_level    :077} text is all=4
(null)           00:00:13-114 {read_log_level    :079} module is all, log_level is 4
rockit default level 4, can use export rt_log_level=x, x=0,1,2,3,4,5,6 change
(null)           00:00:13-114 {read_log_level    :077} text is all=4
(null)           00:00:13-114 {read_log_level    :079} module is all, log_level is 4
(null)           00:00:13-115 {dump_version      :055} ---------------------------------------------------------
(null)           00:00:13-115 {dump_version      :056} rockit version: git-8fd75a764 Thu May 22 13:59:59 2025 +0800
(null)           00:00:13-115 {dump_version      :057} rockit building: built-chu 2025-05-27 14:04:41
(null)           00:00:13-115 {dump_version      :058} ---------------------------------------------------------
vsys dev open 4
(null)           00:00:13-117 {monitor_log_level :131} #Start monitor_log_level thread, arg:(nil)
load library(librga.so) in releative path
load library(librkaudio_vqe.so) in releative path
LOG (dump_version(): ,47), ---------------------------------------------------------
LOG (dump_version(): ,48), VQE version: git-0f0bd67 Thu Nov 20 11:54:30 2025 +0800
LOG (dump_version(): ,49), VQE building: built-by-Rockchip 2025-11-26 11:16:25
LOG (dump_version(): ,50), ---------------------------------------------------------
LOG (RKRxProcess_init(): ,103), RX-RELEASE-VERSION 3.0,RELEASE DATE [2025-Nov-26:11:16:26], SVNver-CustomerName-ProductType-SampleRate-Releaser-Date, Remark
 PATH_RX_IN is null
 PATH_RX_OUT is null
LOG (rkaudio_filter_init(): ,297), filter0 - ch=0 filter_type=9 post_gain=1.000000 mode=1 fc=800.000000 bw=0.707000 gain=0.000000 slope=0.000000
LOG (rkaudio_filter_init(): ,301), filter0 - a1: -1.560976 a2: 0.641307 b0: 0.800571 b1: -1.601141 b2: 0.800571
LOG (rkaudio_filter_init(): ,308), filter1 - ch=0 filter_type=9 post_gain=1.000000 mode=1 fc=6300.000000 bw=0.707000 gain=0.000000 slope=0.000000
LOG (rkaudio_filter_init(): ,312), filter1 - a1: 1.092363 a2: 0.390983 b0: 0.620837 b1: 1.241673 b2: 0.620837
LOG (rkaudio_fifo_prepare(): ,202), rkaudio_fifo_prepare ok
load library(librkaudio_effect_eqdrc.so) in releative path
[   15.645790] [atbm_log]:ieee80211_check_country_limit_scan_chan :country[DE] not support chan [14] ++++++++ 
[   15.645816] [atbm_log]:ieee80211_check_country_limit_scan_chan :country[DE] not support chan [38] ++++++++ 
[   15.645825] [atbm_log]:ieee80211_check_country_limit_scan_chan :country[DE] not support chan [42] ++++++++ 
[   15.645833] [atbm_log]:ieee80211_check_country_limit_scan_chan :country[DE] not support chan [46] ++++++++ 
[   15.645843] [atbm_log]:ieee80211_check_country_limit_scan_chan :country[DE] not support chan [149] ++++++++ 
[   15.645852] [atbm_log]:ieee80211_check_country_limit_scan_chan :country[DE] not support chan [153] ++++++++ 
[   15.645859] [atbm_log]:ieee80211_check_country_limit_scan_chan :country[DE] not support chan [157] ++++++++ 
[   15.645867] [atbm_log]:ieee80211_check_country_limit_scan_chan :country[DE] not support chan [161] ++++++++ 
[   15.645875] [atbm_log]:ieee80211_check_country_limit_scan_chan :country[DE] not support chan [165] ++++++++ 
[   15.645883] [atbm_log]:ieee80211_check_country_limit_scan_chan:country[DE]: scan_n_channals = 32 --------- 
[   15.645892] [atbm_log]:__ieee80211_start_scan:channels[32],cc:DE
[   15.645902] [atbm_log]:atbm_bss_info_changed:associated-0,changed-4000
[   15.645923] [atbm_log]:ieee80211_prep_hw_scan:n_chans(13),space(32),index(0),scaned(0)
[   15.645942] [atbm_log]:atbm_hw_scan:if_id(0)
[   15.645953] [atbm_log]:[WSM] >>> 0x0006 [MIB: 0x1002] (99)
[   15.652922] [atbm_log]:atbm_hw_scan:scan, delay suspend
[   15.654579] [atbm_log]:atbm_scan_work:country code: DE.
[   15.654607] [atbm_log]:private_scan_flag[0],numOfProbeFlag[0] 
[   15.654614] [atbm_log]:scan start band(0),(13)
[   15.654632] [atbm_log]:[WSM] >>> 0x0007 (316)
LOG (AudioPost_Init(): ,88), RK_AudioEffect-RELEASE-VERSION 2.00, RELEASE DATE Dec 13 2024, 11:41:46

LOG (AudioPost_Init(): ,123), The Version of Parameter is 2.0.5
LOG (AudioPost_InitByPath(): ,244), AudioPost_InitByPath - success

(null)           00:00:13-329 {debug_log_level   :036} mod = cmpi, log level= 4
(null)           00:00:13-329 {debug_log_level   :036} mod = mb, log level= 4
(null)           00:00:13-329 {debug_log_level   :036} mod = sys, log level= 4
(null)           00:00:13-329 {debug_log_level   :036} mod = rgn, log level= 4
(null)           00:00:13-329 {debug_log_level   :036} mod = venc, log level= 4
(null)           00:00:13-329 {debug_log_level   :036} mod = vdec, log level= 4
(null)           00:00:13-329 {debug_log_level   :036} mod = vpss, log level= 4
(null)           00:00:13-329 {debug_log_level   :036} mod = vgs, log level= 4
(null)           00:00:13-330 {debug_log_level   :036} mod = vi, log level= 4
(null)           00:00:13-330 {debug_log_level   :036} mod = vo, log level= 4
(null)           00:00:13-330 {debug_log_level   :036} mod = ai, log level= 4
(null)           00:00:13-330 {debug_log_level   :036} mod = ao, log level= 4
(null)           00:00:13-330 {debug_log_level   :036} mod = aenc, log level= 4
(null)           00:00:13-330 {debug_log_level   :036} mod = adec, log level= 4
(null)           00:00:13-330 {debug_log_level   :036} mod = tde, log level= 4
(null)           00:00:13-330 {debug_log_level   :036} mod = isp, log level= 4
(null)           00:00:13-330 {debug_log_level   :036} mod = wbc, log level= 4
(null)           00:00:13-330 {debug_log_level   :036} mod = avs, log level= 4
(null)           00:00:13-330 {debug_log_level   :036} mod = gdc, log level= 4
(null)           00:00:13-330 {debug_log_level   :036} mod = rga, log level= 4
(null)           00:00:13-330 {debug_log_level   :036} mod = af, log level= 4
(null)           00:00:13-330 {debug_log_level   :036} mod = ivs, log level= 4
(null)           00:00:13-330 {debug_log_level   :036} mod = pvs, log level= 4
(null)           00:00:13-330 {debug_log_level   :036} mod = dis, log level= 4
(null)           00:00:13-330 {debug_log_level   :036} mod = cac, log level= 4
(null)           00:00:13-330 {debug_log_level   :036} mod = aiisp, log level= 4
mb               00:00:13-355 {mb_create_buffer  :485} allocated buffer(this=0xa6c727e0, data=0xa3b43000, size=8192, phy=(nil), id = 1051)
mb               00:00:13-355 {mb_create_buffer  :485} allocated buffer(this=0xa6c72840, data=0xa3b3f000, size=8192, phy=(nil), id = 1052)
mb               00:00:13-355 {mb_create_buffer  :485} allocated buffer(this=0xa6c728a0, data=0xa3b3b000, size=8192, phy=(nil), id = 1053)
mb               00:00:13-355 {mb_create_buffer  :485} allocated buffer(this=0xa6c72900, data=0xa3b37000, size=8192, phy=(nil), id = 1054)
[   15.731885] vepu_pp_create_chn 0
XCORE:K:Module DM: opMode:1,en:1,bypass:0,man_ptr:0x174bc1c
XCORE:K:Module BTNR: opMode:1,en:1,bypass:0,man_ptr:0x1754c98
XCORE:K:Module YNR: opMode:1,en:1,bypass:0,man_ptr:0x1756f44
XCORE:K:Module CNR: opMode:1,en:1,bypass:0,man_ptr:0x17580ac
XCORE:K:Module gamma: opMode:1,en:1,bypass:0,man_ptr:0x174ccaa
XCORE:K:Module SHARP: opMode:1,en:1,bypass:0,man_ptr:0x175a94c
XCORE:K:Module TEXEST: opMode:1,en:1,bypass:0,man_ptr:0x17555f0
XCORE:K:Module drc: opMode:1,en:1,bypass:0,man_ptr:0x174e104
XCORE:K:Module trans: opMode:2,en:1,bypass:0,man_ptr:0x174e278
XCORE:K:Module BLC: opMode:1,en:1,bypass:0,man_ptr:0x1749b94
XCORE:K:Module DPC: opMode:1,en:1,bypass:0,man_ptr:0x1751a04
XCORE:K:Module GIC: opMode:1,en:1,bypass:0,man_ptr:0x174b6fc
XCORE:K:Module CAC: opMode:1,en:1,bypass:0,man_ptr:0x175b274
XCORE:K:Module LDC: opMode:1,en:0,bypass:0,man_ptr:0x1a10918
XCORE:K:Module HISTEQ: opMode:1,en:1,bypass:0,man_ptr:0x1751294
XCORE:K:Module enh: opMode:1,en:1,bypass:0,man_ptr:0x174ebac
XCORE:K:Module hsv: opMode:1,en:1,bypass:0,man_ptr:0x174edc8
XCORE:K:Module csm: opMode:2,en:1,bypass:0,man_ptr:0x175b2f4
XCORE:K:Module MERGE: opMode:1,en:0,bypass:0,man_ptr:0x174ca00
XCORE:K:Module LSC: opMode:1,en:1,bypass:0,man_ptr:0x1751e30
XCORE:K:Module cgc: opMode:2,en:1,bypass:0,man_ptr:0x175b322
XCORE:K:Module cp: opMode:2,en:1,bypass:0,man_ptr:0x1751ae2
XCORE:K:Module ie: opMode:1,en:0,bypass:0,man_ptr:0x1751aef
XCORE:K:Module gain: opMode:2,en:1,bypass:0,man_ptr:0x175b3c8
XCORE:K:Module CCM: opMode:1,en:1,bypass:0,man_ptr:0x174a42c
XCORE:K:Module postisp: opMode:1,en:1,bypass:0,man_ptr:0x175b980
ANALYZER:K:new calib 0x1c567c0
AWB:E:awb prepare: 1,gray_mode: 0
XCORE:K:cid[0] rk_aiq_uapi2_sysctl_switch_scene: success. main:normal, sub:day
XCORE:K:CGC: 0x1a3af29, man en:1, bypass:0
XCORE:K:CSM: 0x1a3ad69, man en:1, bypass:0
XCORE:K:CP: 0x1a3add9, man en:1, bypass:0
XCORE:K:GAIN: 0x1a3b5c1, man en:1, bypass:0
I/TC: key index 3 is written!
I rkcrypto: [rk_crypto_init, 397]: rkcrypto api version 1.2.3
I/TC: key index 3 is written!
I rkcrypto: [rk_crypto_init, 397]: rkcrypto api version 1.2.3
I/TC: key index 3 is written!
I rkcrypto: [rk_crypto_init, 397]: rkcrypto api version 1.2.3
I/TC: key index 3 is written!
I rkcrypto: [rk_crypto_init, 397]: rkcrypto api version 1.2.3
I/TC: key index 3 is written!
I rkcrypto: [rk_crypto_init, 397]: rkcrypto api version 1.2.3
I/TC: key index 3 is written!
I rkcrypto: [rk_crypto_init, 397]: rkcrypto api version 1.2.3
vi               00:00:13-852 {rkViChn_getChnBufW:1769} vi chn:2 wrap enable: 0
vi               00:00:13-852 {rkViChn_getChnBufW:1770} vi chn:2 wrap line: 0
vi               00:00:13-852 {rkViChn_getChnBufW:1771} vi chn:2 wrap buf size: 0
vi               00:00:13-852 {rkViChn_setPubAttr:491} pipe:0 chn:2 run enter bChangeRes:0 !!!
vi               00:00:13-852 {rkViChn_setPubAttr:502} pipe:0 chn:2 run ctx->mStatus = 3 !!!
vi               00:00:13-852 {rkViChn_setPubAttr:514} pipe:0 chn:2 run bChangeRes = 0 !!!
vi               00:00:13-855 {rkViChn_getFrameRu:1489} -------------------------------vviBuf->buf_size: 356352
vi               00:00:13-855 {rkViChn_getFrameRu:1490} -------------------------------buffer->fd      : 98
vi               00:00:13-856 {rkViChn_getFrameRu:1489} -------------------------------vviBuf->buf_size: 356352
vi               00:00:13-856 {rkViChn_getFrameRu:1490} -------------------------------buffer->fd      : 99
vi               00:00:13-870 {rkViChn_setPubAttr:491} pipe:0 chn:0 run enter bChangeRes:1 !!!
vi               00:00:13-870 {rkViChn_setPubAttr:502} pipe:0 chn:0 run ctx->mStatus = 1 !!!
vi               00:00:13-870 {rkViChn_prepareRun:409} ---------------------------------------------------------
vi               00:00:13-870 {rkViChn_prepareRun:411} vi version: 1.22, name:vvi
vi               00:00:13-870 {rkViChn_prepareRun:412} rockit-ko version: vmpi:d5a5153bb751
vi               00:00:13-870 {rkViChn_prepareRun:413} rockit-ko building: -2025-05-27-14:10:31
vi               00:00:13-870 {rkViChn_prepareRun:414} ---------------------------------------------------------
vi               00:00:13-873 {rkViChn_createRunt:797} [non-WRAP MODE]: buff size = 5529600
vi               00:00:13-873 {rkViChn_createRunt:875} video model type is: isp
vi               00:00:13-895 {rkViChn_getFrameRu:1489} -------------------------------vviBuf->buf_size: 356352
vi               00:00:13-895 {rkViChn_getFrameRu:1490} -------------------------------buffer->fd      : 106
>>>>>> videv 0: 0xa6c832dc, driver: v4l2-output
vi               00:00:13-898 {rkViChn_open      :1011} pipe:0 chn:0 video_name:/dev/video7
pipe:0 chn:0 stream open fd:110

vi               00:00:13-901 {rkViChn_open      :1033} pipe:0 chn:0 open video:/dev/video7, fd=111 ok
vi               00:00:13-901 {rkViChn_open      :1037} VVI_IOCTL_STREAM_OPEN: pipe:0, ViChn:0 ctx->mFd = 111
[   16.237744] >>>>>> videv 0: 5f288d39, driver: rkisp-vir0
vi               00:00:13-908 {vi_enable_chn     :2112} vi pipe:0 chn:0 streamOn success
vi               00:00:13-909 {rkViChn_getChnBufW:1769} vi chn:0 wrap enable: 0
vi               00:00:13-909 {rkViChn_getChnBufW:1770} vi chn:0 wrap line: 0
vi               00:00:13-909 {rkViChn_getChnBufW:1771} vi chn:0 wrap buf size: 0
cmpi             00:00:13-922 {ma_encode_create  :1741} ringbuf buf_size 749568
[   16.268190] rkisp queue buf done
[   16.286827] mpp_vcodec: 45: num_chan = 0
cmpi             00:00:13-928 {ma_encode_create  :1780} mem_fd = 114
[   16.286912] 109: using rc impl smart
XCORE:K:CGC: 0x1a3af29, man en:1, bypass:0
[   16.286942] mpp_vcodec: 383: attr->max_width = 2560, attr->max_height = 1440
XCORE:K:CSM: 0x1a3ad69, man en:1, bypass:0
[   16.292218] mpp_vcodec: 104: create channel 0 handle 2cb07ada online 0
mb               00:00:13-935 {mb_create_buffer  :485} allocated buffer(this=0xa6c72a80, data=0xa28ef000, size=373248, phy=(nil), id = 51)
[   16.293215] 875: MPP_ENC_SET_CFG in 
mb               00:00:13-936 {mb_create_buffer  :485} allocated buffer(this=0xa6c72ae0, data=0xa2837000, size=373248, phy=(nil), id = 52)
[   16.293237] 509: MPP_ENC_SET_RC_CFG bps 11197440 [10497600 : 11897280] fps [30:30] gop 60
mb               00:00:13-943 {mb_create_buffer  :485} allocated buffer(this=0xa6c72b40, data=0xa277f000, size=373248, phy=(nil), id = 54)
[   16.293261] h265e_proc_prep_cfg:421: MPP_ENC_SET_PREP_CFG w:h [2304:1296] stride [2304:1296]
mb               00:00:13-943 {mb_create_buffer  :485} allocated buffer(this=0xa6c72ba0, data=0xa26c7000, size=373248, phy=(nil), id = 55)
[   16.293270] 257: send header for set cfg change input/format 
mb               00:00:13-951 {mb_create_buffer  :485} allocated buffer(this=0xa6c72c00, data=0xa260f000, size=373248, phy=(nil), id = 57)
[   16.293417] 875: MPP_ENC_SET_CFG in 
mb               00:00:13-951 {mb_create_buffer  :485} allocated buffer(this=0xa6c72c60, data=0xa2557000, size=373248, phy=(nil), id = 58)
[   16.293431] 509: MPP_ENC_SET_RC_CFG bps 2048000 [2048000 : 4505000] fps [30:30] gop 48
[   16.293439] 257: send header for set cfg change rc_mode/fps/gop
[   16.293505] 875: MPP_ENC_SET_CFG in 
[   16.293516] 509: MPP_ENC_SET_RC_CFG bps 2048000 [2048000 : 4505000] fps [24:24] gop 48
vi               00:00:13-962 {rkViChn_getFrameRu:1489} -------------------------------vviBuf->buf_size: 5529600
[   16.293523] 257: send header for set cfg change rc_mode/fps/gop
vi               00:00:13-962 {rkViChn_getFrameRu:1490} -------------------------------buffer->fd      : 127
[   16.293646] 875: MPP_ENC_SET_CFG in 
[   16.293658] 509: MPP_ENC_SET_RC_CFG bps 2048000 [2048000 : 4505000] fps [24:24] gop 48
[   16.293666] 257: send header for set cfg change rc_mode/fps/gop
[   16.293776] 875: MPP_ENC_SET_CFG in 
[   16.293788] 257: send header for set cfg change rc_mode/fps/gop
vi               00:00:13-967 {rkViChn_setPubAttr:491} pipe:0 chn:1 run enter bChangeRes:1 !!!
[   16.295711] 875: MPP_ENC_SET_CFG in 
vi               00:00:13-967 {rkViChn_setPubAttr:502} pipe:0 chn:1 run ctx->mStatus = 1 !!!
[   16.295731] 257: send header for set cfg change rc_mode/fps/gop
vi               00:00:13-967 {rkViChn_prepareRun:409} ---------------------------------------------------------
[   16.295783] 875: MPP_ENC_SET_CFG in 
vi               00:00:13-967 {rkViChn_prepareRun:411} vi version: 1.22, name:vvi
[   16.295791] 257: send header for set cfg change rc_mode/fps/gop
vi               00:00:13-967 {rkViChn_prepareRun:412} rockit-ko version: vmpi:d5a5153bb751
[   16.295837] 875: MPP_ENC_SET_CFG in 
vi               00:00:13-967 {rkViChn_prepareRun:413} rockit-ko building: -2025-05-27-14:10:31
[   16.295847] 257: send header for set cfg change rc_mode/fps/gop
vi               00:00:13-967 {rkViChn_prepareRun:414} ---------------------------------------------------------
[   16.295924] 875: MPP_ENC_SET_CFG in 
vi               00:00:13-970 {rkViChn_createRunt:797} [non-WRAP MODE]: buff size = 3133440
[   16.295935] 257: send header for set cfg change rc_mode/fps/gop
vi               00:00:13-970 {rkViChn_createRunt:875} video model type is: isp
[   16.296054] 875: MPP_ENC_SET_CFG in 
>>>>>> videv 0: 0xa6c832dc, driver: v4l2-output
[   16.296069] 509: MPP_ENC_SET_RC_CFG bps 2048000 [2048000 : 4505000] fps [24:24] gop 48
vi               00:00:13-975 {rkViChn_open      :1011} pipe:0 chn:1 video_name:/dev/video8
[   16.296078] 257: send header for set cfg change rc_mode/fps/gop
pipe:0 chn:1 stream open fd:131
[   16.334730] >>>>>> videv 0: 5f288d39, driver: rkisp-vir0

vi               00:00:13-975 {rkViChn_open      :1033} pipe:0 chn:1 open video:/dev/video8, fd=132 ok
vi               00:00:13-975 {rkViChn_open      :1037} VVI_IOCTL_STREAM_OPEN: pipe:0, ViChn:1 ctx->mFd = 132
vi               00:00:13-976 {vi_enable_chn     :2112} vi pipe:0 chn:1 streamOn success
[   16.340731] rkisp queue buf done
[   16.356597] 1201: mode vbr bps [2048000:2048000:4505000] fps fix [24/1] -> fix [24/1] gop i [48] v [0]
cmpi             00:00:14-008 {ma_encode_get_pack:2086} map ptr: 0xa1ea3000, fd 137
[   16.379428] mpp_vcodec: 45: num_chan = 1
cmpi             00:00:14-014 {ma_encode_create  :1741} ringbuf buf_size 520192
[   16.379511] 109: using rc impl smart
cmpi             00:00:14-018 {ma_encode_create  :1780} mem_fd = 136
[   16.379550] mpp_vcodec: 383: attr->max_width = 1920, attr->max_height = 1080
[   16.383111] mpp_vcodec: 104: create channel 1 handle f7d185ca online 0
[   16.383618] 875: MPP_ENC_SET_CFG in 
[   16.383640] 509: MPP_ENC_SET_RC_CFG bps 7776000 [7290000 : 8262000] fps [30:30] gop 60
[   16.383675] 341: MPP_ENC_SET_PREP_CFG w:h [1920:1080] stride [1920:1080]
[   16.383686] 257: send header for set cfg change input/format 
[   16.384112] 875: MPP_ENC_SET_CFG in 
[   16.384132] 509: MPP_ENC_SET_RC_CFG bps 2048000 [2048000 : 4505000] fps [30:30] gop 48
vi               00:00:14-028 {rkViChn_getFrameRu:1489} -------------------------------vviBuf->buf_size: 5529600
[   16.384142] 257: send header for set cfg change rc_mode/fps/gop
vi               00:00:14-029 {rkViChn_getFrameRu:1490} -------------------------------buffer->fd      : 139
[   16.384266] 875: MPP_ENC_SET_CFG in 
[   16.384280] 509: MPP_ENC_SET_RC_CFG bps 2048000 [2048000 : 4505000] fps [24:24] gop 48
[   16.384288] 257: send header for set cfg change rc_mode/fps/gop
[   16.384378] 875: MPP_ENC_SET_CFG in 
[   16.384389] 509: MPP_ENC_SET_RC_CFG bps 2048000 [2048000 : 4505000] fps [24:24] gop 48
[   16.384426] 257: send header for set cfg change rc_mode/fps/gop
[   16.384898] 875: MPP_ENC_SET_CFG in 
mb               00:00:14-037 {mb_create_buffer  :485} allocated buffer(this=0xa6c72de0, data=0xa18dd000, size=259200, phy=(nil), id = 76)
[   16.384917] 257: send header for set cfg change rc_mode/fps/gop
mb               00:00:14-037 {mb_create_buffer  :485} allocated buffer(this=0xa6c72e40, data=0xa185d000, size=259200, phy=(nil), id = 77)
[   16.384961] 875: MPP_ENC_SET_CFG in 
XCORE:K:CGC: 0x1a3af29, man en:1, bypass:0
[   16.384970] 257: send header for set cfg change rc_mode/fps/gop
XCORE:K:CSM: 0x1a3ad69, man en:1, bypass:0
[   16.385008] 875: MPP_ENC_SET_CFG in 
[   16.385016] 257: send header for set cfg change rc_mode/fps/gop
[   16.385075] 875: MPP_ENC_SET_CFG in 
[   16.385086] 257: send header for set cfg change rc_mode/fps/gop
mb               00:00:14-045 {mb_create_buffer  :485} allocated buffer(this=0xa6c72ea0, data=0xa17dd000, size=259200, phy=(nil), id = 79)
[   16.385366] 875: MPP_ENC_SET_CFG in 
mb               00:00:14-046 {mb_create_buffer  :485} allocated buffer(this=0xa6c72f00, data=0xa175d000, size=259200, phy=(nil), id = 80)
[   16.385383] 257: send header for set cfg change rc_mode/fps/gop
mb               00:00:14-050 {mb_create_buffer  :485} allocated buffer(this=0xa6c72f60, data=0xa16dd000, size=259200, phy=(nil), id = 82)
[   16.385477] 875: MPP_ENC_SET_CFG in 
mb               00:00:14-051 {mb_create_buffer  :485} allocated buffer(this=0xa6c72fc0, data=0xa165d000, size=259200, phy=(nil), id = 83)
[   16.385493] 509: MPP_ENC_SET_RC_CFG bps 2048000 [2048000 : 4505000] fps [24:24] gop 48
[   16.385502] 257: send header for set cfg change rc_mode/fps/gop
vi               00:00:14-060 {rkViChn_getFrameRu:1489} -------------------------------vviBuf->buf_size: 3133440
vi               00:00:14-060 {rkViChn_getFrameRu:1490} -------------------------------buffer->fd      : 153
[   16.426741] 1201: mode vbr bps [2048000:2048000:4505000] fps fix [24/1] -> fix [24/1] gop i [48] v [0]
cmpi             00:00:14-073 {ma_encode_get_pack:2086} map ptr: 0xa120b000, fd 155
vi               00:00:14-103 {rkViChn_getFrameRu:1489} -------------------------------vviBuf->buf_size: 3133440
vi               00:00:14-103 {rkViChn_getFrameRu:1490} -------------------------------buffer->fd      : 157
cmpi             00:00:14-248 {RKAIPrepare       :294} HAVE_MODULE_SKV && HAVE_MODULE_SED
cmpi             00:00:14-248 {RKAIPrepare       :304} check enabled - file_read:0 vqe:1 aed:0 bcd:0 buz:0 gbs:0
[tagD] key: ainr-modelpath, get info: /oem/usr/share/vqefiles/rkaudio_model_ainr.rknn
LOG (dump_version(): ,47), ---------------------------------------------------------
LOG (dump_version(): ,48), VQE version: git-0f0bd67 Thu Nov 20 11:54:30 2025 +0800
LOG (dump_version(): ,49), VQE building: built-by-Rockchip 2025-11-26 11:16:25
LOG (dump_version(): ,50), ---------------------------------------------------------
LOG (RKAecProcess_init(): ,274), AEC-RELEASE-VERSION 3.0,RELEASE DATE [2025-Nov-26:11:16:26], SVNver-CustomerName-ProductType-SampleRate-Releaser-Date, Remark
LOG (RKAecProcess_init(): ,280), This AEC version is used for no more than 2 microphones!

LOG (rkaudio_filter_init(): ,297), filter0 - ch=0 filter_type=9 post_gain=1.000000 mode=1 fc=100.000000 bw=0.707000 gain=0.000000 slope=0.000000
LOG (rkaudio_filter_init(): ,301), filter0 - a1: -1.944470 a2: 0.945970 b0: 0.972610 b1: -1.945220 b2: 0.972610
LOG (rkaudio_filter_init(): ,308), filter1 - ch=0 filter_type=9 post_gain=1.000000 mode=1 fc=6300.000000 bw=0.707000 gain=0.000000 slope=0.000000
LOG (rkaudio_filter_init(): ,312), filter1 - a1: 1.092363 a2: 0.390983 b0: 0.620837 b1: 1.241673 b2: 0.620837
LOG (skv_preprocess_state_init(): ,962), BEAMFORM-RELEASE-VERSION 3.0,RELEASE DATE [2025-Nov-26:11:16:27], SVNver-CustomerName-ProductType-SampleRate-Releaser-Date, Remark AINR: 1 NPU: 0 ASYNC: 0
LOG (skv_preprocess_state_init(): ,973), This Beamform version is only used for 2 microphones!

LOG (rkaudio_fifo_prepare(): ,202), rkaudio_fifo_prepare ok
cmpi             00:00:14-283 {RKAISetQueueCnt   :1922} sed queue len = 0
cmpi             00:00:14-284 {RKAIPrepare       :350} mb pool creat success, MBCnt:8
card(hw:0,0): ts_type = BOOTTIME
XCORE:K:CP: 0x1a3add9, man en:1, bypass:0
XCORE:K:CP: 0x1a3add9, man en:1, bypass:0
LOG (rkaudio_fifo_release(): ,232), rkaudio_fifo_release ok
[tagD] key: ainr-modelpath, get info: /oem/usr/share/vqefiles/rkaudio_model_ainr.rknn
LOG (dump_version(): ,47), ---------------------------------------------------------
LOG (dump_version(): ,48), VQE version: git-0f0bd67 Thu Nov 20 11:54:30 2025 +0800
LOG (dump_version(): ,49), VQE building: built-by-Rockchip 2025-11-26 11:16:25
LOG (dump_version(): ,50), ---------------------------------------------------------
LOG (RKAecProcess_init(): ,274), AEC-RELEASE-VERSION 3.0,RELEASE DATE [2025-Nov-26:11:16:26], SVNver-CustomerName-ProductType-SampleRate-Releaser-Date, Remark
LOG (RKAecProcess_init(): ,280), This AEC version is used for no more than 2 microphones!

LOG (rkaudio_filter_init(): ,297), filter0 - ch=0 filter_type=9 post_gain=1.000000 mode=1 fc=100.000000 bw=0.707000 gain=0.000000 slope=0.000000
LOG (rkaudio_filter_init(): ,301), filter0 - a1: -1.944470 a2: 0.945970 b0: 0.972610 b1: -1.945220 b2: 0.972610
LOG (rkaudio_filter_init(): ,308), filter1 - ch=0 filter_type=9 post_gain=1.000000 mode=1 fc=6300.000000 bw=0.707000 gain=0.000000 slope=0.000000
LOG (rkaudio_filter_init(): ,312), filter1 - a1: 1.092363 a2: 0.390983 b0: 0.620837 b1: 1.241673 b2: 0.620837
LOG (skv_preprocess_state_init(): ,962), BEAMFORM-RELEASE-VERSION 3.0,RELEASE DATE [2025-Nov-26:11:16:27], SVNver-CustomerName-ProductType-SampleRate-Releaser-Date, Remark AINR: 1 NPU: 0 ASYNC: 0
LOG (skv_preprocess_state_init(): ,973), This Beamform version is only used for 2 microphones!

LOG (rkaudio_fifo_prepare(): ,202), rkaudio_fifo_prepare ok
cmpi             00:00:14-630 {RKAIPrepare       :294} HAVE_MODULE_SKV && HAVE_MODULE_SED
cmpi             00:00:14-630 {RKAIPrepare       :304} check enabled - file_read:0 vqe:0 aed:0 bcd:0 buz:0 gbs:0
cmpi             00:00:14-630 {RKAISetQueueCnt   :1922} sed queue len = 0
cmpi             00:00:14-631 {RKAIPrepare       :350} mb pool creat success, MBCnt:8
[   17.154320] [atbm_log]:cmd type: 62
[   17.157034] [atbm_log]:comma=,0, input_cmd_len = 12
[   17.157067] [atbm_log]:atbm_ioctl_get_err_data:ptr:get_err_data,0 param:0 
[   17.165546] [atbm_log]:all_pkg:[0] crc_err_pkg:[0] 
[   17.167953] [atbm_log]:cmd type: 49
[   17.167978] [atbm_log]:atbm_dev_get_sta_info_new
[   17.169860] [atbm_log]:cmd type: 1
[   17.169883] [atbm_log]:atbm_dev_ioctl_sta_get_rssi : rssi = 0 
[   17.171757] [atbm_log]:
[   17.171757]  snr=0
[   17.403099] motor HOR reset, compensation_steps=45000, delta_steps=-3975000
[   17.403123] motor VER reset, compensation_steps=119000, delta_steps=-2063000
mb               00:00:15-534 {mb_create_buffer  :485} allocated buffer(this=0xa6dfa720, data=0xa4a31000, size=345600, phy=(nil), id = 87)
[   18.480838] [atbm_log]:hw_priv->scan.status 0
[   18.480906] [atbm_log]:atbm_scan_work:country code: DE.
[   18.480915] [atbm_log]:atbm_scan_work:end(0)
[   18.480944] [atbm_log]:ieee80211_prep_hw_scan:n_chans(19),space(32),index(0),scaned(0)
[   18.480962] [atbm_log]:atbm_hw_scan:if_id(0)
[   18.480972] [atbm_log]:[WSM] >>> 0x0006 [MIB: 0x1002] (93)
[   18.484390] [atbm_log]:atbm_hw_scan:scan, delay suspend
[   18.484452] [atbm_log]:__ieee80211_scan_completed:1897
[   18.484464] [atbm_log]:atbm_scan_work:country code: DE.
[   18.484481] [atbm_log]:private_scan_flag[0],numOfProbeFlag[0] 
[   18.484488] [atbm_log]:scan start band(1),(14)
[   18.484505] [atbm_log]:[WSM] >>> 0x0007 (336)
[   21.530566] [atbm_log]:hw_priv->scan.status 0
[   21.530640] [atbm_log]:atbm_scan_work:country code: DE.
[   21.530657] [atbm_log]:private_scan_flag[0],numOfProbeFlag[0] 
[   21.530663] [atbm_log]:scan start band(1),(5)
[   21.530679] [atbm_log]:[WSM] >>> 0x0007 (156)
[   22.635569] [atbm_log]:hw_priv->scan.status 0
[   22.635639] [atbm_log]:atbm_scan_work:country code: DE.
[   22.635649] [atbm_log]:atbm_scan_work:end(0)
[   22.635666] [atbm_log]:stop scan:policy empty 
[   22.635780] [atbm_log]:atbm_bss_info_changed:associated-0,changed-4000
[   22.688145] [atbm_log]:atbm_dev_set_country_code:country_code = DE---------------
[   22.691427] [atbm_log]:cmd type: 49
[   22.691466] [atbm_log]:atbm_dev_get_sta_info_new
[   22.865764] [atbm_log]:ieee80211_check_country_limit_scan_chan:country[DE]: scan_n_channals = 1 --------- 
[   22.865792] [atbm_log]:__ieee80211_start_scan:channels[1],cc:DE
[   22.865803] [atbm_log]:atbm_bss_info_changed:associated-0,changed-4000
[   22.865826] [atbm_log]:ieee80211_prep_hw_scan:n_chans(1),space(1),index(1),scaned(1)
[   22.865847] [atbm_log]:atbm_hw_scan:if_id(0)
[   22.865858] [atbm_log]:[WSM] >>> 0x0006 [MIB: 0x1002] (93)
[   22.866285] [atbm_log]:atbm_hw_scan:scan, delay suspend
[   22.866404] [atbm_log]:atbm_scan_work:country code: DE.
[   22.866422] [atbm_log]:private_scan_flag[0],numOfProbeFlag[0] 
[   22.866430] [atbm_log]:scan start band(1),(1)
[   22.866443] [atbm_log]:[WSM] >>> 0x0007 (76)
[   23.101941] [atbm_log]:hw_priv->scan.status 0
[   23.102010] [atbm_log]:atbm_scan_work:country code: DE.
[   23.102019] [atbm_log]:atbm_scan_work:end(0)
[   23.102040] [atbm_log]:stop scan:policy empty 
[   23.102129] [atbm_log]:atbm_bss_info_changed:associated-0,changed-4000
[   23.126703] [atbm_log]:wlan0:free authen bss ++
[   23.126735] [atbm_log]:authen:(REDACTED),ssid(REDACTED)
[   23.126837] [atbm_log]:atbm_bss_info_changed:associated-0,changed-4000
[   23.126856] [atbm_log]:authenticate[REDACTED]:[0][1]
[   23.126867] [atbm_log]:wlan0: authenticate with REDACTED (try 1) (1)(0)
[   23.126907] [atbm_log]:[STA] Join DTIM: 1, interval: 100
[   23.126916] [atbm_log]:atbm_set_pm:if_id(0) is not assco
[   23.126927] [atbm_log]:[WSM] >>> 0x0006 [MIB: 0x1006] (16)
[   23.127254] [atbm_log]:[WSM] >>> 0x0006 [MIB: 0x100E] (16)
[   23.127572] [atbm_log]:[WSM] >>> 0x0006 [MIB: 0x1020] (16)
[   23.127749] [atbm_log]:[WSM] >>> 0x000B (72)
[   23.164455] [atbm_log]:[WSM] >>> 0x0006 [MIB: 0x1003] (16)
[   23.167659] [atbm_log]:[WSM] >>> 0x0006 [MIB: 0x1026] (16)
[   23.167924] [atbm_log]:Sta[REDACTED] has been joined
[   23.167958] [atbm_log]:[TX]:authen, delay suspend
[   23.167987] [atbm_log]:cancle_work_done:[REDACTED][15][11]
[   23.674535] [atbm_log]:authenticate[REDACTED]:[0][2]
[   23.674561] [atbm_log]:wlan0: authenticate with REDACTED (try 2) (1)(0)
[   23.674570] [atbm_log]:sta has been insert(0)
[   23.674593] [atbm_log]:[TX]:authen, delay suspend
[   23.679646] [atbm_log]:wlan0: authenticated
[   23.679703] [atbm_log]:work:flush sta[REDACTED]
[   23.690908] [atbm_log]:wlan0:free authen bss ++
[   23.690933] [atbm_log]:wlan0:free authen bss --
[   23.692959] [atbm_log]:work:flush sta[REDACTED]
[   23.692985] [atbm_log]:sta has been insert(0)
[   23.693038] [atbm_log]:cancle_work_done:[REDACTED][15][11]
[   23.693049] [atbm_log]:flush sta(0):
[   23.698295] [atbm_log]:wlan0: associated
[   23.698319] [atbm_log]:wlan0:free authen bss ++
[   23.698377] [atbm_log]:[WSM] >>> 0x0012 (20)
[   23.699910] [atbm_log]:[WSM] >>> 0x0013 (52)
[   23.700221] [atbm_log]:atbm_set_uapsd_param:uapsdFlags(0)
[   23.700234] [atbm_log]:[WSM] >>> 0x0006 [MIB: 0x1013] (20)
[   23.701063] [atbm_log]:[WSM] >>> 0x0012 (20)
[   23.701726] [atbm_log]:[WSM] >>> 0x0013 (52)
[   23.702138] [atbm_log]:atbm_set_uapsd_param:uapsdFlags(0)
[   23.702154] [atbm_log]:[WSM] >>> 0x0006 [MIB: 0x1013] (20)
[   23.703246] [atbm_log]:[WSM] >>> 0x0012 (20)
[   23.705261] [atbm_log]:[WSM] >>> 0x0013 (52)
[   23.706744] [atbm_log]:atbm_set_uapsd_param:uapsdFlags(0)
[   23.706768] [atbm_log]:[WSM] >>> 0x0006 [MIB: 0x1013] (20)
[   23.709508] [atbm_log]:[WSM] >>> 0x0012 (20)
[   23.710117] [atbm_log]:[WSM] >>> 0x0013 (52)
[   23.712449] [atbm_log]:atbm_set_uapsd_param:uapsdFlags(0)
[   23.712473] [atbm_log]:[WSM] >>> 0x0006 [MIB: 0x1013] (20)
[   23.713106] [atbm_log]:atbm_bss_info_changed:associated-0,changed-2000
[   23.713132] [atbm_log]:[REDACTED]:20M channel
[   23.713165] [atbm_log]:atbm_bss_info_changed:associated-1,changed-8010f9
[   23.713174] [atbm_log]:atbm_bss_info_changed:chatype(1),channelNumber(36)
[   23.713182] [atbm_log]:[WSM] >>> 0x0024 (16)
[   23.714123] [atbm_log]:[WSM] >>> 0x0006 [MIB: 0x1009] (16)
[   23.715121] [atbm_log]:[WSM] >>> 0x0006 [MIB: 0x1010] (20)
[   23.715693] [atbm_log]:[WSM] >>> 0x0006 [MIB: 0x1025] (16)
[   23.716528] [atbm_log]:[WSM] >>> 0x0011 (16)
[   23.717489] [atbm_log]:[WSM] >>> 0x0006 [MIB: 0x1007] (16)
[   23.717943] [atbm_log]:[WSM] >>> 0x0006 [MIB: 0x100E] (16)
[   23.719358] [atbm_log]:[WSM] >>> 0x0006 [MIB: 0x1002] (42)
[   23.719602] [atbm_log]:[WSM] >>> 0x0006 [MIB: 0x0003] (16)
[   23.720115] [atbm_log]:[wlan0] Waiting Txq Ready[1]
[   23.734521] [atbm_log]:[REDACTED]:assoc success band[1]
[   23.734564] [atbm_log]:[wlan0]:[8e88] deliver slow
[   23.736913] [atbm_log]:[wlan0]:down_eap_rate
[   23.736936] [atbm_log]:wlan0:2/4 Pairwise
[   23.745454] [atbm_log]:ieee80211_bss_info_update:bssid:[REDACTED],ssid[REDACTED][17][1][2][5180][-69][15]
[   23.745477] [atbm_log]:[wlan0]:dtim changed [0]->[1]
[   23.745493] [atbm_log]:atbm_bss_info_changed:associated-1,changed-400000
[   23.745505] [atbm_log]:[WSM] >>> 0x0006 [MIB: 0x1007] (16)
[   23.751363] [atbm_log]:[wlan0]:[8e88] deliver slow
[   23.825791] [atbm_log]:[wlan0]:down_eap_rate
[   23.825820] [atbm_log]:wlan0:4/4 Pairwise
[   23.827010] [atbm_log]:3SET_KEY:idx(0),if_id(0)
[   23.827033] [atbm_log]:[WSM] >>> 0x000C (52)
[   23.836988] [atbm_log]:3SET_KEY:idx(1),if_id(0)
[   23.837033] [atbm_log]:[WSM] >>> 0x000C (52)
[   23.839337] [atbm_log]:set_rtsthr is 1999
[   23.839357] [atbm_log]:[WSM] >>> 0x0006 [MIB: 0x0007] (16)
[   23.845519] [atbm_log]:ieee80211_recalc_ps:work busy
[   23.845733] [atbm_log]:KEK[REDACTED]
[   23.845745] [atbm_log]:KCK[REDACTED]
child process /sbin/udhcpc start
udhcpc: started, v1.38.0
udhcpc: broadcasting discover
[   24.113836] [atbm_log]:dhcp work(1)
[   24.118089] [atbm_log]:ieee80211_process_addba_request:mac[REDACTED],tid[6]
[   24.119685] <WIFI> rx ampdu ++ 
[   24.119783] [atbm_log]:[wlan0]:[8] deliver slow
udhcpc: broadcasting select for 192.168.178.155, server 192.168.178.1
[   24.119802] [atbm_log]:dhcp done
[   24.120474] [atbm_log]:dhcp work(1)
[   24.127766] [atbm_log]:[wlan0]:[8] deliver slow
udhcpc: lease of 192.168.178.155 obtained from 192.168.178.1, lease time 864000
[   24.127798] [atbm_log]:dhcp done
[   24.149614] [atbm_log]:reqr1-ieee80211_ifa_changed: orig sdata->sta_ipv4_addr-0, addr-9bb2a8c0,local-9bb2a8c0,mask-ffffff,bcast-ffb2a8c0
[   24.149641] [atbm_log]:reqr1-ip ctxt assign,drv_priv=b09c9068
[   24.149648] [atbm_log]:reqr-rdyToQipv4_changed_work
[   24.149655] [atbm_log]:reqr2-ifa-N
[   24.149664] [atbm_log]:atbm_bss_info_changed:associated-1,changed-1000
[   24.149686] [atbm_log]:connecting done
[   24.149722] [atbm_log]:reqr-ipv4 changed, notify...
[   24.149730] [atbm_log]:atbm_bss_info_changed:associated-1,changed-1000000
[   24.149737] [atbm_log]:reqr-CHANGED_IPV4,changed(1000000),id0
[   24.149745] [atbm_log]:reqr-BssInfo-Snd_IP_0-c0,1-a8,2-b2,3-9b
[   24.149752] [atbm_log]:reqr-BssInfo-Target_IP_0-c0,1-a8,2-b2,3-1
[   24.149758] [atbm_log]:wsm_set_sta_ipv4_ctxt:if_id-0
[   24.149767] [atbm_log]:[WSM] >>> 0x0006 [MIB: 0x1028] (32)
[   24.150381] [atbm_log]:[WSM] >>> 0x0006 [MIB: 0x1003] (16)
[   24.150666] [atbm_log]:[WSM] >>> 0x0006 [MIB: 0x1026] (16)
[   24.217981] [atbm_log]:comma=,c0a8b201,20,REDACTED, input_cmd_len = 7
[   24.218010] [atbm_log]:length=38,data=ka_info,c0a8b201,20,REDACTED,strheadLen=7
[   24.218017] [atbm_log]:pbuffer[strheadLen+1]:63
[   24.218026] [atbm_log]:&gw_addr = b0d75e08-0,&sdata->sta_ipv4_gw = b09c8f44-c0a8b201
[   24.218034] [atbm_log]:reqr-ioctl-set to sdata:gw_addr = c0.a8.b2.01
[   24.218043] [atbm_log]:reqr-ioctl-b0a8a2d4, pbuffer[strheadLen+1+8+1]-32,arpkaperiod assigned-20
[   24.218050] [atbm_log]:addr5-REDACTED 9034
[   24.218057] [atbm_log]:addr4-REDACTED 9037
[   24.218063] [atbm_log]:addr3-REDACTED 9040
[   24.218069] [atbm_log]:addr2-REDACTED 9043
[   24.218076] [atbm_log]:addr1-REDACTED 9046
[   24.218081] [atbm_log]:addr0-REDACTED 9049
[   24.218089] [atbm_log]:reqr-ioctl-DA mac assigned[REDACTED]
[   24.218097] [atbm_log]:reqr-ioctl-Snd_IP_0-c0,1-a8,2-b2,3-9b
[   24.218105] [atbm_log]:reqr-ioctl-Target_IP_0-c0,1-a8,2-b2,3-1
[   24.218111] [atbm_log]:reqr-ioctl-rdy set ka_info to FW,i-0, if_id-0
[   24.218118] [atbm_log]:wsm_set_sta_ipv4_ctxt:if_id-0
[   24.218129] [atbm_log]:[WSM] >>> 0x0006 [MIB: 0x1028] (32)
[   24.351732] [atbm_log]:ieee80211_process_addba_request:mac[REDACTED],tid[0]
[   24.875604] sg process
[   24.875630] sg_tailneed(8)
2026-11-26 17:52:27
[   25.090915] [atbm_log]:atbm_dev_set_country_code:country_code = DE---------------
[   25.100524] [atbm_log]:cmd type: 49
[   25.100545] [atbm_log]:atbm_dev_get_sta_info_new
[   25.100559] [atbm_log]:[WSM] >>> 0x0005 (12)
[   25.101075] [atbm_log]:atbm_get_txrx_status-6,23,20,20
[   25.101089] [atbm_log]:[WSM] >>> 0x0005 (12)
[   25.101499] [atbm_log]:[WSM] >>> 0x0005 (12)
[   25.101919] [atbm_log]:maxrate_id = 16 
[   25.101930] [atbm_log]:atbm_internal_get_current_txrate 3737 
[   25.101940] [atbm_log]:[WSM] >>> 0x0006 [MIB: 0x1039] (18)
[   25.414487] [atbm_log]:[WSM] >>> 0x0005 (12)
[   25.414834] [atbm_log]:[WSM] >>> 0x0006 [MIB: 0x1039] (17)
[   25.415098] [atbm_log]:    SSID REDACTED
[   25.415111] [atbm_log]:    BSSID REDACTED
[   25.415116] [atbm_log]:    RSSI -69
[   25.415122] [atbm_log]:    RX Pkts 23
[   25.415128] [atbm_log]:    TX Pkts 20
[   25.415149] [atbm_log]:    TX suc Pkts 20
[   25.415156] [atbm_log]:    RX agv rate 60
[   25.415162] [atbm_log]:    TX main rate 195
[   25.415167] [atbm_log]:    channel idle 0
[   25.415173] [atbm_log]:    ground noise -94
[   25.421919] [atbm_log]:cmd type: 12
[   25.421940] [atbm_log]:current work channel is [36] 
[   25.437207] [atbm_log]:cmd type: 62
[   25.451799] [atbm_log]:comma=,0, input_cmd_len = 12
[   25.451833] [atbm_log]:atbm_ioctl_get_err_data:ptr:get_err_data,0 param:0 
[   25.453941] [atbm_log]:all_pkg:[270] crc_err_pkg:[71] 
[   25.457198] [atbm_log]:cmd type: 49
[   25.457224] [atbm_log]:atbm_dev_get_sta_info_new
[   25.457239] [atbm_log]:[WSM] >>> 0x0005 (12)
[   25.463206] [atbm_log]:atbm_get_txrx_status-20,45,41,41
[   25.463228] [atbm_log]:[WSM] >>> 0x0005 (12)
[   25.463653] [atbm_log]:[WSM] >>> 0x0005 (12)
[   25.464002] [atbm_log]:maxrate_id = 16 
[   25.464013] [atbm_log]:atbm_internal_get_current_txrate 3737 
[   25.464022] [atbm_log]:[WSM] >>> 0x0006 [MIB: 0x1039] (18)
[   25.784592] [atbm_log]:[WSM] >>> 0x0005 (12)
[   25.784828] [atbm_log]:[WSM] >>> 0x0006 [MIB: 0x1039] (17)
[   25.785276] [atbm_log]:    SSID REDACTED
[   25.785310] [atbm_log]:    BSSID REDACTED
[   25.785316] [atbm_log]:    RSSI -69
[   25.785322] [atbm_log]:    RX Pkts 45
[   25.785327] [atbm_log]:    TX Pkts 41
[   25.785332] [atbm_log]:    TX suc Pkts 41
[   25.785338] [atbm_log]:    RX agv rate 200
[   25.785345] [atbm_log]:    TX main rate 195
[   25.785350] [atbm_log]:    channel idle 0
[   25.785355] [atbm_log]:    ground noise -93
[   25.785768] [atbm_log]:cmd type: 1
[   25.785784] [atbm_log]:atbm_dev_ioctl_sta_get_rssi : rssi = -69 
[   25.786050] [atbm_log]:reqr loop i=0
[   25.786064] [atbm_log]:atbm_ioctl_get_snr, snr 12
[   25.786069] [atbm_log]:
[   25.786069]  snr=12
[   25.936652] [atbm_log]:cmd type: 62
[   25.939161] [atbm_log]:comma=,0, input_cmd_len = 12
[   25.939197] [atbm_log]:atbm_ioctl_get_err_data:ptr:get_err_data,0 param:0 
[   25.939537] [atbm_log]:all_pkg:[409] crc_err_pkg:[92] 
[   25.942504] [atbm_log]:cmd type: 49
[   25.942527] [atbm_log]:atbm_dev_get_sta_info_new
[   25.942544] [atbm_log]:[WSM] >>> 0x0005 (12)
[   25.942928] [atbm_log]:atbm_get_txrx_status-21,99,111,111
[   25.942942] [atbm_log]:[WSM] >>> 0x0005 (12)
[   25.943343] [atbm_log]:[WSM] >>> 0x0005 (12)
[   25.943807] [atbm_log]:maxrate_id = 16 
[   25.943821] [atbm_log]:atbm_internal_get_current_txrate 3737 
[   25.943831] [atbm_log]:[WSM] >>> 0x0006 [MIB: 0x1039] (18)
[   26.254437] [atbm_log]:[WSM] >>> 0x0005 (12)
[   26.255938] [atbm_log]:[WSM] >>> 0x0006 [MIB: 0x1039] (17)
[   26.256215] [atbm_log]:    SSID REDACTED
[   26.256229] [atbm_log]:    BSSID REDACTED
[   26.256235] [atbm_log]:    RSSI -68
[   26.256241] [atbm_log]:    RX Pkts 99
[   26.256247] [atbm_log]:    TX Pkts 111
[   26.256252] [atbm_log]:    TX suc Pkts 111
[   26.256258] [atbm_log]:    RX agv rate 210
[   26.256264] [atbm_log]:    TX main rate 195
[   26.256269] [atbm_log]:    channel idle 0
[   26.256275] [atbm_log]:    ground noise -94
[   26.256648] [atbm_log]:cmd type: 1
[   26.256663] [atbm_log]:atbm_dev_ioctl_sta_get_rssi : rssi = -68 
[   26.256935] [atbm_log]:reqr loop i=0
[   26.256947] [atbm_log]:atbm_ioctl_get_snr, snr 12
[   26.256954] [atbm_log]:
[   26.256954]  snr=12
[   26.280388] [atbm_log]:atbm_dev_set_country_code:country_code = DE---------------
[   26.281684] [atbm_log]:cmd type: 49
[   26.281706] [atbm_log]:atbm_dev_get_sta_info_new
[   26.281720] [atbm_log]:[WSM] >>> 0x0005 (12)
[   26.284203] [atbm_log]:atbm_get_txrx_status-21,116,229,229
[   26.284223] [atbm_log]:[WSM] >>> 0x0005 (12)
[   26.285137] [atbm_log]:[WSM] >>> 0x0005 (12)
[   26.285613] [atbm_log]:maxrate_id = 16 
[   26.285634] [atbm_log]:atbm_internal_get_current_txrate 3737 
[   26.285645] [atbm_log]:[WSM] >>> 0x0006 [MIB: 0x1039] (18)
[   26.604549] [atbm_log]:[WSM] >>> 0x0005 (12)
[   26.605547] [atbm_log]:[WSM] >>> 0x0006 [MIB: 0x1039] (17)
[   26.605881] [atbm_log]:    SSID REDACTED
[   26.605896] [atbm_log]:    BSSID REDACTED
[   26.605903] [atbm_log]:    RSSI -68
[   26.605908] [atbm_log]:    RX Pkts 116
[   26.605914] [atbm_log]:    TX Pkts 229
[   26.605919] [atbm_log]:    TX suc Pkts 229
[   26.605925] [atbm_log]:    RX agv rate 210
[   26.605931] [atbm_log]:    TX main rate 195
[   26.605937] [atbm_log]:    channel idle 0
[   26.605944] [atbm_log]:    ground noise -93
[   26.618188] [atbm_log]:cmd type: 12
[   26.618212] [atbm_log]:current work channel is [36] 
[   26.636595] [atbm_log]:cmd type: 62
[   26.644714] [atbm_log]:comma=,0, input_cmd_len = 12
[   26.644756] [atbm_log]:atbm_ioctl_get_err_data:ptr:get_err_data,0 param:0 
[   26.645472] [atbm_log]:all_pkg:[602] crc_err_pkg:[162] 
[   26.648495] [atbm_log]:cmd type: 49
[   26.648516] [atbm_log]:atbm_dev_get_sta_info_new
[   26.648532] [atbm_log]:[WSM] >>> 0x0005 (12)
[   26.648890] [atbm_log]:atbm_get_txrx_status-20,130,241,241
[   26.648916] [atbm_log]:[WSM] >>> 0x0005 (12)
[   26.649414] [atbm_log]:[WSM] >>> 0x0005 (12)
[   26.649825] [atbm_log]:maxrate_id = 16 
[   26.649838] [atbm_log]:atbm_internal_get_current_txrate 3737 
[   26.649848] [atbm_log]:[WSM] >>> 0x0006 [MIB: 0x1039] (18)
[   26.726626] [atbm_log]:ieee80211_process_addba_request:mac[REDACTED],tid[2]
[   26.964440] [atbm_log]:[WSM] >>> 0x0005 (12)
[   26.964742] [atbm_log]:[WSM] >>> 0x0006 [MIB: 0x1039] (17)
[   26.965153] [atbm_log]:    SSID REDACTED
[   26.965166] [atbm_log]:    BSSID REDACTED
[   26.965172] [atbm_log]:    RSSI -68
[   26.965178] [atbm_log]:    RX Pkts 130
[   26.965183] [atbm_log]:    TX Pkts 241
[   26.965189] [atbm_log]:    TX suc Pkts 241
[   26.965195] [atbm_log]:    RX agv rate 200
[   26.965200] [atbm_log]:    TX main rate 195
[   26.965206] [atbm_log]:    channel idle 0
[   26.965212] [atbm_log]:    ground noise -94
[   26.965580] [atbm_log]:cmd type: 1
[   26.965594] [atbm_log]:atbm_dev_ioctl_sta_get_rssi : rssi = -68 
[   26.965857] [atbm_log]:reqr loop i=0
[   26.965872] [atbm_log]:atbm_ioctl_get_snr, snr 12
[   26.965878] [atbm_log]:
[   26.965878]  snr=12
[   26.993836] [atbm_log]:cmd type: 62
[   26.994258] [atbm_log]:comma=,0, input_cmd_len = 12
[   26.994305] [atbm_log]:atbm_ioctl_get_err_data:ptr:get_err_data,0 param:0 
[   27.000456] [atbm_log]:all_pkg:[678] crc_err_pkg:[166] 
[   27.004288] [atbm_log]:cmd type: 49
[   27.004312] [atbm_log]:atbm_dev_get_sta_info_new
[   27.004327] [atbm_log]:[WSM] >>> 0x0005 (12)
[   27.005401] [atbm_log]:atbm_get_txrx_status-20,156,268,268
[   27.005417] [atbm_log]:[WSM] >>> 0x0005 (12)
[   27.005666] [atbm_log]:[WSM] >>> 0x0005 (12)
[   27.005989] [atbm_log]:maxrate_id = 16 
[   27.006001] [atbm_log]:atbm_internal_get_current_txrate 3737 
[   27.006010] [atbm_log]:[WSM] >>> 0x0006 [MIB: 0x1039] (18)
[   27.324461] [atbm_log]:[WSM] >>> 0x0005 (12)
[   27.324753] [atbm_log]:[WSM] >>> 0x0006 [MIB: 0x1039] (17)
[   27.324980] [atbm_log]:    SSID REDACTED
[   27.324991] [atbm_log]:    BSSID REDACTED
[   27.324998] [atbm_log]:    RSSI -68
[   27.325004] [atbm_log]:    RX Pkts 156
[   27.325009] [atbm_log]:    TX Pkts 268
[   27.325014] [atbm_log]:    TX suc Pkts 268
[   27.325021] [atbm_log]:    RX agv rate 200
[   27.325026] [atbm_log]:    TX main rate 195
[   27.325032] [atbm_log]:    channel idle 0
[   27.325045] [atbm_log]:    ground noise -94
[   27.325427] [atbm_log]:cmd type: 1
[   27.325441] [atbm_log]:atbm_dev_ioctl_sta_get_rssi : rssi = -68 
[   27.325700] [atbm_log]:reqr loop i=0
[   27.325713] [atbm_log]:atbm_ioctl_get_snr, snr 15
[   27.325719] [atbm_log]:
[   27.325719]  snr=15
[   27.400480] [atbm_log]:cmd type: 62
[   27.402448] [atbm_log]:comma=,0, input_cmd_len = 12
[   27.402482] [atbm_log]:atbm_ioctl_get_err_data:ptr:get_err_data,0 param:0 
[   27.405475] [atbm_log]:all_pkg:[736] crc_err_pkg:[166] 
[   27.408474] [atbm_log]:cmd type: 49
[   27.408496] [atbm_log]:atbm_dev_get_sta_info_new
[   27.408511] [atbm_log]:[WSM] >>> 0x0005 (12)
[   27.409509] [atbm_log]:atbm_get_txrx_status-20,183,296,296
[   27.409527] [atbm_log]:[WSM] >>> 0x0005 (12)
[   27.410038] [atbm_log]:[WSM] >>> 0x0005 (12)
[   27.410269] [atbm_log]:maxrate_id = 16 
[   27.410297] [atbm_log]:atbm_internal_get_current_txrate 3737 
[   27.410307] [atbm_log]:[WSM] >>> 0x0006 [MIB: 0x1039] (18)
[   27.724460] [atbm_log]:[WSM] >>> 0x0005 (12)
[   27.724760] [atbm_log]:[WSM] >>> 0x0006 [MIB: 0x1039] (17)
[   27.725020] [atbm_log]:    SSID REDACTED
[   27.725032] [atbm_log]:    BSSID REDACTED
[   27.725038] [atbm_log]:    RSSI -68
[   27.725044] [atbm_log]:    RX Pkts 183
[   27.725050] [atbm_log]:    TX Pkts 296
[   27.725055] [atbm_log]:    TX suc Pkts 296
[   27.725061] [atbm_log]:    RX agv rate 200
[   27.725067] [atbm_log]:    TX main rate 195
[   27.725072] [atbm_log]:    channel idle 1005
[   27.725078] [atbm_log]:    ground noise -94
[   27.725448] [atbm_log]:cmd type: 1
[   27.725472] [atbm_log]:atbm_dev_ioctl_sta_get_rssi : rssi = -68 
[   27.725735] [atbm_log]:reqr loop i=0
[   27.725747] [atbm_log]:atbm_ioctl_get_snr, snr 18
[   27.725752] [atbm_log]:
[   27.725752]  snr=18
[   27.984737] [atbm_log]:atbm_dev_set_country_code:country_code = DE---------------
[   27.985019] [atbm_log]:cmd type: 49
[   27.985034] [atbm_log]:atbm_dev_get_sta_info_new
[   27.985069] [atbm_log]:[WSM] >>> 0x0005 (12)
[   27.986892] [atbm_log]:atbm_get_txrx_status-21,196,305,305
[   27.986911] [atbm_log]:[WSM] >>> 0x0005 (12)
[   27.987207] [atbm_log]:[WSM] >>> 0x0005 (12)
[   27.988124] [atbm_log]:maxrate_id = 16 
[   27.988142] [atbm_log]:atbm_internal_get_current_txrate 3737 
[   27.988152] [atbm_log]:[WSM] >>> 0x0006 [MIB: 0x1039] (18)
[   28.305539] [atbm_log]:[WSM] >>> 0x0005 (12)
[   28.307521] [atbm_log]:[WSM] >>> 0x0006 [MIB: 0x1039] (17)
[   28.308254] [atbm_log]:    SSID REDACTED
[   28.308274] [atbm_log]:    BSSID REDACTED
[   28.308281] [atbm_log]:    RSSI -68
[   28.308296] [atbm_log]:    RX Pkts 196
[   28.308302] [atbm_log]:    TX Pkts 305
[   28.308308] [atbm_log]:    TX suc Pkts 305
[   28.308314] [atbm_log]:    RX agv rate 210
[   28.308320] [atbm_log]:    TX main rate 195
[   28.308326] [atbm_log]:    channel idle 1005
[   28.308332] [atbm_log]:    ground noise -93
[   28.313196] [atbm_log]:cmd type: 12
[   28.313218] [atbm_log]:current work channel is [36] 
[   28.332970] [atbm_log]:atbm_dev_set_country_code:country_code = DE---------------
[   28.333291] [atbm_log]:cmd type: 49
[   28.333305] [atbm_log]:atbm_dev_get_sta_info_new
[   28.333321] [atbm_log]:[WSM] >>> 0x0005 (12)
[   28.333831] [atbm_log]:atbm_get_txrx_status-21,196,305,305
[   28.333844] [atbm_log]:[WSM] >>> 0x0005 (12)
[   28.334167] [atbm_log]:[WSM] >>> 0x0005 (12)
[   28.336763] [atbm_log]:maxrate_id = 16 
[   28.336785] [atbm_log]:atbm_internal_get_current_txrate 3737 
[   28.336796] [atbm_log]:[WSM] >>> 0x0006 [MIB: 0x1039] (18)
[   28.654447] [atbm_log]:[WSM] >>> 0x0005 (12)
[   28.654916] [atbm_log]:[WSM] >>> 0x0006 [MIB: 0x1039] (17)
[   28.655205] [atbm_log]:    SSID REDACTED
[   28.655224] [atbm_log]:    BSSID REDACTED
[   28.655231] [atbm_log]:    RSSI -68
[   28.655236] [atbm_log]:    RX Pkts 196
[   28.655242] [atbm_log]:    TX Pkts 305
[   28.655247] [atbm_log]:    TX suc Pkts 305
[   28.655253] [atbm_log]:    RX agv rate 210
[   28.655259] [atbm_log]:    TX main rate 195
[   28.655265] [atbm_log]:    channel idle 1005
[   28.655270] [atbm_log]:    ground noise -93
[   28.662516] [atbm_log]:cmd type: 12
[   28.662536] [atbm_log]:current work channel is [36] 
[   28.696856] [atbm_log]:cmd type: 62
[   28.697812] [atbm_log]:comma=,0, input_cmd_len = 12
[   28.697990] [atbm_log]:atbm_ioctl_get_err_data:ptr:get_err_data,0 param:0 
[   28.700390] [atbm_log]:all_pkg:[824] crc_err_pkg:[188] 
[   28.709471] [atbm_log]:cmd type: 49
[   28.709498] [atbm_log]:atbm_dev_get_sta_info_new
[   28.709513] [atbm_log]:[WSM] >>> 0x0005 (12)
[   28.710525] [atbm_log]:atbm_get_txrx_status-57,198,397,397
[   28.710543] [atbm_log]:[WSM] >>> 0x0005 (12)
[   28.710911] [atbm_log]:[WSM] >>> 0x0005 (12)
[   28.711157] [atbm_log]:maxrate_id = 18 
[   28.711167] [atbm_log]:atbm_internal_get_current_txrate 3737 
[   28.711176] [atbm_log]:[WSM] >>> 0x0006 [MIB: 0x1039] (18)
[   29.024774] [atbm_log]:[WSM] >>> 0x0005 (12)
[   29.025212] [atbm_log]:[WSM] >>> 0x0006 [MIB: 0x1039] (17)
[   29.025507] [atbm_log]:    SSID REDACTED
[   29.025520] [atbm_log]:    BSSID REDACTED
[   29.025526] [atbm_log]:    RSSI -68
[   29.025532] [atbm_log]:    RX Pkts 198
[   29.025538] [atbm_log]:    TX Pkts 397
[   29.025543] [atbm_log]:    TX suc Pkts 397
[   29.025549] [atbm_log]:    RX agv rate 570
[   29.025555] [atbm_log]:    TX main rate 390
[   29.025561] [atbm_log]:    channel idle 1005
[   29.025566] [atbm_log]:    ground noise -94
[   29.025974] [atbm_log]:cmd type: 1
[   29.026005] [atbm_log]:atbm_dev_ioctl_sta_get_rssi : rssi = -68 
[   29.026392] [atbm_log]:reqr loop i=0
[   29.026408] [atbm_log]:atbm_ioctl_get_snr, snr 15
[   29.026414] [atbm_log]:
[   29.026414]  snr=15
[   29.059319] [atbm_log]:atbm_dev_set_country_code:country_code = DE---------------
[   29.061208] [atbm_log]:cmd type: 49
[   29.061226] [atbm_log]:atbm_dev_get_sta_info_new
[   29.061241] [atbm_log]:[WSM] >>> 0x0005 (12)
[   29.062648] [atbm_log]:atbm_get_txrx_status-21,210,414,414
[   29.062668] [atbm_log]:[WSM] >>> 0x0005 (12)
[   29.063038] [atbm_log]:[WSM] >>> 0x0005 (12)
[   29.063582] [atbm_log]:maxrate_id = 18 
[   29.063595] [atbm_log]:atbm_internal_get_current_txrate 3737 
[   29.063604] [atbm_log]:[WSM] >>> 0x0006 [MIB: 0x1039] (18)
[   29.374444] [atbm_log]:[WSM] >>> 0x0005 (12)
[   29.375921] [atbm_log]:[WSM] >>> 0x0006 [MIB: 0x1039] (17)
[   29.376646] [atbm_log]:    SSID REDACTED
[   29.376666] [atbm_log]:    BSSID REDACTED
[   29.376672] [atbm_log]:    RSSI -68
[   29.376678] [atbm_log]:    RX Pkts 210
[   29.376683] [atbm_log]:    TX Pkts 414
[   29.376689] [atbm_log]:    TX suc Pkts 414
[   29.376695] [atbm_log]:    RX agv rate 210
[   29.376701] [atbm_log]:    TX main rate 390
[   29.376707] [atbm_log]:    channel idle 1005
[   29.376713] [atbm_log]:    ground noise -94
[   29.384292] [atbm_log]:cmd type: 12
[   29.384314] [atbm_log]:current work channel is [36] 
[   29.404575] [atbm_log]:cmd type: 62
[   29.404916] [atbm_log]:comma=,0, input_cmd_len = 12
[   29.404943] [atbm_log]:atbm_ioctl_get_err_data:ptr:get_err_data,0 param:0 
[   29.406089] [atbm_log]:all_pkg:[933] crc_err_pkg:[225] 
[   29.408877] [atbm_log]:cmd type: 49
[   29.408903] [atbm_log]:atbm_dev_get_sta_info_new
[   29.408918] [atbm_log]:[WSM] >>> 0x0005 (12)
[   29.411247] [atbm_log]:atbm_get_txrx_status-21,218,420,420
[   29.411270] [atbm_log]:[WSM] >>> 0x0005 (12)
[   29.413016] [atbm_log]:[WSM] >>> 0x0005 (12)
[   29.418669] [atbm_log]:maxrate_id = 18 
[   29.418697] [atbm_log]:atbm_internal_get_current_txrate 3737 
[   29.418708] [atbm_log]:[WSM] >>> 0x0006 [MIB: 0x1039] (18)
[   29.734456] [atbm_log]:[WSM] >>> 0x0005 (12)
[   29.734887] [atbm_log]:[WSM] >>> 0x0006 [MIB: 0x1039] (17)
[   29.735227] [atbm_log]:    SSID REDACTED
[   29.735241] [atbm_log]:    BSSID REDACTED
[   29.735247] [atbm_log]:    RSSI -68
[   29.735253] [atbm_log]:    RX Pkts 218
[   29.735258] [atbm_log]:    TX Pkts 420
[   29.735264] [atbm_log]:    TX suc Pkts 420
[   29.735270] [atbm_log]:    RX agv rate 210
[   29.735289] [atbm_log]:    TX main rate 390
[   29.735295] [atbm_log]:    channel idle 1005
[   29.735301] [atbm_log]:    ground noise -92
[   29.735706] [atbm_log]:cmd type: 1
[   29.735723] [atbm_log]:atbm_dev_ioctl_sta_get_rssi : rssi = -68 
[   29.736015] [atbm_log]:reqr loop i=0
[   29.736032] [atbm_log]:atbm_ioctl_get_snr, snr 18
[   29.736038] [atbm_log]:
[   29.736038]  snr=18
[   29.850419] [atbm_log]:cmd type: 62
[   29.850984] [atbm_log]:comma=,0, input_cmd_len = 12
[   29.851009] [atbm_log]:atbm_ioctl_get_err_data:ptr:get_err_data,0 param:0 
[   29.851344] [atbm_log]:all_pkg:[964] crc_err_pkg:[232] 
[   29.854053] [atbm_log]:cmd type: 49
[   29.854076] [atbm_log]:atbm_dev_get_sta_info_new
[   29.854091] [atbm_log]:[WSM] >>> 0x0005 (12)
[   29.856018] [atbm_log]:atbm_get_txrx_status-21,227,427,427
[   29.856038] [atbm_log]:[WSM] >>> 0x0005 (12)
[   29.856368] [atbm_log]:[WSM] >>> 0x0005 (12)
[   29.856747] [atbm_log]:maxrate_id = 18 
[   29.856758] [atbm_log]:atbm_internal_get_current_txrate 3737 
[   29.856768] [atbm_log]:[WSM] >>> 0x0006 [MIB: 0x1039] (18)
[   30.174541] [atbm_log]:[WSM] >>> 0x0005 (12)
[   30.174896] [atbm_log]:[WSM] >>> 0x0006 [MIB: 0x1039] (17)
[   30.175193] [atbm_log]:    SSID REDACTED
[   30.175206] [atbm_log]:    BSSID REDACTED
[   30.175212] [atbm_log]:    RSSI -68
[   30.175219] [atbm_log]:    RX Pkts 227
[   30.175224] [atbm_log]:    TX Pkts 427
[   30.175230] [atbm_log]:    TX suc Pkts 427
[   30.175236] [atbm_log]:    RX agv rate 210
[   30.175241] [atbm_log]:    TX main rate 390
[   30.175247] [atbm_log]:    channel idle 1005
[   30.175253] [atbm_log]:    ground noise -92
[   30.175618] [atbm_log]:cmd type: 1
[   30.175633] [atbm_log]:atbm_dev_ioctl_sta_get_rssi : rssi = -68 
[   30.175882] [atbm_log]:reqr loop i=0
[   30.175894] [atbm_log]:atbm_ioctl_get_snr, snr 18
[   30.175900] [atbm_log]:
[   30.175900]  snr=18
[   30.210379] [atbm_log]:atbm_dev_set_country_code:country_code = DE---------------
[   30.213649] [atbm_log]:cmd type: 49
[   30.213670] [atbm_log]:atbm_dev_get_sta_info_new
[   30.213704] [atbm_log]:[WSM] >>> 0x0005 (12)
[   30.214082] [atbm_log]:atbm_get_txrx_status-21,227,428,428
[   30.214098] [atbm_log]:[WSM] >>> 0x0005 (12)
[   30.214854] [atbm_log]:[WSM] >>> 0x0005 (12)
[   30.215875] [atbm_log]:maxrate_id = 18 
[   30.215891] [atbm_log]:atbm_internal_get_current_txrate 3737 
[   30.215902] [atbm_log]:[WSM] >>> 0x0006 [MIB: 0x1039] (18)
[   30.534541] [atbm_log]:[WSM] >>> 0x0005 (12)
[   30.534864] [atbm_log]:[WSM] >>> 0x0006 [MIB: 0x1039] (17)
[   30.535189] [atbm_log]:    SSID REDACTED
[   30.535202] [atbm_log]:    BSSID REDACTED
[   30.535209] [atbm_log]:    RSSI -68
[   30.535215] [atbm_log]:    RX Pkts 227
[   30.535221] [atbm_log]:    TX Pkts 428
[   30.535226] [atbm_log]:    TX suc Pkts 428
[   30.535232] [atbm_log]:    RX agv rate 210
[   30.535238] [atbm_log]:    TX main rate 390
[   30.535244] [atbm_log]:    channel idle 1005
[   30.535249] [atbm_log]:    ground noise -92
[   30.540104] [atbm_log]:cmd type: 12
[   30.540127] [atbm_log]:current work channel is [36] 
[   30.565545] [atbm_log]:cmd type: 62
[   30.567486] [atbm_log]:comma=,0, input_cmd_len = 12
[   30.567521] [atbm_log]:atbm_ioctl_get_err_data:ptr:get_err_data,0 param:0 
[   30.568243] [atbm_log]:all_pkg:[994] crc_err_pkg:[239] 
[   30.569276] [atbm_log]:cmd type: 49
[   30.569295] [atbm_log]:atbm_dev_get_sta_info_new
[   30.569311] [atbm_log]:[WSM] >>> 0x0005 (12)
[   30.570451] [atbm_log]:atbm_get_txrx_status-6,235,462,462
[   30.570468] [atbm_log]:[WSM] >>> 0x0005 (12)
[   30.570925] [atbm_log]:[WSM] >>> 0x0005 (12)
[   30.571810] [atbm_log]:maxrate_id = 18 
[   30.571824] [atbm_log]:atbm_internal_get_current_txrate 3737 
[   30.571835] [atbm_log]:[WSM] >>> 0x0006 [MIB: 0x1039] (18)
[   30.884530] [atbm_log]:[WSM] >>> 0x0005 (12)
[   30.884799] [atbm_log]:[WSM] >>> 0x0006 [MIB: 0x1039] (17)
[   30.889046] [atbm_log]:    SSID REDACTED
[   30.889071] [atbm_log]:    BSSID REDACTED
[   30.889077] [atbm_log]:    RSSI -68
[   30.889083] [atbm_log]:    RX Pkts 235
[   30.889088] [atbm_log]:    TX Pkts 462
[   30.889094] [atbm_log]:    TX suc Pkts 462
[   30.889100] [atbm_log]:    RX agv rate 60
[   30.889106] [atbm_log]:    TX main rate 390
[   30.889112] [atbm_log]:    channel idle 1005
[   30.889118] [atbm_log]:    ground noise -92
[   30.889484] [atbm_log]:cmd type: 1
[   30.889499] [atbm_log]:atbm_dev_ioctl_sta_get_rssi : rssi = -68 
[   30.889741] [atbm_log]:reqr loop i=0
[   30.889753] [atbm_log]:atbm_ioctl_get_snr, snr 18
[   30.889759] [atbm_log]:
[   30.889759]  snr=18
[   30.918624] [atbm_log]:cmd type: 62
[   30.921851] [atbm_log]:comma=,0, input_cmd_len = 12
[   30.921884] [atbm_log]:atbm_ioctl_get_err_data:ptr:get_err_data,0 param:0 
[   30.922243] [atbm_log]:all_pkg:[1010] crc_err_pkg:[239] 
[   30.923958] [atbm_log]:cmd type: 49
[   30.923980] [atbm_log]:atbm_dev_get_sta_info_new
[   30.923994] [atbm_log]:[WSM] >>> 0x0005 (12)
[   30.924365] [atbm_log]:atbm_get_txrx_status-21,240,476,476
[   30.924378] [atbm_log]:[WSM] >>> 0x0005 (12)
[   30.925102] [atbm_log]:[WSM] >>> 0x0005 (12)
[   30.925386] [atbm_log]:maxrate_id = 18 
[   30.925397] [atbm_log]:atbm_internal_get_current_txrate 3737 
[   30.925407] [atbm_log]:[WSM] >>> 0x0006 [MIB: 0x1039] (18)
[   31.244446] [atbm_log]:[WSM] >>> 0x0005 (12)
[   31.244830] [atbm_log]:[WSM] >>> 0x0006 [MIB: 0x1039] (17)
[   31.245111] [atbm_log]:    SSID REDACTED
[   31.245125] [atbm_log]:    BSSID REDACTED
[   31.245131] [atbm_log]:    RSSI -68
[   31.245137] [atbm_log]:    RX Pkts 240
[   31.245143] [atbm_log]:    TX Pkts 476
[   31.245148] [atbm_log]:    TX suc Pkts 476
[   31.245154] [atbm_log]:    RX agv rate 210
[   31.245160] [atbm_log]:    TX main rate 390
[   31.245166] [atbm_log]:    channel idle 1015
[   31.245172] [atbm_log]:    ground noise -92
[   31.245586] [atbm_log]:cmd type: 1
[   31.245601] [atbm_log]:atbm_dev_ioctl_sta_get_rssi : rssi = -68 
[   31.245892] [atbm_log]:reqr loop i=0
[   31.245903] [atbm_log]:atbm_ioctl_get_snr, snr 15
[   31.245910] [atbm_log]:
[   31.245910]  snr=15


```

</details>

### Analysing the boot sequence

#### DDR init and the SPL

The very first output on the wire comes from the DDR init stub and the U-Boot SPL (Secondary Program Loader):

```
DDR a0d2414c29 cym 24/10/14-16:17:47,fwver: v1.05
DDR3, 924MHz
BW=16 Col=10 Bk=8 CS0 Row=13 CS=1 Size=128MB
U-Boot SPL board init
U-Boot SPL 2017.09 (Dec 05 2025 - 02:28:41)
SPL Hotkey: ctrl+`
```

This shows that the board has **128 MB of DDR3** running at 924 MHz. The SPL also advertises a hotkey (`Ctrl` + `` ` ``). It looked like a promising way into the bootloader, but it never interrupts booting on a production unit.

The SPL then identifies the flash and loads the next stage from it:

```
SPI Nand ID c2 26 3
Trying to boot from MTD1
```

The ID `c2 26` identifies the SPI NAND as a **Macronix** part.

#### Verified boot: the chain of trust

This is the most significant part of the log. Each stage undergoes hash and RSA signature verification before execution:

```
## Verified-boot: 1
## Checking optee 0x03e00000 ... sha256(...) + sha256(...) + OK
## Checking uboot 0x00200000 ... sha256(...) + sha256(...) + OK
## Checking fdt 0x002895f8 ... sha256(...) + OK
Jumping to U-Boot(0x00200000) via OP-TEE(0x03e00000)
```

U-Boot runs **via OP-TEE**, a TrustZone secure-world OS that initializes before normal-world boot continues:

```
I/TC: OP-TEE version: 3.13.0-914-g6b118d039-dev ...
I/TC: Primary CPU switching to normal world boot
```

The device establishes a hardware-backed chain of trust before running U-Boot.

#### U-Boot and the A/B update scheme

```
U-Boot 2017.09 (Dec 05 2025 - 02:28:41 +0000), fwver: jenkins-VMC3073-release-MR4-40
Model: Rockchip RV1103B EVB1 Board
DRAM:  127 MiB
```

The build string reveals the internal model number **VMC3073**. The board identifies as a Rockchip RV1103B reference design. U-Boot then evaluates two boot slots through its firmware update bootstrap:

```
[TL_FotaInitBootstrap,32] TONLY_ARLO_AB: validateding and init bootstrap
[TL_BootstrapValidate,354] [0] ver: 0x00000001, activeSlot: 0, ... state: 0 0, retry: 4 4
[TL_FotaDecreaseRetryTimes,56] TONLY_ARLO_AB: slot a status is bootup success, continue to bootup
```

This is a **dual-slot (A/B) update scheme with retry counters**. If one slot repeatedly fails, the firmware can fall back to the other. The `TONLY_ARLO` string also identifies Tonly as the camera's ODM.

#### Loading and verifying the kernel (FIT image)

The autoboot countdown is set to zero. There is no opportunity to interrupt it from the console:

```
Net:   Hit key to stop autoboot('CTRL+C'):  0
```

The kernel, ramdisk and device tree are each pulled from a signed FIT image and hash-verified before use:

```
## Loading kernel from FIT Image at 0647a980 ...
     Type:         Kernel Image
     Data Size:    2487112 Bytes = 2.4 MiB
   Verifying Hash Integrity ... sha256+ OK
## Loading ramdisk from FIT Image at 0647a980 ...
   Verifying Hash Integrity ... sha256+ OK
## Loading fdt from FIT Image ...
   Verifying Hash Integrity ... sha256+ OK
Starting kernel ...
```

#### The kernel boots

```
Linux version 5.10.209 (...) arm-rockchip831-linux-uclibcgnueabihf-gcc ...
OF: fdt: Machine model: Rockchip RV1103B EVB1 V10 Board
```

The camera runs **Linux 5.10.209**. Its kernel command line reveals the partition table and a read-only SquashFS root filesystem:

```
... earlycon=uart8250,mmio32,0x20540000 console=ttyFIQ0 ...
ubi.mtd=5 ubi.block=0,rootfs rootfstype=squashfs
mtdparts=spi-nand0:256K(env),512K(idblock),512K(uboot),768K(bootstrap),
7M(boot),32M(rootfs),7M(boot_b),32M(rootfs_b),175M(data),512K(factory)
root=/dev/ubiblock0_0
```

#### dm-verity: the root filesystem is integrity-protected

After init starts, the root filesystem mounts through **device-mapper verity**. Modifying the SquashFS invalidates its verity hash, so the system rejects it:

```
device-mapper: verity: sha256 using implementation "sha256-asm"
###DM:info init[/init] dm goto /dev/ubiblock0_0
```

#### The flash, confirmed from the kernel's side

```
spi-nand spi1.0: Macronix SPI NAND was found.
spi-nand spi1.0: 256 MiB, block size: 128 KiB, page size: 2048, OOB size: 64
10 cmdlinepart partitions found on MTD device spi-nand0
```

The camera has a **256 MB Macronix SPI NAND** divided into ten partitions.

#### The camera hardware comes alive

The image sensor, Wi-Fi/Bluetooth module, and pan-and-tilt motors all announce themselves:

```
os03b10 4-003c: Detected OV005303 sensor
[atbm_log]: ======>>>TONLY_VERSION:Atbm6132_20260623_V2.1<<<======
SDIO_ID=007A:6011
motor version : 1.4.3
motor_create:324, motor HOR created, ...
motor_create:324, motor VER created, ...
```

This confirms an **OmniVision OS03B10** image sensor, an **AltoBeam ATBM6132** Wi-Fi/Bluetooth module using **SDIO**, and separate horizontal and vertical stepper motors.

#### Debug interfaces are switched off

Production mode disables interactive UART access. Although boot output and a login: prompt remain visible, I could not obtain a usable shell. On a production unit, an init script reads a stage variable and disables the debug interfaces:

```
************Setting debug mode: AGW_STAGE=prod************
current AGW_STAGE is prod
AGW_STAGE is prod, disable debug mode.
disable uart
disable adb
disable ssh
```

`AGW_STAGE` is set to `prod`. The complete boot log remains visible, but UART, ADB, and SSH are disabled before a shell is available.

#### It connects to Wi-Fi and gets an address

Near the end, the network stack associates with the access point and obtains a DHCP lease:

```
[atbm_log]:authen:(redacted),ssid(redacted)
udhcpc: lease of 192.168.178.155 obtained from 192.168.178.1
```

The boot log reveals the camera's hardware, storage layout, and security controls. However, production mode disables interactive UART access, preventing a usable shell.

### Open ports

I also checked for exposed network services. A quick Nmap scan found no open ports. The camera can only be configured and accessed through its cloud connection. Without internet access, it is unavailable.

Next: [Extracting the Firmware](extracting-the-firmware.md)
