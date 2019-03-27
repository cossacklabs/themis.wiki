# Thread Safety

Themis is thread-safe but has no internal synchronization.
You may have to provide your own locking when calling Themis functions.
Selected cryptographic backend may impose additional safety considerations.

## Themis functions

### Object handles

You must never share the same _Secure Comparator_ or _Secure Session_ object in multiple threads.
You can pass the handle from one thread to another,
but you must never use a single object from more than one thread at any given time.

### Shared objects

If you use _Secure Session_ in [wrap/unwrap mode](Secure-Session-cryptosystem#usage-modes)
then you may share the transport callbacks between multiple Secure Session objects
and between multiple threads,
provided that your callback implementation is correctly synchronized internally.

_Secure Sessions_ in [send/receive mode](Secure-Session-cryptosystem#usage-modes)
requires individual transport objects that must never be shared
between multiple Secure Sessions
(and by extension, between several threads).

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

<!--

## Language wrappers

Individual language wrappers may have additional thread safety considerations described below.

### Objective-C, Swift

Objective-C and Swift wrappers currently use OpenSSL 1.0.2,
therefore they may need to implement additional callbacks [described above](#openssl).

-->