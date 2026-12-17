:original_name: sfs_01_0036.html

.. _sfs_01_0036:

Configuring Multi-VPC Access
============================

A VPC enables you to provision logically isolated, configurable, and manageable virtual networks for ECSs, improving the security of cloud resources and simplifying network deployment. When using SFS to share files, a file system and the ECSs need to be in the same VPC.

In addition, VPC can use network access control lists (ACLs) to implement access control. A network ACL is an access control policy system for one or more subnets. Based on inbound and outbound rules, it determines whether data packets are allowed in or out of any associated subnet. In the VPC list of a file system, each time an authorized address is added and corresponding permissions are set, a network ACL is created.

For more information about VPC, see the *Virtual Private Cloud User Guide*.

Scenarios
---------

You can configure multiple VPCs for an SFS Capacity-Oriented or general purpose file system so that ECSs in different VPCs can share the same file system, as long as the VPCs are added as authorized VPCs or the ECS IP addresses are added as authorized IP addresses of the VPC.

This section describes how to configure multi-VPC access for an SFS Capacity-Oriented, or a general purpose file system.

Constraints
-----------

-  You can add a maximum of 20 VPCs for each file system. A maximum of 400 ACL rules for added VPCs can be created. When adding a VPC, the default IP address 0.0.0.0/0 is automatically added.
-  If a VPC added to a file system has been deleted from the VPC console, the IP addresses or IP address ranges of this VPC can still be seen as active in the file system's VPC list. But this VPC can no longer be used and you are advised to delete it from the list.
-  You need to configure a VPC endpoint for each VPC you want to add as an authorized VPC of a general purpose file system. Or, the file system will fail to be mounted.

Procedure for SFS Capacity-Oriented
-----------------------------------

#. Log in to the SFS console.

#. In the file system list, click the name of the target file system. On the displayed page, locate the **Authorizations** area.

#. If no VPCs are available, create one. You can add multiple VPCs for a file system. Click **Add Authorized VPC** to open the **Add Authorized VPC** dialog box, as shown in :ref:`Figure 1 <sfs_01_0036__fig8892193084618>`.

   You can select multiple VPCs from the drop-down list.

   .. _sfs_01_0036__fig8892193084618:

   .. figure:: /_static/images/en-us_image_0000002809376381.png
      :alt: **Figure 1** Adding VPCs

      **Figure 1** Adding VPCs

#. Click **OK**. A successfully added VPC is displayed in the list. When adding a VPC, the default IP address **0.0.0.0/0** is automatically added. The default read/write permission is **Read-write**, the default user permission is **no_all_squash**, and the default root permission is **no_root_squash**.

#. View the VPC information in the VPC list. For details about the parameters, see :ref:`Table 1 <sfs_01_0036__table99851739124510>`.

   .. _sfs_01_0036__table99851739124510:

   .. table:: **Table 1** Parameter description

      +-------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | Parameter                     | Description                                                                                                                                                                                                                                                                                     |
      +===============================+=================================================================================================================================================================================================================================================================================================+
      | Name                          | Name of the added VPC, for example, **vpc-01**                                                                                                                                                                                                                                                  |
      +-------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | Authorized Addresses/Segments | Number of added IP addresses or IP address segments                                                                                                                                                                                                                                             |
      +-------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | Operation                     | The value can be **Add** or **Delete**. **Add**: Adds an authorized VPC. This operation configures the IP address, read/write permission, user permission, user root permission, and priority. For details, see :ref:`Table 2 <sfs_01_0036__table1242824684814>`. **Delete**: Deletes this VPC. |
      +-------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+

