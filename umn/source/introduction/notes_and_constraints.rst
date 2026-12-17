:original_name: sfs_01_0011.html

.. _sfs_01_0011:

Notes and Constraints
=====================

General
-------

-  SFS supports the NFSv3 protocol only. The default export options are **rw**, **no_root_squash**, **no_all_squash**, and **sync**.
-  Currently, SFS does not support replication.
-  Currently, SFS does not support cross-region access.
-  SFS Capacity-Oriented is not suitable for file storage scenarios requiring low latency and high IOPS, such as database services, website building, and code storage.

SFS Capacity-Oriented
---------------------

-  SFS Capacity-Oriented can be accessed only on the intranet and used only on the cloud.

-  NFSv3 is supported (NFSv4 is not supported).
-  A maximum of 10,000 compute nodes can be mounted to and access a single file system at the same time.
-  The maximum capacity of a single file system is 2 PB, and that of a single file is 240 TB.
-  Multi-VPC access is supported. You can add a maximum of 20 VPCs for one file system and create a maximum of 400 ACL rules for all added VPCs.

General Purpose File System
---------------------------

-  Only the NFSv3 protocol is supported (NFSv4 is not supported).

-  General purpose file systems can only be accessed over the intranet.

-  A single directory can contain a maximum of 30 million files.

-  General purpose file systems cannot be mounted to 32-bit Linux servers.

-  The name of a general purpose file system must be globally unique. It cannot be the same as the name of any existing general purpose file system or one created by any other user. And it cannot be changed after the file system is created.

-  If a general purpose file system is deleted, you can create a new file system with the same name after at least 12 hours.

-  General purpose file systems cannot be mounted to Windows servers.

-  General purpose file systems' root directory permissions cannot be changed.

-  When general purpose file systems are used as the storage backend of CCE or CCI, you need to empty the file systems before you can delete any PVCs or PVs. If you directly delete the PVCs or PVs, the file systems may fail to be deleted. Check whether the file systems are deleted on the General Purpose File System console.

   Deleting PVCs or PVs takes some time. The billing does not end until the corresponding general purpose file systems are deleted.

-  When creating an encrypted general purpose file system on the console, you can select only a custom KMS key in the default project. Custom KMS keys in other projects are not supported. To use a custom KMS key in a non-default project, call the API for creating a file system and specify the project ID associated with the KMS key in the request header.

SFS Turbo
---------

-  Only the NFSv3 protocol is supported (NFSv4 is not supported).
-  A maximum of 500 compute nodes can be mounted to and access a single file system at the same time.
-  An SFS Turbo Standard or Performance file system can be up to 32 TB, a Standard-Enhanced or Performance-Enhanced file system can be up to 320 TB, and a 20 MB/s/TiB, 40 MB/s/TiB, 125 MB/s/TiB, 250 MB/s/TiB, 500 MB/s/TiB, or 1,000 MB/s/TiB file system can be up to 1 PB.
-  A single file in a Standard, Performance, Standard-Enhanced, or Performance-Enhanced file system can be up to 16 TB, and a single file in a 20 MB/s/TiB, 40 MB/s/TiB, 125 MB/s/TiB, 250 MB/s/TiB, 500 MB/s/TiB, or 1,000 MB/s/TiB file system can be up to 320 TB.
-  Maximum number of files supported by a single file system = Capacity/16. For example, the maximum number of files supported by a 500 GB file system is 32,768,000 (500 GB/16 KB = 500 x 1024 x 1024/16).
-  By default, a single directory can contain a maximum of 20 million files.

   .. note::

      If you need to perform operations such as **ls**, **du**, **cp**, **chmod**, or **chown** on an entire directory, you are advised to store no more than 500,000 files or subdirectories in a single directory level. Otherwise, requests may take a long time as the NFS protocol needs to send a large number of traversal requests to the server, causing requests to queue up.

-  The maximum full path is 4,096 bytes, and the maximum file name length is 255 bytes.
-  The maximum soft link length is 1,024 bytes.
-  The maximum number of hard links is 255.
-  The maximum directory depth is 100 layers.
