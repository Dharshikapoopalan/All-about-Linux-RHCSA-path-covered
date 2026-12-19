# Project 2: Linux Storage Management Using LVM

**Platform:** CentOS / RHEL-compatible Linux  
**Level:** Beginner to intermediate  
**Focus:** Linux administration, disk management, LVM, filesystems, persistent mounts, and storage expansion

## Project scenario

A company’s CentOS server is running out of storage. As the Linux administrator, you must add new disks, configure Logical Volume Manager (LVM), create separate storage areas for project files and backups, configure persistent mounts, and expand a logical volume when capacity becomes limited.

> **Safety first:** These instructions assume `/dev/sdb` and `/dev/sdc` are new, empty lab disks. Device names can differ. Always verify with `lsblk` and `sudo fdisk -l` before modifying disks. Never run disk-modifying commands on the operating-system disk or a disk containing data you need.

## Objectives

- Identify newly attached block devices.
- Initialize Physical Volumes (PVs).
- Combine PVs into a Volume Group (VG).
- Create Logical Volumes (LVs).
- Create XFS filesystems and mount them.
- Configure persistent mounts through `/etc/fstab`.
- Extend a logical volume and its filesystem online.
- Verify capacity and troubleshoot common storage issues.
- Document the work as a practical portfolio project.

## Architecture

Example lab design (actual usable capacity will be slightly lower than raw disk capacity):

```text
Two additional virtual disks
  /dev/sdb (5 GB)      /dev/sdc (5 GB)
          \              /
           Physical Volumes (PVs)
                    |
             vg_company (VG)
             /             \
    lv_projects (3 GB)   lv_backups (2 GB)
       /projects            /backups

Remaining VG capacity is reserved for later expansion.
```

## Prerequisites

- A CentOS or RHEL-compatible virtual machine.
- Two additional empty virtual disks, approximately 5 GB each.
- Root privileges or a user with `sudo`.
- A snapshot or other recovery option for the lab VM, if available.

If you are using a cloud VM, attach the disks through the cloud provider’s disk management interface first. If you are using a local hypervisor, add the disks through its virtual-machine settings.

## Step 1 — Identify the disks

```bash
lsblk
sudo fdisk -l
```

Identify the two newly attached empty disks. The rest of this guide uses `/dev/sdb` and `/dev/sdc` as examples. Substitute the correct device names if yours differ.

## Step 2 — Create Physical Volumes

```bash
sudo pvcreate /dev/sdb /dev/sdc
sudo pvs
sudo pvdisplay
```

`pvcreate` initializes the devices for use by LVM. It does not create a mountable filesystem.

## Step 3 — Create a Volume Group

```bash
sudo vgcreate vg_company /dev/sdb /dev/sdc
sudo vgs
sudo vgdisplay vg_company
```

The Volume Group pools capacity from both Physical Volumes.

## Step 4 — Create Logical Volumes

```bash
sudo lvcreate -L 3G -n lv_projects vg_company
sudo lvcreate -L 2G -n lv_backups vg_company
sudo lvs
```

The remaining free capacity in `vg_company` will be used for the expansion exercise.

## Step 5 — Create XFS filesystems

```bash
sudo mkfs.xfs /dev/vg_company/lv_projects
sudo mkfs.xfs /dev/vg_company/lv_backups
```

`mkfs.xfs` creates a filesystem on each new logical volume. **Do not rerun these commands on volumes containing data you need to preserve**; formatting can destroy existing filesystem data.

## Step 6 — Create mount points and mount the filesystems

```bash
sudo mkdir -p /projects
sudo mkdir -p /backups

sudo mount /dev/vg_company/lv_projects /projects
sudo mount /dev/vg_company/lv_backups /backups

df -hT
lsblk
```

- `/projects` is the storage area for project files.
- `/backups` is the storage area for backup files.

## Step 7 — Configure persistent mounts

First, retrieve each filesystem UUID:

```bash
sudo blkid /dev/vg_company/lv_projects
sudo blkid /dev/vg_company/lv_backups
```

Back up the existing mount configuration before editing it:

```bash
sudo cp -a /etc/fstab /etc/fstab.bak
sudo vi /etc/fstab
```

Add two lines, replacing the placeholders with the actual UUIDs returned by `blkid`:

```text
UUID=<projects-UUID> /projects xfs defaults 0 0
UUID=<backups-UUID>  /backups  xfs defaults 0 0
```

Validate the file before rebooting:

```bash
sudo findmnt --verify
sudo mount -a
df -hT
```

