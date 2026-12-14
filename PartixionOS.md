# A fully self-contained (ready or not) storage configuring OS 

> ShredOS doesn't handle mtd's, ssd's, nvme FTL errors, or do post wipe partitioning. 


> The idea here is a minimal "pi/embedded compatible" PartixionOS.
> That you can connect a drive to... give it some time, and have a light turn either orange or green.
> Telling you it went properly or not.


### Next-Gen Bootable Drive Sanitization & Provisioning OS — Architecture Summary

## 1. Problem Statement & Motivation
* **Limitations of Legacy Tools (e.g., DBAN / ShredOS `nwipe`):** Block-level overwriting (`dd`, `shred`, `nwipe`) is built for spinning HDDs and is ineffective or destructive on modern flash storage due to wear leveling, over-provisioning, and hidden spare blocks.
* **FTL & Controller Failures:** When an SSD's Flash Translation Layer (FTL) degrades or enters a read-only panic state, high-level commands (`nvme format`, ATA Secure Erase) often fail, requiring lower-level `nvme sanitize`, raw MTD erasure, or controller resets.
* **USB Bridge Blind Spots:** Common USB-to-NVMe/SATA enclosures (JMicron, Realtek, ASMedia) silently drop pass-through sanitize/erase commands; the OS must detect bridge chips and warn the operator or fall back gracefully.

---

## 2. Core OS Architecture
* **Base Stack:** Minimal Buildroot or Alpine Linux environment (`initramfs` + `mdev` hotplug + OpenRC/BusyBox).
* **Immutable Root in Compressed RAM:**
  1. Bootloader loads kernel + `initramfs` containing a read-only `rootfs.squash` (`squashfs`).
  2. Early `init` initializes `/dev/zram0` (zstd-compressed), unpacks `rootfs.squash` into it, and executes `switch_root`.
  3. **Benefit:** Entire OS runs fast in RAM (~150–250MB footprint) and remains completely immune to I/O hangs caused by dying storage controllers.
* **Zero-Config Policy Injection (`iso-append`):**
  * A standalone host utility (`iso-append <policy.tar.zst>`) pads the base hybrid ISO to a 4KB boundary and appends a `policy.tar.zst` archive followed by a fixed-size magic footer (magic bytes + archive length + SHA-256 checksum).
  * During early boot, `init` verifies the footer on the boot device and extracts the archive directly into `/var/policy/` before `switch_root`.

---

## 3. Tooling & Hardware Stack
| Layer | Tools / Packages | Purpose |
| :--- | :--- | :--- |
| **Hotplug & Bus Control** | BusyBox `mdev`, `libudev-zero`, `uhubctl` | Instant device detection (`/dev/nvme*`, `/dev/sd*`, `/dev/mtd*`), PCIe bus resets, and USB port power cycling without systemd bloat. |
| **NVMe / SATA / eMMC** | `nvme-cli`, `hdparm`, `mmc-utils`, `blkdiscard` | Executes `nvme sanitize` (crypto/block erase), `nvme format`, `rtcwake` unfreeze + ATA `SECURITY ERASE`, and `mmc erase`. |
| **Raw Flash / Embedded** | `mtd-utils` (`flash_erase`, `nandwrite`, `ubiformat`) | Bypasses the FTL to issue direct `MEMERASE` ioctls on raw NAND/NOR and SPI flash devices. |
| **Firmware & Hardware IDs** | `fwupd`, `hwdata` (`pci.ids`, `usb.ids`, `oui.txt`) | Identifies enclosures, HBAs, and controllers; supports firmware updates/resets for bugged drives. |

---

## 4. Declarative Policy & Partitioning Engine
* **Sysfs-Based Classification:** Drives are classified via `/sys/block/` attributes (`transport`, `queue/rotational`, subsystem chain) rather than unreliable `/dev/sdX` naming.
* **Policy Execution (`source /var/policy/*`):**
  ```sh
  source /var/policy/*

  case "\${TYPE}" in
    nvme)
      # Prefer nvme sanitize (crypto/block) -> fallback to nvme format
      ;;
    ssd)
      # Check frozen state -> rtcwake unfreeze -> hdparm security-erase
      ;;
    hdd)
      # Single-pass PRNG/zero overwrite or multi-pass shred
      ;;
    usb_bridge)
      # Warn operator of bridge limitations -> fallback to physical block wipe
      ;;
    mtd)
      # Raw flash_erase via mtd-utils
      ;;
  esac
