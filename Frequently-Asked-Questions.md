### Requirements

Before you can use this library (and the accompanying command line tool), you need a recent version (`>= 4.0.0`) of [Node.js](https://nodejs.org/en/download/) to be installed.

### How does it work?

Communication between the iOS and Android apps and the Nefit/Bosch backend is based on the [XMPP](https://en.wikipedia.org/wiki/XMPP) protocol.

The client (the app) authenticates itself to the backend and, after successful authentication, starts a _chat_ stream where the client sends commands to the backend, to which the backend responds.

Even though XMPP is XML-based, the commands themselves look like HTTP-requests (with `GET` and `PUT` "requests" being sent by the client).

Once a command has been sent, the client has to wait for a response from the backend before it can send another command (this library will queue commands internally to prevent more than one command being "active" at all times).

Communications are encrypted using TLS. Additionally, message contents (`<body>` contents) are encrypted using AES-256.

### Can we use your library in a commercial product?

Yes. The library is published under the [MIT](https://github.com/robertklep/nefit-easy-client/blob/master/LICENSE) license, which means that you are free to use it, or pieces of it, in your own product—commercial, closed source or otherwise—without limitation _other than_ that you need to include the provided copyright/permission notice in your product.

### Safety

##### Credentials

The client needs three pieces of information before it can authenticate itself with the backend: the Nefit Easy™ serial number, its unique access key, and a user-defined password.

If this information is exposed to third parties, those third parties can gain control over the thermostat and through it, the central heating system.

As with the official iOS and Android apps, this library depends on the user not exposing their credentials to third parties.

##### Settings

This library does not provide _any_ safeguards regarding (incorrect) settings.

### Legality

Dutch copyright law (_Auteurswet_) contains an exemption (article 45m) that allow reverse engineering if this is required to achieve interoperability between an independently developed software system (this library) and other (existing) computer systems (the Nefit/Bosch backend).

This library is based solely on reverse engineering the communications protocol that is used between the iOS and Android apps and the Nefit/Bosch backend. It's not based on any formal or informal documentation written or provided by Nefit/Bosch.

I believe that this library fully complies with the reverse engineering exemption.
