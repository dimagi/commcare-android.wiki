# Key Exchange API #
 
**NOTE: This API is currently only for testing and shouldn't be considered available for long-term support. It is only available on CCODK2.4+**

In order to use some API's, CommCare requires you to perform an authenticated exchange to hand off keys to secure potentially sensitive information

## Prerequisites ##
In order to use this API, you'll need

 * An application installed in CommCare

## Workflow ##

Calling applications will request an intent for a response. CommCare will inform the user that your application has requested the ability to communicate securely and prompt the user to accept. If the user accepts, the calling application will receive a success response with a payload containing a private key. You can use this key with the [[ApiRemoteSignaling| Remote Signaling API]] to send CommCare information securely.

## Calling Intent Details ##

**Action: ** ```org.commcare.dalvik.action.CommCareKeyAccessRequest```

**Extras: ** [Optional] ```commcare_sharing_caller_key```, **An RSA Public Key (described below) from your app if you want to be able to receive information from CommCare**

## Response Intent Details ##

**Extras:**

 * ```commcare_sharing_key_id```[```string```] - An id that you should send with signalling requests to identify that data was encrypted with your key
 * ```commcare_sharing_key_payload```[```byte[]```] - An RSA public key that you can use to encrypt data that you submit to CommCare in the future

## Data Format Details ##

RSA public keys are exchanged as X.509 encoded bytes.