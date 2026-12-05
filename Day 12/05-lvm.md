# 5. Logical Volume Management (LVM)

## 5.1 Why use LVM?

Traditional partitions have fixed boundaries. LVM adds a flexible storage-management layer. It can combine one or more physical volumes into a storage pool and allocate logical volumes from that pool.

LVM is commonly used for flexible allocation and expansion. It does not replace backups.

## 5.2 PV, VG, and LV

- **PV – Physical Volume:** a disk or partition initialized for LVM.
- **VG – Volume Group:** a pool made from one or more PVs.
- **LV – Logical Volume:** a virtual block device allocated from a VG.

```mermaid
flowchart TD
    D1[Disk or partition A] --> PV1[PV A]
    D2[Disk or partition B] --> PV2[PV B]
    PV1 --> VG[Volume Group: vg_data]
    PV2 --> VG
    VG --> LV1[Logical Volume: lv_app]
    VG --> LV2[Logical Volume: lv_logs]
    LV1 --> FS1[XFS or ext4]
    LV2 --> FS2[XFS or ext4]
    FS1 --> M1[/appdata]
    FS2 --> M2[/logs]
```

## 5.3 Inspect LVM

```bash
sudo pvs
sudo vgs
sudo lvs
sudo pvdisplay
sudo vgdisplay
sudo lvdisplay
```

## 5.4 Example LVM lab

Use only a dedicated, empty lab disk or partition. The following example assumes `/dev/sdc` is confirmed to be an empty disposable data disk. Substitute the actual device only after inspection.

Initialize the PV:

```bash
sudo pvcreate /dev/sdc
sudo pvs
```

Create a VG:

```bash
sudo vgcreate vg_data /dev/sdc
sudo vgs
```

Create a 2 GiB LV:

```bash
sudo lvcreate -L 2G -n lv_app vg_data
sudo lvs
```

Create an XFS filesystem:

```bash
sudo mkfs.xfs /dev/vg_data/lv_app
```

Create and mount a mount point:

```bash
sudo mkdir -p /appdata
sudo mount /dev/vg_data/lv_app /appdata
df -hT /appdata
```

## 5.5 Extend an LV

Inspect available free space first:

```bash
sudo vgs
sudo lvs
```

If the VG has at least 1 GiB free, extend the LV by 1 GiB:

```bash
sudo lvextend -L +1G /dev/vg_data/lv_app
```

For XFS, grow the mounted filesystem:

```bash
sudo xfs_growfs /appdata
```

For ext4, the filesystem can be grown with:

```bash
sudo resize2fs /dev/vg_data/lv_app
```

The ext4 filesystem should be mounted or unmounted according to the operation and tool requirements; online growth is supported. Check the tool documentation for the exact situation.

An alternative for supported LVM/filesystem combinations is:

```bash
sudo lvextend -r -L +1G /dev/vg_data/lv_app
```

`-r` asks LVM to resize the filesystem as well as the LV. Verify the result rather than assuming it succeeded.

## 5.6 Extend a VG with another PV

This is an additional lab using another confirmed empty disk, for example `/dev/sdd`:

```bash
sudo pvcreate /dev/sdd
sudo vgextend vg_data /dev/sdd
sudo pvs
sudo vgs
```

This adds capacity to the VG. It does not automatically enlarge an existing LV or filesystem.

## 5.7 LVM removal concepts

Commands such as `lvremove`, `vgremove`, and `pvremove` are destructive. Before removing storage, unmount filesystems, check dependencies, and confirm that the data is backed up and no longer required.

Useful inspection commands:

```bash
findmnt
sudo lvs -a -o +devices
sudo pvs
sudo vgs
```

Do not practise removal commands on a production system or a disk containing required data.
