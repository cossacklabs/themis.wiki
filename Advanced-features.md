## Intro

Themis has a number of work-in-progress advanced features. As they mature to be tried, they're merged into mainline Themis code. Since these features are experimental, and include our own cryptographic math or cryptosystem implementation, we cannot deliver them as out-of-the-box usable procedures like well-proven cryptosystems behind Secure Cell, Secure Message and Secure Auth. 

To make sure no experimental code proliferates into mainline math and mainline code, we've come up with three measures: 
* in source files, experimental code is included via conditional includes
* while building the binary, you need to specify certain compilation flags for these conditional includes to happen
* the build targets for experimental features are binaries with different names. 

We intentionally avoid mentioning these features in main documentation until they're well proven and tested, but see a lot of sense presenting them to cryptographic community within general Themis infrastructure to ensure that the real-world implementation, not dry lab test environment, gets evaluated. 

## Secure Comparator

Secure Comparator is ed25519-based SMP implementation of ZKP. You can read more about that [here](link_to_secure_comparator_post).

By default themis will build without Secure Comparator support.

To enable Secure Comparator, add "SECURE_COMPARATOR=enable" to make command on build and install stage:

make SECURE_COMPARATOR=enable
make SECURE_COMPARATOR=enable install 

