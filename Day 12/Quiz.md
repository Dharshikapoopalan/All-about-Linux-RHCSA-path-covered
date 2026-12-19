1. What is a disk partition?

2. What does LVM stand for?

3. What is the main difference between a traditional partition and an LVM logical volume?

4. Can we create a filesystem directly on a traditional partition?

5. What are PV, VG, and LV in LVM?

6. Does LVM replace the need for a filesystem?


**Practical scenario questions**

Question 7

**You have a 20 GB disk. You create a traditional 10 GB partition. Later, you need 15 GB for that partition. What challenges might you face? How could LVM help?**

Tests: resizing, free space, storage flexibility.


Question 8

**You have two 10 GB disks. Can you use both disks to create one 15 GB logical volume with LVM?**

Tests: PVs, VGs, and LVs.


Question 9

**You created a 5 GB LV, but your VG has another 10 GB free. Can you increase the LV to 8 GB without creating a new partition?**

Tests: extending an LV.


Question 10

**If you delete a logical volume, will the data remain accessible just because the physical disk still exists?**

Tests: storage layers and data safety.

Question 11

**Does increasing an LV's size automatically increase the filesystem size?**

Tests: LV versus filesystem.


Question 12

**Can LVM combine storage from multiple physical disks? Does a traditional partition do the same thing by itself?**

Tests: architecture.
