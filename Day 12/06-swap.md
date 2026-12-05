# 6. Swap management

## 6.1 What is swap?

Swap is disk-backed space that Linux can use as backing storage for memory pages. It can be configured as a swap partition, an LVM logical volume, or a swap file.

Swap is not a replacement for sufficient RAM. Heavy swapping can reduce system performance.

## 6.2 Inspect swap

```bash
swapon --show
free -h
cat /proc/swaps
```

## 6.3 Swap-file example

Only use an appropriately sized file on a filesystem that supports the required swap-file behavior. On XFS, a normal swap file can be used; follow the distribution's documented procedure.

Example using `fallocate`:

```bash
sudo fallocate -l 1G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
swapon --show
```

If `fallocate` is unsuitable for the filesystem or environment, use a supported alternative such as creating the file with `dd`, according to the distribution documentation.

To make it persistent, add an entry to `/etc/fstab`:

```text
/swapfile none swap defaults 0 0
```

Validate the configuration and test with care.

Disable the swap file:

```bash
sudo swapoff /swapfile
```

Do not delete a swap file while it is active. Disable it first, then remove it only if it is no longer needed and its configuration has been updated.
