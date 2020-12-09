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

The sequence of p_i could be the sequence of primes and X^i could be taken modulo 256 instead of modulo 2. Then the keystream would give a byte each cycle, but that is not unheard of either. That sounds more interesting and more original! Hence, I proposed that Alice implemented the following design:

She picks a secret X and initially starts with X, X^2,..., X^n in the bytes. Every cycle, a new byte is generated and put as S(n-1) while S(0) is removed and put in the keystream.

This doesn't work, and on hindsight it is stupidly insecure, probably worse than LFSR. I did not believe that his idea was = LFSR, and had no idea what it actually was, so I opened Hint 2, fearing that Hint 1 would be to extract the zip file, and I read the hint.

``Primitive polynomials``

Well his idea = LFSR huh. What an unoriginal idea.

### Attempt 3 - Reinterpreting Bob's ideas

I now know Bob was essentially asking for a LFSR because the concept of primitive polynomials is usually applied to it, and very difficult if not, non-existent, for my initial interpretation. 

Primitive polynomials are essentially choices of p_i (each p_i is 0 or 1) such that, as Bob asks for in the pcapng of the previous challenge, runs through all possible states without repeating (except all 0s). 

There are not many of them and could be generated for increasing n (n as in the image). An online search also leads to **[databases](https://users.ece.cmu.edu/~koopman/lfsr/index.html)** which could be used instead. The number of polynomials/choices of p_i is much lower than without this condition. 

Then, by guessing that the "govtech-csg" prefix should appear in the plaintext, we can brute-force the cipher by checking each primitive polynomial and whether any combination of string of bits in the ciphertext and key could get "govtech-csg". 

Psuedo-code:
```
check(key, p):
    for i in range(88-n):
        if key[i]!=sum(key[:i]*p)%2:
             return False
    return True

n=1
while True:
    n++
    for P in primitive_polynomial_deg_n:
        for i in range(4000):
            key = xor(ciphertext[i:i+88],"govtech-csg")
            if check(key, p)==True:
                print(key)
```
Then the key and polynomial can be used to decrypt the message to get the flag.

This method should work. I say should since I didn't do it this way... 

### Attempt 4 - Berlekamp Massey Algorithm

While searching for the databases of primitive polynomials and reading up, I also came across the **[Berlekamp-Massey algorithm](https://en.wikipedia.org/wiki/Berlekamp%E2%80%93Massey_algorithm)**. It is an algorithm which, given the key, will calculate the shortest polynomial i.e. smallest n such that there is a choice of p_i that will work. There are **[implementations](http://bma.bozhu.me/)** available online.

It is also clear this polynomial should be correct. This is because the challenge cannot have n to be ridiculously large. If Alice had chose n>500 then the keystream would be a completely random secret key that we could not possibly analyse and decrypt. Hence, it is likely the smallest n/shortest polynomial is correct. 

By guessing that "govtech-csg" is in Bob's message, I changed where it appeared in the text and checked which key required the smallest polynomial. 

Pseudo-code:
```
BM(x) = algorithm that returns the polynomial/choice of p with smallest degree that works.
for i in range(0,4000-88): #it is also possible to range over bytes, but just in case...
    key = XOR(ciphertext[i:i+88], "govtech-csg")
    if len(BM(x))<current_n:    
        p = BM(x)
        current_n = len(BM(x))
print(p, key)
``` 

Then similar to above, with p and key, Alice's design can be reconstructed and the plaintext attained (noting that "encrypting" the ciphertext leads to the plaintext). This gives the flag.