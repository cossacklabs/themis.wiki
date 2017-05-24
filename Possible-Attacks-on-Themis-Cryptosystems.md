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

The most famous known attacks on the AES Cipher are:

- **Timing attack** ([SCA](https://github.com/cossacklabs/themis/wiki/Attacks-on-Cryptosystems#various-techniques-of-cryptoanalysis));
- **Biclique attack** ([Man-in-the-Middle](https://github.com/cossacklabs/themis/wiki/Attacks-on-Cryptosystems#known-active-and-passive-attacks));
- **XSL attack** ([KPA](https://github.com/cossacklabs/themis/wiki/Attacks-on-Cryptosystems#known-theoretical-attack-models-on-cryptosystems));
- **Gilbert-Peyrin distinguishing attack** ([OKMA](https://github.com/cossacklabs/themis/wiki/Attacks-on-Cryptosystems#known-theoretical-attack-models-on-cryptosystems)).

