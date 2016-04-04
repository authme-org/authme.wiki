# Encryption Keys and Key Management

## Overview

There are four core sets of keys currently used by AuthMe.  This feels like overkill but is based in the need to meet a core philosophy used for building the service component - it should be possible for the service to be compromised without an individual's security being compromised.  That's not been completely possible - but the system tries to minimise the damage as much as possible.

The four key types are as follows:

1. [Service Keys](#service-keys) are the main keys used to authorise and decrypt data on a mobile device.  
2. [Device Keys](#device-keys) Each mobile device has a _device key_ - primarily used to wrap the service keys so they can be accessed by that device.   
3. [System Keys](#system-keys) are keys held on desktops or laptops for local encryption purposes.  They are typically only used when encrypting or decrypting files and are generally used in conjunction with _service keys_.
4. [Traffic Keys](#traffic-keys) are one off keys generated for the purpose of a specific encryption action (e.g. encrypting a file).  They are wrapped for storage or transmission using either the _system key_ or _service key_ and often both.

## Service Keys

These are the keys that other components either encrypt to or validate signatures from.  They are only held on a device when needed and are permanently stored in the service wrapped in _device keys_.

These are the most important keys in AuthMe.  If the _service key_ is compromised, the user must consider their account fully compromised and any authorisation from that point on suspect.

### Generation

_Service keys_ are generated when an account is first set up.  Whenever a mobile device starts a session of the AuthMe client and connects to the service it registers itself.  In responding to the registration request, the service indicates whether any _service key_ has been set for this account.  If not, the registering device generates a 2048 bit RSA key and a 256 bit AES key.  The RSA key is wrapped in the newly generated AES key which in turn is wrapped using the _device key_ for the generating device (see below).  The two wrapped keys are then sent to the service as the _service key_ and the service marks the account as fully initialised.

### Loading into a device

As mentioned above, AuthMe mobile clients register on startup to the service.  When they register they check to see if the service has a wrapped _service key_ for their device ID.  If so, the service sends it and the device attempts to unwrap using the local _device key_.  If this works, the device knows it is authorised for the account and can accept authorisation requests.

### Deletion

Because the devices only hold the _service key_ when running the AuthMe client, a user can log into their AuthMe account on the service and "delete" a device.  This deletes the copy of the _service key_ that was wrapped using that device's _device key_.  The device can no longer perform authorisations.

## Device Keys

_Device keys_ are unique to a specific mobile device.  They are generated the first time the AuthMe client app is run on the mobile device.  Once the user provides their username and password for the AuthMe service, the device will register to the service.  As described above, the device will generate a _service key_ if none currently exists.  

If however a _service key_ currently does exist, another authorised device (i.e. one that can load the _service key_) can authorise the new device through the AuthMe mobile client.  To do this, the authorising device gets the public key for the new device, wraps the AES component of the _service keys_ in the public key and sends the result back to the service, marked as being the wrapped key for the new device.  As part of this, the device signs the submission to the service so the service can validate the submission comes from a valid device.

## System Keys

_System keys_ are 2048 bit RSA keys stored on the end user PC or desktop.  They are used for encrypting files.  Essentially a file encryption process will generate an AES key, wrap it using the _system key_ and then wrap the result of the first encryption in the _service key_.  This means that to decrypt the file, a request must first go to a mobile device that can decrypt the first wrap using the _service key_ and return the result to the user's PC which can then unwrap _traffic key_ in turn.

This seems like a complicated approach - but it ensures that if the service is compromised, it is still seeing encrypted data for file decryptions.  When requesting a decrypt authorisation, the phone returns the resulting decrypted data back through the AuthMe servers.  Because of this double wrapping process, what is sent through the service is the _traffic key_ wrapped using the _system key_.  Given this is an RSA 2048 bit key based encryption process, it is considered reasonably secure even though the first layer of encryption has been removed.

## Traffic Keys

_Traffic keys_ are "single use", 256 bit AES keys generated for the purpose of a specific encryption operation.  They will always be wrapped in one of the other types of keys.  And end user should never interact (or even notice) these keys during normal operations.
