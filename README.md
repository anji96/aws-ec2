EC2- EBS

Attach a volume (ex: 10 GB) to an existing EC2 instance

1) Before attach:

   [ec2-user@ip-10-2-1-196 ~]$ lsblk
NAME      MAJ:MIN RM SIZE RO TYPE MOUNTPOINTS
xvda      202:0    0   8G  0 disk
├─xvda1   202:1    0   8G  0 part /
├─xvda127 259:0    0   1M  0 part
└─xvda128 259:1    0  10M  0 part /boot/efi


2) After attach a volume:

   [ec2-user@ip-10-2-1-196 ~]$ lsblk
NAME      MAJ:MIN RM SIZE RO TYPE MOUNTPOINTS
xvda      202:0    0   8G  0 disk
├─xvda1   202:1    0   8G  0 part /
├─xvda127 259:0    0   1M  0 part
└─xvda128 259:1    0  10M  0 part /boot/efi
xvdd      202:48   0  10G  0 disk

======================================
   ec2-user@ip-10-2-1-196 ~]$ **sudo fdisk -l**
Disk /dev/xvda: 8 GiB, 8589934592 bytes, 16777216 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disklabel type: gpt
Disk identifier: 4CE0A2D2-02FE-4503-B979-123E302AB739

Device       Start      End  Sectors Size Type
/dev/xvda1   24576 16777182 16752607   8G Linux filesystem
/dev/xvda127 22528    24575     2048   1M BIOS boot
/dev/xvda128  2048    22527    20480  10M EFI System

Partition table entries are not in disk order.


Disk** /dev/xvdd: 10 GiB,** 10737418240 bytes, 20971520 sectors
Units: sectors of 1 * 512 = 512 bytes
=========
[ec2-user@ip-10-2-1-196 ~]$ sudo file -s /dev/xvdd
/dev/xvdd: data

=====================  ====== Create FS
[ec2-user@ip-10-2-1-196 ~]$ sudo mkfs -t xfs /dev/xvdd
meta-data=/dev/xvdd              isize=512    agcount=4, agsize=655360 blks
         =                       sectsz=512   attr=2, projid32bit=1
         =                       crc=1        finobt=1, sparse=1, rmapbt=0
         =                       reflink=1    bigtime=1 inobtcount=1 nrext64=0
         =                       exchange=0
data     =                       bsize=4096   blocks=2621440, imaxpct=25
         =                       sunit=0      swidth=0 blks
naming   =version 2              bsize=4096   ascii-ci=0, ftype=1, parent=0
log      =internal log           bsize=4096   blocks=16384, version=2
         =                       sectsz=512   sunit=0 blks, lazy-count=1
realtime =none                   extsz=4096   blocks=0, rtextents=0
[ec2-user@ip-10-2-1-196 ~]$

=================================
[ec2-user@ip-10-2-1-196 ~]$ sudo file -s /dev/xvdd
/dev/xvdd: SGI XFS filesystem data (blksz 4096, inosz 512, v2 dirs)

=======================
[ec2-user@ip-10-2-1-196 ~]$ sudo file -s /dev/xvdd
/dev/xvdd: SGI XFS filesystem data (blksz 4096, inosz 512, v2 dirs)
[ec2-user@ip-10-2-1-196 ~]$
[ec2-user@ip-10-2-1-196 ~]$
[ec2-user@ip-10-2-1-196 ~]$
[ec2-user@ip-10-2-1-196 ~]$ sudo mkdir /myebsvolume
[ec2-user@ip-10-2-1-196 ~]$ sudo mount /dev/xvdd /myebsvolume

============



Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
[ec2-user@ip-10-2-1-196 ~]$ sudo file -s /dev/xvdd
