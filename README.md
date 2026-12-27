<h1 align="center">GrubZilla – User Guide & Documentation</h1>



**GrubZilla** integrates Clonezilla directly into your system's GRUB bootloader, enabling single-click system backup and bare-metal restore operations directly from the boot menu.

While Clonezilla is an exceptionally reliable and powerful utility for disk imaging, its classic Text User Interface (TUI) can be overwhelming for everyday desktop users. GrubZilla bridges this gap by fully automating partition detection, unattended execution, and encrypted storage handling for Debian- and Ubuntu-based Linux distributions (with experimental Windows NTFS support).

---

<mark>**CRITICAL WARNING – DATA LOSS HAZARD**</mark>

Initializing a drive with GrubZilla **completely formats the selected target device**, creating a dedicated two-partition layout:

1. **2 GB FAT32** partition (Label: `CLONEZILLA`)
2. **Ext4 storage partition** utilizing remaining disk space (Label: `CLONEZILLA_DATA`)

*<mark>System drives are safeguarded against accidental formatting, but selecting the wrong external USB drive will result in permanent data loss.</mark> Verify drive identifiers carefully before proceeding.*

---




## 1. Initial Setup: Preparing the USB Storage Drive

1. Connect your target external USB drive (HDD, SSD, or high-capacity flash drive).

2. Launch **GrubZilla** from your desktop environment (`Menu -> Administration` in Linux Mint, or `System` in other distributions).

   

   <img src="img/image-20261101113151309.png" alt="image-20261101113151309" width="650" />

   

3. Select the primary **GrubZilla** option from the control panel to initialize the USB drive:

   * Select your target drive from the list (e.g., `sdb`, `sdc`).
   
 <p align="center">
  <img src="img/image-20261101113449050.png" alt="image-20261101113449050" width="300" />
</p>

   * Enter a descriptive name for your Linux system to display in the GRUB boot menu.

     
<p align="center">
  <img src="img/image-20261101113522646.png" alt="image-20261101113522646" width="300" />
</p>

​     

