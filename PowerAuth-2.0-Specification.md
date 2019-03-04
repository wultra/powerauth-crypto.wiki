***
**PowerAuth Cryptography documentation has been moved to: https://developers.wultra.com/docs/current/powerauth-crypto/PowerAuth-Specification**

**Please use the new developer portal to access documentation.**
***

PowerAuth 2.0 is a protocol for a key exchange and for subsequent request signing designed specifically for the purposes of applications with high security demands, such as banking applications or identity management applications. It defines all items that are required for a complete security solution: a used cryptography, a security scheme and standard RESTful API end-points.

A typical use-case for PowerAuth 2.0 protocol would be assuring the security of a mobile banking application. User usually downloads a "blank" (non-personalized) mobile banking app from the mobile application market. Then, user activates (personalizes, using a key-exchange algorithm) the mobile banking using some application that is assumed secure, for example via the internet banking or via the branch kiosk system. Finally, user can use activated mobile banking application to create signed requests - to log in to mobile banking, send a payment, certify contracts, etc.

The protocol also supports end-to-end encryption and secure storage. Unlike the authentication, these features are currently experimental and require better validation by the cryptography experts and market.

Following chapters describe the cryptography that is used in PowerAuth 2.0.

- [Basic Definitions](./Basic-definitions) - Explains the basic terminology used in the documentation.
- [Activation](./Activation) - Describes the activation ("personalization") process.
- [Key Derivation](./Key-derivation) - Explains what keys are derived after the base activation key exchange.
- [Checking Activation Status](./Activation-Status) - Explains how client can fetch information about given activation.
- [Computing and Validating Signatures](./Computing-and-Validating-Signatures) - Shows how signatures are computed and validated.
- [End-To-End Encryption](./End-To-End-Encryption) - Explains personalized and non-personalized encryption.
- [List of Used Keys](./List-of-Used-Keys) - Lists all keys that are used in the PowerAuth 2.0 protocol.

These additional chapters provide additional insight in the practical protocol implementation.

- [Standard RESTful API](./Standard-Restful-Api)
- [Implementation Details](./Implementation-Notes)

For any questions related to the protocol, please write to hello@powerauth.com.
