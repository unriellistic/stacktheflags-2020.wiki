# Can COViD break Alice's design?
## crypto-challenge-2 [2000]

Problem is dependent on crypto-challenge-1.

Resources provided: crypto-challenge-2

Download link: -

### Recon

The resource provided is 1000 bytes because each byte is written in ASCII. Bob's message is 500 bytes, so each byte in the ciphertext likely "equals"/"translates to" one byte in the plain text.

We also need Bob's genius(?) idea. This should be hinted by the large transmissions in the previous challenge that have went unused, if it is not already done. By piecing the 2 long transmissions in the previous challenge we get a **zip file**. By using their secret i.e. the flag, we receive an image, clearly made in PowerPoint, **CryptoDesign.png** titled Keystream Generator (as below). 

![Bob's Brilliant Brainstorm](https://github.com/unriellistic/stacktheflags-2020/blob/6f567502d8116c8336b7fd30e5a0e03a5570e415/CryptoDesign.png)

### Attempt 1 - Interpreting Bob's idea

A **[keystream](https://en.wikipedia.org/wiki/Keystream)** generator functions by generating a pseudo-random sequence of bits/bytes that can be used to encrypt the plaintext. Commonly, ciphertext = XOR(plaintext, keystream). This is fine since the keystream is supposed to be secure and cannot be figured out. The aim then, is to work out how the keystream is generated and use it to get the plaintext.

Note: Due to properties of XOR, plaintext = XOR(ciphertext, keystream). We have the ciphertext so we only need the keystream.

We try to interpret Bob's cryptic image. It seems the initial data go through the diagonal cross (multiply?) and are successively passed through the vertical/horizontal cross (addition? xor?). The result is then put into the last data and seems to be pushed through the initial data? No, it would make more sense for the new data to replace the S(n-1), then S(n-1) replaces S(n-2) and so on, with S(0) being the new bit (bits?) added to the keystream.

This movement of data by multiplying with pi (a bit? a prime?) and "adding" is reminiscent of another keystream generator, the **[Linear Feedback Shift Register (LFSR)](https://en.wikipedia.org/wiki/Linear-feedback_shift_register)**. In it, several bits are added together to form a new bit, which is added to the back with the bit in front added to the keystream. 

But Bob added those extra marks of p_i and X^i and they must mean something? Additionally, LFSR isn't an original idea anyways, so he must be better than that... **_right?_**

### Attempt 2 - Misinterpreting Bob's idea