4. After formatting finishes, download the official **[Clonezilla Live ISO](https://clonezilla.org/downloads.php)**.

5. Copy the downloaded ISO file to the root of the **`CLONEZILLA`** (FAT32) partition and rename it strictly to:

   ```text
   /clonezilla.iso
   ```

> **Note:** If partitions fail to mount immediately after formatting, simply disconnect and reconnect the USB drive.

GrubZilla will automatically update your local GRUB configuration and store a backup copy of your original `/etc/grub.d/40_custom` in your home directory.

## 2. Multi-Boot Environments: Configuring Additional Systems

To add backup entries for secondary Linux installations residing on the same computer:

1. Boot into the secondary Linux distribution and connect the prepared GrubZilla USB drive.

2. Run the configuration tool:

   - **Via Terminal:**

     ```
     sudo bash /media/$USER/CLONEZILLA_DATA/grubzilla-scripts/configurator_OS.sh
     ```

   - **Via GUI Helper:** Launch the graphical helper script `configuratorOS-click-terminal`.

3. Specify a menu label for this OS. The script generates a configuration fragment on the FAT32 partition (`/system_name_id_grub_menu.txt`).

4. Repeat this procedure for each installed Linux system.

### Applying Menu Entries

> **IMPORTANT:** <mark>GRUB updates must be managed strictly from your **primary OS**</mark> (the system controlling the main MBR/EFI bootloader). Updating GRUB across multiple installations simultaneously will desynchronize boot configurations.

Return to your primary Linux OS, connect the USB drive, and trigger an update via:

- **GRUB Updater** from the GrubZilla control panel, or

- Running the updater directly in a terminal:

  ```
  sudo /usr/share/grubzilla/grubzilla-scripts/updater_GRUB.sh
  ```
  After updating GRUB and rebooting the system, additional entries should appear in
the GRUB menu. :

<p align="center">
  <img src="img/6.jpg" alt="6.jpg" width="600" />
</p>

## 3. Windows Support (Dual-Boot Environments)

GrubZilla automatically detects existing Windows NTFS installations (verifying partition structure and `System32` presence) and generates corresponding automated backup and restore menu entries.

- **Requirement:** The Windows system volume must **not** be encrypted with BitLocker or suspended in Windows Fast Startup / Hibernation mode.

## 4. Hardware Safety & Partition Boundaries

- **UUID Partition Binding:** Modern Linux kernels identify block devices non-deterministically during boot. To prevent destructive misalignments across varying drive layouts, GrubZilla binds partition operations strictly to unique **filesystem UUIDs** rather than static device identifiers like `/dev/sda` or `/dev/nvme0n1`.
- **System Scope:** GrubZilla images **only the system root partition (`/`)**. If your installation utilizes dedicated, isolated partitions or secondary drives for `/home` or personal data containers, they are **excluded** from the automated system image.

## 5. Restoration & Image Version Management

- **Default Restore Behavior:** Selecting a Restore entry from GRUB automatically rolls back your system using the **most recent** image archive located on the USB storage drive.
- **Selecting Specific Archives:** To restore an earlier point-in-time image, use the **Backup Selection** tool within the GrubZilla utility suite. This generates a dedicated GRUB entry for that specific archive.
<p align="center">
  <img src="img/4.png" alt="4.png" width="300" />
</p>

- **Manual Override:** Selecting `CloneZilla - Standard TUI (EN)` from the boot menu drops into Clonezilla's native interface for unrestricted manual operations.

## 6. Backup Encryption (gocryptfs)

GrubZilla integrates on-the-fly encryption utilizing modern `gocryptfs` containers within Clonezilla:

<p align="center">
  <img src="img/image-20261101113901337.png" alt="image-20261101113901337" width="350" />
</p>

- **Mode: Manual** (Manually in the terminal) Encrypts the backup while requiring manual password entry directly in the Clonezilla terminal during backup and restore phases. This setting **persists permanently** across reboots until manually disabled in GrubZilla settings.

- **Mode: Automatic** (Unsupervised / for convenience): Configured by specifying an encryption password beforehand inside the GrubZilla interface. Enables completely silent, unattended execution without user intervention at boot.

  *Security Precaution:* The temporary configuration containing the active passphrase is **permanently destroyed via `shred`** immediately upon completion of the imaging run.
  
  
<p align="center">
  <img src="img/image-20261101114010809.png" alt="image-20261101114010809.png" width="350" />
</p>



## 7. Managing multiple disks

If your USB drive becomes full and you do not wish to delete the saved backups, simply connect an additional USB storage device, follow all the steps described in this tutorial/guide, and alternate between the drives using the following option:

- Launch the tool **Remover** **GRUB**, to remove old entries from the local GRUB boot configuration without uninstalling the program's core packages.
- Run the **Verifier** **USB** program to detect device incompatibilities and automatically synchronize UUID configurations when switching between multiple backup drives.



### **8. Recovering files from backups**

**GrubZilla** also includes an option to browse and recover files from system backups (though this is limited to uncompressed CloneZilla images, which may be encrypted using gocryptfs). We have the option to choose a path: **USB** / **another location**. The files are read-only; you may copy them to your own drive, but you cannot modify the content of the copies (for security reasons). If the backup was encrypted, we must also provide the password.

<p align="center">
  <img src="img/Zrzut ekranu z 2026-12-11 18-21-59.png" alt="Zrzut ekranu z 2026-12-11 18-21-59" width="600" />
</p>


###  **9.  Backup compression / decompression** 

Since **GrubZilla** has compression (-z9p) enabled by default to save disk space, an option labeled "**Compression**" has been added to the menu - specifically to address the aforementioned need **for file recovery** - offering two choices:

**1** - enable / disable -  backup compression 

**2** – Decompress an existing backup 

Here, you can choose the destination path for saving the decompressed image; note that when using a USB drive, all copies are saved to a partition named CLONEZILLA_DATA, within a folder called : **DECOMPRESSED**.

<p align="center">
  <img src="img/Zrzut ekranu z 2026-12-06 16-52-41.png" alt="Zrzut ekranu z 2026-12-06 16-52-41" width="350" />
</p>




### 10. **Bootable USB** (Failure of the GRUB bootloader and its menu)



Since it is possible that, in addition to an operating system failure, you might also be unable to launch the GRUB bootloader and its menu, a "**Bootable USB**" option has been added to the GrubZilla menu. This allows you to make your USB drive bootable. **Please note:** this option will only work correctly if you have first run the "**Updater GRUB**" utility, which creates a file named **grubzilla_full_config.txt** containing the full configuration of your system's GRUB menu (including settings from the `40_custom` file) on the **CLONEZILLA** (FAT32) partition.

Should such a situation occur—where the GRUB menu fails to load—you can boot your computer from this USB drive. Simply restart your computer, press the key that opens the boot menu (e.g., F12, F11, or Esc), and select your USB drive from the list. This will launch the backup GRUB bootloader and the menu that you previously installed onto the USB drive.

Appearance of the emergency GRUB menu:



<p align="center">
  <img src="img/777.jpg" width="50%" />
</p>


**Other:**

If administrative scripts are run directly in the terminal, you should check the permissions required to execute them, for example:

```
sudo chmod +x /usr/share/grubzilla/grubzilla-scripts/updater_GRUB.sh
```

> **FINAL BOOT REQUIREMENT**
>
> For Clonezilla images to execute unattended from the bootloader, your <mark>**GrubZilla USB storage drive MUST be connected before system power-on** (prior to the GRUB screen displaying).</mark>



PS:
I performed several tests backing up a Linux Mint system to an external USB drive—an enclosure containing a standard 512GB Samsung laptop SSD, supporting the **USB-C 3.2** standard (**10 Gbps**).
Partition size: **96 GB** / Used space: **60 GB** / Free space: **36 GB**. Saving the system backup took just 2.5 minutes.
