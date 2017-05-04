Themis consists of two large parts: 

* **Soter** library: the backbone of all Themis operations, Soter is a cryptographic abstractions library that acts as an active interface between implementations of crypto-primitives and the main code.
* **Themis** library: cryptographic procedures proper, built on top of the cryptographic abstractions.

## Under the hood

The idea behind **Themis** is simple: wrap complicated multi-step procedures with shared data (like end-to-end perfect forward secrecy messaging with session control) into simple objects. Make these objects available through simple interfaces.

## Interoperability

Same generation versions of **Themis** across different platforms are guaranteed to be compatible. For different versions, check build flags in makefile. Although different platforms might have different implementations of cryptographic primitives, our [pluggable cryptographic stack](https://github.com/cossacklabs/themis/wiki/Soter) will take care of all the differences.

## Architecture

**Themis** has a layered architecture to ensure high portability as well as ease of use.  Every layer provides some level of abstraction to upper layers. Below is a high-level overview of **Themis**:

[[images/themis_architecture.png]]

### Low-level cryptographic bindings

At the lowest level, there are bindings to popular cryptographic libraries and APIs. They provide implementations of the needed core cryptographic primitives and allow our stack to operate in different environments. This simplifies porting to new platforms - only bindings with corresponding donor libraries have to be updated. We usually follow best practices and sensible recommendations of each platform maintainer and try to utilise each platform native cryptographic implementation.

### Soter

[Soter](https://github.com/cossacklabs/themis/wiki/Soter) provides an abstraction layer for **Themis** by wrapping all those different low-level cryptographic implementations in consistent cryptographic interfaces. These interfaces share the same signatures and behaviour across all the supported platforms and environments. This allows our stack to interoperate between instances in different environments. Also, we tried to make our interfaces easier to use as well as more secure.

### Themis

**Themis** provides a set of high-level cryptographic operations wrapped into full cryptosystem. Each operation is a carefully selected combination of cryptographic primitives for providing security for different scenarios and use-cases. We believe there is no best generic solution to every security problem. Instead, we've picked common scenarios for a set of use cases **Themis**'s users (including us) are likely to stumble upon, and polished cryptosystems to support a broad range of similar use-cases. 

So far, we have 4 services with separate cryptosystems available in **Themis**:

[[https://github.com/cossacklabs/themis/blob/master/docs/images/themis_4.png]]

- [Secure Message](https://github.com/cossacklabs/themis/wiki/Secure-Message-cryptosystem),
- [Secure Session](https://github.com/cossacklabs/themis/wiki/Secure-Session-cryptosystem),
- [Secure Cell](https://github.com/cossacklabs/themis/wiki/Secure-Cell-cryptosystem), and
- [Secure Comparator](https://github.com/cossacklabs/themis/wiki/Secure-Comparator-cryptosystem).

### Algorithms

Cryptographic algorithms used by **Themis** by default are:
* АES256-GCM+ for symmetric encryption (and AES256-CTR in the context-imprint mode of Secure Cell),
* ECDH with EC-NID_X9_62_prime256v1 curve for asymmetric key agreement
* RSA 2048bit for asymmetric encryption.

### High-level language bindings

We want **Themis** to be as easy as it is secure. We understand that the effort in adopting an "alien" module into your well-established codebase may negate all the potential benefits it brings. So, with a diverse set of high-level language bindings, we try to bring **Themis** closer to your application architecture and language coding style and minimise this effort. 

While keeping the general object model across all languages, we try to tailor each binding so **Themis** could look natural in that specific language. So far we support:

* [Java/Android](https://github.com/cossacklabs/themis/wiki/Android-Howto)
* [Objective-C (iOS/OSX)](https://github.com/cossacklabs/themis/wiki/Objective-C-Howto)
* [Python](https://github.com/cossacklabs/themis/wiki/Python-Howto)
* [PHP](https://github.com/cossacklabs/themis/wiki/PHP-Howto)
* [Ruby](https://github.com/cossacklabs/themis/wiki/Ruby-Howto)
* [С++](https://github.com/cossacklabs/themis/wiki/CPP-Howto)
* [GoLang](https://github.com/cossacklabs/themis/wiki/Go-Howto)
* [JavaScript (NodeJS)](https://github.com/cossacklabs/themis/wiki/NodeJS-Howto)