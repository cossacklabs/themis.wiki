# Do you roll your own crypto? 

If you're reading this section, you might already know the short answer: no. 

Themis relies on algorithm implementations coming from platform providers and open-source projects. We believe that anyone in clear state of mind should use well-known, audited implementations of well-known and proven cryptographic ciphers for their core security needs. 

We've built Themis to have easy-to-use large building blocks, bound to precise security guarantees and use cases - these are the Secure Cell, Secure Message, Secure Session and Secure Comparator cryptosystems. They are composed according to modern best practices in achieving certain security guarantees. 

## So, what do you use

#### Current state of things

Cryptographic algorithms mentioned in main [Soter](Soter) page, come from 3 cryptographic donors, all of them from one family of products: 

* libcrypto from OpenSSL
* libcrypto from LibreSSL 
* libcrypto from BoringSSL (right now for Android only)

However: 
* it does not contain all the primitives we need (Secure Comparator, for example, relies on ed25519, and in future might require implementation of even more esoteric elliptic curve).
* some of performance and implementation elegance considerations made us also experiment with: 

* BearSSL
* LibSodium (yes!)