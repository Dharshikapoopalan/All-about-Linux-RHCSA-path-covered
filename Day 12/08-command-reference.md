# 8. Command quick reference

| Command | Purpose |
|---|---|
| `lsblk` | List block devices |
| `lsblk -f` | Show filesystem details |
| `fdisk -l` | List partition tables |
| `parted <disk> print` | Print partition information |
| `parted -s <disk> print` | Print in script mode |
| `parted <disk> unit s print` | Show positions in sectors |
| `blkid` | Show filesystem identifiers |
| `mkfs.xfs <partition>` | Create XFS filesystem |
| `mkfs.ext4 <partition>` | Create ext4 filesystem |
| `mkdir -p <mountpoint>` | Create mount-point directory |
| `mount <source> <mountpoint>` | Mount filesystem |
| `umount <mountpoint>` | Unmount filesystem |
| `findmnt` | Show mount relationships |
| `df -hT` | Show filesystem usage and type |
| `df -i` | Show inode usage |
| `du -sh <directory>` | Summarize directory space |
| `findmnt --verify` | Verify fstab/mount configuration |
| `partprobe <disk>` | Ask kernel to reread partition table |
| `pvs` | Show physical volumes |
| `pvcreate <device>` | Initialize LVM physical volume |
| `vgs` | Show volume groups |
| `vgcreate <vg> <pv>` | Create volume group |
| `vgextend <vg> <pv>` | Add PV to volume group |
| `lvs` | Show logical volumes |
| `lvcreate` | Create logical volume |
| `lvextend` | Extend logical volume |
| `xfs_growfs <mountpoint>` | Grow mounted XFS filesystem |
| `resize2fs <device>` | Resize ext filesystem |
| `swapon --show` | Show active swap |
| `free -h` | Show RAM and swap summary |
| `mkswap <device-or-file>` | Prepare swap area |
| `swapon <device-or-file>` | Enable swap |
| `swapoff <device-or-file>` | Disable swap |

Always read the relevant manual page for exact options:

```bash
man lsblk
man parted
man fdisk
man mkfs.xfs
man fstab
man lvm
man xfs_growfs
```
