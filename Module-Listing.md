This page contains a brief summary of each module in the CyberEd project

## Hashing
The hashing and message digests module is an introduction to what a hash function is, how they can be used ensure message integrity, and how a hash function can be used with a password to create a keyed hash.

Tools:
* Hash generator: Displays the SHA0, SHA1, SHA2, and MD5 hashes for user-entered text
* Keyed hash generator: Displays the SHA1, SHA2, SHA3, and MD5 hashes for user-entered text combined with a password

## Password Security

The password security module examines how passwords are used for user authentication. In particular, it covers

* How authentication is performed (identification, then verification)
* How passwords are stored in a password database
  * Why hashes are stored
  * Why the passwords are salted
* To motivate the discussion of salting passwords, the use of rainbow tables as a password cracking device is employed.
* Elementary cracking methods (dictionary and common passwords)
* What makes passwords strong (it's length!)

The passwords module employs a number of interactive forms, but the only standalone tools are the salted hash generator -- which is essentially just the same keyed hash generator from the hashing module, and the password entropy calculator.
We chose to limit the standalone tooling in order to limit the computational burden on the hosting server (we don't want to DDoS ourselves by scheduling 30+ intensive password cracking jobs simultaneously).

## Steganography
The steganography module is an introduction to the art of hiding data in other pieces of data. It provides some simple explanation of how image data is stored, and shows three different ways that data can be hidden in an image using image header data and pixel deltas.

Tools:
* Text concealment in image header: Hides data in a JPEG image by putting it in the EXIF header 
* Image in image encoding: Hides a black and white image in a greyscale image by modifying pixels by +/-1
* Text in image encoding: Hides text in a black and white image by modifying pixels by +/-13