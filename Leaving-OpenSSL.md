We're planning to move away from OpenSSL everywhere, and use BoringSSL as default engine on every platform.

The list of crypto-primitives and ciphers we rely on contains following: AES, RSA, ChaCha, KDF, Rand, SHA / HMAC, ECDSA, ECDH. We consider OpenSSL, LibreSSL and BoringSSL as engines that fully support these crypto-primitives and ciphers on Linux, macOS, Windows, iOS and Android.

We shall accumulate various sources of algorithms for different platforms to roadmap the migration away from libcrypto dependency soon.

You can check our plans connected with BoringSSL support and migration [in the issues list](https://github.com/cossacklabs/themis/issues?utf8=%E2%9C%93&q=is%3Aissue+boringssl).