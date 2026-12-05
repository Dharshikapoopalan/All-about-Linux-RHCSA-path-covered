# 7. Troubleshooting and practice scenarios

## 7.1 Troubleshooting checklist

### Disk is not visible

```bash
lsblk
sudo fdisk -l
dmesg | tail -50
```

Check the cloud-provider attachment state, VM device discovery, and system logs. Do not create a partition on a guessed device.

### Partition exists but filesystem is missing

```bash
lsblk -f
sudo blkid
```

If the partition is intentionally empty, create the required filesystem only after confirming the target and data-retention requirements.

### Filesystem exists but is not mounted

```bash
findmnt
lsblk -f
sudo mount <device-or-UUID> <mount-point>
```

### Mount fails

```bash
sudo findmnt --verify --verbose
sudo journalctl -b
dmesg | tail -50
```

Check the source UUID, filesystem type, mount-point directory, options, and `/etc/fstab` syntax.

### Filesystem is full

```bash
df -hT
df -i
sudo du -xhd1 /data
```

Check both byte capacity and inode usage. Identify large directories before deleting anything.

### Device is busy during unmount

```bash
sudo fuser -vm /data
```

Stop or move processes using the filesystem, then retry the unmount.

### LVM has no free space

```bash
sudo pvs
sudo vgs
sudo lvs
```

Check whether the VG has free extents. If more storage is needed, a new PV may be added to the VG after it is safely prepared.

## 7.2 Practice scenarios

1. Identify a newly attached disk without changing it.
2. Explain the difference between a disk and a partition.
3. Identify whether a disk uses MBR or GPT.
4. Explain the four MBR partition-table entries.
5. Create a partition on a disposable lab disk.
6. Create an XFS filesystem on the lab partition.
7. Mount it at `/data`.
8. Find its UUID and configure persistent mounting.
9. Validate `/etc/fstab` without rebooting.
10. Create a PV, VG, and LV on a separate disposable lab disk.
11. Extend an LV and grow its filesystem.
12. Identify active swap and explain how it is configured.

## 7.3 Knowledge-check questions

1. What is a block device?
2. What is the difference between a partition table and a filesystem?
3. What is the traditional MBR sector size?
4. How many entries are in the MBR partition table?
5. What does the MBR signature `0x55AA` identify?
6. What does `msdos` mean in GNU Parted?
7. What does the `-s` option mean in Parted?
8. Does `parted mkpart ... xfs ...` create an XFS filesystem?
9. Why is a UUID useful in `/etc/fstab`?
10. What are the six fields in an fstab entry?
11. What do PV, VG, and LV stand for?
12. What is the difference between `lvextend` and `xfs_growfs`?
13. Can XFS be shrunk?
14. Which commands show filesystem capacity and inode usage?
15. What is swap used for?

## 7.4 Suggested answers

1. A device that provides block-based data access.
2. A partition table describes disk partitions; a filesystem organizes files within a storage area.
3. 512 bytes in the traditional MBR layout.
4. Four.
5. The traditional boot-sector signature.
6. GNU Parted's label name for the MBR partitioning scheme.
7. Script/non-interactive mode.
8. No. It creates a partition; `mkfs.xfs` creates the filesystem.
9. Device names may change; UUIDs identify the filesystem.
10. Source, mount point, type, options, dump field, fsck pass field.
11. Physical Volume, Volume Group, Logical Volume.
12. `lvextend` grows the logical block device; `xfs_growfs` grows the XFS filesystem.
13. No.
14. `df -hT` and `df -i`.
15. Disk-backed support for memory pages.
