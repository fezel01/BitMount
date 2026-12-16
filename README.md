# BitMount

A portable Linux command-line utility for unlocking, mounting, unmounting, and locking BitLocker volumes through **UDisks2**.

## Features

- Automatically detects BitLocker partitions (no hardcoded `/dev/sdX` paths).
- Unlocks and mounts a selected BitLocker volume.
- Unmounts and locks an unlocked BitLocker volume.
- Automatically selects the drive when only one is detected.
- Offers a numbered selection when multiple drives are detected.
- Uses UDisks2 and PolicyKit for authentication.
- Distributed as an AppImage.

## Important: what the AppImage does and does not bundle

This AppImage packages BitLocker Manager itself. It does **not** bundle or replace the system storage/security services. The host Linux system must provide:

- UDisks2 (`udisksctl`) and a running UDisks2 service
- PolicyKit authentication agent
- `lsblk` and `findmnt` (normally provided by util-linux)
- `notify-send` (optional)
- `thunar` (optional; used to open the mounted folder)

The AppImage does not include `dislocker`; native UDisks2 BitLocker support is used. Your distribution must support unlocking BitLocker through UDisks2.

## Run

Make the downloaded file executable, then run it:

```bash
chmod +x BitLocker-Manager-x86_64.AppImage
./BitLocker-Manager-x86_64.AppImage
```

The application opens a terminal menu. Choose Unlock or Lock. Authentication, when required, is handled by UDisks2/PolicyKit.

You can also run the packaged scripts directly:

```bash
./BitLocker-Manager-x86_64.AppImage unlock
./BitLocker-Manager-x86_64.AppImage lock
```

## Build locally (Debian 13 / x86_64)

Install build prerequisites:

```bash
sudo apt update
sudo apt install bash coreutils util-linux desktop-file-utils curl
```

Build:

```bash
chmod +x build.sh
./build.sh
```

The script downloads the official AppImage `appimagetool` and creates `dist/BitLocker-Manager-x86_64.AppImage`.

Official AppImage packaging documentation:
- https://docs.appimage.org/packaging-guide/manual.html
- https://github.com/AppImage/appimagetool

## GitHub Actions release

Push a version tag such as `v1.0.0`. GitHub Actions will build the x86_64 AppImage and attach it to a GitHub Release.

```bash
git tag v1.0.0
git push origin v1.0.0
```

## Security notes

- The application does not store, log, or transmit BitLocker passwords.
- Password prompts are provided by UDisks2/PolicyKit.
- Review the source before running it. Unlocking and locking volumes changes system storage state.
- Do not run the AppImage with `sudo`; run it as your normal desktop user.

## License

MIT. See `LICENSE`.
