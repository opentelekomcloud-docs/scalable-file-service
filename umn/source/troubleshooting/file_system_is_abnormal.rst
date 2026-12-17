:original_name: sfs_01_0059.html

.. _sfs_01_0059:

File System Is Abnormal
=======================

Currently, file system exceptions include the following: deletion error, expansion error, reduction error, and reduction failure. When a file system is in any of these statuses, refer to the following handling suggestions.

.. table:: **Table 1** Measures for handling file system abnormalities

   +-------------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | Exception         | Suggestion                                                                                                                                                                            |
   +===================+=======================================================================================================================================================================================+
   | Deletion error    | When the file system is in the deletion error status, it can automatically recover to the available state. If the status cannot be restored to available, contact the administrator.  |
   +-------------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | Expansion error   | When the file system is in the expansion error status, it can automatically recover to the available state. If the status cannot be restored to available, contact the administrator. |
   +-------------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | Reduction error   | When the file system is in the reduction error status, it takes approximately five minutes for the file system to return to the available state.                                      |
   +-------------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | Reduction failure | When the file system is in the reduction failure status, it takes approximately five minutes for the file system to return to the available state.                                    |
   +-------------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
