# Do you roll your own crypto? 

> NOTE: This section is under construction. Come back frequently for changes.

If you're reading this section, you might already know the short answer: no. 

Themis relies on algorithm implementations coming from platform providers and open-source projects. We believe that anyone in clear state of mind should use well-known, audited implementations of well-known and proven cryptographic ciphers for their core security needs. 

We've built Themis to have easy-to-use large building blocks, bound to precise security guarantees and use cases - these are the Secure Cell, Secure Message, Secure Session and Secure Comparator cryptosystems. They are composed according to modern best practices in achieving certain security guarantees. 

## So, what do you use

#### Current state of things

Cryptographic algorithms mentioned in main [Soter](Soter) page, come from 3 cryptographic donors, all of them from one family of products, linked `librcrypto.so` from: 

* OpenSSL
* LibreSSL 
* BoringSSL

However: 

1. these kinds of `libcrypto.so` do not contain all the primitives we need (Secure Comparator, for example, relies on ed25519, and in future might require implementation of even more esoteric elliptic curve), so we have to supply primitives from different backends in one build.
2. some of the performance and implementation elegance considerations made us also build experimental backends from: 

* BearSSL
* LibSodium 
* CommonCrypto

## Controlling backends

While what should be used as a default backend is a question of taste and specific contraints of task in question, in 0.9.5 release, Themis' `make` system will enable you to build Themis based on different backends yourself. 

Our goal is not only in developing Themis with the best implementations of the best cryptographic algorithms available under the hood, but be able to consciously choose, which ones are optimal for which use-case, on every build.
