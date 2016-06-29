SailElfCloud supports local file encryption meaning that files are encrypted before transmitted and stored to the cloud. Encryption key is also local for the client which means that only the owner of the encryption key used for the file can open the file.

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
