## Intro

Themis has a number of advanced features that are still work-in-progress. As they mature to be tried, they're merged into the mainline Themis code. Since these features are experimental and contain our own cryptographic math or cryptosystem implementation, we cannot deliver them as out-of-the-box usable procedures like well-proven cryptosystems behind Secure Cell, Secure Message, and Secure Comparator. 

To make sure that no experimental code bleeds into the mainline math and mainline code, we've come up with three preventive measures: 
* all the experimental code is included via conditional inclusions in the source files; 
* certain compilation flags need to be specified while building the binaries for these conditional includes to happen;
* the build targets for experimental features are binaries with different names. 

We intentionally avoid mentioning these features in the main documentation until they're proven and well tested, but we see the point and the practical benefit in presenting them to the cryptographic community within the general Themis infrastructure to ensure that the real-world implementation, not a dry lab test species, gets evaluated. 

