## What is Themis Server

Themis Server is remote debugging server for Themis library. If you're only getting to know Themis, it can come handy: you can avoid investing a lot of effort into building client and server, making sure you get the keys right, etc. Using a simple 'remote party simulator' you can try Secure Session and Secure Message in interactive mode, and use copy-pasting to test encryption/decryption of containers with Secure Cell. 

Themis Server is slowly evolving in it's UI, so don't mind if the buttons move a bit: core functionality will be preserved. 

### Why should you use it

- When you want to try Themis without building a lot of code.
- When you need to understand whether you're using Themis right.
- When you have problems in your code and are flexible enough to adapt it to talk to our server,- it's log console and output could be used to test against "canonic" implementation.

## Getting started

#### Registering

When you type ``themis.cossacklabs.com``, you're going to see something like this: 

[[images/th-server-root.png]]

Registration is pretty straightforward - pick "Registration" from top menu, fill the form and you're good to go. Return to main page, login with your credentials and proceed. 

#### Interface overview

On screenshot above, there are a few sections, which might be useful to people who use Themis in their apps, or would like to get bird's eye view on the project: 

- *Get Themis* downloads latest stable release, archived
- *Themis documentation* leads you to the place where you are reading this
- *Latest news* contains one-liner news about Themis and Themis server (usually, if it has anything long enough to announce, it's a link to our blog)
- *Releases* is a list of recent releases with release statements
- *Commits* is a list of recent commits to main themis repo
- *Issues* is a list of open github issues
- *Recent builds* is information from our Continuous Integration system, whether latest build passes all tests or not. Most of the time you're likely to see one line - builds successful, but if not, don't worry, somebody must be working on that problem already. 

Top menu leads you to three different features Themis Server has right now: (replace with anchors)
- Interactive Simulator for Secure Session and Secure Message
- Data Simulator:
-- for Secure Cell
-- for Secure Message

For every screen of Themis server there is a help mode, which provides extra verbosity for any field: 

[[images/th-server-helpmode.png]]

## Interactive simulator

[[images/th-server-interactive.png]]

Interactive simulator allows your code to connect to our server in real-time, and use debug console (appears at the bottom of the screen) to actually test it.

When you log in, Server generates you a new JSON endpoint (address, to which you can talk via HTTP RESTful API), if there is no active session at the point. It also generates server key. 

Server can either generate a client keypair or pick the client public key you've entered. Themis Server works with EC keys only right now due to set of reasons, but one can easily modify key type back and forth in Themis usage just to test things. 

Pasting keys:

[[images/th-server-interactive-pastekeys.png]]

Generating keys:

[[images/th-server-interactive-generatekeys.png]]

To talk to the server, you need to: 

- write client application, which will:
-- send encrypted test messages encoded in base64
-- decode received messages from base64, then decrypt

When server successfully decodes a message, it sends back the same message reversed, e.g. 'tset' for 'test'. Once you successfully connect to server, you'll see debug console on the bottom of the screen 

### Snippets

In ``https://github.com/cossacklabs/themis/tree/master/docs/examples/Themis-server`` you have very simple examples for every language Themis supports. These examples are specifically aimed at Themis server: they are base64-friendly, they have all the primitives to talk to server API. 

Moreover, for every language Themis supports, there is interactive snippet generator, which generates the changing parts of snippet code dependent on keys and endpoint URL: 

[[images/th-server-snippets.png]].

## Data simulator

Data simulator allows you to copy/paste base64-encoded objects containing secure cell and secure message. It is used for debugging either: 

#### Secure Cell

[[images/th-server-scell.png]]

Pick [Secure Cell Mode](https://github.com/cossacklabs/themis/wiki/Secure-Cell-cryptosystem) in 2nd level menu, input parameters and encrypt/decrypt messages. Pretty straightforward, ain't it?

#### Secure Message

[[images/th-server-smessage.png]]

Paste client public key and generate server key (or generate one) and you're good to go. As you can see, sign mode only adds signature to the message, without altering it's contents. 

## Things to consider

* Themis Server was created to aid debugging Themis-based applications, and learning Themis. It is not suitable for industrial usage, and can be down sometimes (most probably because we're working on it). 
* By giving us your proper e-mail you won't get any spam from us, apart from really important announcements which relate to every Themis user. If we can avoid disturbing you - we'll use other channels.