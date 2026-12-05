# RHCSA – Linux Storage Management

## Overview

This repository contains practical exercises, Linux commands, theoretical explanations, and troubleshooting scenarios related to RHCSA storage management.

The practical exercises are performed using Linux virtual machines hosted on Microsoft Azure.

## Topics Covered

### 1. Disk Management
- Linux block devices
- `lsblk`
- `fdisk`
- `parted`
- Disk identification

### 2. Partition Management
- Master Boot Record (MBR)
- GUID Partition Table (GPT)
- Primary partitions
- Extended partitions
- Logical partitions
- MBR magic number

### 3. Filesystem Management
- XFS
- EXT4
- Filesystem creation
- Filesystem identification
- Mounting and unmounting

### 4. Persistent Mounting
- UUID
- `/etc/fstab`
- `mount -a`
- `findmnt`

### 5. Logical Volume Management
- Physical Volumes (PV)
- Volume Groups (VG)
- Logical Volumes (LV)
- Creating logical volumes
- Extending logical volumes
- Growing filesystems

### 6. Swap Management
- Swap space
- Swap partitions
- Swap files
- `swapon`
- `swapoff`

## Practical Environment

- Cloud Platform: Microsoft Azure
- Operating System: Linux
- Disk Management: parted / fdisk
- Filesystem: XFS
- Storage Management: LVM

## Learning Objectives

By completing these exercises, students should be able to:

1. Identify and inspect Linux storage devices.
2. Create and manage disk partitions.
3. Understand MBR and GPT partitioning schemes.
4. Create XFS and EXT4 filesystems.
5. Mount and unmount filesystems.
6. Configure persistent filesystem mounting.
7. Create and manage LVM storage.
8. Extend logical volumes and filesystems.
9. Troubleshoot common Linux storage problems.

## Disclaimer

All practical exercises should be performed on dedicated lab disks. Verify disk identifiers before running partitioning, formatting, or removal commands.
