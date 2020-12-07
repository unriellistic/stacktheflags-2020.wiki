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


### Theory

The goal of the key exchange is so that Alice and Bob can have a secret key that the eavesdropper (us/COViD) cannot steal even if we know the information they send between them. 

Diffie-Hellman does this using properties of prime numbers and elementary Number Theory. I will assume some theory (such as modulo) without proof.

In essence, _p_ is a prime and _g_ is a (primitive) residue of _p_. Alice secretly generates a secret constant _a_ and Bob secretly generates _b_. 

Alice computes _A_ = _g^a_ (mod _p_) and Bob computes _B_ = _g^b_ (mod _p_). They then send each other _A_ and _B_.

Alice then computes _A^b_ (mod _p_) and Bob computes _B^a_ (mod _p_). It turns out they are equal since they are both equal to **_g^(ab)_ (mod _p_)**, and this is their secret key. 

We want to calculate this secret key. The fact that the flag is a numeric string suggests that this secret key is the flag.