Do not reboot until the entries have been checked and any errors resolved. `/etc/fstab` configures filesystems to be mounted automatically during boot.

## Step 8 — Test the mount points

```bash
sudo touch /projects/project1.txt
sudo touch /projects/project2.txt
sudo touch /backups/backup1.txt

ls -l /projects
ls -l /backups
df -hT
sudo lvs
sudo vgs
```

Explain the purpose of each command:

| Command | What it shows |
|---|---|
| `lsblk` | Block devices and their relationships |
| `pvs` | Physical Volume information |
| `vgs` | Volume Group size and free capacity |
| `lvs` | Logical Volume sizes and attributes |
| `df -hT` | Mounted filesystem capacity, usage, and type |
| `findmnt` | Mounted filesystem tree and mount details |
| `blkid` | Filesystem identifiers and types |

## Step 9 — Extend a logical volume

### Scenario

The projects team reports that `/projects` needs more capacity. Increase `lv_projects` from 3 GB to 4 GB without recreating the logical volume.

Check the current capacity and free space:

```bash
df -hT /projects
sudo vgs
sudo lvs
```

Extend the LV and request filesystem resizing in the same operation:

```bash
sudo lvextend -r -L 4G /dev/vg_company/lv_projects
```

Verify:

```bash
sudo lvs
df -hT /projects
```

The `-r` option requests filesystem resizing along with the logical-volume extension. XFS supports growing while mounted, so the filesystem can normally be expanded online.

**Important:** The Volume Group must have sufficient free extents. If it does not, the administrator must add capacity to the VG (for example, attach and initialize another disk, then use `vgextend`) or choose a different capacity plan. Do not reduce an XFS filesystem; XFS does not support shrinking.

## Step 10 — Optional extension exercise: add another disk

Only do this after attaching a third new, empty disk and confirming its device name.

Example assumes the new disk is `/dev/sdd`:

```bash
lsblk
sudo pvcreate /dev/sdd
sudo vgextend vg_company /dev/sdd
sudo pvs
sudo vgs
```

This adds the new PV's capacity to the existing Volume Group. Verify the device name carefully before running `pvcreate`.

## Troubleshooting exercises

1. **`mount -a` reports an error:** Check UUIDs, filesystem type, mount-point spelling, and `/etc/fstab` syntax. Use `sudo findmnt --verify`.
2. **`lvextend` says there is not enough free space:** Run `sudo vgs` and inspect `VFree`. Add capacity to the VG or revise the requested size.
3. **The mount point appears empty:** Confirm the filesystem is mounted with `findmnt /projects` and inspect `df -hT`. Files written to a directory before a filesystem is mounted can be hidden beneath the mounted filesystem.
4. **A device name is different from the guide:** Use `lsblk` to identify the correct device; never assume `/dev/sdb` or `/dev/sdc`.
5. **The filesystem does not mount after a reboot:** Check `/etc/fstab`, UUIDs, and boot logs. Correct errors before attempting another reboot.

## Student assignment

Complete each task and record the commands and verification output in your lab notes.

- [ ] Identify the two new disks.
- [ ] Create two PVs and `vg_company`.
- [ ] Create `lv_projects` and `lv_backups`.
- [ ] Format both LVs with XFS.
- [ ] Mount them at `/projects` and `/backups`.
- [ ] Configure and validate persistent mounts.
- [ ] Create test files in both locations.
- [ ] Extend `/projects` to 4 GB and verify the new size.
- [ ] Explain what happens when a VG runs out of free space.
- [ ] Explain the difference between `pvs`, `vgs`, `lvs`, and `df -hT`.
- [ ] Add a troubleshooting note for one issue encountered.

## Suggested repository evidence

Include in your GitHub repository:
- This README.
- Terminal screenshots showing `pvs`, `vgs`, `lvs`, `lsblk`, and `df -hT`.
- A short troubleshooting log (remove hostnames, public IPs, usernames, and other sensitive details).
- A brief reflection describing what you learned and how you verified the changes.

## Cleanup

This lab creates filesystems and changes storage configuration. Do not remove LVs, VGs, or PVs until you are certain that no data is needed. If you want to reset the lab, first unmount the filesystems and carefully plan the reverse operations. Do not run destructive cleanup commands blindly.

## Completion criteria

The project is complete when both filesystems are mounted, mounts are configured persistently, the logical volume expansion is verified, and the student can explain the PV → VG → LV → filesystem → mount-point relationship.
