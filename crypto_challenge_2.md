# Can COViD break Alice's design?
## crypto-challenge-2 [2000]

Problem is dependent on crypto-challenge-1.

Resources provided: crypto-challenge-2

### Recon

The resource provided is 1000 bytes because each byte is written in ASCII. Bob's message is 500 bytes, so each byte in the ciphertext likely "equals"/"translates to" one byte in the plain text.

We also need Bob's genius(?) idea. This should be hinted by the large transmissions in the previous challenge that have went unused, if it is not already done. By piecing the 2 long transmissions in the previous challenge we get a **zip file**. By using their secret i.e. the flag, we receive an image, clearly made in PowerPoint, **CryptoDesign.png** titled Keystream Generator. 

### Attempt 1 - Misinterpreting Bob's idea

