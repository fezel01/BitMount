# BitMount - Mount BitLocker Drives in Linux

A portable command-line utility for unlocking and mounting BitLocker drives/volumes on Linux.

## Features

- Automatically detects BitLocker partitions (no hardcoded `/dev/sdX` paths).
- Unlocks and mounts a selected BitLocker volume.
- Unmounts and locks an unlocked BitLocker volume.
- Automatically selects the drive when only one is detected.
- Offers a numbered selection when multiple drives are detected.
- Uses UDisks2 and PolicyKit for authentication.
- Distributed as an AppImage.

## Instructions

Requirements:

- OS: Linux (x86/64bit).
- UDisks2: Required for disk operations.
- PolicyKit: Authentication agent required.
- udisksctl: UDisks2 command-line utility.
- util-linux: Provides lsblk and findmnt.
- Terminal emulator: Required when launching through a graphical file manager (Thunar, etc.).

### Step 1. Debian / Ubuntu

Install the required packages:

"sudo apt update"
"sudo apt install udisks2 util-linux polkitd"

For XFCE users who want the graphical launcher to open a terminal and the mounted drive in Thunar:

"sudo apt install xfce4-terminal thunar"

Optional desktop notifications:

"sudo apt install libnotify-bin"

### Step 2. Arch Linux / CachyOS

Install the required packages:

"sudo pacman -Syu"
"sudo pacman -S udisks2 util-linux polkit"

For XFCE users:

"sudo pacman -S xfce4-terminal thunar"

Optional desktop notifications:

"sudo pacman -S libnotify"

### Step 3. Verify Dependencies

Check whether UDisks2 is available:

"udisksctl status"

Check the required system utilities:

"command -v udisksctl lsblk awk grep sed findmnt"

Make sure your desktop environment has a running PolicyKit authentication agent so you can authorize drive unlock and lock operations.

### Step 4. Run BitMount

Double click the "BitMount-Linux-x86_64.appimage" to launch.
Mounting the BitLocker drive:
<img width="819" height="526" alt="Screenshot 2026-12-16 18 36 48" src="https://github.com/user-attachments/assets/a71e0804-ff93-4f19-88b7-adc532aaffe4" />
1. Type "1" and hit enter to detect and mount the BitLocker drive.
2. Enter the BitLocker passphrase.
3. Enter the root password for authentication to unlock the encrypted drive.
4. Enter the root password again to mount the encrypted drive.
3. Type "2" and hit enter to lock and unmount the BitLocker drive.

Important: Run BitMount as your normal desktop user. Do not launch it using sudo, because UDisks2 uses PolicyKit to authenticate disk operations.

## Note: what the AppImage does and does not bundle

This AppImage packages BitMount itself. It does **not** bundle or replace the system storage/security services. The host Linux system must provide:

- UDisks2 (`udisksctl`) and a running UDisks2 service
- PolicyKit authentication agent
- `lsblk` and `findmnt` (normally provided by util-linux)

The AppImage does not include `dislocker`; native UDisks2 BitLocker support is used. Your Linux distribution must support unlocking BitLocker through UDisks2.

## Security notes

- The application does not store, log, or transmit BitLocker passwords.
- Password prompts are provided by UDisks2/PolicyKit.
- Review the source before running it. Unlocking and locking volumes changes system storage state.
- Do not run the AppImage with `sudo`; run it as your normal desktop user.

## License

MIT. See `LICENSE`.
