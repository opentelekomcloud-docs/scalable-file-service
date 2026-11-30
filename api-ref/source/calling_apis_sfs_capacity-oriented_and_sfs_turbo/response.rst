:original_name: sfs_02_0012.html

.. _sfs_02_0012:

Response
========

Status Code
-----------

After sending a request, you will receive a response, including a status code, response header, and response body.

A status code is a group of digits, ranging from 1\ *xx* to 5\ *xx*. It indicates the status of a request. For more information, see :ref:`Status Codes <sfs_02_0089>`.

For example, if status code **201** is returned for calling the API used to obtain a user token, the request is successful.

Response Header
---------------

Similar to a request, a response also has a header, for example, **Content-Type**.

:ref:`Figure 1 <sfs_02_0012__en-us_topic_0170155703_fig4865141011511>` shows the response headers for the API used to obtain a user token. The **X-Subject-Token** header shows the desired user token. This token can then be used to authenticate the calling of other APIs.

.. note::

   For security purposes, you are advised to set the token in ciphertext in configuration files or environment variables and decrypt it when using it.

.. _sfs_02_0012__en-us_topic_0170155703_fig4865141011511:

.. figure:: /_static/images/en-us_image_0000002780177808.png
   :alt: **Figure 1** Header fields of the response to the request for obtaining a user token

   **Figure 1** Header fields of the response to the request for obtaining a user token

(Optional) Response Body
------------------------

The body of a response is often returned in a structured format (for example, JSON or XML) as specified in the **Content-Type** header field. The response body transfers content except the response header.

The following shows part of the response body for the API used to obtain a user token.

If an error occurs during API calling, an error code and a message will be displayed. The following shows an error response body.

::

   {
       "error_msg": "The request message format is invalid.",
       "error_code": "IMG.0001"
   }

In the response body, **error_code** is an error code, and **error_msg** provides information about the error.
