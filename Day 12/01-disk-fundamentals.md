# 1. Disk and block-device fundamentals

## 1.1 What is a block device?

A block device stores and retrieves data in addressable blocks. Examples include hard disks, SSDs, virtual disks, and some storage devices presented by a hypervisor.

Linux exposes many devices under `/dev`.

Common names include:

| Device pattern | Typical meaning |
|---|---|
| `/dev/sda`, `/dev/sdb` | SCSI/SATA-style disks or virtual disks |
| `/dev/nvme0n1` | NVMe disk |
| `/dev/vda` | VirtIO virtual disk |
| `/dev/sda1` | First partition on `/dev/sda` |
| `/dev/nvme0n1p1` | First partition on an NVMe disk |

Do not assume that a disk will always receive the same `/dev/sdX` name. Device discovery order can change. UUIDs and stable device identifiers are often better for persistent configuration.

## 1.2 Disk, partition, filesystem, and mount point

- **Disk:** The whole storage device, for example `/dev/sdb`.
- **Partition:** A defined region of a disk, for example `/dev/sdb1`.
- **Filesystem:** The on-disk structure used to store directories, files, and metadata, for example XFS.
- **Mount point:** A directory in the Linux directory tree through which a filesystem is accessed, for example `/data`.

```mermaid
flowchart TD
    A[Disk /dev/sdb] --> B[Partition /dev/sdb1]
    B --> C[Filesystem: XFS]
    C --> D[Mounted at /data]
    D --> E[Applications and users access files]
```

A partition does not automatically contain a usable filesystem. Creating a partition and formatting it are separate operations.

## 1.3 Inspecting disks

```bash
lsblk
lsblk -f
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS,MODEL
sudo fdisk -l
sudo blkid
findmnt
df -hT
```

What each command shows:

- `lsblk`: block-device tree, sizes, types, and mount points.
- `lsblk -f`: filesystem type, label, UUID, and mount point.
- `fdisk -l`: partition-table information for detected disks.
- `blkid`: filesystem and partition identifiers.
- `findmnt`: mounted filesystem relationships.
- `df -hT`: used and available space on mounted filesystems.

`df` reports filesystem space; `du` estimates space used by files and directories.

```bash
df -hT
sudo du -sh /var/log
```

## 1.4 Disk capacity units

Storage tools may display decimal or binary units:

- 1 kB = 1,000 bytes
- 1 KiB = 1,024 bytes
- 1 MB = 1,000,000 bytes
- 1 MiB = 1,048,576 bytes

For sector calculations, always check the logical sector size:

```bash
lsblk -o NAME,LOG-SEC,PHY-SEC,SIZE
sudo blockdev --getss /dev/sdb
```

For a 512-byte logical sector disk, 2,048 sectors equal 1 MiB:

`2048 × 512 = 1,048,576 bytes`

A 1 MiB starting offset is commonly used to align partitions.

## 1.5 Azure data-disk notes

An Azure managed data disk is attached to a VM and exposed to the guest operating system as a block device. The guest OS device name is not guaranteed to be a particular `/dev/sdX` name in every configuration.

Before using a disk:

1. Check the disk in the Azure portal.
2. Inspect the VM with `lsblk` and `sudo fdisk -l`.
3. Compare disk size and other available identifiers.
4. Confirm the disk is not the operating-system disk.
5. Follow the organization's process for backups and data retention.

Example inspection only:

```bash
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS,MODEL
```

Never assume `/dev/sdb` is the new data disk just because it was `/dev/sdb` in a previous lab.
