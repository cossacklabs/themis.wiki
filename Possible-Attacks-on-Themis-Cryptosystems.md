# Possible Attacks on Cryptosystems in Themis

Themis consists of 4 basic cryptosystems:

- [Secure Message](https://github.com/cossacklabs/themis/wiki/Secure-Message-cryptosystem)
- [Secure Session](https://github.com/cossacklabs/themis/wiki/Secure-Session-cryptosystem)
- [Secure Cell](https://github.com/cossacklabs/themis/wiki/Secure-Cell-cryptosystem)
- [Secure Comparator](https://github.com/cossacklabs/themis/wiki/Secure-Comparator-cryptosystem)

To evaluate the security of each cryptosystem against theoretical attacks, we first need to outline the algorithms used. The table below demonstrates concrete algorithms that constitute structural parts of each cryptosystem. Note that ECDH and ECDSA both work on ANSI X9.62 Prime 256v1 Elliptic curve, so the key length is 256 bit.

| Themis  Cryptosystems |       Modes       |      Involved cryptoalgorithms / protocols (by default)     |
|:---------------------:|:-----------------:|:-----------------------------------------------------------:|
|     Secure Message    |   Signed message  |                    ECDSA or RSA-2048-PSS                    |
|                       | Encrypted message |         ECDH / ECDSA  or RSA-2048-PSS/  AES-256-GCM         |
|      Secure Cell      |        Seal       |                         AES-256-GCM                         |
|                       |   Token protect   |                         AES-256-GCM                         |
|                       |  Context imprint  |                         AES-256-CTR                         |
|     Secure Session    |    Send/Receive   | ECDH / ECDSA  or RSA-2048-PSS/  HMAC-SHA-256 /  AES-256-GCM |
|                       |    Wrap/Unwrap    | ECDH / ECDSA  or RSA-2048-PSS/  HMAC-SHA-256 /  AES-256-GCM |
|                       |       Mixed       | ECDH / ECDSA  or RSA-2048-PSS/  HMAC-SHA-256 /  AES-256-GCM |
| Secure Comparator     |         -         |                        SMP + ed25519                        |

## The Most Famous Known Attacks on the Cryptoalgorhitms Used in Themis 

**The most famous known attacks on the AES Cipher are:**

- **Timing attack** ([SCA](https://github.com/cossacklabs/themis/wiki/Attacks-on-Cryptosystems#various-techniques-of-cryptoanalysis));
- **Biclique attack** ([Man-in-the-Middle](https://github.com/cossacklabs/themis/wiki/Attacks-on-Cryptosystems#known-active-and-passive-attacks));
- **XSL attack** ([KPA](https://github.com/cossacklabs/themis/wiki/Attacks-on-Cryptosystems#known-theoretical-attack-models-on-cryptosystems));
- **Gilbert-Peyrin distinguishing attack** ([OKMA](https://github.com/cossacklabs/themis/wiki/Attacks-on-Cryptosystems#known-theoretical-attack-models-on-cryptosystems)).

The most powerful of these attacks on the AES is the biclique (Man-in-the-Middle) attack. Its complexity is approximately 2126, 2190 and 2190 for AES-128, AES-192, and AES-256 respectively. However, currently this is a seriously impractical attack from an applied point of view, and it _has no practical implication on the AES security_.  

**The most famous known attacks on the block cipher modes:**

- **Related-Mode attacks** ([CPA, CCA](https://github.com/cossacklabs/themis/wiki/Attacks-on-Cryptosystems#known-theoretical-attack-models-on-cryptosystems)) on ECB, CBC, CFB, OFB, CTR;
- **Padding oracle attacks** ([SCA](https://github.com/cossacklabs/themis/wiki/Attacks-on-Cryptosystems#various-techniques-of-cryptoanalysis)) on CBC, CFB.

**The most powerful attack on the block cipher mode:**   
The most powerful attack on the block cipher mode is Vaudenay’s padding oracle attack. Since the cryptosystems of Themis only use AES in GCM/CTR mode (Security Cell / Secure Message / Secure Session), in practice they are secure against the above-mentioned attacks.

**Security of HMAC-SHA256 message authentication code:**   
There are no known attacks on HMAC-SHA256, so it’s extremely secure.

**Security of the RSA-PSS signature:**   
There are no known attacks on the RSA-PSS signature algorithm, assuming that the underlying factorization problem is intractable. In fact, the security of RSA in general completely relies on the factorization problem. A simple formula can be applied for calculating a secure key size: (year - 2000) * 32 + 512. The Secure Message and Secure Session of Themis have a potential flaw – they support 1024 bit RSA keys (the user is allowed to build a library with such key size). It’s done for the sake of compatibility with other cryptosystems. However, by default, the key size is set to 2048.

**Security of ECC algorithms (ECDH, ECDSA):**   
All the ECC algorithms rely on the elliptic curve discrete logarithm problem (ECDLP). The Mathematical community has not made any major progress in improving the algorithms for solving this problem since it was independently introduced by Koblitz and Miller in 1985. _This means that theoretically, ECDLP is intractable, and ECC algorithms are secure._ The great advantage of ECC algorithms is the key size:

| Symmetric | ECC | DH/DSA/RSA |
|:---------:|:---:|:----------:|
|     80    | 163 |    1024    |
|    112    | 233 |    2048    |
|    128    | 283 |    3072    |
|    192    | 409 |    7680    |
|    256    | 571 |    15360   |

The illustration above demonstrates the comparison of key sizes needed for achieving the same security level.

**Analysis of Secure Comparator:**   
The security of Secure Comparator is based on the security of Socialist millionaire problem Off-the-Record Messaging (OTR) solution (which in turn depends on the discrete logarithm problem - DLP). When moving OTR SMP to ECC domain (ed25519) - DLP becomes ECDLP, which is considered to be more secure, because for ECDLP solution there only exist exponential time algorithms (and sub-exponential algorithms exist for DLP). 

There are some known threats to OTR SMP - they arise when one of the communicating players is being dishonest and presents a secret or some of the intermediate parameters that are forged. This may cause potential security flaws - i.e. some indirect information about the honest player’s secret may leak if they present their real secret value for comparison. A cheating player would present his/her fake secret value, and then he/she will be able to learn everything that is implied by the knowledge of x1, … , xn and f (x1, y), …, f (xn, y), where y is a real secret value of the honest player. Since Secure Comparator involves additional [security proofs and verifications (Zero-knowledge proofs)](https://www.cossacklabs.com/files/secure-comparator-paper-rev12.pdf) on each step of its execution, it’s considered to be secure against “cheating players”.

### Additionally

All the cryptosystems of Themis also follow these rules:

- We don’t roll our own crypto;
- We only use proven public algorithms that are cryptographically strong;
- We use encryption with message authentication;
- We use cryptographically strong pseudorandom number generators seeded with enough entropy;
- We don’t use weak block cipher modes (ECB, CBC).

