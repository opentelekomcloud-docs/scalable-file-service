:original_name: ShowActiveDirectoryDomain.html

.. _ShowActiveDirectoryDomain:

Querying the AD Domain Configuration
====================================

Function
--------

This API is used to query the AD domain configuration. AD DS is a directory service that provides unified identity and permissions management through domain networks. By adding an SFS Turbo file system to an AD domain, you can easily authenticate and manage user identities and control file permissions in that domain.

Constraints
-----------

This API is only supported for SMB file systems.

URI
---

GET /v1/{project_id}/sfs-turbo/shares/{share_id}/fs/active-directory-domain

.. table:: **Table 1** Path Parameters

   ========== ========= ====== ===================
   Parameter  Mandatory Type   Description
   ========== ========= ====== ===================
   project_id Yes       String The project ID.
   share_id   Yes       String The file system ID.
   ========== ========= ====== ===================

Request Parameters
------------------

.. table:: **Table 2** Request header parameters

   ============ ========= ====== ==================
   Parameter    Mandatory Type   Description
   ============ ========= ====== ==================
   X-Auth-Token Yes       String The account token.
   Content-Type Yes       String The MIME type.
   ============ ========= ====== ==================

Response Parameters
-------------------

**Status code: 200**

.. table:: **Table 3** Response header parameters

   ============ ====== ===============
   Parameter    Type   Description
   ============ ====== ===============
   X-request-id String The request ID.
   ============ ====== ===============

.. table:: **Table 4** Response body parameters

   +-----------------------+-----------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | Parameter             | Type                  | Description                                                                                                                                                                                                                         |
   +=======================+=======================+=====================================================================================================================================================================================================================================+
   | domain_name           | String                | The domain name of the domain controller. It is specified when the domain server is created.                                                                                                                                        |
   +-----------------------+-----------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | system_name           | String                | The name of the file system in the AD domain.                                                                                                                                                                                       |
   +-----------------------+-----------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | dns_server            | Array of strings      | The IP address of the DNS server. It is used to resolve the AD domain name.                                                                                                                                                         |
   +-----------------------+-----------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | organization_unit     | String                | A group of domain objects, such as users, computers, and printers. If you add the file system to an OU, it will become a member of that OU. If this parameter is left blank, the file system will be added to the **computers** OU. |
   +-----------------------+-----------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | status                | String                | The current status of the AD domain.                                                                                                                                                                                                |
   |                       |                       |                                                                                                                                                                                                                                     |
   |                       |                       | Enumeration values:                                                                                                                                                                                                                 |
   |                       |                       |                                                                                                                                                                                                                                     |
   |                       |                       | -  **JOINING**: joining domain                                                                                                                                                                                                      |
   |                       |                       |                                                                                                                                                                                                                                     |
   |                       |                       | -  **AVAILABLE**: available                                                                                                                                                                                                         |
   |                       |                       |                                                                                                                                                                                                                                     |
   |                       |                       | -  **EXITING**: leaving domain                                                                                                                                                                                                      |
   |                       |                       |                                                                                                                                                                                                                                     |
   |                       |                       | -  **JOIN_FAILED**: joining domain failed                                                                                                                                                                                           |
   |                       |                       |                                                                                                                                                                                                                                     |
   |                       |                       | -  **EXIT_FAILED**: leaving domain failed                                                                                                                                                                                           |
   +-----------------------+-----------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+

**Status code: 500**

.. table:: **Table 5** Response header parameters

   ============ ====== ===============
   Parameter    Type   Description
   ============ ====== ===============
   X-request-id String The request ID.
   ============ ====== ===============

.. table:: **Table 6** Response body parameters

   ========= ====== ==================
   Parameter Type   Description
   ========= ====== ==================
   errCode   String The error code.
   errMsg    String The error message.
   ========= ====== ==================

Example Requests
----------------

Querying the AD domain configuration of a specified file system.

.. code-block:: text

   GET HTTPS://{endpoint}/v1/{project_id}/sfs-turbo/shares/{share_id}/fs/active-directory-domain

Example Responses
-----------------

**Status code: 200**

Successful query

.. code-block::

   {
     "domain_name" : "SFSTURBO.COM",
     "system_name" : "sfs",
     "dns_server" : [ "192.168.xx.xx" ],
     "organization_unit" : "computers",
     "status" : "AVAILABLE"
   }

**Status code: 500**

Error response

.. code-block::

   {
     "errCode" : "SFS.TURBO.0005",
     "errMsg" : "Internal server error"
   }

Status Codes
------------

=========== ================
Status Code Description
=========== ================
200         Successful query
500         Error response
=========== ================

Error Codes
-----------

See :ref:`Error Codes <errorcode>`.
