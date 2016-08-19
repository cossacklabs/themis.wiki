# Secure Message

**Secure message** is a lightweight service which can help to deliver some message or data to your peer in a secure manner. It provides a simple way to protect your messages and bind them to credentials of communicating peers using strong cryptography. It adds data confidentiality, integrity and authenticity to your message in one shot (single function call). Some features are:
* strong data encryption
* message integrity and authentication
* key generation (both RSA and ECC)
* stateless, easy-to-use API

Secure message only assumes that peers have each other's public key which they trust. Then they can freely exchange any messages with high security level and little overhead.

[[images/secure_message.png]]

Secure message comes in two flavors: **signed message** (integrity and authentity) and **encrypted message** (confidentiality, integrity and authentity).

## Signed message

**Signed** message is useful for cases where you do not need data confidentiality. It allows the receiver to verify the origin and integrity of the data while still allowing intermediate nodes to process it accordingly (for example, route data based on its type).

[[images/signed_message.png]]

## Encrypted message

**Encrypted** message is useful when you need full stack of protection for your data and in most cases you will use this flavor. Currently, internally, encrypted message uses [Secure Cell](https://github.com/cossacklabs/themis/wiki/Secure-Cell-cryptosystem) in **seal** mode for data protection.

[[images/encrypted_message.png]]

# Implementation details

Secure Message may be used in two modes:

1. sign/verify (integrity and authenticity only)
2. encrypt/decrypt (confidentiality, integrity and authenticity)

In _sign/verify mode_ message will be signed by appropriate signature algorithm (ECDSA by default) and packed in `THEMIS_SIGNED_MESSAGE_CONTAINER`.

In _encrypt/decrypt_ mode message will be encrypted by randomly generated (in RSA) or derived by ECDH (in ECDSA) symmetric key. All additional necessary data for encryption will be derived by Themis and packed to `THEMIS_ENCRYPTED_MESSAGE_CONTAINER`.

Selection of secure message mode can be made by setting key parameters to themis_secure_message_wrap function. If peer_public_key parameter set to NULL secure message will work in sign/verify mode, message will be signed and packet in `THEMIS_SIGNED_MESSAGE_CONTAINER`:

```
    themis_secure_message_wrap(
                               private_key, 
                               private_key_length, 
                               NULL,               // peer_public_key 
                               0,                  // peer_public_key_length
                               message, 
                               message_length,  
                               wrapped_message, 
                               &wrapped_message_length);
```

If `peer_public_key` parameter is set to peer's public key secure message will work in encrypt/decrypt mode, message will be encrypted and packed in `THEMIS_ENCRYPTED_MESSAGE_CONTAINER`:

```
    themis_secure_message_wrap(
                               private_key, 
                               private_key_length, 
                               peer_public_key,
                               peer_public_key_length
                               message, 
                               message_length,  
                               wrapped_message, 
                               &wrapped_message_length);
```

Unwrapping mode is selected by parsing `wrapped_message` header.

```
    themis_secure_message_unwrap(
                               peer_private_key ,
                               peer_private_key_length, 
                               public_key, 
                               public_key_length, 
                               wrapped_message, 
                               wrapped_message_length, 
                               unwrapped_message, 
                               &unwrapped_message_length);
```