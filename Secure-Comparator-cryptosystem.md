# What is Secure Comparator

Secure Comparator is Zero-Knowledge Proof based protocol, built around [OTR](https://otr.cypherpunks.ca/) [SMP](http://twistedoakstudios.com/blog/Post3724_explain-it-like-im-five-the-socialist-millionaire-problem-and-secure-multi-party-computation) implementation, but ported to ECC domain and hardened with additional checks and features. 

Secure Comparator allows two parties to compare shared secret, without revealing it to potentially dishonest party. 

You might want to consult our whitepaper on Comparator's development and cryptographic protocol [here](https://cossacklabs.com/files/secure-comparator-paper-rev12.pdf) to study the security/cryptography details. 

## Secure Comparator use-cases

- **Login/password authentication**: by sending login, client allows server to allocate password (or secure derivative) and start comparing it. 
- **OTP reinforcement**: authenticating action within already established communication/trust protocol.
- **Request authentication**: authenticating data request by proving to know some significant part of data's  identification fields.
- **Repeated authentication**: authenticating already established trust relationships using initial tokens and shared state data accumulated during the session.

## Secure Comparator availability in Themis

Being recently introduced into mainline Themis code, Secure Comparator has yet to get all the shine and polish our other objects do have. However, Secure Comparator is already available in Go, C++, Ruby, Python, NodeJs, Java, Objective-C/Swift wrappers. You can find language-specific examples in [docs/examples](https://github.com/cossacklabs/themis/tree/master/docs/examples) folder.

# Protocol

Our SMP protocol is very similar to SMP implementation in Cypherpunk’s OTR except that we
use ECC for all computations.

Let’s suppose we have two parties with secrets x and y respectively, and they wish to know whether
x == y. They use ed25519 curve with G as a basepoint. Alice starts the protocol:

- Alice
   - picks two random numbers: a2 and a3
   - computes G2a = a2 * G and G3a = a3 * G
   - sends G2a and G3a to Bob
- Bob
   - picks two random numbers: b2 and b3
   - computes G2b = b2 * G and G3b = b3 * G
   - computes G2 = b2 * G2a and G3 = b3 * G3a
   - picks random number r
   - computes Pb = r * G3 and Qb = r * G + y * G2
   - sends G2b, G3b, Pb and Qb to Alice
- Alice
   - computes G2 = a2 * G2b and G3 = a3 * G3b
   - picks random number s
   - computes Pa = s * G3 and Qa = s * G + x * G2
   - computes Ra = a3 * (Qa - Qb)
   - sends Pa, Qa, Ra to Bob
- Bob
   - computes Rb = b3 * (Qa - Qb)
   - computes Rab = b3 * Ra
   - checks whether Rab == Pa - Pb
   - sends Rb to Alice
- Alice
   - computes Rab = a3 * Rb
   - checks whether Rab == Pa - Pb 

If the _Rab == Pa - Pb_ check succeeds then each party is convinced that _x == y_. Since _Rab = (Pa -_
_Pb) + (a3 * b3 * (x - y)) * G2_, _if x == y, Rab = (Pa - Pb) + 0 * G2 = Pa - Pb_. _If x≠ y, then a3 * b3_
_* (x - y) * G2_ is a random ECC point not known to any party, so no information is revealed.

# Secure Comparator usage examples

Secure Comparator has two parties: initiator (client) and responder (server). They both initialize Secure Comparator object, and upon receiving anything from the communication channel, execute the next protocol step until the protocol is either successful or failed. 

For example, you may look at Python [client](https://github.com/cossacklabs/themis/blob/master/docs/examples/python/scomparator_test_client.py) and [server](https://github.com/cossacklabs/themis/blob/master/docs/examples/python/scomparator_test_server.py).

# Implementation details

Secure comparator interface is described in [src/themis/secure_comparator.h](https://github.com/cossacklabs/themis/blob/master/src/themis/secure_comparator.h). Implementation doesn't cover network layer, so it's your responsibility to send and receive messages from one side to another.

To create Secure Comparator object use `secure_comparator_create` function, then enter `secret_data` you want to compare using `secure_comparator_append_secret`:

```c
secure_comparator_t* secure_comparator_create(void);
themis_status_t secure_comparator_append_secret(secure_comparator_t *comp_ctx,
                                                const void *secret_data,
                                                size_t secret_data_length);
```

First step of comparison is made by initiator, you should send `compare_data` to the responder.

```c
themis_status_t secure_comparator_begin_compare(secure_comparator_t *comp_ctx,
                                                void *compare_data,
                                                size_t *compare_data_length);
```

Then responder and initiator are proceeding message calculations, results of the each step should be sent to the other party.

```c
themis_status_t secure_comparator_proceed_compare(secure_comparator_t *comp_ctx,
                                                  const void *peer_compare_data,
                                                  size_t peer_compare_data_length,
                                                  void *compare_data,
                                                  size_t *compare_data_length);
```

Result of comparison can be checked calling `secure_comparator_get_result` function, and returns if secrets match.

```c
themis_status_t secure_comparator_get_result(const secure_comparator_t *comp_ctx);
```