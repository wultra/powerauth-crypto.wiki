***
**PowerAuth Cryptography documentation has been moved to: https://developers.wultra.com/docs/develop/powerauth-crypto/**

**Please use the new developer portal to access documentation.**
***

PowerAuth 2.0 is a protocol for a key exchange and for subsequent request signing designed specifically for the purposes of applications with high security demands, such as banking applications or identity management applications. It defines all items that are required for a complete security solution: a used cryptography, a security scheme and standard RESTful API end-points.

A typical use-case for PowerAuth 2.0 protocol would be assuring the security of a mobile banking application. User usually downloads a "blank" (non-personalized) mobile banking app from the mobile application market. Then, user activates (personalizes, using a key-exchange algorithm) the mobile banking using some application that is assumed secure, for example via the internet banking or via the branch kiosk system. Finally, user can use activated mobile banking application to create signed requests - to log in to mobile banking, send a payment, certify contracts, etc.

## PowerAuth 2.0 Specification

- [Basic Definitions](./Basic-definitions)
- [Activation](./Activation)
- [Key Derivation](./Key-derivation)
- [Checking Activation Status](./Activation-Status)
- [Computing and Validating Signatures](./Computing-and-validating-signatures)
- [MAC Token Based Authentication](./MAC-Token-Based-Authentication)
- [End-To-End Encryption](./End-To-End-Encryption)
- [Standard RESTful API](./Standard-restful-api)
- [Implementation Details](./Implementation-notes)
- [List of Used Keys](./List-of-used-keys)

## Deployment

- [Deployment Checklist](./Deployment-Checklist)
- [Architecture Overview](./Architecture-Overview)

## Applications

- [PowerAuth Server](https://github.com/lime-company/powerauth-server)
- [PowerAuth Admin](https://github.com/lime-company/powerauth-admin)
- [PowerAuth Push Server](https://github.com/lime-company/powerauth-push-server)
- [PowerAuth Command-Line Tool](https://github.com/lime-company/powerauth-cmd-tool)
- [PowerAuth Mobile SDK for iOS and Android](https://github.com/lime-company/powerauth-mobile-sdk)
- [Integration Libraries for RESTful APIs](https://github.com/lime-company/powerauth-restful-integration)

## Releases

- [List of Releases](./Releases)

# Development

In order to start developing PowerAuth 2.0, read our [Developer documentation](./Development).
