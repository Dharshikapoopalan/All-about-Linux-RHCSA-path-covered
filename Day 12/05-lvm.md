# 5. Logical Volume Management (LVM)
 
**Topic:** Linux Storage Administration
---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Learning Objectives](#2-learning-objectives)
3. [What Is LVM?](#3-what-is-lvm)
4. [Traditional Partitions vs LVM](#4-traditional-partitions-vs-lvm)
5. [LVM Architecture](#5-lvm-architecture)
6. [Important Concepts](#6-important-concepts)
7. [Safety Before Starting](#7-safety-before-starting)
8. [Lab Environment and Preparation](#8-lab-environment-and-preparation)
9. [Lab 1: Create a PV, VG, LV and Filesystem](#9-lab-1-create-a-pv-vg-lv-and-filesystem)
10. [Lab 2: Create Multiple Logical Volumes](#10-lab-2-create-multiple-logical-volumes)
11. [Lab 3: Extend a Logical Volume](#11-lab-3-extend-a-logical-volume)
12. [Lab 4: Add a New Disk to a Volume Group](#12-lab-4-add-a-new-disk-to-a-volume-group)
13. [Lab 5: Make Mounts Persistent](#13-lab-5-make-mounts-persistent)
14. [Lab 6: Reduce a Logical Volume](#14-lab-6-reduce-a-logical-volume)
15. [Snapshots, Striping and Mirroring](#15-snapshots-striping-and-mirroring)
16. [Essential LVM Command Reference](#16-essential-lvm-command-reference)
17. [Troubleshooting](#17-troubleshooting)
18. [Practical Challenge](#18-practical-challenge)
19. [Revision Questions and Answers](#19-revision-questions-and-answers)
20. [Completion Checklist](#20-completion-checklist)

---

## 1. Project Overview

Logical Volume Management (LVM) is a Linux storage management technology that provides a flexible layer between storage devices and filesystems.

In this project, we will use a CentOS virtual machine and additional empty virtual disks to learn how to:

- Inspect disks and partitions.
- Initialize disks for LVM.
- Create physical volumes (PVs).
- Create and extend volume groups (VGs).
- Create and manage logical volumes (LVs).
- Format logical volumes with filesystems.
- Mount filesystems and make mounts persistent.
- Extend logical volumes and filesystems.
- Diagnose common storage issues.

### Example scenario

An application stores files under `/data`. Initially, it has a 2 GiB logical volume. Later, the application needs more capacity. LVM can allow an administrator to allocate additional free capacity from the volume group and grow the logical volume without recreating the entire storage layout.

---

## 2. Learning Objectives

By completing this project, the learner should be able to:

- Explain the purpose of LVM.
- Describe the relationship between a disk, PV, VG, LV, filesystem and mount point.
- Use `lsblk`, `pvs`, `vgs`, `lvs`, `df` and related commands to inspect storage.
- Create an LVM storage layout.
- Create XFS and understand ext4 at a basic level.
- Mount and verify a filesystem.
- Extend a logical volume and its filesystem.
- Add a new physical volume to an existing volume group.
- Configure persistent mounts in `/etc/fstab`.
- Explain why shrinking filesystems requires extra care.
- Troubleshoot common LVM problems.

---

## 3. What Is LVM?

LVM stands for **Logical Volume Management**. It allows Linux administrators to manage storage through logical volumes instead of relying exclusively on fixed-size partitions.

LVM can pool capacity from one or more physical storage devices and allocate portions of that pool to logical volumes.

### Why use LVM?

- **Flexibility:** Logical volumes can often be resized as storage needs change.
- **Storage pooling:** Multiple physical volumes can contribute capacity to a volume group.
- **Simplified administration:** Storage can be managed through logical volumes rather than being tied directly to a single partition.
- **Expansion:** New disks can be added to a volume group, subject to the storage layout and operational requirements.
- **Advanced features:** LVM supports features such as snapshots and, in suitable configurations, striping and mirroring.

### Important limitation

LVM is not a backup system. It does not automatically protect data from disk failure, accidental deletion, filesystem corruption or incorrect commands. RAID, replication, backups and disaster recovery solve different problems.

---

## 4. Traditional Partitions vs LVM

### Traditional partitioning

With conventional partitioning, a filesystem is generally created directly on a disk partition. Expanding a filesystem may require suitable adjacent space, partition-table changes, or other storage operations.

### LVM-based storage

With LVM, the typical layout is:

1. Disk or partition.
2. Physical volume (PV).
3. Volume group (VG).
4. Logical volume (LV).
5. Filesystem.
6. Mount point.

LVM provides a flexible storage layer between the underlying device and the filesystem. Resizing still depends on free capacity, filesystem support, the type of LV, and the current storage layout.

---

## 5. LVM Architecture

```text
Physical disk or partition
          |
          v
Physical Volume (PV)
          |
          v
Volume Group (VG)
          |
          v
Logical Volume (LV)
          |
          v
Filesystem (XFS or ext4)
          |
          v
Mount point (for example, /data)
          |
          v
Files and directories
```

### Example

```text
/dev/sdb
   |
   v
PV: /dev/sdb
   |
   v
VG: vg_vg1
   |
   +----------------------+
   |                      |
   v                      v
LV: lv_data           LV: lv_logs
   |                      |
   v                      v
XFS filesystem         XFS filesystem
   |                      |
   v                      v
/data                  /logs
```

Both logical volumes use capacity from the same volume group, but they are separate logical block devices with separate filesystems.

---

## 6. Important Concepts

| Term | Full name | Explanation |
|---|---|---|
| Disk | Storage device | A physical or virtual block device, such as `/dev/sdb`. |
| Partition | Disk partition | A defined region of a disk. LVM can use a whole disk or a partition as a PV. |
| PV | Physical Volume | A disk or partition initialized for LVM. |
| VG | Volume Group | A pool of storage capacity made from one or more PVs. |
| LV | Logical Volume | A virtual block device allocated from a VG. |
| PE | Physical Extent | An allocation unit within a volume group. |
| LE | Logical Extent | An allocation unit within a logical volume, mapped to physical extents. |
| Filesystem | Filesystem structure | Organizes files and directories on a block device, such as XFS or ext4. |
| Mount point | Directory | The directory through which a filesystem is accessed. |
| UUID | Universally Unique Identifier | An identifier that can be used to identify a filesystem in `/etc/fstab`. |
| Snapshot | Point-in-time LVM view | A feature that can preserve a point-in-time view, subject to snapshot type and capacity requirements. |

### Physical Volume (PV)

A PV is a storage device prepared for LVM. It can be a whole disk, such as `/dev/sdb`, or a partition such as `/dev/sdb1`.

Create a PV with:

```bash
sudo pvcreate /dev/sdb
```

### Volume Group (VG)

A VG pools capacity from one or more PVs. Logical volumes are allocated from this pool.

Create a VG with:

```bash
sudo vgcreate vg_vg1 /dev/sdb
```

### Logical Volume (LV)

An LV is a logical block device created from free capacity in a VG.

Create a 2 GiB LV with:

```bash
sudo lvcreate -L 2G -n lv_data vg_vg1
```

### Physical and Logical Extents

LVM divides storage into allocation units called extents. The extent size depends on the VG configuration; 4 MiB is common but should not be assumed without checking.

For example, if the extent size is 4 MiB:

```text
2 GiB = 2048 MiB
2048 MiB / 4 MiB = 512 extents
```

Inspect extent details with:

```bash
sudo vgdisplay vg_vg1
sudo lvdisplay /dev/vg_vg1/lv_data
```

### Filesystem vs LV

Creating an LV does not automatically create a filesystem. A filesystem must be created separately before normal files can be stored on it.

```bash
sudo mkfs.xfs /dev/vg_vg1/lv_data
```

### Mount point

A filesystem becomes accessible through a directory after it is mounted.

```bash
sudo mkdir -p /data
sudo mount /dev/vg_vg1/lv_data /data
```

---

## 7. Safety Before Starting

**Important: LVM and filesystem commands can destroy data. Perform this project only on a disposable virtual machine or on newly attached, empty lab disks.**

Never assume that `/dev/sdb` or `/dev/sdc` is the correct disk. Device names depend on the environment and can change.

Before running `pvcreate`, `mkfs`, partitioning commands, or removal commands:

1. Inspect the device with `lsblk`.
2. Check filesystems and mount points with `lsblk -f`.
3. Check partitions with `sudo fdisk -l`.
4. Confirm that the device is the intended empty lab disk.
5. Back up any data that matters.

Do not force LVM metadata removal to overcome an error unless you understand the existing storage layout and have verified that the data can be discarded.

---

## 8. Lab Environment and Preparation

### Assumed lab devices

For the examples below, assume:

- `/dev/sdb` is a newly attached, empty 5 GiB lab disk.
- `/dev/sdc` is another newly attached, empty 5 GiB lab disk, used later.
- VG name: `vg_vg1`.
- LV names: `lv_data` and `lv_logs`.
- Mount points: `/data` and `/logs`.

**These device names are examples only. Replace them with the actual devices identified on your own VM. Do not run the commands against a disk that contains needed data.**

### Step 1: Check CentOS version

```bash
cat /etc/centos-release
```

### Step 2: Check the current user

```bash
whoami
```

### Step 3: Inspect block devices

```bash
lsblk
lsblk -f
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS
```

### Step 4: Inspect disk partitions

```bash
sudo fdisk -l
```

### Step 5: Inspect mounted filesystems

```bash
df -hT
```

### Step 6: Check LVM tools

```bash
lvm version
rpm -q lvm2
```

Install LVM tools if required.

For CentOS releases that use DNF:

```bash
sudo dnf install -y lvm2
```

For older CentOS releases that use YUM:

```bash
sudo yum install -y lvm2
```

---

## 9. Lab 1: Create a PV, VG, LV and Filesystem

### Goal

Create this layout:

```text
/dev/sdb
   |
   v
PV: /dev/sdb
   |
   v
VG: vg_vg1
   |
   v
LV: lv_data (2 GiB)
   |
   v
XFS filesystem
   |
   v
/data
```

### Step 1: Create the physical volume

```bash
sudo pvcreate /dev/sdb
```

Verify:

```bash
sudo pvs
sudo pvdisplay /dev/sdb
```

**Explanation:** `pvcreate` initializes the device with LVM metadata. It does not create a normal filesystem.

### Step 2: Create the volume group

```bash
sudo vgcreate vg_vg1 /dev/sdb
```

Verify:

```bash
sudo vgs
sudo vgdisplay vg_vg1
```

**Explanation:** `vgcreate` creates a storage pool from the specified PV.

### Step 3: Create the logical volume

```bash
sudo lvcreate -L 2G -n lv_data vg_vg1
```

Verify:

```bash
sudo lvs
sudo lvdisplay /dev/vg_vg1/lv_data
```

The LV is generally available through these device paths:

```text
/dev/vg_vg1/lv_data
/dev/mapper/vg_vg1-lv_data
```

These refer to the same logical volume.

**Command breakdown:**

- `lvcreate`: creates a logical volume.
- `-L 2G`: requests a total size of 2 GiB.
- `-n lv_data`: sets the LV name.
- `vg_vg1`: identifies the source VG.

### Step 4: Create an XFS filesystem

```bash
sudo mkfs.xfs /dev/vg_vg1/lv_data
```

Verify:

```bash
sudo blkid /dev/vg_vg1/lv_data
lsblk -f
```

**Warning:** Formatting an existing filesystem can destroy data. Run `mkfs.xfs` only on the newly created lab LV.

### Step 5: Create the mount point

```bash
sudo mkdir -p /data
```

### Step 6: Mount the filesystem

```bash
sudo mount /dev/vg_vg1/lv_data /data
```

Verify:

```bash
findmnt /data
df -hT /data
lsblk
```

### Step 7: Create a test file

```bash
echo "Chris's first LVM lab" | sudo tee /data/lvm-demo.txt
cat /data/lvm-demo.txt
```

Check filesystem and directory usage:

```bash
df -h /data
sudo du -sh /data
```

**Teaching point:** `df` reports filesystem capacity and usage. `du` measures space used by files and directories.

---

## 10. Lab 2: Create Multiple Logical Volumes

### Goal

Create a second LV for logs using the same VG.

```bash
sudo lvcreate -L 1G -n lv_logs vg_vg1
sudo mkfs.xfs /dev/vg_vg1/lv_logs
sudo mkdir -p /logs
sudo mount /dev/vg_vg1/lv_logs /logs
```

Verify:

```bash
sudo lvs
df -hT /data /logs
lsblk
```

Create test files:

```bash
echo "Application data" | sudo tee /data/app.txt
echo "Application log" | sudo tee /logs/app.log
```

Check the volume group:

```bash
sudo vgs
sudo lvs
```

If the VG was approximately 5 GiB and we allocated a 2 GiB LV plus a 1 GiB LV, around 2 GiB may remain free, subject to metadata, extent allocation and the actual disk size.

**Teaching point:** A VG can contain multiple LVs. Each LV can host its own filesystem and mount point.

---

## 11. Lab 3: Extend a Logical Volume

### Scenario

The application stored in `/data` needs more capacity.

Initially:

- `lv_data` is 2 GiB.
- `vg_vg1` has free capacity.
- The desired total LV size is 3 GiB.

### Step 1: Check the current size and available space

```bash
df -hT /data
sudo lvs
sudo vgs
```

Check `VFree` in the VG output to confirm that enough free capacity is available.

### Step 2: Extend the LV and resize the filesystem

```bash
sudo lvextend -r -L 3G /dev/vg_vg1/lv_data
```

Explanation:

- `lvextend`: grows the LV.
- `-r`: asks LVM to resize the filesystem as well.
- `-L 3G`: sets the new total size to 3 GiB, not an extra 3 GiB.
- `/dev/vg_vg1/lv_data`: identifies the LV.

Verify:

```bash
sudo lvs
df -hT /data
sudo vgs
```

### Step 3: Add a specific amount of capacity

To add 500 MiB to the current size:

```bash
sudo lvextend -r -L +500M /dev/vg_vg1/lv_data
```

The `+` means add to the existing size.

### Step 4: Allocate all remaining free VG space

```bash
sudo lvextend -r -l +100%FREE /dev/vg_vg1/lv_data
```

**Warning:** This consumes all currently free VG capacity. Use it only when this is the intended allocation.

### Step 5: Understand manual filesystem resizing

If you extend the LV without `-r`, resize the filesystem separately.

For XFS, after the LV has been extended:

```bash
sudo xfs_growfs /data
```

For ext4:

```bash
sudo resize2fs /dev/vg_vg1/lv_data
```

Use only the command matching the actual filesystem.

Check the filesystem type:

```bash
df -Th /data
```

**Key distinction:**

- `lvextend` changes the LV size.
- `xfs_growfs` grows an XFS filesystem.
- `resize2fs` grows or shrinks an ext filesystem, subject to its requirements.
- `lvextend -r` can coordinate LV extension and filesystem resizing.

XFS supports growing while mounted but does not support shrinking. Ext4 can be shrunk under suitable conditions, normally while unmounted.

---

## 12. Lab 4: Add a New Disk to a Volume Group

### Goal

Increase the available storage capacity by adding another empty disk.

Assume `/dev/sdc` is a second, verified, empty lab disk.

### Step 1: Initialize the new PV

```bash
sudo pvcreate /dev/sdc
sudo pvs
```

### Step 2: Extend the VG

```bash
sudo vgextend vg_vg1 /dev/sdc
```

Verify:

```bash
sudo pvs
sudo vgs
sudo vgdisplay vg_vg1
```

The VG now has capacity from both PVs.

**Important:** Adding a PV increases VG capacity, but it does not automatically enlarge existing LVs.

### Step 3: Extend the LV using the new capacity

```bash
sudo lvextend -r -L +1G /dev/vg_vg1/lv_data
```

Verify:

```bash
sudo lvs -o lv_name,lv_size,segtype,devices
df -hT /data
sudo vgs
```

The `devices` column helps show which underlying PVs provide the LV's extents. Placement depends on the allocation layout and LVM policy.

### Optional: Move allocated extents before removing a PV

If a PV is in a VG and contains allocated extents, those extents must be moved or the associated LVs must be safely removed before the PV can be removed from the VG.

Inspect first:

```bash
sudo pvs -o pv_name,pv_size,pv_free,vg_name
sudo lvs -o lv_name,devices
```

If the target PV has allocated extents and the VG has enough suitable free space elsewhere, `pvmove` can relocate them:

```bash
sudo pvmove /dev/sdc
```

This command is an example only. Confirm the target device and the available destination capacity before using it.

After confirming the PV no longer contains allocated extents, it may be removed from the VG:

```bash
sudo vgreduce vg_vg1 /dev/sdc
```

Only after verifying that the device is no longer needed by LVM should you consider removing its LVM metadata. Never run these commands blindly.

---

## 13. Lab 5: Make Mounts Persistent

A filesystem mounted with a normal `mount` command is not necessarily mounted automatically after a reboot. `/etc/fstab` defines filesystems that should be mounted automatically.

### Step 1: Get the filesystem UUID

```bash
sudo blkid /dev/vg_vg1/lv_data
```

Example output:

```text
/dev/mapper/vg_vg1-lv_data: UUID="example-uuid" TYPE="xfs"
```

Use the real UUID from your machine, not `example-uuid`.

### Step 2: Back up `/etc/fstab`

```bash
sudo cp -a /etc/fstab /etc/fstab.backup
```

### Step 3: Edit `/etc/fstab`

```bash
sudo vi /etc/fstab
```

Add an entry using the real UUID:

```text
UUID=YOUR_ACTUAL_UUID /data xfs defaults 0 0
```

Replace the placeholder with the UUID returned by `blkid`.

Avoid duplicate entries for `/data`. Ensure the filesystem type and mount options match your setup.

### Step 4: Validate the configuration

```bash
sudo findmnt --verify
sudo mount -a
findmnt /data
df -hT /data
```

Resolve any errors before rebooting.

### Step 5: Test after reboot

On a disposable lab VM:

```bash
sudo reboot
```

After reconnecting:

```bash
findmnt /data
cat /data/lvm-demo.txt
```

The mount should be active and the test file should still exist.

---

## 14. Lab 6: Reduce a Logical Volume

Reducing a logical volume is riskier than extending it because the filesystem and LV must be reduced in the correct order.

### Important filesystem differences

- **XFS cannot be shrunk.** Do not attempt to shrink an XFS filesystem with `resize2fs`.
- **ext4 can be shrunk** under suitable conditions, usually while unmounted.
- Always back up important data before any shrink operation.
- The LV must not be reduced to a size smaller than the filesystem and its data require.

### Safe conceptual order for ext4

1. Back up the data.
2. Unmount the filesystem.
3. Run a filesystem check.
4. Shrink the filesystem.
5. Reduce the LV to a size greater than or equal to the resulting filesystem size.
6. Run any required verification.
7. Remount and verify the data.

### Disposable example only

Assume `/dev/vg_lab/lv_test` is a separate disposable ext4 LV mounted at `/mnt/test`. Assume the current LV is larger than 1 GiB and the filesystem can safely be reduced to 900 MiB.

```bash
sudo umount /mnt/test
sudo e2fsck -f /dev/vg_lab/lv_test
sudo resize2fs /dev/vg_lab/lv_test 900M
sudo lvreduce -L 1G /dev/vg_lab/lv_test
sudo mount /dev/vg_lab/lv_test /mnt/test
df -hT /mnt/test
```

This is not a generic command sequence for an arbitrary LV. Verify the real device, filesystem, size and data usage before proceeding. A mistake can cause irreversible data loss.

---

## 15. Snapshots, Striping and Mirroring

These are additional LVM concepts worth understanding after mastering the basic labs.

### Snapshots

An LVM snapshot provides a point-in-time view of a logical volume. Snapshot behavior and space requirements depend on the snapshot type and configuration. A snapshot is not a substitute for a backup.

### Striping

Striping spreads data across multiple devices to potentially improve throughput. It requires appropriate configuration and multiple suitable devices. It can also increase the impact of a device failure if no additional redundancy is provided.

### Mirroring and RAID

LVM supports certain RAID and mirrored layouts, depending on the configuration. Redundancy can improve availability, but it does not protect against all types of data loss. Backups remain necessary.

Do not experiment with these features on production data during the introductory lab.

---

## 16. Essential LVM Command Reference

### Inspect disks and filesystems

| Command | Purpose |
|---|---|
| `lsblk` | Lists block devices and their relationships. |
| `lsblk -f` | Lists filesystem information. |
| `sudo fdisk -l` | Shows disks and partition tables. |
| `df -hT` | Shows mounted filesystem capacity and type. |
| `findmnt` | Shows mounted filesystems. |
| `sudo blkid` | Shows block-device attributes such as UUID and filesystem type. |

### Physical volume commands

| Command | Purpose |
|---|---|
| `sudo pvs` | Lists PVs. |
| `sudo pvdisplay` | Shows detailed PV information. |
| `sudo pvcreate /dev/sdb` | Initializes a verified device as a PV. |
| `sudo pvmove /dev/sdc` | Moves allocated extents off a PV when a suitable destination exists. |
| `sudo pvremove /dev/sdb` | Removes LVM metadata; use only after safe verification. |

### Volume group commands

| Command | Purpose |
|---|---|
| `sudo vgs` | Lists VGs and free capacity. |
| `sudo vgdisplay vg_vg1` | Shows detailed VG information. |
| `sudo vgcreate vg_vg1 /dev/sdb` | Creates a VG. |
| `sudo vgextend vg_vg1 /dev/sdc` | Adds a PV to an existing VG. |
| `sudo vgreduce vg_vg1 /dev/sdc` | Removes a PV from a VG after its allocated extents are safely dealt with. |
| `sudo vgrename vg_vg1 vg_production` | Renames a VG; check dependent configuration first. |

### Logical volume commands

| Command | Purpose |
|---|---|
| `sudo lvs` | Lists LVs. |
| `sudo lvdisplay /dev/vg_vg1/lv_data` | Shows detailed LV information. |
| `sudo lvcreate -L 2G -n lv_data vg_vg1` | Creates a 2 GiB LV. |
| `sudo lvextend -L +500M /dev/vg_vg1/lv_data` | Adds 500 MiB to an LV without automatically resizing the filesystem. |
| `sudo lvextend -r -L +500M /dev/vg_vg1/lv_data` | Adds 500 MiB and attempts to resize the filesystem. |
| `sudo lvrename vg_vg1 lv_data lv_appdata` | Renames an LV; check dependent configuration first. |

### Filesystem and mount commands

| Command | Purpose |
|---|---|
| `sudo mkfs.xfs /dev/vg_vg1/lv_data` | Creates an XFS filesystem on a new LV. |
| `sudo mkfs.ext4 /dev/vg_vg1/lv_data` | Creates an ext4 filesystem on a new LV. |
| `sudo mkdir -p /data` | Creates a mount-point directory. |
| `sudo mount /dev/vg_vg1/lv_data /data` | Mounts the filesystem. |
| `sudo umount /data` | Unmounts the filesystem when it is safe to do so. |
| `sudo xfs_growfs /data` | Grows a mounted XFS filesystem after the underlying device is extended. |
| `sudo resize2fs /dev/vg_vg1/lv_data` | Resizes an ext filesystem to the available device size, where supported. |
| `sudo findmnt --verify` | Checks `/etc/fstab` entries and related mount definitions. |

**Removal commands:** Commands such as `lvremove`, `vgremove`, `pvremove`, and filesystem formatting or shrinking commands can cause data loss. Use them only after verifying the device, dependencies and backups.

---

## 17. Troubleshooting

### Scenario 1: There is not enough free space to extend an LV

Inspect:

```bash
sudo vgs
sudo pvs
sudo lvs
```

**Possible reason:** The VG does not have enough unallocated capacity.

**Approach:** Add a verified empty PV and extend the VG, or safely review the existing allocation. Do not remove or shrink other LVs without understanding their contents and dependencies.

### Scenario 2: The LV grew but `df` shows the old size

Inspect:

```bash
sudo lvs
df -hT /data
```

**Possible reason:** The filesystem was not resized after the LV was extended.

**Approach:** Use `lvextend -r` when appropriate, or grow the filesystem with the correct filesystem-specific command.

### Scenario 3: A mount fails after reboot

Inspect:

```bash
sudo findmnt --verify
sudo blkid
sudo systemctl --failed
```

**Possible causes:**

- Incorrect UUID in `/etc/fstab`.
- Incorrect filesystem type.
- Duplicate or malformed mount entries.
- Missing storage device.
- Filesystem or boot dependency issue.

### Scenario 4: A disk is missing

Inspect:

```bash
lsblk
sudo fdisk -l
sudo dmesg | tail -50
```

**Approach:** Confirm that the disk is attached in the hypervisor or cloud platform and recognized by the operating system before attempting to initialize it.

### Scenario 5: `pvcreate` reports that the device is already in use

Inspect:

```bash
sudo pvs
sudo vgs
lsblk -f
```

**Possible reason:** The device already has LVM metadata, belongs to a VG, or contains another storage layout.

**Approach:** Investigate the existing configuration. Do not force initialization just to bypass the warning.

### Scenario 6: A filesystem cannot be unmounted

Inspect:

```bash
findmnt /data
sudo fuser -vm /data
```

**Possible reason:** A process has files open or has its working directory inside the mounted filesystem.

**Approach:** Stop or move the relevant process safely before unmounting. Do not force an unmount without understanding the consequences.

---

## 18. Practical Challenge

Give the learner this task without providing the commands initially.

### Requirements

Using a newly attached, empty lab disk:

1. Create a physical volume.
2. Create a VG named `vg_practice`.
3. Create a 1 GiB LV named `lv_web`.
4. Format it with XFS.
5. Mount it at `/webdata`.
6. Create a test file inside `/webdata`.
7. Extend the LV to a total size of 2 GiB.
8. Verify that the filesystem has grown.
9. Configure a persistent mount using `/etc/fstab`.
10. Explain the purpose of each layer and each command.

### Evidence to capture for GitHub

```bash
cat /etc/centos-release
lsblk -f
sudo pvs
sudo vgs
sudo lvs -o lv_name,lv_size,segtype,devices
df -hT /webdata
findmnt /webdata
cat /webdata/test-file.txt
```

Screenshots can be added to an `images/` directory in the repository. Remove or obscure any sensitive hostnames, usernames, IP addresses or other environment details before publishing screenshots.

---

## 19. Revision Questions and Answers

### Q1. What does LVM stand for?

**Answer:** Logical Volume Management.

### Q2. What is a physical volume?

**Answer:** A disk or partition initialized for LVM so that it can contribute storage capacity to a volume group.

### Q3. What is a volume group?

**Answer:** A pool of storage capacity made from one or more physical volumes.

### Q4. What is a logical volume?

**Answer:** A logical block device created from capacity allocated out of a volume group.

### Q5. What is the correct basic creation order?

**Answer:** Prepare a PV, create a VG, create an LV, create a filesystem, and mount it.

### Q6. What does `pvs` show?

**Answer:** A summary of physical volumes and their size, free space and VG association.

### Q7. What does `vgs` show?

**Answer:** A summary of volume groups, including total and free capacity.

### Q8. What does `lvs` show?

**Answer:** A summary of logical volumes and their sizes and attributes.

### Q9. Does creating an LV automatically create a filesystem?

**Answer:** No. A filesystem must be created separately unless one is already present.

### Q10. What does `lvextend -r` do?

**Answer:** It extends an LV and attempts to resize the filesystem as part of the operation.

### Q11. What is the difference between `-L 3G` and `-L +3G`?

**Answer:** `-L 3G` specifies a total target size of 3 GiB; `-L +3G` requests an additional 3 GiB.

### Q12. What happens when a new PV is added to a VG?

**Answer:** The VG's available capacity increases, but existing LVs do not automatically grow.

### Q13. Can an XFS filesystem be shrunk?

**Answer:** No. XFS supports growing but not shrinking.

### Q14. Why use `/etc/fstab`?

**Answer:** To define filesystems that should be mounted automatically, including after a reboot.

### Q15. Is an LVM snapshot a backup?

**Answer:** No. It can provide a point-in-time view but does not replace independent backups.

### Q16. Does LVM alone guarantee protection against disk failure?

**Answer:** No. LVM is a storage management layer. Resilience depends on the underlying storage layout and other protections.

---

## 20. Completion Checklist

Mark each item after the learner demonstrates it successfully.

- [ ] Explain the LVM architecture.
- [ ] Identify the correct lab disks.
- [ ] Initialize a physical volume.
- [ ] Create a volume group.
- [ ] Create a logical volume.
- [ ] Create and identify a filesystem.
- [ ] Mount the filesystem and create a test file.
- [ ] Create multiple logical volumes in one VG.
- [ ] Extend an LV and its filesystem.
- [ ] Add a new PV to an existing VG.
- [ ] Configure and verify a persistent mount.
- [ ] Explain the risks of reducing a logical volume.
- [ ] Troubleshoot a full VG and an unsuccessful mount.
- [ ] Complete the practical challenge independently.

---

## Key Takeaways

1. **PV:** A storage device prepared for LVM.
2. **VG:** A pool of capacity contributed by PVs.
3. **LV:** A virtual block device allocated from a VG.
4. **Filesystem:** Organizes data on the LV.
5. **Mount point:** Makes the filesystem accessible in the directory tree.
6. **Extending storage:** Check VG free space, extend the LV, and ensure the filesystem is resized.
7. **Persistent mounting:** Configure and validate `/etc/fstab`.
8. **Data safety:** Verify every target device, keep backups, and be particularly careful when formatting, removing or shrinking storage.

## References

- [Red Hat Enterprise Linux 9: Configuring and managing logical volumes](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/configuring_and_managing_logical_volumes/index)
- `man lvm`
- `man pvcreate`
- `man vgcreate`
- `man lvcreate`
- `man lvextend`
- `man xfs_growfs`
- `man resize2fs`

---

**Project:** Linux System Administration — Project 2  
**Topic:** Logical Volume Management (LVM)  
**Environment:** CentOS Virtual Machine  
**Status:** Learning notes and practical lab guide