#. Click |image1| on the left of the VPC name to view details about the IP addresses/segments added to this VPC. You can add, edit, or delete IP addresses/segments. In the **Operation** column of the target VPC, click **Add**. The **Add Authorized Address/Segment** dialog box is displayed, as shown in :ref:`Figure 2 <sfs_01_0036__fig3912714184914>`. :ref:`Table 2 <sfs_01_0036__table1242824684814>` describes the parameters to be configured.

   .. _sfs_01_0036__fig3912714184914:

   .. figure:: /_static/images/en-us_image_0000002809376383.png
      :alt: **Figure 2** Adding an authorized address or segment

      **Figure 2** Adding an authorized address or segment

   .. _sfs_01_0036__table1242824684814:

   .. table:: **Table 2** Parameter description

      +-----------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | Parameter                         | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
      +===================================+=================================================================================================================================================================================================================================================================================================================================================================================================================================================================================================================================================================================================+
      | Authorized Address/Segment        | -  Enter one IPv4 address or range in each line.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
      |                                   | -  Enter a valid IPv4 address or range that is not starting with 0 except 0.0.0.0/0. If you add **0.0.0.0/0**, any IP address within this VPC will be authorized to access the file system. Do not enter an IP address or IP address range starting with any number ranging from 224 to 255, for example 224.0.0.1 or 255.255.255.255, because class D and class E IP addresses are not supported. IP addresses starting with 127 are also not supported. If you enter an invalid IP address or IP address range, the permission rule may fail to be added, or the authorization will not work. |
      |                                   | -  Do not enter multiple IP addresses (separated using commas) at a time. For example, do not enter 10.0.1.32,10.5.5.10.                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
      |                                   | -  If you enter an IP address range, enter it in the format of *IP address/mask*. For example, enter 192.168.1.0/24. Do not use the following format:192.168.1.0-255 or 192.168.1.0-192.168.1.255. The number of bits in a subnet mask must be an integer ranging from 0 to 31, and mask value **0** is valid only in 0.0.0.0/0.                                                                                                                                                                                                                                                                |
      +-----------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | Read-Write Permission             | The value can be **Read-write** or **Read-only**. The default value is **Read-write**.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
      +-----------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | User Permission                   | Whether to retain the user identifier (UID) and group identifier (GID) of the shared directory. The default value is **no_all_squash**.                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
      |                                   |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
      |                                   | -  **all_squash**: The UID and GID of a shared directory are mapped to user **nobody**, which is applicable to public directories.                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
      |                                   | -  **no_all_squash**: The UID and GID of a shared directory are retained.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
      +-----------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | User Root Permission              | Whether to allow the client to access as **root**. The default value is **no_root_squash**.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
      |                                   |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
      |                                   | -  **root_squash**: Clients cannot access as the **root** user. When a client accesses as the **root** user, the user is mapped to the **nobody** user.                                                                                                                                                                                                                                                                                                                                                                                                                                         |
      |                                   | -  **no_root_squash**: Clients are allowed to access as the **root** user who has full control and access permissions of the root directories.                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
      +-----------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | Priority                          | The value must be an integer ranging from **0** to **100**. **0** indicates the highest priority, and **100** indicates the lowest priority. In the same VPC, the permission of the IP address or address segment with the highest priority is preferentially used. If some IP addresses or address segments are of the same priority, the permission of the most recently added or modified one is used.                                                                                                                                                                                       |
      |                                   |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
      |                                   | For example, if the client IP address is 10.1.1.32 and both authorized addresses 10.1.1.32 (with read/write permission and priority 100) and 10.1.1.0/24 (with read-only permission and priority 50) meet the requirements, the permission of 10.1.1.0/24 (read-only) is used because it has a higher priority. If no higher-priority rule applies, all IP addresses in 10.1.1.0/24, including 10.1.1.32, receive read-only permission.                                                                                                                                                         |
      +-----------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+

   .. note::

      For an ECS in VPC A, its IP address can be added as an authorized IP address of VPC B, but the file system in VPC B cannot be mounted to this ECS. The VPC used by the ECS and the file system must be the same.

Procedure for General Purpose File System
-----------------------------------------

#. Log in to the SFS console.

#. In the file system list, click the name of the target file system. On the displayed page, locate the permissions list.

#. If no VPCs are available, create one. Click **Add VPC**.

   :ref:`Table 3 <sfs_01_0036__table334110121292>` describes the parameters.


   .. figure:: /_static/images/en-us_image_0000002780176860.png
      :alt: **Figure 3** Add VPC

      **Figure 3** Add VPC

   .. _sfs_01_0036__table334110121292:

   .. table:: **Table 3** Parameter description

      +----------------+----------------------------------------------------------------------------------------+
      | Parameter      | Description                                                                            |
      +================+========================================================================================+
      | VPC            | VPC you want to add, for example, **vpc-30e0**. If no VPC is available, create one.    |
      +----------------+----------------------------------------------------------------------------------------+
      | Authorizations | The value can be **Read/Write** or **Read-only**. The default value is **Read/Write**. |
      +----------------+----------------------------------------------------------------------------------------+

#. Click **OK**. The added VPC will be displayed in the list.

#. On the **VPC Endpoints** page, click **Create VPC Endpoint**.

   The **Create VPC Endpoint** page is displayed.


   .. figure:: /_static/images/en-us_image_0000002780216840.png
      :alt: **Figure 4** Create VPC Endpoint

      **Figure 4** Create VPC Endpoint

