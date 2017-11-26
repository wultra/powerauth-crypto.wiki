In order to consolidate the information about the current versions, we have introduced new "Product versions" and prepared a table where product versions are mapped to library and application technical versions.

- Naming for the product versions is following: `PowerAuth YYYY.MM`, where:
    - `mm` - month of publishing, for example `11`
    - `YYYY` - year of publishing, for example `2017`
- Naming for the technical releases is following: `X.Y.Z`, where:
    - `X` is the major version. Upgraded in case of a significant change.
    - `Y` is the minor version. Upgraded with each release that contains some changes.
    - `Z` is the bugfix version. Upgraded in case a hotfix is needed in some `X.Y.*` version.

## PowerAuth 2017.11

### Back-End Applications

| Component | Application Name | Version | Description |
|---|---|---|---|
| PowerAuth Server | `powerauth-java-server.war` | 0.17.0 | Core back-end component for PowerAuth stack. |
| PowerAuth Admin | `powerauth-java-server.war` | 0.17.0 | Administration console for PowerAuth Server. |
| PowerAuth Push Server | `powerauth-push-server.war` | 0.17.0 | Simple to deploy push server for APNS and FCM |
| PowerAuth Command Line Tool | `powerauth-java-cmd.jar` | 0.17.0 | Command line tool for integration testing |

### Back-End Integration Libraries

| Component | Library Name |  Version | Description |
|---|---|---|---|
| PowerAuth RESTful Model | `powerauth-restful-model.jar` | 0.17.0 | Model classes for request and response objects used in PowerAuth Standard RESTful API. |
| PowerAuth RESTful API Security for Spring | `powerauth-restful-security-spring.jar` | 0.17.0 | High-level integration libraries for RESTful API security, build for Spring MVC. |
| PowerAuth RESTful API Security for JAX-RS | `powerauth-restful-security-javaee.jar` | 0.17.0 | High-level integration libraries for RESTful API security, build for Java EE (JAX-RS). |
| PowerAuth SOAP Client for Spring WS | `powerauth-java-client-spring.jar` | 0.17.0 | SOAP service client for PowerAuth Server service, built using Spring WS. |
| PowerAuth SOAP Client for Axis2 | `powerauth-java-client-axis.jar` | 0.17.0 | SOAP service client for PowerAuth Server service, built using Axis2. |
| PowerAuth Push Server RESTful Model | `powerauth-push-model.jar` | 0.17.0 | Model classes for request and response objects used in PowerAuth Push Server. |
| PowerAuth Push Server RESTful Client | `powerauth-push-client.jar` | 0.17.0 | Client implementation that simplifies integration with PowerAuth Push Server service. |

### Technical Dependencies

| Component | Library Name | Version | Description |
|---|---|---|---|
| PowerAuth Cryptography | `powerauth-java-crypto.jar` | 0.17.0 | Core cryptography implementation of the PowerAuth protocol. |
| PowerAuth HTTP Utilities | `powerauth-java-http.jar` | 0.17.0 | Utilities used for binding PowerAuth cryptography to HTTP technology. |
| PowerAuth Cryptography Provider | `powerauth-java-prov.jar` | 0.17.0 | Abstraction on top of cryptography providers, so that Bouncy Castle can be switched to other implementation more easily |
| PowerAuth Command-Line Tool Library | `powerauth-java-cmd-lib.jar` | 0.17.0 |
| PowerAuth RESTful Security Base Support | `powerauth-restful-security-base.jar` | 0.17.0 | Base classes for RESTful API security, shared between JAX-RS and Spring implementations. |