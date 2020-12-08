# Can COViD steal Bob's idea?
## crypto-challenge-1 [1000]

Problem was not dependent on any other problem.

Resources provided: crypto-challenge-1.pcapng


### Recon

To read a .pcapng as intended open the file in **Wireshark**. It reveals several transmissions with data, but the interesting ones are
- p = [insert number here]
- g = [insert number here]
- g^a = [insert number here]
- g^b = [insert number here]
- A text transmission from Bob mentioning a zip file with his idea, Alice's design should run with maximum period, and the password being their Diffie-Hellman secret key.
- 2 transmissions around 15kB/9kB which contains the string "CryptoDesign.png"

A quick search reveals that **Diffie-Hellman** is a method of key exchange and it seems that our first goal is to get their secret key so that we can open the aforementioned zip file and steal the idea. 


### Theory - Diffie Hellman key exchange

The goal of the key exchange is so that Alice and Bob can have a secret key that the eavesdropper (us/COViD) cannot steal even if we know the information they send between them. 

Diffie-Hellman does this using properties of prime numbers and elementary Number Theory. I will assume some theory (such as modulo) without proof.

In essence, _p_ is a prime and _g_ is a (primitive) residue of _p_. Alice secretly generates a secret constant _a_ and Bob secretly generates _b_. 

Alice computes _A_ = _g^a_ (mod _p_) and Bob computes _B_ = _g^b_ (mod _p_). They then send each other _A_ and _B_.

Alice then computes _A^b_ (mod _p_) and Bob computes _B^a_ (mod _p_). It turns out they are equal since they are both equal to **_g^(ab)_ (mod _p_)**, and this is their secret key. 

We want to calculate this secret key. The fact that the flag is a numeric string suggests that this secret key is the flag.


### Attempt 1 - Very naïve brute force

To calculate the secret key, we could either calculate _a_ or _b_ based on _A_ or _B_ respectively. The naïve attempt would be to brute force _a_ by repeatedly multiplying _g_ and calculating (mod _p_) to check if it equals _A_ or _B_. If we found _a_ then taking _B^a_ (mod _p_) would give the secret key. 

NB: Exponentiation can be done quickly via **fast exponentiation**, so it is not a problem.

E.g.
```
p,g,A,B = [insert p], [insert g], [insert g^a], [insert g^b]
count = 0
product = 1
while True:
    product = (product*g)%p
    count += 1
    if product == A or product == B:
        print(product, count)
        exit()
```
Unfortunately this is too naïve and does not work for this problem. It had an extremely small chance of working anyways.


### Attempt 2 - Looking for hints

I felt that breaking the secret key directly from only p, g, A (g^a) and B (g^b) would be too difficult, so I thought there may be a hint in the capture.

Hence, I pieced together the 2 large transmissions. From Bob's comment about a zip file and the data having the name "CryptoDesign.png" it is likely a zip file. However, trying to unzip it asks for a password, as the problem suggests. 

Nothing else in the transmission seems interesting, so this is also a dead end. We now know that we can check the secret key by submitting the secret key as the password for the zip file.

### Attempt 3 - Research


