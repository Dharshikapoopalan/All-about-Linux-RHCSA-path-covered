# 2. MBR, GPT, and partition management

## 2.1 What is a partition table?

A partition table describes how a disk is divided into partitions. It is metadata on the disk; it is not the filesystem itself.

Two common partition-table formats are:

- **MBR** – Master Boot Record; GNU Parted calls this label `msdos`.
- **GPT** – GUID Partition Table.

## 2.2 MBR structure

The traditional MBR is the first 512-byte sector of a disk. Its conventional layout is:

| Region | Size | Purpose |
|---|---:|---|
| Bootstrap/boot code area | 446 bytes | Initial boot code and related data |
| Partition table | 64 bytes | Four entries, 16 bytes each |
| Signature | 2 bytes | `0x55AA` |
| **Total** | **512 bytes** | One sector |

The signature bytes are stored as `0x55` at byte offset 510 and `0xAA` at offset 511.

The MBR partition table has four entries. These are often informally called partition entries 1–4 (P1–P4). They are not four special bootloader stages. Each 16-byte entry describes a partition.

### Primary, extended, and logical partitions

- MBR allows up to four primary partition entries.
- One of those entries may describe an extended partition.
- The extended partition acts as a container for logical partitions.
- Logical partitions are traditionally numbered from 5, such as `/dev/sda5`.

```mermaid
flowchart TD
    A[MBR partition table: four entries] --> P1[Entry 1: Primary]
    A --> P2[Entry 2: Extended]
    A --> P3[Entry 3: Primary]
    A --> P4[Entry 4: Unused]
    P2 --> L5[Logical partition 5]
    P2 --> L6[Logical partition 6]
    P2 --> L7[Logical partition 7]
```

### What is the MBR magic number?

The final two bytes of the traditional MBR sector contain the signature `0x55AA`. It is a boot-sector signature, not a password or encryption key.

### MBR and the bootloader

In a traditional BIOS boot flow, firmware selects a boot device and executes its initial boot code. The MBR bootstrap area can contain initial bootloader code that transfers control to a later bootloader stage.

Do not confuse the 446-byte MBR bootstrap area with the complete GRUB bootloader. Modern Linux boot setups can use different arrangements, especially with UEFI and GPT.

## 2.3 GPT

GPT means GUID Partition Table. It is the modern partitioning scheme commonly used with UEFI systems.

GPT includes:

- A protective MBR for compatibility with older disk tools.
- A primary GPT header and partition-entry array.
- A backup GPT header and partition-entry array near the end of the disk.
- Partition type GUIDs and unique partition GUIDs.

Many common GPT tools support 128 partition entries by default, but the actual limit depends on the partition-entry array size and implementation.

GPT supports disks much larger than the traditional MBR limit. The often-quoted MBR limit of about 2 TiB assumes 512-byte logical sectors.

```mermaid
flowchart LR
    A[Protective MBR] --> B[Primary GPT header]
    B --> C[Primary partition entries]
    C --> D[Usable partition area]
    D --> E[Backup partition entries]
    E --> F[Backup GPT header]
```

## 2.4 MBR vs GPT

| Feature | MBR (`msdos`) | GPT (`gpt`) |
|---|---|---|
| Partition entries | Four primary entries | Commonly 128 by default |
| Extended/logical partitions | Supported | Not needed |
| Backup partition metadata | No standard backup table | Backup header and entries |
| Large disks | Traditional 512-byte-sector limit around 2 TiB | Supports much larger disks |
| Typical boot association | Legacy BIOS | Commonly UEFI |
| Modern general-purpose choice | Mainly legacy compatibility | Usually preferred |

GPT is not restricted to UEFI for data disks. A system's boot configuration depends on firmware, bootloader, and operating-system support.

## 2.5 Why does Parted use `msdos`?

In GNU Parted, `msdos` is the label name for the traditional MBR partition table. It does not mean that the operating system is MS-DOS.

Examples:

```bash
# Inspect a disk
sudo parted /dev/sdb print

# Create an MBR partition table - DESTRUCTIVE
sudo parted -s /dev/sdb mklabel msdos

# Create a GPT partition table - DESTRUCTIVE
sudo parted -s /dev/sdb mklabel gpt
```

Use `mklabel` only on a confirmed empty/disposable disk or when intentionally replacing its partition table after a verified backup. It can make existing partitions inaccessible.

## 2.6 What does `-s` mean?

For GNU Parted, `-s` means script mode (also called `--script`). It suppresses interactive prompts and is useful in scripts or repeatable command sequences.

```bash
sudo parted -s /dev/sdb print
sudo parted --script /dev/sdb print
```

Interactive mode:

```bash
sudo parted /dev/sdb
(parted) print
(parted) quit
```

Script mode does not make a destructive command safe. It can make destructive operations easier to run without interactive confirmation, so verify every target.

## 2.7 Creating a partition with Parted

First inspect the target disk:

```bash
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS
sudo parted /dev/sdb print
```

On a confirmed disposable data disk with an MBR label, an example partition command is:

```bash
sudo parted -s /dev/sdb mkpart primary xfs 1MiB 2000MiB
```

The command targets the **whole disk** `/dev/sdb`, not a partition such as `/dev/sdb2`.

Breakdown:

- `parted`: partition editor.
- `-s`: script mode.
- `/dev/sdb`: whole target disk.
- `mkpart`: create a partition.
- `primary`: MBR partition type.
- `xfs`: filesystem-type hint; it does **not** create an XFS filesystem.
- `1MiB`: start position.
- `2000MiB`: end position.

The resulting partition name depends on the disk and partition layout. It may be `/dev/sdb1` or another partition number. Always check:

```bash
lsblk
sudo parted -s /dev/sdb print
```

To display positions in sectors:

```bash
sudo parted /dev/sdb unit s print
```

## 2.8 fdisk basics

```bash
sudo fdisk -l
sudo fdisk /dev/sdb
```

Common interactive keys:

| Key | Meaning |
|---|---|
| `m` | Help |
| `p` | Print partition table |
| `n` | Add a partition |
| `d` | Delete a partition |
| `t` | Change partition type |
| `w` | Write changes and exit |
| `q` | Quit without writing changes |

`w` commits changes. `q` exits without committing pending changes.

After partition-table changes, the kernel may need to reread the table:

```bash
sudo partprobe /dev/sdb
lsblk
```

If the device is busy, the kernel may not be able to reread the table immediately. Do not force changes on a mounted or active disk; investigate and plan a safe maintenance window.
