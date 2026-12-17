:original_name: sfs_03_0038.html

.. _sfs_03_0038:

Migrating Data from SFS Capacity-Oriented to SFS Turbo Using fpart
==================================================================

Solution Overview
-----------------

This section describes how to use fpart to migrate data from SFS Capacity-Oriented to SFS Turbo. The migration aims to efficiently and securely migrate data while ensuring data integrity and consistency. The entire process includes a full migration (no impact on services), a first incremental migration (no impact on services), unmounting the SFS Capacity-Oriented file system (services are interrupted), a second incremental migration (services are interrupted), and changing the mount point (services are interrupted).

Constraints
-----------

-  This solution applies only to data migration using Linux cloud servers.
-  The Linux ECS, SFS Capacity-Oriented file system, and SFS Turbo file system must be in the same VPC.
-  This solution is not applicable for SFS Capacity-Oriented file systems using CIFS or those mounted on Windows clients.
-  If the SFS Turbo file system is used by a CCE cluster, the CCE cluster must be upgraded to version 1.15+, and the everest add-on version must be later than 1.1.13.

Solution Architecture
---------------------


.. figure:: /_static/images/en-us_image_0000002809376407.png
   :alt: **Figure 1** Process of migrating data from SFS Capacity-Oriented to SFS Turbo

   **Figure 1** Process of migrating data from SFS Capacity-Oriented to SFS Turbo

Preparations
------------

#. Create an SFS Turbo file system in the VPC where the SFS Capacity-Oriented file system resides. If no VPC is available, create one in the same region and then create the SFS Turbo file system. For how to create an SFS Turbo file system, see :ref:`Creating an SFS Turbo File System <en-us_topic_0034428727__section761663912242>`. For details about how to create a VPC, see section "Creating a VPC with a Subnet" in the *Virtual Private Cloud User Guide*.

#. If a Linux ECS is available, skip this step. If not, buy a Linux ECS. You are advised to buy an ECS with 8 or 16 vCPUs. Configure the VPC of the ECS to ensure that the ECS can communicate with the SFS Capacity-Oriented and SFS Turbo file systems.

#. Install the fpart tool on the Linux ECS. Use yum to install the tool on CentOS (install the EPEL source before installing fpart) and use apt to install the tool on Ubuntu.

   a. CentOS

      .. code-block::

         yum install -y epel-release
         yum install -y fpart

   b. Ubuntu

      .. code-block::

         apt-get install -y fpart

#. Create two local mount points on the Linux ECS.

   .. code-block::

      mkdir /mnt/src

   .. code-block::

      mkdir /mnt/dst

#. Obtain the mount addresses of the SFS Capacity-Oriented and SFS Turbo file systems from the console. Then, run the following commands to mount the SFS Capacity-Oriented file system on the **/mnt/src** directory and the SFS Turbo file system on the **/mnt/dst** directory (The directory names must be **/mnt/src** and **/mnt/dst**):

   .. code-block::

      mount -t nfs -o vers=3,timeo=600,nolock <mount-address-of-the-SFS-Capacity-Oriented-file-system> /mnt/src

   .. code-block::

      mount -t nfs -o vers=3,timeo=600,nolock <mount-address-of-the-SFS-Turbo-file-system> /mnt/dst

#. If the mount fails, install the required tool package by referring to section "Mounting an NFS File System to ECSs (Linux)" in the *Scalable File Service Getting Started*.

Procedure
---------

#. Full migration: Migrate all files from the SFS Capacity-Oriented file system to the SFS Turbo file system.

   a. Log in to the ECS using VNC and run the following command to synchronize data:

      .. code-block::

         fpsync -n 500 -f 500 -o "-lptgoDvu --numeric-ids" -v /mnt/src/ /mnt/dst/

      .. note::

         -  **n**: the number of parallel copy threads
         -  **f**: the number of files each thread can copy
         -  **o**: the rsync configuration option
         -  **v**: the output detailed logs
         -  If there are a large number of files, you can run the command concurrently for the subdirectories in **/mnt/src**.
         -  You can adjust the **n** and **f** options based on the file and directory structure.

   b. The default run log files are stored in **/tmp/fpsync**, under which **log** stores task run logs, **parts** stores file partition logs, **queue** stores execution configurations, and **work** stores the copy commands. You can check the task running status based on these logs.

#. First incremental migration: Synchronize the incremental data generated after the full migration to the SFS Turbo file system.

   .. code-block::

      fpsync -n 500 -f 500 -o "-lptgoDvu --numeric-ids" -v /mnt/src/ /mnt/dst/

   .. important::

      Take note of the start time and end time of this operation. This period is approximately equal to how long customer services need to be stopped in the following steps.

