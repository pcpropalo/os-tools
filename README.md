## os-tools

os-tools packs the Arch-based system you are running into one squashfs
file. The file is the whole root filesystem — applications, settings,
users — compressed and kept next to the script. A small unified kernel
image (`.efi`) boots it. Together they behave like an ordinary system,
with one difference: the image is mounted read-only and never changes.
Everything done during a session lives in RAM and disappears at reboot,
unless it is written into a new image or redirected to the optional
`changes=` directory.

The image is made from the running system, not from a package list or a
recipe. What is installed and configured at build time is what boots
later. That makes the same file both the operating system and its
backup: copy the image, with its `.efi`, to another disk or machine,
rename it, keep several versions — each copy boots a complete system.
Nothing has to be installed on the target, and no separate backup
procedure is involved.

A collection of systems is therefore just a collection of files. A base
system, a work profile, a separate machine for someone else, a
throwaway build for risky experiments — they can share one partition,
sit in one directory or many, and carry any names. Moving a variant to
another partition means copying two files and editing one boot entry.
Restoring it means unpacking the image into the root of a partition.
Neither takes an installer or more than a few minutes.

> Status **Alpha** (v26.12-alpha). Menu items, file names and CLI flags
> may still change. Tested on Arch-based Linux. Distributions that produce
> their initramfs with `mkinitcpio` or `dracut` (Void-based, openSUSE,
> Ubuntu 25.10 and later, for example) can also be packed; the
> package-update and cleanup menu items remain Arch-specific.

#### Demo
![screenshot](demo/os-tools.png)

#### Why and for whom

The usual reasons to use os-tools:

- **A system that tolerates experiments.** The running OS is read-only.
  You can log in as root, install, remove, misconfigure and try things;
  a reboot returns to the state of the image. There are no snapshots to
  manage and no half-finished upgrade to repair.
- **A backup that is also a bootable system.** The image is not an
  archive of selected files that has to be restored onto a fresh
  installation. It boots as is. Keeping a previous image is the
  rollback; copying it to another disk is the backup.
- **Several systems without several installations.** One partition can
  hold a clean base, a tuned working environment and a separate profile
  for another person. Each is a pair of files and a boot entry; they do
  not interfere.
- **A customized live system.** Boot a distribution's live image,
  configure it to taste, pack it with os-tools, and boot the result from
  then on. The distribution never has to be installed.
- **A test bench for the whole OS.** The test build (`test.sfs`) sits
  next to the main image. Changes can be tried, booted and discarded
  without touching the system that works.
- **Less maintenance.** The base image is rebuilt only when its contents
  should change. Between rebuilds there is nothing to patch in the
  image: the running system is already a copy of the file on disk.

It is a poor fit for someone who keeps documents, downloads and media
inside the home directory: those files would live in RAM and inflate
the image. The intended style is system separate from data — the OS and
its settings in the image, personal data on ordinary partitions mounted
when needed. A machine with 8 GB of RAM or more is comfortable; 4 GB is
tight for a large update.

#### Live systems as a base

The source does not have to be an installed system. Boot a
distribution's live ISO, bring it to the state you want — locale,
desktop, drivers, packages, settings — put os-tools on a mounted
`ext4`, `btrfs` or `xfs` partition with room for the image, and run it.
The image captures the live root as it is at that moment. The result
boots without the ISO, the installer, or an installation step; the
original ISO and the live medium are left untouched.

This is also a way to prepare a customized live system for someone
else: configure it once, build an image, and hand over the `.sfs` and
`.efi` pair with a boot entry. The recipient boots the system you
configured, not a fresh installation. On a foreign live system, install
the build dependencies first — and note that a live system has to use
`mkinitcpio` or `dracut` for its initramfs; the Arch-specific package
and cleanup menu items do not apply there.

#### What is in the image

The squashfs contains the root filesystem of the running system:
everything installed in `/usr`, `/etc`, `/home`, `/var` and the rest,
with owners, permissions and extended attributes. Virtual filesystems
and in-memory mounts (`/dev`, `/proc`, `/sys`, `/run`, and `/tmp` when
it is a tmpfs) are not included. Neither are filesystems mounted
separately under the root — a separate `/home`, `/boot` or `/var`, a
data disk, a network share — the build copies the root filesystem
itself, not its submounts.

