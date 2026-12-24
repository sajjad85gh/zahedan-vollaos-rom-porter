# VollaOS (Quintus) for Daria Bond I

**English** | [فارسی](https://www.google.com/search?q=README.fa.md)

An unofficial, fully automated port of **Volla OS** to the **Daria Bond I** (`zahedan`), with native **Volla Multi-Boot (ABM)** support enabled via the Volla Quintus `lk` bootloader.

> [!WARNING]
> This ROM is built automatically and is **unofficial**. It can brick your device. Flash at your own risk and back up your important partitions first:
> ```bash
> su -c 'for partition in nvcfg nvdata nvram persist proinfo protect1 protect2; do
>     dd if=/dev/block/by-name/$partition of=/sdcard/${partition}.img
> done'
> ```

> [!CAUTION]
> **NEVER relock the bootloader** while using Volla's `lk` on Daria Bond I, and **never flash `preloader` from Volla Quintus**. Hardware Secure Boot (`hw sbc`) is enabled on Daria Bond I; relocking the bootloader or flashing a foreign `preloader` will brick the device.

## Requirements

- Daria Bond I with an **unlocked bootloader**
- **7-Zip** on your PC
- A good USB cable

## Download & extract

1. Download **all** `volla-algiz-stable.7z.*` parts from the latest release into **one folder**.
2. Extract **only the first part** (`.001`), the rest are picked up automatically:
   - **Windows:** right-click `volla-algiz-stable.7z.001` → *7-Zip* → *Extract Here*
   - **Linux/Mac:** `7z x volla-algiz-stable.7z.001`

After extraction, all partition images live inside the **`OS/`** folder, while the flash scripts sit right next to **`OS/`** and **`platform-tools/`**.

## Flashing guide (VollaOS)

Reboot the phone to the bootloader first: `adb reboot bootloader`, or power off and hold *Volume Down + Power*.

### Windows

Nothing to install: the latest `platform-tools` is bundled in the `platform-tools` folder.

1. Open the extracted folder (keep the `OS` and `platform-tools` folders next to the scripts).
2. Double-click **`flash_all.bat`**.
3. Type `YES` and press Enter.
4. Wait until it says **DONE**. The script wipes `frp`, sets Slot A active, and reboots the phone to recovery by itself.

### Linux / Mac

1. Install `fastboot`:
   - Debian/Ubuntu: `sudo apt install fastboot`
   - Arch: `sudo pacman -S android-tools`
   - Or place Google's [platform-tools](https://www.google.com/search?q=https%3A%2F%2Fdeveloper.android.com%2Ftools%2Freleases%2Fplatform-tools) folder next to the script as `platform-tools/`.
2. Open a terminal in the extracted folder and run:
   ```bash
   bash flash_all.sh
   ```
3. Type `YES` and press Enter.
4. Wait until it says **DONE**.

If the phone is not detected on Linux, install `android-udev-rules` (or run with `sudo`).

### Manual flashing

The exact same commands (pointing to `OS/*.img`), in the same intentional order, are in `commands.txt`.

## Multi-Boot (Volla ABM)

Native **Volla Multi-Boot (ABM)** is enabled out of the box using the Volla Quintus `lk` bootloader (`DroidBoot`). You can install and manage secondary operating systems (such as Ubuntu Touch) directly from the built-in **Multi-Boot / Boot Manager** inside VollaOS without manual GPT partitioning.
