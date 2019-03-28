# Thread Safety

Themis is thread-safe but has no internal synchronization.
You may have to provide your own locking when calling Themis functions.
Selected cryptographic backend may impose additional safety considerations.

## Themis functions

### Secure Message, Secure Cell

_Secure Message_ and _Secure Cell_ objects are generally immutable.
Thus they can be safely used from multiple threads concurrently.
However, some language wrappers have specific exceptions,
[see details below](#language-wrappers).

### Secure Comparator, Secure Session

_Secure Comparator_ and _Secure Session_ objects implement stateful interactive protocols.
Therefore you must never share them between multiple threads.
You may create a handle in one thread and then pass it to another,
but you must never use a single object from more than one thread at any given time.

#### Shared Secure Session transport objects

If you use Secure Session in [wrap/unwrap mode](Secure-Session-cryptosystem#usage-modes)
then you may share the transport callbacks between multiple Secure Session objects
and between multiple threads,
provided that your callback implementation is correctly synchronized internally.

Secure Sessions in [send/receive mode](Secure-Session-cryptosystem#usage-modes)
requires individual transport objects that must never be shared
between multiple Secure Sessions
(and by extension, between multiple threads).

## Crypto backends

### OpenSSL

[Modern OpenSSL 1.1.0+](https://www.openssl.org/docs/man1.1.0/man3/CRYPTO_THREAD_lock_new.html)
can be safely used in multi-threaded applications,
provided that support for the underlying OS threading API is built-in.
This is usually the case with distribution-provided packages for OpenSSL.

[Older OpenSSL 1.0.2](https://www.openssl.org/docs/man1.0.2/man3/CRYPTO_lock.html)
requires developers to install several callbacks
in order to be used safely in multithreaded environment.
Note that you always **have to** install these callbacks,
regardless of synchronization for individual Themis objects and function calls.
(Unless all Themis and OpenSSL usage throughout the application is restricted to a single thread.)

<!-- Do we need to provide an example code to do this? -->

### LibreSSL

Themis uses LibreSSL in a way that is fully thread-safe.

### BoringSSL

Themis uses BoringSSL in a way that is fully thread-safe.

## Language wrappers

Individual language wrappers may have additional thread safety considerations described below.

### ThemisPP (C++)

_Secure Cell_ and _Secure Message_ objects are **not thread-safe** in C++,
contrary to other language wrappers.
You must never use on the same object from multiple threads.

<!--

### Objective-C, Swift

Objective-C and Swift wrappers currently use OpenSSL 1.0.2,
therefore they may need to implement additional callbacks [described above](#openssl).

-->