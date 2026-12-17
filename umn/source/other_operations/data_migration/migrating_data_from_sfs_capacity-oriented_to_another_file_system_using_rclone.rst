:original_name: sfs_03_0036.html

.. _sfs_03_0036:

Migrating Data from SFS Capacity-Oriented to Another File System Using rclone
=============================================================================

Solution Overview
-----------------

You can migrate data from SFS Capacity-Oriented to General-Purpose File System or SFS Turbo.

This solution uses a Linux ECS to connect the SFS Capacity-Oriented file system and destination file system for data migration.

Constraints
-----------

-  Only Linux ECSs can be used for data migration.
-  The Linux ECS, SFS Capacity-Oriented file system, and destination file system must be in the same VPC. If the destination file system is a general-purpose file system, you need to configure a VPC endpoint.
-  Incremental migration is supported, so you can only migrate the changed data. You can run the data synchronization command multiple times to implement incremental migration until data on the source and destination is the same.

Prerequisites
-------------

-  A Linux ECS has been created.
-  An EIP has been bound to the Linux ECS to ensure that the ECS can access the Internet to download the rclone tool.
-  The SFS Capacity-Oriented file system and a destination file system have been created, and their mount addresses have been obtained.

Procedure
---------

#. Log in to the ECS console.

#. Log in to the created Linux ECS, which can access both the SFS Capacity-Oriented and the destination file systems.

#. Mount the SFS Capacity-Oriented file system, which is *file system 1* in this example.

   .. code-block::

      mount -t nfs -o vers=3,timeo=600,noresvport,nolock <mount-address-of-file-system-1> /mnt/src

#. Mount the general-purpose file system or SFS Turbo file system, which is *file system 2* in this example.

   .. code-block::

      mount -t nfs -o vers=3,timeo=600,noresvport,nolock <mount-address-of-file-system-2> /mnt/dst

#. Install the rclone tool on the Linux ECS.

   .. code-block::

      wget https://downloads.rclone.org/v1.53.4/rclone-v1.53.4-linux-amd64.zip --no-check-certificate
      unzip rclone-v1.53.4-linux-amd64.zip
      chmod 0755 ./rclone-*/rclone
      cp ./rclone-*/rclone /usr/bin/
      rm -rf ./rclone-*

   .. note::

      rclone does not retain the file permissions or owner group information from the source. Use rsync if you have such requirements.

#. Synchronize data to the destination file system.

   .. code-block::

      rclone copy /mnt/src /mnt/dst -P --transfers 32 --checkers 64 --links --create-empty-src-dirs

   .. note::

      The parameters are described as follows. Set **transfers** and **checkers** based on the system specifications.

      -  **/mnt/src**: the source path
      -  **/mnt/dst**: the destination path
      -  **--transfers**: the number of files that can be transferred concurrently
      -  **--checkers**: The number of local files that can be scanned concurrently.
      -  **-P**: The data copy progress.
      -  **--links**: replicates the symbolic links from the source and saves them as symbolic links in the destination. Parameter **--links** is optional. Use either **--links** or **--copy-links** based on your requirements.
      -  **--copy-links**: replicates the content of files to which the symbolic links point and saves them as files rather than symbolic links in the destination. Parameter **--copy-links** is optional. Use either **--links** or **--copy-links** based on your requirements.
      -  **--create-empty-src-dirs**: replicates the empty directories from the source to the destination.

   After data synchronization is complete, go to the destination directory to check whether data is successfully migrated.

Verification
------------

#. Log in to the Linux ECS.

#. Run the following commands on the destination server to verify data integrity. If the file count on the source and destination is the same, the file count verification is passed.

   .. code-block::

      find /mnt/src -type f | wc -l
      find /mnt/dst -type f | wc -l

   .. note::

      -  **find**: the command to search for files
      -  **-type f**: searches only for files, excluding directories and symbolic links.
      -  **wc -l**: counts the number of output lines to obtain the file count.

#. Run the following commands to compare the data size on the source and destination. If the data size on the source and destination is the same, the data size verification is passed.

   .. code-block::

      du -sh /mnt/src/
      du -sh /mnt/dst/

   .. note::

      -  **du**: the command to collect disk usage statistics
      -  **-s**: displays only the total size, without listing subdirectories level by level.
      -  **-h**: converts and displays the size in a human-readable unit, for example, KB, MB, or GB.

#. Run the following command to check for file differences. The **rclone check** command outputs a list of file differences.

   .. code-block::

      rclone check /mnt/src /mnt/dst --one-way

   .. note::

      -  **rclone check**: checks whether the files in both systems are consistent.
      -  **--one-way**: checks only the differences from the source to destination (files that exist in the source but are missing in the destination, or files with different content). It does not check for redundant files on the destination.

   If the file count and data size match and **rclone check** returns no differences, the data migration is complete.