The unified kernel image contains the kernel of the running system, an
initramfs built for this layout, and the microcode available at build
time. It is generated with the `autodetect` hook disabled (`mkinitcpio`)
or in non-hostonly mode (`dracut`), so it does not depend on the
hardware of the machine that produced it. Booting it on another UEFI
machine is intended to work, as long as the image and the partition
around it are reachable; hardware support still depends on the kernel
and the modules included at build time. When booting an image directly,
the bootloader is not part of it: it stays on its own partition and
chainloads the `.efi` file.

At boot the initramfs finds the partition named in `root=`,
loop-mounts the `.sfs` read-only, and puts an overlayfs on top. By
default the upper layer is a tmpfs; with `changes=` it is a directory
on the same partition. The image itself is never written to by the
running system.

#### Requirements

- Root privileges. The script checks and refuses to run otherwise.
- A data partition with `ext4`, `btrfs` or `xfs`, mounted outside the
  root of the running system, with at least 15 GB free for a build
  (more for a large system). The script cannot image the root it is
  running from.
- `squashfs-tools`, `mkinitcpio` or `dracut`, `binutils`, `util-linux`.
- A UEFI bootloader that can chainload an `.efi` file — grub, for
  example. The boot entry is added by hand; the script prints a ready
  template.
- Optional: `pikaur` for AUR updates as root, `bleachbit` for the
  cleanup step.

The menu's package update installs the missing build and filesystem
tools (`squashfs-tools`, `mkinitcpio`, `binutils`, `systemd`,
`btrfs-progs`, `exfatprogs`, `e2fsprogs`, `f2fs-tools`, `dosfstools`,
`ntfs-3g`, `xfsprogs`), so images can be built and mounted with the
usual filesystems present.

#### Run

Put the script on the data partition, in a directory of any name, and
start it as root:

```shell
cd /mnt/data/os-dir
curl -O https://raw.githubusercontent.com/pcpropalo/os-tools/main/os-tools
chmod +x os-tools
sudo ./os-tools
```

With no arguments the interactive menu opens. The images are created in
the directory where the script file itself is located, not in the
current working directory. That directory can be renamed or moved
later, and the image files can be moved or renamed too.

#### First build and first boot

On a system that has never been packed, use menu item 4, *Test build*.
It writes `test.sfs` and `test.efi` and prints a boot entry for the
running directory, partition label and UUID. Add that entry to the
bootloader, reboot into the test system, and check that hardware,
network, desktop and applications behave. When satisfied, run item 3,
*Rebuild the OS*, from that booted test system to produce the main
`OS.sfs` and `OS.efi`. The test image can be kept as a second profile or
deleted.

A rebuild from an ordinary, unpacked system is possible — item 3 asks
for an explicit `yes` — but a test build first is the safer route: the
image can be booted before it replaces anything.

The boot entry is not automated on purpose. The exact path, partition
label and bootloader layout differ from machine to machine, and a wrong
entry is easy to create and hard to notice. The template below is
printed by the script whenever a new image appears — on the first build
of a variant and on every test build — with the real values
substituted:

```
menuentry 'OS from OS.sfs' {
  search --set -f /Dir/OS.efi
  chainloader /Dir/OS.efi root=LABEL='your_label' rw sfs=/Dir/OS.sfs
}
```

What the lines mean:

- `search --set -f /Dir/OS.efi` finds the partition that holds the
  kernel image and makes it the current root for the following
  commands.
- `/Dir/` is the path from the root of that partition, not from the
  mount point. If the script sits at `/mnt/data/os-dir`, the path is
  `/os-dir`; if it sits at the root of the partition, it is `/`.
- `chainloader` starts the unified kernel image.
- `root=LABEL='your_label'` names the same partition. A unique label is
  easier to read; `root=UUID=...` is equally valid and survives label
  changes. The command
  `lsblk -f -o model,path,label,uuid,fstype` shows the available
  values.
- `rw` mounts that partition writable and visible in the booted system.
- `sfs=/Dir/OS.sfs` is the image to mount, again relative to the
  partition root.

Add the entry to `/boot/grub/grub.cfg` (usually on the EFI partition),
or to `/etc/grub.d/40_custom` and regenerate the configuration in the
usual way. After the first or a test build, the script leaves the
terminal open and warns not to close it or reboot until the entry is in
place: without it the newly built image cannot be booted.

For the previous version there is a matching pair, `archive.sfs` and
`archive.efi`. An entry for it is useful before the first rebuild:

