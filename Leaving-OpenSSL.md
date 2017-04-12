As we're planning to move away from OpenSSL everywhere but on Android (because the mighty G provides their own, Google-approved hack of OpenSSL), here's a discussable table of all targets:

Cipher     | Linux | Mac OS | Windows | iOS | Android |
---------- | ----- | ------ | ------- | --- | ------- |
AES        | Open/Libre | Open/Libre | Open/Libre | Open/Libre | OpenSSL | 
RSA        | Open/Libre | Open/Libre | Open/Libre | Open/Libre | OpenSSL | 
ChaCha     | Open/Libre | Open/Libre | Open/Libre | Open/Libre | OpenSSL | 
KDF        | Open/Libre | Open/Libre | Open/Libre | Open/Libre | OpenSSL | 
Rand       | Open/Libre | Open/Libre | Open/Libre | Open/Libre | OpenSSL | 
SHA / HMAC | Open/Libre | Open/Libre | Open/Libre | Open/Libre | OpenSSL | 
ECDSA      | Open/Libre | Open/Libre | Open/Libre | Open/Libre | OpenSSL | 
ECDH       | Open/Libre | Open/Libre | Open/Libre | Open/Libre | OpenSSL | 

We shall accumulate various sources of algorithms for different platforms to roadmap the migration away from libcrypto dependency soon.