# Using Themis in Ruby

## Introduction

The **Ruby** extension provides access to the features and functions of the Themis cryptographic library:

- **[Key generation](#keypair-generation)**: the creation of public/private key pairs, used in Secure Message and Secure Session.
- **[Secure Message](#secure-message)**: the secure exchange of messages between two parties. RSA + PSS + PKCS#7 or ECC + ECDSA (based on the key choice), AES GCM containers.
- **[Secure Storage (aka Secure Cell)](#secure-cell)**: provides secure storage of record-based data through symmetric encryption and data authentication. AES GCM / AES CTR container.
- **[Secure Session](#secure-session)**: establishing a session between two peers, within which the data can be securely exchanged with higher security guarantees. EC + ECDH, AES containers.
- **[Secure Comparator](#secure-comparator)**: compare the secret between two parties without leaking anything related to the secret: Zero-Knowledge Proof-based authentication system. Hardened Socialist Millionaire Protocol + ed25519.

You can learn more about Themis in our [general documentation](https://www.github.com/cossacklabs/themis/wiki).

There are also example console utils available for the Ruby wrapper for Themis (as well as for some other wrappers — see the full list [here](https://github.com/cossacklabs/themis/wiki/Encrypt-Decrypt-Console-Utils#availability)). They help understand the specific mechanics of encryption/decryption processes of this specific wrapper. You can find the example console utils for the Ruby wrapper [here](https://github.com/cossacklabs/themis/wiki/Encrypt-Decrypt-Console-Utils#ruby).

## Quickstart

### Requirements

In addition to the common set of build tools,
Themis currently requires either the [OpenSSL] or [LibreSSL] package
with the developer version of the package
(as it provides header files).
In either case, we **strongly** recommend you using the most recent version of these packages.

[OpenSSL]: https://www.openssl.org
[LibreSSL]: http://www.libressl.org

### Installing stable version from packages

The easiest way to install Themis is to use package managers.

1. [Install OpenSSL, LibreSSL or BoringSSL][deps] as a system library.
2. [Install Themis as a system library][packages] using your system's package manager.
3. [Install RubyThemis][rbthemis] gem:
   ```
   gem install rbthemis
   ```

⚠️ **Important:**
Recently we have renamed gem to `rbthemis`.
If you were previously using an older version of rubythemis,
please uninstall it from your system using `gem uninstall rubythemis`
before installing `rbthemis`.
This change affects only the public gem name,
function names and imports remain the same.

[deps]: https://github.com/cossacklabs/themis/wiki/What-is-Themis#dependencies
[packages]: https://github.com/cossacklabs/themis/wiki/What-is-Themis#getting-themis
[rbthemis]: https://rubygems.org/gems/rbthemis

### Building latest version from source

If the stable package version does not suit your needs,
you can manually build and install the latest version of Themis from source code.

Get Themis source code from [GitHub](https://www.github.com/cossacklabs/themis):

```
git clone https://github.com/cossacklabs/themis.git
```

Note that the default installation process assumes
the use of the standard LibreSSL/OpenSSL library
and will install Themis to the standard `/usr/lib` and `/usr/include` locations.

In a typical case, all you need to do next is (with sudo as necessary):

```
make install
```

If you need to customise installation path or other options,
please see [Building and installing][build].

[build]: https://github.com/cossacklabs/themis/wiki/Building-and-installing

You can install RubyThemis afterwards:

```
make rubythemis_install
```

If you want to install RubyThemis into the user folder,
use `GEM_INSTALL_OPTIONS`:

```
GEM_INSTALL_OPTIONS=--user-install make rubythemis_install
```

You can then run RubyThemis test suite to verify the installation:

```
make prepare_tests_all test_ruby
```

### Importing Themis into your project

Add to your code:

```ruby
require 'rubythemis'
```

and you're good to go!

## Examples

* You can see Themis in action with Ruby in our [Building Secure Chat](https://www.cossacklabs.com/building-secure-chat) blog post and its accompanying [github repo](https://github.com/cossacklabs/mobile-websocket-example).

* Some code samples for Themis objects are available in [docs/examples/ruby](https://github.com/cossacklabs/themis/tree/master/docs/examples/ruby) folder.


## Using Themis

### Keypair generation

Themis supports both Elliptic Curve and RSA algorithms for asymmetric cryptography. Algorithm type is chosen according to the generated key type. Asymmetric keys are needed for [Secure Message](https://github.com/cossacklabs/themis/wiki/Secure-Message-cryptosystem) and [Secure Session](https://github.com/cossacklabs/themis/wiki/Secure-Session-cryptosystem) objects.

> WARNING: When you distribute private keys to your users, make sure the keys are sufficiently protected. You can find the guidelines [here](https://github.com/cossacklabs/themis/wiki/Key-management).

> NOTE: When using public keys of other peers, make sure they come from trusted sources.

#### Keypair generation interface

```ruby
class SKeyPairGen
  def ec
  def rsa
end
```
Description:

- `ec`<br/>
  Return private key and public key strings for Elliptic Curve algorithm.<br/>
  Raises **ThemisError** on failure.

- `rsa`<br/>
  Return private key and public key strings for RSA algorithm.<br/>
  Raises **ThemisError** on failure.

#### Example

```ruby
generator = Themis::SKeyPairGen.new
private_key, public_key = generator.ec
private_key, public_key = generator.rsa
```

### Secure Message

The Secure Message functions provide a sequence-independent, stateless, contextless messaging system. This may be preferred in cases that don't require frequent sequential message exchange and/or in low-bandwidth contexts. It is secure enough for exchanging messages from time to time, but if you'd like to have Perfect Forward Secrecy and higher security guarantees, please consider using [Secure Session](#secure-session) instead.

The Secure Message functions offer two modes of operation:

In **Sign/Verify** mode, the message is signed using the sender's private key and is verified by the receiver using the sender's public key. The message is packed into a suitable container and ECDSA is used by default to sign the message (when RSA key is used, RSA+PSS+PKCS#7 digital signature is used).

In **Encrypt/Decrypt** mode, the message will be encrypted with a randomly generated key (in RSA) or a key derived by ECDH (in ECDSA), via symmetric algorithm with Secure Cell in seal mode (keys are 256 bits long).

You can [read more](https://github.com/cossacklabs/themis/wiki/Secure-Message-cryptosystem) about Secure Message's cryptographic internals.

#### Secure Message interface:

```ruby
class Smessage
  def initialize(private_key, peer_public_key)
  def wrap(message)
  def unwrap(message)
end

def s_sign(private_key, message)
def s_verify(peer_public_key, message)
```

Description:

- `Smessage`: encrypted secure message.

  - `initialize(private_key, peer_public_key)`<br/>
    Initialise encrypted Secure Message object with **private_key** and **peer_public_key**.<br/>
    Raises **ThemisError** on failure.
  - `wrap(message)`<br/>
    Encrypt **message**.<br/>
    Return encrypted Secure Message container as a binary string.<br/>
    Raises **ThemisError** on failure.

  - `unwrap(message)`<br/>
    Decrypt binary **message**. Return plaintext.
    Raises **ThemisError** on failure.

- Signed secure message

  - `s_sign(private_key, message)`<br/>
    Sign **message** with **private_key**.<br/>
    Return signed Secure Message container as a binary string.<br/>
    Raises **ThemisError** on failure.

  - `s_verify(peer_public_key, message)`<br/>
    Verify **message** with **peer_public_key**.<br/>
    Return original message without signature.<br/>
    Raises **ThemisError** on failure.

#### Example

For a detailed explanation of Secure Message, see [Secure Message description](https://github.com/cossacklabs/themis/wiki/Secure-Message-cryptosystem).

Initialise encrypter:

```ruby
smessage = Themis::Smessage.new(private_key, peer_public_key)
```

Encrypt message:

```ruby
begin
  encrypted_message = smessage.wrap(message)
rescue ThemisError => e
  # error occured
end
```

Decrypt message:

```ruby
begin
  decrypted_message = smessage.unwrap(encrypted_message)
rescue ThemisError => e
  # error occured
end
```
Sign message:

```ruby
begin
  signed_message = Themis.s_sign(private_key, message)
rescue ThemisError => e
  # error occured
end
```

Verify message:

```ruby
begin
  message = Themis.s_verify(peer_public_key, message_signed_by_peer)
rescue ThemisError => e
  # error occured
end
```

### Secure Cell

The **Secure Сell** functions provide the means of protection for arbitrary data contained in stores, such as database records or filesystem files. These functions provide both strong symmetric encryption and data authentication mechanisms.

The general approach is that given:
- _input_: some source data to protect
- _key_: a password
- _context_: plus an optional "context information"

Secure Cell functions will produce:
- _cell_: the encrypted data
- _authentication tag_: some authentication data

The purpose of the optional "context information" (i.e. a database row number or filename) is to establish a secure association between this context and the protected data. In short, even when the password is known, if the context is incorrect, the decryption will fail.

The purpose of using the authentication data is to validate that given a correct password (and context), the decrypted data is indeed the same as the original source data.

The authentication data must be stored somewhere. The most convenient way is to simply append it to the encrypted data, but this is not always possible due to the storage architecture of your application. The Secure Cell functions offer variants that address this issue in different ways.

The encryption algorithm used by Secure Cell (by default) is AES-256. The length of the generated authentication data is 16 bytes.

Secure Cell is available in 3 modes:

- **[Seal mode](#secure-cell-seal-mode)**: the mode that is the most secure and easy to use. This is your best choice most of the time.
- **[Token protect mode](#secure-cell-token-protect-mode)**: the mode that is the most secure and easy to use. Also your best choice most of the time.
- **[Context imprint mode](#secure-cell-context-imprint-mode)**: length-preserving version of Secure Cell with no additional data stored. Should be used carefully.

You can [learn more](https://github.com/cossacklabs/themis/wiki/Secure-Cell-cryptosystem) about the underlying considerations, limitations, and features.

#### Secure Cell interface:

```ruby
class Scell
  def initialize(key, mode)
  def encrypt(message, context = nil)
  def decrypt(message, context = nil)
end
```

Description:

- `initialize(key, mode)`<br/>
  Initialise Secure Cell object with master **key** and **mode**. Where _mode_ is one of:
  - `SEAL_MODE` - for Seal mode.
  - `TOKEN_PROTECT_MODE` - for Token-Protect mode.
  - `CONTEXT_IMPRINT_MODE` - for Context-Imprint mode.

- `encrypt(message, context = nil)`<br/>
  Encrypt **message** with optional **context**.<br/>
  Return encrypted string in _seal_ and _context-imprint_ modes.<br/>
  Return an array of two strings (encrypted string and token) in _token-protect_ mode.<br/>
  Raises **ThemisError** on failure.

- `decrypt(message, context = nil)`<br/>
  Decrypt **message** with optional **context**.<br/>
  (For _token-protect_ mode pass an array of message and token.)<br/>
  Return decrypted string.<br/>
  Raises **ThemisError** on failure.

#### Examples

##### Secure Cell Seal Mode

```ruby
scell_seal = Themis::Scell.new(key, Themis::Scell::SEAL_MODE)

encrypted_message = scell_seal.encrypt(message, context)

decrypted_message = scell_seal.decrypt(encrypted_message, context)
```

##### Secure Cell Token-Protect Mode

```ruby
scell_token = Themis::Scell.new(key, Themis::Scell::TOKEN_PROTECT_MODE)

encrypted_message, token = scell_token.encrypt(message, context)

decrypted_message = scell_token.decrypt([encrypted_message, token], context)
```

##### Secure Cell Context-Imprint Mode

> NOTE: Context is _required_ in context-imprint mode.

```ruby
scell_context = Themis::Scell.new(key, Themis::Scell::CONTEXT_IMPRINT_MODE)

encrypted_message = scell_context.encrypt(message, context)

decrypted_message = scell_context.decrypt(encrypted_message, context)
```

### Secure Session

Secure Session is a sequence- and session-dependent, stateful messaging system. It is suitable for protecting long-lasting peer-to-peer message exchanges where the secure data exchange is bound to a specific session context.

Secure Session operates in two stages: **session negotiation** where the keys are established and cryptographic material is exchanged to generate ephemeral keys and **data exchange** the where exchanging of messages can be carried out between peers.

You can [read a more detailed description](https://github.com/cossacklabs/themis/wiki/Secure-Session-cryptosystem) of the process.

Put simply, Secure Session takes place as follows:

- Both clients and a server construct a Secure Session object, providing:
    - an arbitrary identifier,
    - a private key, and
    - a callback function that enables it to acquire the public key of the peers with which they may establish communication.
- The client will generate a "connection request" and will dispatch that to the server by whatever means available.
- The server will enter a negotiation phase in response to the client's "connection request".
- Clients and servers will exchange messages until a "connection" is established.
- Once a connection is established, clients and servers may exchange secure messages according to whatever application level protocol was chosen.

#### Secure Session interface

```ruby
class Ssession
  def initialize(id, private_key, transport)
  def established?
  def connect_request
  def wrap(message)
  def unwrap(message)
end
```

Description:

- `initialize(id, private_key, transport)`<br/>
  Initialize Secure Session object with peer **id**, **private_key** and a **transport** — reference to callback object with the following interface:
  ```ruby
  class transport < Themis::Callbacks
    def get_pub_key_by_id(id) # - return public_key associated with id
  end
  ```
  Raises **ThemisError** on failure.

- `established?`<br/>
  Checks whether the connection has been established.<br/>
  Raises **ThemisError** on failure.

- `connect_request`<br/>
  Create connection initialisation message, send it to the peer.<br/>
  Raises **ThemisError** on failure.

- `wrap(message)`<br/>
  Encrypts user **message** for sending.<br/>
  Raises **ThemisError** on failure.

- `unwrap(message)`<br/>
  Decrypts **message** from the peer.<br/>
  Return a pair of status code and message. If the status is `Themis::SEND_AS_IS`, the returned message is a connection reply that must be sent to the peer without any corrections. Otherwise it is a decrypted user message received from the peer.<br/>
  Raises **ThemisError** on failure.

#### Secure Session Workflow

Secure Session can be used in two ways:
 - send/receive - when communication flow is fully controlled by a Secure Session object.
 - wrap/unwrap - when communication is controlled by the user.

> NOTE: We consider **wrap/unwrap** more fit for typical Ruby frameworks (we've looked into Ruby on Rails and Eventmachine), so currently Secure Session supports wrap/unwrap mode only. However, if you find that a fully-automatic send/receive mode might be a good use case for something, [let us know](https://github.com/cossacklabs/themis/wiki/contact-us).

Secure Session has two parties that are called client and server for the sake of simplicity, but they could be more precisely called initiator and acceptor - the only difference between them is in who starts the communication.

Secure Session relies on the user to send/receive messages and retrieve the keys from a local storage (see more in [Secure Session cryptosystem description](https://github.com/cossacklabs/themis/wiki/Secure-Session-cryptosystem)).

#### Wrap/Unwrap

Initialise callbacks:

```ruby
class CallbacksForThemis < Themis::Callbacks
  def get_pub_key_by_id(id)
    # retrieve public_key for id from trusted storage (file, db, etc.)
    return public_key
  end
end
```

##### Secure Session client

First, initialisation:

```ruby
@callbacks = CallbacksForThemis.new
@session = Themis::Ssession.new(id, client_private_key, @callbacks)

# only the client calls this method
connect_request = @session.connect_request
send_to_server(connect_request)

connection_message = receive_from_server()
res, message = @session.unwrap(connection_message)

while res == Themis::SEND_AS_IS
  send_to_server(message)

  connection_message = receive_from_server()
  res, message = @session.unwrap(connection_message)
end
```

After the loop finishes Secure Session is established and is ready to be used.

To encrypt an outgoing message use:

```ruby
encrypted_message = @session.wrap(message)
send_to_server(encrypted_message)
```

To decrypt the received message use:

```ruby
encrypted_message = receive_from_server()
message = @session.unwrap(encrypted_message)
```

##### Secure Session server

First, initialise everything:

```ruby
@callbacks = CallbacksForThemis.new
@session = Themis::Ssession.new(id, server_private_key, @callbacks)

# there is not connect_request call - it is a server

# receive message from client
connection_message = receive_from_client()
res, message = @session.unwrap(connection_message)

while res == Themis::SEND_AS_IS
  send_to_client(message)

  connection_message = receive_from_client()
  res, message = @session.unwrap(connection_message)
end
```

Secure Session is ready. Sending and receiving encrypted messages are the same.

Send encrypted:

```ruby
encrypted_message = @session.wrap(message)
send_to_client(encrypted_message)
```

Receive and decrypt:

```ruby
encrypted_message = receive_from_client()
message = @session.unwrap(encrypted_message)
```

That's it! See the full example available in [docs/examples/ruby](https://github.com/cossacklabs/themis/tree/master/docs/examples/ruby).

### Secure Comparator

Secure Comparator is an interactive protocol for two parties that compares whether they share the same secret or not. It is built around a [Zero Knowledge Proof](https://www.cossacklabs.com/zero-knowledge-protocols-without-magic.html)-based protocol ([Socialist Millionaire's Protocol](https://en.wikipedia.org/wiki/Socialist_millionaires)), with a number of [security enhancements](https://www.cossacklabs.com/files/secure-comparator-paper-rev12.pdf). 

Secure Comparator is transport-agnostic and only requires the user(s) to pass messages in a certain sequence. The protocol itself is ingrained into the functions and requires minimal integration efforts from the developer. 

#### Secure Comparator interface

```ruby
class Scomparator
   def initialize(shared_secret)
   def begin_compare
   def proceed_compare(control_message)
   def result
end
```

Description:

- `initialize(shared_secret)`<br/>
  Initialise Secure Comparator object with a **shared_secret** to compare.<br/>
  Raises **ThemisError** on failure.

- `begin_compare`<br/>
  Return a Secure Comparator initialisation message.<br/>
  Raises **ThemisError** on failure.

- `proceed_compare(control_message)`<br/>
  Process **control_message** and return the next one.<br/>
  Raises **ThemisError** on failure.

- `result`<br/>
  Return the status of comparison:
  - `NOT_READY` – continue calling `proceed_compare`
  - `MATCH` or `NOT_MATCH` – comparison result

#### Secure Comparator workflow

Secure Comparator has two parties — called client and server — the only difference between them is in who starts the comparison.

#### Secure Comparator client

```ruby
@comparator = Themis::Scomparator.new('Test shared secret')

# this call is specific to the client
comparison_message = @comparator.begin_compare

while @comparator.result == Themis::Scomparator::NOT_READY do
    user_send_function(comparison_message)
    comparison_message = user_receive_function()
    comparison_message = @comparator.proceed_compare(comparison_message)
end
``` 

After the loop finishes, the comparison is over and its result can be checked by calling `@comparator.result`.

#### Secure Comparator server 

```ruby
@comparator = Themis::Scomparator.new('Test shared secret')

while @comparator.result == Themis::Scomparator::NOT_READY do
    comparison_message = user_receive_function()
    comparison_message = @comparator.proceed_compare(comparison_message)
    user_send_function(comparison_message)
end
``` 

After the loop finishes, the comparison is over and its result can be checked by calling `@comparator.result`.

That's it! See the full example available in [docs/examples/ruby](https://github.com/cossacklabs/themis/tree/master/docs/examples/ruby).