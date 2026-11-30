:original_name: sfs_02_0011.html

.. _sfs_02_0011:

Authentication
==============

Requests for calling an API can be authenticated using either of the following methods:

-  AK/SK authentication: Requests are encrypted using AK/SK pairs. AK/SK authentication is recommended because it is more secure than token authentication.
-  Token authentication: Requests are authenticated using tokens.

AK/SK Authentication
--------------------

.. note::

   -  AK/SK authentication supports API requests with a body not larger than 12 MB. For API requests with a larger body, token authentication is recommended.
   -  API Gateway checks the time format and compares the request time with the time when API Gateway received the request. If the time difference exceeds 15 minutes, API Gateway will reject the request. So, the local time on the client must be synchronized with the clock server to avoid a large offset in the value of **X-Sdk-Date** in the request header.

In AK/SK authentication, an AK/SK pair is used to sign a request and the signature is then added to the request header for identity verification.

-  AK: access key ID, which is a unique identifier used in conjunction with a secret access key to sign requests cryptographically.
-  SK: secret access key, which is used in conjunction with an AK to sign requests cryptographically. It identifies a request sender and prevents the request from being modified.

In AK/SK authentication, you can use an AK/SK pair to sign requests based on a signature algorithm or using the signing SDK.

.. note::

   The signing SDK is only used for signing requests and is different from the SDKs provided by services.

Token Authentication
--------------------

.. note::

   -  A token remains valid for 24 hours after it is generated. You can cache a token and reuse it for authentication instead of generating a new one each time.
   -  Before using a token, ensure that it has sufficient time remaining before expiration. Using a near-expiry token may cause API call failures.

A token specifies temporary permissions in a computer system. During API authentication using a token, the token is added to requests to get permissions for calling the API. You can obtain a token by calling the `Obtaining a User Token <https://docs.otc.t-systems.com/en-us/api/iam/en-us_topic_0057845583.html>`__ API.

Calling APIs of this service requires a project-level token. That is, when calling the `Obtaining a User Token <https://docs.otc.t-systems.com/en-us/api/iam/en-us_topic_0057845583.html>`__ API, set **auth.scope** in the request body to **project**.

.. code-block::

   {
       "auth": {
           "identity": {
               "methods": [
                   "password"
               ],
               "password": {
                   "user": {
                       "name": "username",   // IAM user name
                       "password": $ADMIN_PASS,  // IAM user password. You are advised to store it in ciphertext in the configuration file or an environment variable and decrypt it when needed to ensure security.
                       "domain": {
                           "name": "domainname"  // Name of the domain that the IAM user belongs to
                       }
                   }
               }
           },
           "scope": {
               "project": {
                   "name": "xxxxxxxx"    // Project name
               }
           }
       }
   }

After a token is obtained, the **X-Auth-Token** header field must be added to requests to specify the token when calling other APIs. For example, if the token is **ABCDEFG....**, **X-Auth-Token: ABCDEFG....** can be added to a request as follows:

.. code-block:: text

   GET https://{{endpoint}}/v3/auth/projects
   Content-Type: application/json
   X-Auth-Token: ABCDEFG....
