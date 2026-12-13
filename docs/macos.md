# macOS Setup

Docker Desktop on macOS cannot pass USB devices into Linux containers. The workaround: keep using Docker for all build steps, but run device-facing tools (`uuu`, `fastboot`, `dd`) natively on the host.

## One-time host setup

### 1. Install Docker Desktop

Download and install: https://www.docker.com/products/docker-desktop/

### 2. Install native device tools

```sh
brew install libusb
```

Download macOS builds:
- **uuu**: https://github.com/nxp-imx/mfgtools/releases (look for macOS binary)
- **fastboot**: https://developer.android.com/studio/releases/platform-tools (macOS build)

Add them to your PATH or use full paths.

## What stays the same

All build steps are unchanged — run them in Docker exactly as the README documents:

```sh
docker build . -t lulumirror
docker run --privileged -ti --rm -v "$PWD:/code" -v /dev:/dev lulumirror
```

Inside the container, run all build scripts as documented:
- `sh /code/scripts/download-lemonade-release.sh`
- `python3 /code/scripts/extract-boot-components.py`
- `sh /code/scripts/build-uboot-baseline.sh backup-ums-direct`
- `sh /code/scripts/build-shim-experimental.sh`
- `sh /code/scripts/package-shim-experimental.sh`

## What changes: device-facing steps

The following steps require **native host tools** instead of running inside the container.

### Download-mode boot (uuu)

Instead of running `uuu` inside the privileged container, run it natively:

```sh
uuu SDP: boot -f "$PWD/reference-images/spl_0-60k.img"
sleep 5
uuu SDPV: write -f "$PWD/build/extracted-boot-components/atf.bin" -addr 0x00920000
uuu SDPV: write -f "$PWD/build/extracted-boot-components/tee.bin" -addr 0xbe000000
uuu SDPV: write -f "$PWD/build/uboot-nxp/u-boot.bin" -addr 0x40200000
uuu SDPV: write -f "$PWD/build/extracted-boot-components/fdt.dtb" -addr 0x43000000
uuu SDPV: write -f "$PWD/build/shim-package/shim.imx" -addr 0x40000000
uuu -t 20 SDPV: jump -addr 0x40000000
sleep 5
```

### Find the MIRROR disk

Linux uses `/sys/block`; macOS uses `diskutil`:

```sh
diskutil list
```

Look for the USB disk (often `/dev/disk4` or similar). Note the disk number.

### Unmount before raw writes

macOS auto-mounts USB disks. Unmount before raw access:

```sh
diskutil unmountDisk /dev/diskN
```

Replace `N` with your disk number.

### Backup

When backing up, use this command

```sh
dd if=/dev/rdiskN of="$PWD/build/mirror-backup/disk.img" bs=4194304 status=progress
```

### Write boot commands

The `dd` syntax is similar, but use `rdisk` and ensure the disk is unmounted:

```sh
dd if="$PWD/build/set-lemonade-boot.bin" of=/dev/rdiskN bs=4096 seek=1024 count=1 conv=notrunc
sync
```

### Flash Lemonade

Run the upstream installer natively. It's pure Python (standard library only) and works on macOS as-is; pass the **`rdisk`** device:

```sh
sudo sh "$PWD/build/lemonademirror-v1.0-kernel-6.18.60/flash-mirror.sh" /dev/rdiskN
```

Replace `N` with your disk number from `diskutil list`. The tool refuses anything that isn't a Mirror V1.1, backs up `boot_b` first, and verifies both written regions by read-back hash. It prompts for settings interactively, or accept a `--settings KEY=value` file and `--yes-i-have-a-backup` to run non-interactively.

## Troubleshooting

- **`dd` permission denied** — macOS may require `sudo` for raw disk access: `sudo dd ...`
- **Disk re-mounted automatically** — use `diskutil unmountDisk force /dev/diskN` if it keeps re-appearing.

## Summary

| Step | macOS approach |
|------|----------------|
| Build tools | Docker (unchanged) |
| `uuu` download-mode boot | Native host `uuu` |
| Find disk | `diskutil list` |
| Unmount disk | `diskutil unmountDisk /dev/diskN` |
| Backup/raw writes | `dd` with `/dev/rdiskN` |
| Flash | Native `flash-mirror.sh` |

The macOS divergence is limited to device-facing steps. Build steps, scripts, and documentation remain identical.
