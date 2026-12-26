# SoloBSD-live

Build scripts for the SoloBSD live ISO, based on FreeBSD 15.

The image boots from a compressed, read-only root filesystem with a writable layer on top (`gunion` over a swap-backed disk). Changes made in the live session are lost on reboot.

## Status

| Component | Status |
|---|---|
| XFCE on amd64, UEFI (QEMU/KVM) | Boots to the desktop |
| Legacy BIOS boot | Boots to the desktop |
| Installer (`furybsd-install`) | Not verified |
| GNOME, KDE, MATE, Lumina, Fluxbox | Not verified |

## Build requirements

* A FreeBSD 15 (amd64) host, using the release you want the ISO to be based on
* Root access
* The `zip` package
* At least 50 GB of free disk space (recommended)
* An Internet connection, to download the base system and packages

## Building

```sh
git clone https://github.com/SoloBSD/SoloBSD-live.git
cd SoloBSD-live
pkg install -y zip
./build.sh xfce > build.log 2>&1; echo "exit=$?"
```

Run the commands as root. The desktop defaults to `xfce`. The other options are `gnome`, `kde`, `mate`, `lumina` and `fluxbox`.

The ISO and its checksum are written to `/usr/local/solobsd/iso/`, for example `xfce-SoloBSD-15.2-amd64.iso`.

Each build removes the working files of the previous one. Downloaded files are cached under `/usr/local/solobsd/amd64/cache/`.

## Writing to a USB stick

**This erases the whole target device.** Check the device name first with `geom disk list`.

```sh
dd if=/usr/local/solobsd/iso/xfce-SoloBSD-15.2-amd64.iso of=/dev/daX bs=4m status=progress conv=sync
```

## Live session

The `solobsd` user logs in automatically. It has a **blank password** and passwordless `sudo`, so don't expose a live session to untrusted networks or users.

The installer removes this user and the passwordless `sudo` and `doas` rules.

## Customizing

| Path | Contents |
|---|---|
| `settings/packages.common-15` | Packages for every desktop |
| `settings/packages.<desktop>` | Packages for one desktop |
| `settings/rc.conf.common`, `settings/rc.conf.<desktop>` | Services and system settings |
| `settings/overlays.common`, `settings/overlays.<desktop>` | Which overlays to include |
| `overlays/uzip/` | Files added to the live system |
| `overlays/boot/` | Bootloader settings and the live `init_script` |

One package missing from the FreeBSD repositories stops the build. To check the list before building:

```sh
pkg update
cat settings/packages.common-15 settings/packages.xfce | sed 's/#.*//' | awk 'NF{print $1}' | sort -u |
while read p; do
  pkg rquery %n "${p##*/}" >/dev/null || echo "MISSING: $p"
done
```

This checks the build host's repositories, which may differ from those used inside the image.

## Troubleshooting

To see the boot messages from `init_script`, make sure `overlays/boot/boot/loader.conf` contains:

```
boot_serial="NO"
boot_multicons="YES"
```

If the script fails, it prints a line starting with `init_script:` and opens a shell.

## Credits and license

SoloBSD-live derives from the FuryBSD live CD builder and includes work from helloSystem and NomadBSD (`initgfx`). See [LICENSE](LICENSE).
