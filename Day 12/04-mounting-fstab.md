# 4. Mounting, UUIDs, and `/etc/fstab`

## 4.1 What is mounting?

Mounting attaches a filesystem to a directory in the Linux directory tree. That directory is called the mount point.

Example:

```bash
sudo mkdir -p /data
sudo mount /dev/sdb1 /data
```

Verify:

```bash
findmnt /data
df -hT
lsblk -f
```

The mount point should normally exist before mounting. Files already present in the mount-point directory become hidden while the filesystem is mounted there; they are not deleted.

## 4.2 Unmounting

```bash
sudo umount /data
```

Use the mount point or device path. If the filesystem is busy, find processes using it:

```bash
sudo fuser -vm /data
```

Close shells or applications using the filesystem before unmounting. Avoid lazy or forced unmount options unless you understand their consequences.

## 4.3 UUID

A UUID is a filesystem identifier. It is usually more stable for mounting than a name such as `/dev/sdb1`, because device names can change.

```bash
sudo blkid /dev/sdb1
```

Example output (illustrative only):

```text
/dev/sdb1: UUID="1111-2222-3333-4444" TYPE="xfs"
```

Use the actual UUID from the machine, not the example value.

## 4.4 `/etc/fstab`

`/etc/fstab` defines filesystems and mount configuration used during system startup and by commands such as `mount -a`.

A typical entry has six fields:

```text
<source> <mount-point> <filesystem-type> <options> <dump> <fsck-order>
```

Example:

```text
UUID=<actual-filesystem-uuid>  /data  xfs  defaults  0  0
```

Fields:

1. **Source:** device, UUID, label, or other supported source.
2. **Mount point:** directory where it is mounted.
3. **Filesystem type:** `xfs`, `ext4`, and so on.
4. **Options:** for example `defaults`.
5. **Dump:** legacy dump utility field; commonly `0`.
6. **Pass number:** filesystem check order; commonly `0` for XFS.

For XFS, the final field is normally `0`. XFS does not use the traditional boot-time `fsck` pass in the same way as ext filesystems.

## 4.5 Safe persistent-mount workflow

First collect the actual UUID:

```bash
sudo blkid /dev/sdb1
```

Back up the configuration before editing:

```bash
sudo cp -a /etc/fstab /etc/fstab.bak
```

Edit:

```bash
sudo vi /etc/fstab
```

Add one line using the real UUID:

```text
UUID=<actual-filesystem-uuid>  /data  xfs  defaults  0  0
```

Validate:

```bash
sudo findmnt --verify --verbose
```

If the entry is correct and the filesystem is currently mounted, test carefully:

```bash
sudo umount /data
sudo mount -a
findmnt /data
df -hT /data
```

If `mount -a` reports an error, correct `/etc/fstab` before rebooting. Keep a recovery path through the VM console.

## 4.6 Mount options

Common options include:

- `defaults`: standard default options.
- `ro`: read-only.
- `rw`: read-write.
- `noatime`: reduce access-time updates.
- `nofail`: do not make boot fail solely because this device is unavailable; assess whether this is appropriate for the workload.

Do not blindly copy options from another system. Select options based on the intended use and local requirements.
