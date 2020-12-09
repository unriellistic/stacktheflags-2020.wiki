# Can COViD steal Bob's idea?
## crypto-challenge-1 [1000]

Problem was not dependent on any other problem.

Resources provided: crypto-challenge-1.pcapng

Download link: -


### Recon

To read a .pcapng as intended open the file in **[Wireshark](https://www.wireshark.org/#download)**. It reveals several transmissions with data, but the interesting ones are
- p = [insert number here] 
- g = [insert number here]
- g^a = [insert number here]
- g^b = [insert number here] [all 4 numbers are approximately 39 digits long]
- A text transmission from Bob mentioning a zip file with his idea, Alice's design should run with maximum period, and the password being their Diffie-Hellman secret key.
- 2 transmissions around 15kB/9kB which contains the string "CryptoDesign.png"

A quick search reveals that **[Diffie-Hellman](https://en.wikipedia.org/wiki/Diffie%E2%80%93Hellman_key_exchange)** is a method of key exchange and it seems that our first goal is to get their secret key so that we can open the aforementioned zip file and steal the idea. 


### Theory - Diffie Hellman key exchange

The goal of the key exchange is so that Alice and Bob can have a secret key that the eavesdropper (us/COViD) cannot steal even if we know the information they send between them. 

Diffie-Hellman does this using properties of prime numbers and elementary Number Theory. I will assume some theory (such as modulo) without proof.

In essence, _p_ is a prime and _g_ is a (primitive) residue of _p_. Alice secretly generates a secret constant _a_ and Bob secretly generates _b_. 

Alice computes _A_ = _g^a_ (mod _p_) and Bob computes _B_ = _g^b_ (mod _p_). They then send each other _A_ and _B_.

Alice then computes _A^b_ (mod _p_) and Bob computes _B^a_ (mod _p_). It turns out they are equal since they are both equal to **_g^(ab)_ (mod _p_)**, and this is their secret key. 

We want to calculate this secret key. The fact that the flag is a numeric string suggests that this secret key is the flag.


### Attempt 1 - Very naïve brute force

To calculate the secret key, we could either calculate _a_ or _b_ based on _A_ or _B_ respectively. The naïve attempt would be to brute force _a_ by repeatedly multiplying _g_ and calculating (mod _p_) to check if it equals _A_ or _B_. If we found _a_ then taking _B^a_ (mod _p_) would give the secret key. 

Note: Exponentiation can be done quickly via **[fast exponentiation](https://www.khanacademy.org/computing/computer-science/cryptography/modarithmetic/a/fast-modular-exponentiation)**, so it is not a problem.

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

### Attempt 3 - Research and Online tools

When stuck, the Internet is your best friend. A quick search reveals that the Diffie-Hellman key exchange cannot easily be solved, and this problem of how to crack it is called the **[Diffie-Hellman problem](https://en.wikipedia.org/wiki/Diffie%E2%80%93Hellman_problem)**. The current fastest methods solve it by calculating _a_ or _b_ based on _A_ or _B_ and using the value of _a_ to calculate, like Alice does, _B^a_ (mod _p_) and hence get the secret key.

This slightly different problem (there could be a better solution to Diffie-Hellman not involving this method) is called the **[discrete logarithm problem](https://en.wikipedia.org/wiki/Discrete_logarithm)** and reading the wikipedia page gives some faster algorithms.

With these it is possible to program an algorithm (such as **[Pohlig-Hellman](https://en.wikipedia.org/wiki/Pohlig%E2%80%93Hellman_algorithm)**) to derive the secret key, but it is also possible (and seems intended) to find an **online tool** such as **[this](https://www.alpertron.com.ar/DILOG.HTM)** which is able to solve it. Then, by programming fast exponentiation (or using another tool such as Wolfram Alpha), we derive the secret key.

Submitting it as the password to the zip file successfully gives an image and submitting it as the flag (with the govtech-csg prefix!) works.

##### Feel free to stop reading here since it gets more technical below...

### More theory - Pohlig-Hellman algorithm

To solve the problem in a reasonable time, it seems that at least the Pohlig-Hellman algorithm is required, and the tool linked above uses it (and works). There seems to be no good way to solve DHP (Diffie-Hellman problem) without solving DLP (discrete logarithm problem), and basic algorithms for DLP also seem insufficient to solve the challenge in reasonable time. 

The algorithm in general involves **2 techniques**:
- Using a nice prime factorisation of p-1 (meaning no large primes involved in it). Reduces complexity from O(N) to O(largest prime factor of p-1).
- A smarter way to do brute force. Reduces complexity from O(N) to O(N^1/2).

Note: Individually, the techniques cannot solve the challenge. The largest prime factor is approximately 3E12 and the square root of the prime is 2E19, both infeasible algorithms (unless rather lucky)

The first technique uses **[Fermat's Little Theorem](https://en.wikipedia.org/wiki/Fermat%27s_little_theorem)** and **[Lagrange's Theorem](https://en.wikipedia.org/wiki/Lagrange%27s_theorem)**. _g^p_ = g (mod _p_), so the sequence _g, g^2, g^3,... ,g^p,..._ (mod _p_) repeats with period _p-1_. To calculate _a_ where _g^a = A_ (mod _p_), we can isolate prime/prime power q where gcd(p,q)=1 to **calculate a (mod q) separately**.  _g^(p-1/q), g^(2p-1/q),... ,g^(p-1),..._ (mod _p_) now has period _q_ and _g^(a(p-1)/q) = A^((p-1)/q)_ (mod _p_) [Take both sides of the original equation to _(p-1)/q_ power]. This allows us to calculate _a(p-1)/q_ (mod _p-1_) which gives _a_ (mod _q_). By deriving _a_ (mod _q_) for each prime / prime power _q_, we can use the **[Chinese Remainder Theorem](https://en.wikipedia.org/wiki/Chinese_remainder_theorem)** (i.e. reverse Euclidean) to calculate a value of _a_. 

The second technique is **[baby-step giant-step](https://en.wikipedia.org/wiki/Baby-step_giant-step)**. _a_ can be written as im+j for fixed _m_ ~ sqrt(_p_) and variables _i,j_. Then **i,j <= sqrt(_p_)**. _g^(im+j)=A_ can be rewritten as _g^j=A*(g^(-m))^i_. By computing both equations for _i_ and _j_ individually, only 2 sqrt (_p_) values will be calculated but a match between the 2can be more easily found and therefore, _i_, _j_ and ultimately _a_, can be calculated.

By combining these two techniques, the algorithm is sufficiently efficient such that the challenge can be solved in reasonable time. 