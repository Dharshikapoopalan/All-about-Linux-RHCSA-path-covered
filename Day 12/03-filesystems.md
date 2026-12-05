# 3. Filesystem management: XFS and ext4

## 3.1 What is a filesystem?

A filesystem defines how files, directories, metadata, and free space are organized on a storage device. A partition can exist without a filesystem.

Common Linux filesystem types include XFS and ext4. FAT variants are also used for compatibility and removable media.

## 3.2 XFS

XFS is a high-performance journaling filesystem widely used on Enterprise Linux systems.

Key points:

- Supports large filesystems and files.
- Supports online growth while mounted.
- Does not support shrinking.
- Commonly used as the default filesystem on RHEL-family systems.

Create an XFS filesystem on a confirmed, correctly identified empty partition:

```bash
sudo mkfs.xfs /dev/sdb1
```

This formats the target and destroys existing filesystem data on it.

Inspect it:

```bash
sudo blkid /dev/sdb1
lsblk -f
```

## 3.3 ext4

ext4 is a widely used Linux journaling filesystem.

Create it on a confirmed empty partition:

```bash
sudo mkfs.ext4 /dev/sdb1
```

Inspect:

```bash
sudo blkid /dev/sdb1
lsblk -f
```

ext4 can generally be grown and can be shrunk under the appropriate unmounted and carefully managed procedure. XFS cannot be shrunk.

## 3.4 Important distinction: partition type hint vs filesystem creation

This command:

```bash
sudo parted -s /dev/sdb mkpart primary xfs 1MiB 2000MiB
```

creates a partition and supplies a filesystem-type hint to Parted. It does not format the partition.

This command:

```bash
sudo mkfs.xfs /dev/sdb1
```

creates the XFS filesystem.

The actual partition name must be confirmed with `lsblk` and `parted print`.

## 3.5 Filesystem labels and UUIDs

Display filesystem identifiers:

```bash
sudo blkid
sudo blkid /dev/sdb1
```

Set an XFS label:

```bash
sudo xfs_admin -L DATA01 /dev/sdb1
```

Set an ext4 label:

```bash
sudo e2label /dev/sdb1 DATA01
```

Labels should be unique enough to avoid ambiguity. UUIDs are generally preferred for reliable persistent mounts.

## 3.6 Filesystem usage

```bash
df -hT
df -i
sudo du -sh /data
sudo du -xhd1 /var
```

- `df -hT`: human-readable filesystem space and type.
- `df -i`: inode usage.
- `du -sh`: total size of a directory.
- `du -xhd1`: summarize one directory level without crossing filesystem boundaries (option support can vary by `du` implementation).

A filesystem can run out of inodes even when some byte capacity remains. `df -i` helps identify that situation.