```
menuentry 'OS from archive.sfs' {
  search --set -f /Dir/archive.efi
  chainloader /Dir/archive.efi root=LABEL='your_label' rw sfs=/Dir/archive.sfs
}
```

Images other than the reserved `OS`, `test` and `archive` can have any
names and extensions, and can live in the same directory or in
different ones. Each needs its own entry with the correct `sfs=` path.

#### Moving, renaming, restoring

Moving an image to another directory or partition is a copy of the
`.sfs` and `.efi` pair plus an edit of the two paths in its boot entry.
Nothing is installed, and the image does not care where it lives, as
long as the bootloader can read the partition. After moving the script
itself, rebuild once from the new place: the desktop entries it creates
point to the script's absolute path.

Names and locations are free. Apart from the three names the script
reserves for rollback, an image can be called `work`, `2026-06`,
`clean` or anything else; a directory can hold one pair or a dozen. The
files are independent and do not share state, so a single partition is a
good home for a whole collection. The only requirement is that each
boot entry points to the right `.efi` and `.sfs`.

Restoring works in the other direction. Unpack an image into the root of
a partition (`unsquashfs -d /mnt/target image.sfs`), set up the
bootloader for that system as usual, and boot it as an ordinary
installation. The image is a complete root filesystem, not a partial
backup; `/etc/fstab`, the bootloader and the initramfs have to name the
target partition, just as after any disk change.

#### The menu

- **1 — Update packages.** Runs `pacman -Syyu`, or `pikaur -Syyu` when
  pikaur is installed, checks the keyring and suggests a repair on
  signature errors, installs the build dependencies and filesystem
  tools, and removes orphan packages. Arch only.
- **2 — Remove unnecessary files.** Offers to delete the unpacked
  system's initramfs if it will never be booted that way, runs
  BleachBit with its saved preset when available, and clears the pacman
  cache. A smaller image boots faster and leaves more room in RAM.
- **3 — Rebuild the OS.** Compresses the running system into a new
  `OS.sfs` + `OS.efi`. The previous pair is kept as `archive.sfs` +
  `archive.efi`. Intended to be run from a system already booted from
  an image; from an unpacked system it asks for confirmation.
- **4 — Test build.** Same compression, but writes `test.sfs` +
  `test.efi` and leaves the main image alone. The first build of a new
  system, and the safe way to try changes.
- **5 — os-tools readme.** The built-in help, including the current
  paths, labels and boot templates.
- **0 — Exit.**

During a build the script syncs the disks, bind-mounts `/`, and
compresses it. The system should not be used, changed or updated while
this runs; the result would be a snapshot of a moving target. A build
takes a few minutes.

#### Rebuild, archive, rollback

`OS.sfs` hides a simple rule: a rebuild never overwrites the working
image in place. It builds under temporary names, verifies that the
result is readable, and only then moves it into place; the old file
stays as `archive.sfs`. A failed build leaves the working image
untouched.

`archive.sfs` is the previous version, not a snapshot history. To roll
back, boot it through its own entry, or rename `archive.sfs` and
`archive.efi` over `OS.sfs` and `OS.efi`. Only one previous version is
kept; if more are needed, copy the image elsewhere under any name and
add an entry for it.

Rebuilding while booted from `archive.sfs` or `test.sfs` is treated
specially: the result would become the main `OS.sfs`, and after booting
from the archive the current `OS.sfs` would become the new archive,
losing the copy that was booted. The script explains the trade-off and
asks for an explicit `yes`. Rebuilding from a system booted by other
means also triggers warnings; a test build is the recommended way to
move forward there.

#### Changes on disk: `changes=`

By default all changes live in RAM until reboot. For two situations the
script offers a disk-backed upper layer:

- a long initial setup that spans reboots, when settings and packages
  should accumulate;
- a large update or installation that does not fit in RAM.

Add `changes=/Dir` to the boot entry, next to `sfs=` — the directory
part of the `sfs=` path, without the mount point. The initramfs then
keeps the overlay's upper and work directories in `/Dir/changes` on the
image's partition. The image stays read-only; only the changes
directory is written.

Then the rules matter:

- After rebuilding the OS with `changes=` still in the entry, remove or
  comment the parameter, reboot into the new image, and only then delete
  `/Dir/changes`. Otherwise old settings and files are overlaid onto a
  newer system and versions collide.
- Reusing `changes=` is safe only without a gap — for example, across
  several reboots during one setup session. It is not a general
  persistence feature and not a substitute for a normal home directory.
