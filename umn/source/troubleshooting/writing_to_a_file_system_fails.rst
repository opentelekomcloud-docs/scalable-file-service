:original_name: sfs_01_0125.html

.. _sfs_01_0125:

Writing to a File System Fails
==============================

Symptom
-------

Data fails to be written to the file system mounted to ECSs running the same type of operating system.

Possible Causes
---------------

The ECS security group configuration is incorrect. The port used to communicate with the file system is not enabled.

Fault Diagnosis
---------------

On the security group console, check the port configuration for the target ECS and ensure that required ports are correctly configured.

Solution
--------

#. Log in to the ECS console.

   a. Log in to the management console.
   b. Click |image1| in the upper left corner and select your desired region and project.
   c. Under **Compute**, choose **Elastic Cloud Server**.

#. In the navigation pane on the left, choose **Elastic Cloud Server**. On the page displayed, select the target server. Go to the server details page.

#. Click the **Security Groups** tab and select the target security group. Click **Manage Rule** to go to the security group console.

#. On the displayed page, click the **Inbound Rules** tab and click **Add Rule**. The **Add Inbound Rule** page is displayed. Add rules as follows:

   After an SFS Turbo file system is created, the system automatically opens the inbound security group ports required by NFS to ensure the file system can be successfully mounted on the ECS. The inbound ports required by NFS are 111, 2049, 2051, 2052, and 20048. If you need to modify the opened ports, go to the network console, choose **Access Control** > **Security Groups**, locate the target security group, and modify its rules.

   You are advised to use a separate security group for an SFS Turbo file system to keep it isolated from service nodes.

   For SFS Capacity-Oriented file systems, you must manually add the required inbound and outbound rules to the security groups. For details, see section "Adding a Security Group Rule" in the *Virtual Private Cloud User Guide*. The inbound ports required by the NFS protocol for SFS Capacity-Oriented file systems are 111, 2049, 2051, and 2052. The port required by the DNS server is 53.

#. Click **OK**. Access the file system again for verification.

.. |image1| image:: /_static/images/en-us_image_0000002809496567.png
