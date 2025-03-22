## mount / umount

举例：硬盘挂载

```bash
lsblk -ap
```

`lsblk -ap`在类Unix操作系统（如Linux）中使用的命令，显示系统中所有可用的块设备（如硬盘驱动器、分区、USB驱动器等）的列表，包括它们的详细信息。输出会包括设备的名称、挂载点、分区大小、分区类型等信息。

`lsblk`（list block devices）的缩写，其中：

- `ls` 表示列出
- `blk` 表示块设备
- `-a` 表示显示所有设备，包括没有挂载的设备
- `-p` 表示显示更多信息，例如设备大小、挂载点等

```bash

(base) nvidia@tegra-ubuntu:~$ lsblk -ap
NAME              MAJ:MIN RM   SIZE RO TYPE MOUNTPOINTS
/dev/loop0          7:0    0     4K  1 loop /snap/bare/5
/dev/loop1          7:1    0  68.8M  1 loop /snap/core22/1666
/dev/loop2          7:2    0  68.8M  1 loop /snap/core22/1720
/dev/loop3          7:3    0 251.1M  1 loop /snap/firefox/5360
/dev/loop4          7:4    0 483.3M  1 loop /snap/gnome-42-2204/178
/dev/loop5          7:5    0  91.7M  1 loop /snap/gtk-common-themes/1535
/dev/loop6          7:6    0  38.6M  1 loop /snap/snapd/23259
/dev/loop7          7:7    0    16M  1 loop 
/dev/loop8          7:8    0     0B  0 loop 
/dev/sda            8:0    1  14.4G  0 disk 
└─/dev/sda1         8:1    1  14.4G  0 part /media/nvidia/VAGRANT
/dev/zram0        252:0    0   1.9G  0 disk [SWAP]
/dev/zram1        252:1    0   1.9G  0 disk [SWAP]
/dev/zram2        252:2    0   1.9G  0 disk [SWAP]
/dev/zram3        252:3    0   1.9G  0 disk [SWAP]
/dev/nvme0n1      259:0    0 953.9G  0 disk 
├─/dev/nvme0n1p1  259:1    0 952.4G  0 part /
├─/dev/nvme0n1p2  259:2    0   128M  0 part 
├─/dev/nvme0n1p3  259:3    0   768K  0 part 
├─/dev/nvme0n1p4  259:4    0  31.6M  0 part 
├─/dev/nvme0n1p5  259:5    0   128M  0 part 
├─/dev/nvme0n1p6  259:6    0   768K  0 part 
├─/dev/nvme0n1p7  259:7    0  31.6M  0 part 
├─/dev/nvme0n1p8  259:8    0    80M  0 part 
├─/dev/nvme0n1p9  259:9    0   512K  0 part 
├─/dev/nvme0n1p10 259:10   0    64M  0 part /boot/efi
├─/dev/nvme0n1p11 259:11   0    80M  0 part 
├─/dev/nvme0n1p12 259:12   0   512K  0 part 
├─/dev/nvme0n1p13 259:13   0    64M  0 part 
├─/dev/nvme0n1p14 259:14   0   400M  0 part 
└─/dev/nvme0n1p15 259:15   0 479.5M  0 part 
/dev/nvme1n1      259:16   0 119.2G  0 disk 

```

创建挂载文件夹

```bash
# 创建挂载文件夹
mkdir /mnt/udisk
```

我的挂载的U盘是 `/dev/sda1`

```bash
sudo mount /dev/sda1 /mnt/udisk
```

**卸除**
在Windows下当我们用完U盘后，在我们取下U盘前我们先要弹出操作，同样在Linux下我们也要删除挂起点，命令如下：

```
umount /dev/sda1 /mnt/udisk 
或 
umount /dev/sda1
```

**注意：如果不把U盘给umount掉，可能会造成数据的丢失。**

Reference:

[linux 挂载和识别u盘 ](https://www.cnblogs.com/damoblog/p/18124370 "发布于 2024-04-09 17:14")

### issues

```
Error mounting /dev/sda1 at /media/XXXX: Command-line `mount -t "ntfs" -o
```

sudo fdisk -l   # 查看分区挂载情况

sudo ntfsfix /dev/sdb1 # 修复挂载错误的相应的分区

ref:

[一行命令解决Ubuntu不能挂载移动硬盘问题Error mounting /dev/sda1 at /media/XXXX: Command-line `mount -t &#34;ntfs&#34; -o](https://blog.csdn.net/cheneykl/article/details/79203457)
