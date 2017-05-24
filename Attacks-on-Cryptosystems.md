# Attacks on Cryptosystems

## The Ultima Thule of encryption

The one-time pad (OTP) encryption technology was first described by Frank Miller in 1882. In 1917 it was re-invented, and on July 22, 1919, U.S. Patent 1,310,719 was issued to Gilbert S. Vernam for the XOR operation used for one-pad encryption.

The OTP encryption technique is the most secure and cannot be cracked, but it requires the use of a one-time pre-shared key of the same size (or longer) as the message being sent.

If a key is:

- truly random,
- at least as long as the plaintext,
- never reused partly or as a whole,
- kept completely secret,

then it will be impossible to decrypt or break the resulting ciphertext. This method has mathematical proof. However, in real life this system has some unresolved problems:

- How to transmit the key to the decrypting party safely?
- How to keep both of the keys secure?
- How to generate so many totally random keys for each large-sized message?
- How to provide message authentication, the lack of which can pose a security threat in real-world systems?

The impossibility of resolving these problems on the one hand, and the requirements towards the ease of use, on the other hand, have caused the transition from the theoretically secure to practically and/or computationally secure systems. This means that we (prove and) declare a system to be secure if it cannot be cracked in the foreseeable future (practically secure systems), or if we prove that “if you can break my cipher, you can solve a hard problem”, meaning that our problem is at least as difficult to solve as a hard problem. So if the problem is indeed hard to solve, cracking our encryption must be at least as hard.

The above-mentioned transition conditioned the arrival of different models of attacks on modern cryptosystems. Further in the text follow the examples of the most relevant of these attack models.

## Known theoretical attack models on cryptosystems
