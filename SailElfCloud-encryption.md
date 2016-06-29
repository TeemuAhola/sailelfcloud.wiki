SailElfCloud supports local file encryption meaning that files are encrypted before transmitted and stored to the cloud. Encryption key is also local for the client which means that only the owner of the encryption key used for the file can open the file.

Supported encryption algorithms are AES128, AES192 and AES256.

# Key creation

In order to encrypt and descrypt files, at least one key must exist in the device. Keys can be added following ways:
* Randomly generated key
* Importing from XML file
* Importing from clip-board

## Randomly generated key

Unique key can be created from random data which is got from finger movements on device display.

## Importing from XML

Keys stored to XML files by elfCloud Beaver can be imported. The XML files must be located in Documents or Downloads.

## Importing from clip-board

Keys can be also added from clip-board or typed-in manually. In this case actual key and it's initialization vector must be given. Hash calculated from both key and initialization vector can be used to verify that the data is written properly. Hash is calculated as specified by elfCloud API and thus is compatible with elfCloud Beaver.

Key and initialization vector must be given in hex string format (e.g. 12ABF3).  Algorithm is chosen automatically based on the length of the key. So for AES128 the key length is 32 characters, AES192 it is 24 and AES256 it is 64 characters.

# Using of key

Once at keast one key is created, it can be selected to be active one. This selection can be done in log-in screen or in key configuration page. Alternatively no key can be selected which disables encryption for uploaded files. For downloading key is automatically selected from local keys even if no active key is selected.
