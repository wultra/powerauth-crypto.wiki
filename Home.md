---
layout: page
title: PowerAuth 2.0
---

PowerAuth 2.0 is a protocol for a key exchange and for subsequent request signing designed specifically for the purposes of applications with high security demands, such as banking applications or identity management applications. It defines all items that are required for a complete security solution: a used cryptography, a security scheme and standard RESTful API end-points.

A typical use-case for PowerAuth 2.0 protocol would be assuring the security of a mobile banking application. User usually downloads a "blank" (non-personalized) mobile banking app from the mobile application market. Then, user activates (personalizes, using a key-exchange algorithm) the mobile banking using some application that is assumed secure, for example via the internet banking or via the branch kiosk system. Finally, user can use activated mobile banking application to create signed requests - to log in to mobile banking, send a payment, certify contracts, etc.

## PowerAuth 2.0 Specification

- [Basic Definitions](./Basic-definitions.html)
- [Activation](./Activation.html)
- [Key Derivation](./Key-derivation.html)
- [Checking Activation Status](./Activation-Status.html)
- [Computing and Validating Signatures](./Computing-and-validating-signatures.html)
- [End-To-End Encryption](./End-To-End-Encryption.html)
- [Standard RESTful API](./Standard-restful-api.html)
- [Implementation Details](./Implementation-notes.html)
- [List of Used Keys](./List-of-used-keys.html)

## Deployment

- [Deployment Checklist](./Deployment-Checklist.html)
- [Architecture Overview](./Architecture-Overview.html)

## Applications

- [PowerAuth Server](https://github.com/lime-company/powerauth-server)
- [PowerAuth Admin](https://github.com/lime-company/powerauth-admin)
- [PowerAuth Push Server](https://github.com/lime-company/powerauth-push-server)
- [PowerAuth Command-Line Tool](https://github.com/lime-company/lime-security-powerauth-cmd)
- [PowerAuth Mobile SDK for iOS and Android](https://github.com/lime-company/lime-security-powerauth-mobile-sdk)
- [Integration Libraries for RESTful APIs](https://github.com/lime-company/powerauth-restful-integration)

## Releases

- [List of Releases](./Releases.html)

# Development

In order to start developing PowerAuth 2.0, read our [Developer documentation](./Development.html).
