# Secure Session

**Secure session** is a lightweight mechanism to secure any network communications (both private and public networks including Internet). It is protocol agnostic and operates on the 5th layer of the network OSI model. Some features:
* secure end-to-end communication
* perfect forward secrecy
* strong mutual peer authentication
* replay protection
* low negotiation round-trip
* uses strong cryptography (including ECC)
* lightweight, easy to use
* easy to integrate into existing applications

Communications over secure session contains 2 stages: negotiation (key agreement) stage and actual data exchange.

**Negotiation stage**

During negotiation stage peers exchange their cryptographic material and authenticate each other. After successful mutual authentication each peer derives session shared secret and other session auxiliary info (session id, initial vectors etc).
> NOTE: session id is random and derived from negotiated cryptographic material by each peer independently. There is no way specific value can be enforced by one of the peers.

[[images/secure_session_negotiation.png]]

**Data exchange stage**

During data exchange stage peers securely exchange data which is provided by higher layer protocols. Session parameters (state) can be saved and restored in any time, so the lifetime of the session expand the underlying environment's powercycle.

> WARNING: session state contains sensitive information and should be stored and handled in a secure manner. For example, [Secure cell](https://github.com/cossacklabs/themis/wiki/Secure-Cell-cryptosystem) may be used.

Here is how data is protected within the session:

[[images/secure_session_message.png]]

## Integration scenarios 

Secure session only provides security services and does not do actual network communication. In fact, it is decoupled and independent from any networking implementation. So it's callers responsibility to provide actual network transport for it to use. For easy integration and use there are two types of API available: _callback API_ and _buffer-aware API_.

**Callback API**

The easiest way to quickly leverage secure session in your solution is to implement a set of simple callback methods and register them within secure session framework. These callbacks are a little more than just simple send/receive methods, but this is the interface which will bind generic secure session communication with your actual networking implementation.

[[images/secure_session_callback_api.png]]

**Buffer-aware API**
This type of API is useful when integrating secure session in an application with sophisticated established network processing path. So it is more convenient to just add some calls to secure session somewhere in this path. These calls will operate on client-provided buffers rather than using callbacks.

[[images/secure_session_buffer_aware_api.png]]

**Complex scenarios**

With some care in mind it is possible to mix these APIs together and use them simultaneously when neither of the above simple cases is applicable to a specific solution. For example,
* use buffer-aware API for receiving data, but callback API for sending data
* use callback API in negotiation stage, buffer-aware API in data exchange stage
* switch from callback API to buffer-aware API and back in run-time based on some conditions
* etc

> WARNING: invoking any secure session API on same secure session context should be **synchronized** with respect to that context.

# Implementation details

**Secure Session** depends on transport object which must be set by `secure_session_create(init)` method:

```
    themis_status_t secure_session_init(
                    secure_session_t *session_ctx, 
                    const void *id, size_t id_length, 
                    const void *sign_key, 
                    size_t sign_key_length, 
                    const secure_session_user_callbacks_t *user_callbacks);

    secure_session_t* secure_session_create(
                    const void *id, 
                    size_t id_length, 
                    const void *sign_key, 
                    size_t sign_key_length, 
                    const secure_session_user_callbacks_t *user_callbacks);
```

transport object is represented by following stucture:

```
    struct secure_session_user_callbacks_type
    {
        send_protocol_data_callback send_data;
        receive_protocol_data_callback receive_data;
        protocol_state_changed_callback state_changed;
        get_public_key_for_id_callback get_public_key_for_id;
        
        void *user_data;
    };
```

with callbacks function pointers:

```
     ssize_t (*send_protocol_data_callback)(
                const uint8_t *data, 
                size_t data_length, 
                void *user_data);
    
     ssize_t (*receive_protocol_data_callback)(
                uint8_t *data, 
                size_t data_length, 
                void *user_data);

     void (*protocol_state_changed_callback)(
                int event, 
                void *user_data);
     int (*get_public_key_for_id_callback)(
                const void *id, 
                size_t id_length, 
                void *key_buffer, 
                size_t key_buffer_length, 
                void *user_data);
```

Function `get_public_key_for_id_callback` is used to get public key for client id as necessary. This callback is mandatory, otherwise secure session will have no means to authenticate key exchange.

Functions `send_protocol_data_callback` and `receive_protocol_data_callback` used for sending and receiving data from communication channel respectively. `send_protocol_data_callback`, if set, may be triggered by key exchange on session establishment, both `send_protocol_data_callback` and `receive_protocol_data_callback` will be triggered by `secure_session_send` and `secure_session_receive` to communicate over actual communication channel. If these functions are not set **secure session** object can still be used in wrap/unwrap mode (see below).

function `protocol_state_changed_callback` is an optional callback which delivers **secure_session** state transitions to client applications.

**Secure session** object may be used in two modes:

  - **send/receive** In this mode **secure session** object manage communication channel by itself with the help of `send_protocol_data_callback` and `receive_protocol_data_callback` methods.

```
    ssize_t secure_session_send(
                 secure_session_t *session_ctx, 
                 const void *message, 
                 size_t message_length);
    ssize_t secure_session_receive(
                 secure_session_t *session_ctx, 
                 void *message, 
                 size_t message_length);
```

  - **wrap/unwrap** In this mode `send_protocol_data_callback` and `receive_protocol_data_callback` methods are not used. Wrapped message will be returned to the user in a buffer. 

```
    themis_status_t secure_session_wrap(
                 secure_session_t *session_ctx, 
                 const void *message, 
                 size_t message_length, 
                 void *wrapped_message, 
                 size_t *wrapped_message_length);
    themis_status_t secure_session_unwrap(
                 secure_session_t *session_ctx, 
                 const void *wrapped_message, 
                 size_t wrapped_message_length, 
                 void *message, 
                 size_t *message_length);
```

  - mixed mode. Any combination of the above may work as well. For example, `send_protocol_data_callback` may be set and `secure_session_send` may be used to send data, and `secure_session_unwrap` may be used to decrypt data in application receive path.
