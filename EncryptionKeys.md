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
