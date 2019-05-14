***
**PowerAuth Cryptography documentation has been moved to: https://developers.wultra.com/docs/develop/powerauth-crypto/Architecture-Overview**

**Please use the new developer portal to access documentation.**
***

PowerAuth 2.0 architecture is designed so that the deployment can be very simple, but at the same time allows complex deployment alongside of other authentication methods (as a part of the central authentication / authorization component).

## Architecture Diagram

Following diagram captures the basic deployment strategy for the PowerAuth 2.0 technology.

![Architecture Overview](https://github.com/lime-company/powerauth-crypto/wiki/resources/images/arch_overview.png)

As you can see, there are only couple components present:

- Our back-end components
- Your existing back-end components
- Our integration libraries for your back-end components
- Our mobile SDK for iOS and Android apps

### Our Back-End Components

PowerAuth 2.0 Deplyment requires installation of just one easy to deploy component.

- PowerAuth 2.0 Server
    - The core server component that manages activated devices, enables the activation process, verifies signatures and keeps system configuration.
    - Component communicates using SOAP or REST services.
    - Documentation:
        - [Deploying PowerAuth 2.0 Server](https://github.com/lime-company/powerauth-server/wiki/Deploying-PowerAuth-Server)
- PowerAuth 2.0 Admin _(optional)_
    - Simple GUI admin for managing the PowerAuth 2.0 Server.
    - Documentation:
        - [Deploying PowerAuth 2.0 Admin](https://github.com/lime-company/powerauth-admin/wiki/Deploying-PowerAuth-Admin)

### Your Back-End Components

PowerAuth 2.0 instalation has impact on several of your components:

- Mobile Banking API application - Application that publishes API that is consumed by the mobile clients.
- Activation Channels - Various types of applications used to activate PowerAuth 2.0 Client, for example the internet banking, ATM interface, branch applications, etc.
- Internal bank systems / ESB - Of course, you can use any systems to proxy PowerAuth 2.0 Server services.

### Our Back-End Integration Libraries

To simplify deployment, PowerAuth 2.0 brings ready-to-use libraries for Java EE / Spring, namely:

- Easy to use PowerAuth 2.0 Server SOAP service client (Axis2 or Spring-WS)
    - Documentation:
        - [SOAP Service Client for Spring](https://github.com/lime-company/powerauth-server/wiki/Configuring-SOAP-Client-for-Spring)
        - [SOAP Service Client for Axis2](https://github.com/lime-company/powerauth-server/wiki/Configuring-SOAP-Client-for-Axis2)
- High-level integration libraries that publish all required services and simplify signature validation (Java EE or Spring)
    - Documentation:
        - [RESTful API Security for Spring](https://github.com/lime-company/powerauth-restful-integration/wiki/RESTful-API-for-Spring)
        - [RESTful API Security for JAX-RS](https://github.com/lime-company/powerauth-restful-integration/wiki/RESTful-API-for-JavaEE)

### Our Mobile SDK for iOS or Android

You can integrate PowerAuth 2.0 easily with your mobile app using our high-level SDK.

- Documentation:
    - [PowerAuth SDK for iOS](https://github.com/lime-company/powerauth-mobile-sdk/wiki/PowerAuth-SDK-for-iOS)
    - [PowerAuth SDK for Android](https://github.com/lime-company/powerauth-mobile-sdk/wiki/PowerAuth-SDK-for-Android)