#. Set the parameters as prompted.

   .. table:: **Table 4** Parameters for purchasing an endpoint

      +-----------------------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | Parameter                         | Description                                                                                                                                                |
      +===================================+============================================================================================================================================================+
      | Region                            | Region where the VPC endpoint is located. Ensure that this region is the same as the one where the planned general purpose file system resides.            |
      +-----------------------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | Service Category                  | Select **Find a service by name**.                                                                                                                         |
      |                                   |                                                                                                                                                            |
      |                                   | After entering the service name, click **Verify**.                                                                                                         |
      |                                   |                                                                                                                                                            |
      |                                   | If **Service name found** is displayed, proceed with subsequent steps.                                                                                     |
      |                                   |                                                                                                                                                            |
      |                                   | If **Service name not found** is displayed, check whether the entered service name is correct. If the problem persists, contact the website administrator. |
      +-----------------------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | VPC                               | Select the VPC you have added as authorized VPC of the general purpose file system.                                                                        |
      +-----------------------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | Tag                               | Optional                                                                                                                                                   |
      |                                   |                                                                                                                                                            |
      |                                   | VPC endpoint tags. Each tag consists of a key and a value.                                                                                                 |
      |                                   |                                                                                                                                                            |
      |                                   | Tag keys and values must meet the requirements listed in :ref:`Table 5 <sfs_01_0036__table191162312815>`.                                                  |
      |                                   |                                                                                                                                                            |
      |                                   | .. note::                                                                                                                                                  |
      |                                   |                                                                                                                                                            |
      |                                   |    If a predefined tag has been created in TMS, you can select the corresponding tag key and value.                                                        |
      |                                   |                                                                                                                                                            |
      |                                   |    For details about predefined tags, see section "Predefined Tag Overview" in the *Tag Management Service User Guide*.                                    |
      +-----------------------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------+

   :ref:`Table 5 <sfs_01_0036__table191162312815>` describes the tag parameters.

   .. _sfs_01_0036__table191162312815:

   .. table:: **Table 5** Tag parameter description

      +-----------------------+-----------------------------------------------------------------------------------------------------------+-----------------------+
      | Parameter             | Description                                                                                               | Example Value         |
      +=======================+===========================================================================================================+=======================+
      | Tag key               | Each tag has a unique key. You can customize the key or select the key of an existing tag created in TMS. | Key_0001              |
      |                       |                                                                                                           |                       |
      |                       | A tag key:                                                                                                |                       |
      |                       |                                                                                                           |                       |
      |                       | -  Can contain 1 to 36 Unicode characters.                                                                |                       |
      |                       | -  Can contain only letters, digits, hyphens (-), and underscores (_).                                    |                       |
      +-----------------------+-----------------------------------------------------------------------------------------------------------+-----------------------+
      | Tag value             | A tag value can be repetitive or left blank.                                                              | Value_0001            |
      |                       |                                                                                                           |                       |
      |                       | A tag value:                                                                                              |                       |
      |                       |                                                                                                           |                       |
      |                       | -  Can contain 0 to 43 Unicode characters.                                                                |                       |
      |                       | -  Can contain only letters, digits, hyphens (-), and underscores (_).                                    |                       |
      +-----------------------+-----------------------------------------------------------------------------------------------------------+-----------------------+

#. Click **Next**.

   -  If you do not need to modify the specifications, click **Submit**.
   -  If you need to modify the specifications, click **Previous**, modify the parameters as needed, and then click **Submit**.

#. Go back to the VPC endpoint list and check whether the status of the VPC endpoint changes to **Accepted**. If so, the VPC endpoint has been connected to the VPC endpoint service.

Verification
------------

After another VPC is configured for the file system, if the file system can be mounted to ECSs in the VPC and the ECSs can access the file system, the configuration is successful.

Example
-------

A user creates an SFS Capacity-Oriented file system A in VPC-B. The network segment is **10.0.0.0/16**. The user has an ECS D in VPC-C, using the private IP address **192.168.10.11** in network segment **192.168.10.0/24**. If the user wants to mount file system A to ECS D and allow the file system to be read and written, the user needs to add VPC-C to file system A's VPC list, add ECS D's private IP address or address segment to the authorized addresses of VPC-C, and then set **Read-Write Permission** to **Read-write**.

The user purchases an ECS F that uses the private IP address **192.168.10.22** in the VPC-C network segment **192.168.10.0/24**. If the user wants ECS F to have only the read permission for file system A and its read priority to be lower than that of ECS D, the user needs to add ECS F's private IP address to VPC-C's authorized addresses, set **Read-Write Permission** to **Read-only**, and set **Priority** to an integer between 0 and 100 and greater than the priority set for ECS D.

.. |image1| image:: /_static/images/en-us_image_0000002809496493.png
