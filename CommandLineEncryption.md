# Command Line Encryption and Decryption

## Overview

The AuthMe command line operates the same way in both Windows and *NIX (with some minor variations).

1. [(One off) Generate a System Key](#generate-key)
2. [Encrypt](#encrypt)
3. [Decrypt](#decrypt)
4. [Authorise a Decrypt](#authorise-decrypt)

## Generate Key

Generating a _system key_ is a simple operation.  

`authme keygen -k <filename> [--password <password>]`

In the above:

* _filename_ is the file the newly generated key will be stored in.
* _password_ is an optional password that will be used to protect the key.

The key generated is a 2048 bit RSA key that will be stored in a DER encoded PKCS #8 file.

## Encrypt

The following command line is used to encrypt the file:

`authme encrypt -k <keyfile> -r https://www.authme.org/AuthMeWS/Svc -u <userid> --in <input file> --out <output file>`

Where

* _keyfile_ is the file where the _system key_ is stored (generated in the first step above).
* _userid_ is the user ID on the service (email address) of the account that will be able to decrypt the file.
* _input file_ is the file to be encrypted
* _output file_ is the filename in which to store the result.

When this command is executed, the program will connect to the AuthMe service to request the public key of the identified user id.  This will be used to encrypt the _session key_ (along with a second encrypt using the _system key_).  At this point only a person with access to the _system key_ and an AuthMe mobile client with access to the identified _service key_ will be able to decrypt the file.

## Decrypt

The following command line is used to encrypt the file:

`authme decrypt -k <keyfile> -r https://www.authme.org/AuthMeWS/Svc -u <userid> --in <input file> --out <output file>`

Where

* _keyfile_ is the file where the _system key_ is stored (generated in the first step above).
* _userid_ is the user ID on the service (email address) of the account that will be able to decrypt the file.
* _input file_ is the file to be decrypted
* _output file_ is the filename in which to store the result.

## Authorise Decrypt

When the above command is executed, a request will be sent to the AuthMe service, to the identified userid, to decrypt the encrypted _session key_.  This request will appear on the AuthMe client of all registered mobile devices for that account.  The user can approve the request, at which point the client will decrypt the wrapped key (assuming the file was originally encrypted to this account).