- If an update fails for lack of space and the system booted without
  `changes=`, the update menu can create a temporary 4 GB swap file on
  the images partition (not on xfs, which does not support swap files)
  or point to `changes=` instead.

#### Helpers

The same script works as a small squashfs toolkit. The helpers run
outside Arch as well, but follow the same launch rules: root, and the
script on an `ext4`, `btrfs` or `xfs` partition outside the running
root, with `squashfs-tools` installed.

```shell
sudo ./os-tools -s /path/dir          # pack a directory into dir.sfs
sudo ./os-tools -d /path/file.sfs     # extract into a directory next to it
sudo ./os-tools -l /path/file.sfs     # mount read-only; repeat to unmount
sudo ./os-tools -r /path/file.sfs     # extract into / for this session
sudo ./os-tools -i                    # boot parameters, paths, free space
sudo ./os-tools -h                    # help
```

- `-s` refuses to overwrite an existing archive and excludes a few
  volatile files (`/var/lib/upower`, `/var/lib/logrotate.status`,
  temporary `OS-*` entries).
- `-d` extracts next to the archive into a directory named after it,
  and refuses if that directory exists.
- `-l` mounts the image read-only into a same-named directory; running
  it again unmounts and removes the directory. It will not touch a
  mount point that is not squashfs.
- `-r` unpacks an image into `/` until reboot. It is meant for a bulky,
  rarely used application packed by the same person, not for system
  updates: libraries in an old image may not match a rolling system,
  and a rebuild with such files attached captures them into the new
  image. Use with thought.
- `-i` prints the boot parameters, the current `sfs=` and `changes=`,
  the partition label, UUID and filesystem, free space, and the images
  in the launch directory with their sizes.

One copy of the script can run at a time; a second instance exits. The
image helpers are available from the command line and, after a build
started from a graphical session, through desktop entries.

#### Desktop integration

After a build or test build, if a graphical session is present, the
script creates entries in the root user's `~/.local/share/applications`:

- `os-tools` for the menu;
- `dir2squashfs` in the context menu of a directory;
- `squashfs2dir`, `squashfs2loop` and `squashfs2root` in the context
  menu of a `.squashfs` file.

They work while the partition with the script is mounted. If the
partition is not mounted automatically, starting os-tools from the menu
or the file manager will fail until it is; `gnome-disk-utility` or an
`/etc/fstab` entry can mount it at boot. A shell alias is also
convenient:

```shell
alias os-tools='sudo /path/to/os-tools'
```

For a user-level menu entry, save this as
`~/.local/share/applications/os-tools.desktop` and put the real
absolute path in `Exec` — `~` and relative paths are not expanded
there:

```ini
[Desktop Entry]
Type=Application
Name=os-tools
Comment=Turn the running system into a bootable squashfs image
Exec=sudo /absolute/path/to/os-tools
Icon=drive-harddisk
Terminal=true
Categories=System;
```

#### Configuration

There is no configuration file. The compression options (`zstd`,
256 KB blocks, level 13), the exclusion list, the initramfs hooks and
the unified kernel image settings are in the script and are meant to be
edited in place if needed. The reserved image names are `OS`, `test`
and `archive`; the menu and the boot logic rely on them.

To keep images smaller, the built-in readme suggests excluding
documentation and other rarely used informational files from packages
through `NoExtract` lines in `/etc/pacman.conf`, and deleting installed
documentation before a rebuild.

#### Limits worth knowing

- Alpha software. Tested on Arch Linux; the menu's package update and
  cleanup are Arch-only. Other distributions can be packed when their
  initramfs is built with `mkinitcpio` or `dracut`, but the surrounding
  workflow is less exercised.
- Booting the image relies on a UEFI chainloaded `.efi`. Legacy BIOS
  boot needs a different arrangement (a normal kernel and initramfs
  entry); the current build does not automate it.
- No automatic persistence. The default session is disposable by
  design; `changes=` is deliberate, and misusing it across rebuilds
  causes confusing results.
- RAM is the working space. A large desktop, browser caches and big
  applications count against it; data belongs outside the image. 8 GB
  is comfortable, 4 GB is tight.
- The image is only as current as its last rebuild. Updates made in a
  session disappear unless rebuilt into a new image.
- Manual boot entries are part of the design, not a missing feature:
  the script keeps the user in control of the bootloader.
> Undocumented features are undocumented.

#### License

MIT — see [LICENSE](LICENSE).