#. Unmounting the SFS Capacity-Oriented file system: To prevent new data from being written to the file system, before synchronizing the incremental data, stop the service application that uses the source file system on all ECSs and containers.

   .. caution::

      -  Ensure that the SFS Capacity-Oriented file system is unmounted from all service ECSs (or cloud containers). Otherwise, after the migration, data in the SFS Turbo file system may be inconsistent with that in the SFS Capacity-Oriented file system.
      -  Do not unmount the SFS Capacity-Oriented file system from the ECS that you use to perform the migration.
      -  The operations vary in ECS and CCE scenarios. Refer to the operations based on your scenario.
      -  Ensure that services are stopped when you perform this step.

   **ECS scenario:**

   a. Log in to each service ECS that mounts the SFS Capacity-Oriented file system.

   b. Unmount the SFS Capacity-Oriented file system.

      .. code-block::

         umount -f <local-mount-point>

#. Second incremental migration: Synchronize the incremental data generated after the first incremental migration to the SFS Turbo file system. After the synchronization, data in the SFS Turbo file system will be the same as that in the SFS Capacity-Oriented file system.

   .. code-block::

      fpsync -n 500 -f 500 -o "-lptgoDvu --numeric-ids" -v /mnt/src/ /mnt/dst/

   .. caution::

      -  Check that data in the SFS Turbo file system is the same as that in the SFS Capacity-Oriented file system.
      -  Ensure that services are stopped when you perform this step.

#. Data integrity verification: After the second incremental migration is complete, perform the following operations to verify data integrity. If the file count and data size match and no differences are returned, the data migration is complete.

   a. Compare the file count. Run the following commands on the source and destination servers to check whether the file count is the same:

      .. code-block::

         find /mnt/src -type f | wc -l
         find /mnt/dst -type f | wc -l

      .. note::

         -  **find**: the command to search for files
         -  **/mnt/src**: the source mount point, which is the server directory on which the SFS Capacity-Oriented file system is mounted
         -  **/mnt/dst**: the destination mount point, which is the server directory on which the SFS Turbo file system is mounted
         -  **-type f**: searches only for files, excluding directories and symbolic links.
         -  **wc -l**: counts the number of output lines to obtain the file count.

   b. Compare the data size. Run the following commands on the source and destination servers to check whether the total data size is the same:

      .. code-block::

         du -sh /mnt/src/
         du -sh /mnt/dst/

      .. note::

         -  **du**: the command to collect disk usage statistics
         -  **-s**: displays only the total size, without listing subdirectories level by level.
         -  **-h**: converts and displays the size in a human-readable unit, for example, KB, MB, or GB.
         -  **/mnt/src**: the content in the source mount point, which is the content in the server directory on which the SFS Capacity-Oriented file system is mounted
         -  **/mnt/dst**: the content in the destination mount point, which is the content in the server directory on which the SFS Turbo file system is mounted

   c. Check for differences. Run the following command to use rsync in dry-run mode to check for file differences:

      .. code-block::

         rsync -avuni --delete /mnt/src/ /mnt/dst/ | grep -E "^(<f|<d|>f|>d|cL|cD)"

      .. note::

         -  **-a**: the archive mode, which recursively transfers files and retains attributes such as permissions, owners, and timestamps
         -  **-v**: provides detailed output.
         -  **-u**: skips files that are newer on the destination than on the source.
         -  **-n**: the dry-run mode, which simulates the process without actually copying files
         -  **--delete**: checks for files that exist on the destination but are missing on the source.
         -  **/mnt/src**: the content in the source mount point, which is the content in the server directory on which the SFS Capacity-Oriented file system is mounted (The slash (/) at the end indicates the directory content, not the directory itself.)
         -  **/mnt/dst**: the content in the destination mount point, which is the content in the server directory on which the SFS Turbo file system is mounted (The slash (/) at the end indicates the directory content, not the directory itself.)
         -  **grep -E**: uses extended regular expressions to filter lines with differences.

            -  **<f**: files that exist on the source but are missing on the destination
            -  **<d**: directories that exist on the source but are missing on the destination
            -  **>f**: files that exist on the destination but are missing on the source
            -  **>d**: directories that exist on the destination but are missing on the source
            -  **cL**: lines indicating symbolic link changes
            -  **cD**: lines indicating directory attribute changes

#. Mounting the SFS Turbo file system: Switch the service to the SFS Turbo file system by mounting all service ECSs (or cloud containers) to the SFS Turbo file system.

   **ECS scenario:**

   a. Log in to the service ECS and run the following command to unmount the SFS Capacity-Oriented file system:

      .. code-block::

         umount -f <local-mount-point>

   b. Mount the SFS Turbo file system.

      .. code-block::

         mount -t nfs -o vers=3,nolock <mount-address-of-the-SFS-Turbo-file-system> /mnt/dst

   .. caution::

      -  Ensure that the mount parameters and directories are correct. Otherwise, services may be affected.

#. The customer restores services and checks whether services are normal.

#. After observing the services for a period of time, the customer can release the SFS Capacity-Oriented file system resources to prevent unintended charges.
