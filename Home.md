# PowerAuth 2.0

PowerAuth 2.0 is a protocol for a key exchange and for subsequent request signing designed specifically for the purposes of applications with high security demands, such as banking applications or identity management applications. It defines all items that are required for a complete security solution: a used cryptography, a security scheme and standard RESTful API end-points.

A typical use-case for PowerAuth 2.0 protocol would be assuring the security of a mobile banking application. User usually downloads a "blank" (non-personalized) mobile banking app from the mobile application market. Then, user activates (personalizes, using a key-exchange algorithm) the mobile banking using some application that is assumed secure, for example via the internet banking or via the branch kiosk system. Finally, user can use activated mobile banking application to create signed requests - to log in to mobile banking, send a payment, certify contracts, etc.

## PowerAuth 2.0 Specification

- [[Basic Definitions|Basic-definitions]]
- [[Activation|Activation]]
- [[Key Derivation|Key-derivation]]
- [[Checking Activation Status|Activation-Status]]
- [[Computing and Validating Signatures|Computing-and-validating-signatures]]
- [[End-To-End Encryption|End-To-End-Encryption]]
- [[Standard RESTful API|Standard-restful-api]]
- [[Implementation Details|Implementation-notes]]
- [[List of Used Keys|List-of-used-keys]]

## Deployment Tutorials

- [[Architecture Overview|Architecture-Overview]]
- [[Deploying PowerAuth 2.0 Server|Deploying-PowerAuth-2.0-Server]]
- [[Deploying PowerAuth 2.0 Standard RESTful API|Deploying-PowerAuth-2.0-Standard-RESTful-API]]
- [[Using PowerAuth 2.0 Reference Client|Using-PowerAuth-2.0-Reference-Client]]

## Integration Tutorials

- [[Architecture Overview|Architecture-Overview]]
- [[Overview of System Integration|Integration-tutorials]]

### Spring

- [[Integrate PowerAuth 2.0 Server With a Mobile Banking Server App|Mobile-Banking-API-for-Spring]]
- [[Integrate PowerAuth 2.0 Server With an Internet Banking Server App|Internet-banking-integration-for-Spring]]

### JAX-RS

- [[Integrate PowerAuth 2.0 Server With a Mobile Banking Server App|Mobile-Banking-API-for-JavaEE]]
- [[Integrate PowerAuth 2.0 Server With an Internet Banking Server App|Internet-banking-integration-for-JavaEE]]

## Reference Manual

- [[SOAP Interface Methods|SOAP-service-methods]]
- [[PowerAuth 2.0 Database Structure|Database-Structure]]
- [[PowerAuth 2.0 Server Error Codes|Server-Error-Codes]]

# Development

In order to start developing PowerAuth 2.0, read our [[Developer documentation|Development]].

# License

All sources are licensed using Apache 2.0 license, you can use them with no restriction. If you are using PowerAuth 2.0, please let us know. We will be happy to share and promote your project.
