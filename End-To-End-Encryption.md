PowerAuth 2.0 supports end-to-end encryption mechanism based on the symmetric key established during the [[PowerAuth 2.0 Client activation|Activation]]. Only one master transport key `KEY_TRANSPORT` is established during the activation. This key is then used to generate ad-hoc key using a key derivation function (KDF).

This chapter explains the principles of the key derivation and how the resulting derived keys can be used in end-to-end encryption scheme.

## Authenticated vs. Non-Authenticated Encryption

"HTTPS" is an example of a "non-authenticated encryption" mechanism. Data that are transferred over the HTTPS can be encrypted without any identity being provided beforehand, since ad-hoc keys are established for the purpose of data encryption. While the need to protect resources that are available to anyone anytime can be a subject of discussion, HTTPS has proven to be a great technology for common web, and provides value in cases where people fill sensitive data in before they are authenticated.

PowerAuth 2.0 end-to-end encryption is an "authenticated encryption" mechanism. It means that the data are encrypted using a key specific for given activation (activated user device, in most cases). As a result, only the data that are available after the user authentication (including the login response data) can be encrypted using PowerAuth 2.0 end-to-end encryption. For the data that are available before login, the encryption key cannot be obtained on the server side, since there is no information on how to look the key u[].

There are 5 categories of service resources from the security perspective. Each of them can be protected with different combination of encryption mechanisms.

| Resource type | Description | HTTPS | PowerAuth 2.0 Encryption |
|---------------|-------------|-------|---------------|
| Pubic | Any resources that are available before login. For banking application, examples could be the currency exchange rates, contacts, or nearby ATMs or branches. | YES | NO |
| Registration | Any resources that are related to the user registration. In case of PowerAuth 2.0 protected banking application, these are resources related to PowerAuth 2.0 Standard RESTful API. These resources must be available for non-authenticated users and after the activation is complete, the identity is established and can be later authenticated. | YES | NO |
| Authentication | Any resources related to the user authentication. Example could be a `/login` endpoint. These endpoints are interesting, because on the request side, the identity is not yet established and if the authentication is successful, response is authenticated. | YES | Response only |
| Authenticated | Any resources that are available after the login. Example could be the list of accounts, transaction history, list of cards, etc. | YES | YES |
| Authenticated & Signed | Any resources that are available after the login and require additional authentication as a proof of execution. Example could be submitting a new payment, signing a contract, etc. | YES | YES |

As you can see, you should **use HTTPS for all your resources**, including PowerAuth 2.0 protected services, simply because it is a good practice.

## Double Key Derivation Principle

PowerAuth 2.0 Server is able to reconstruct the `KEY_TRANSPORT` any time. However, using this key for end-to-end encryption directly would be a bad practice, or too computationally intensive. To describe the issue in detail, `KEY_TRANSPORT` must not be used directly, because either:

- The PowerAuth 2.0 Server would have to handle all encryption / decryption itself so that other server applications that integrate with it do not have to hold the `KEY_TRANSPORT` key. This, however, would create a lot of extra traffic on the PowerAuth 2.0 Server, which is undesired. _... or_
- Other server applications that integrate with PowerAuth 2.0 Server would have to obtain and store the `KEY_TRANSPORT` key value, so that they can use the key for encryption / decryption themselves. This would create possible key management issues.

In order to design a better mechanism, the key used for data encryption uses the "double key derivation principle". A key is derived using following two indexes:

- `SESSION_INDEX` - 16B long random byte index that is associated with a given "session". In this context, the "session" is any period of time for which the given index may be valid. It can be either an HTTP session established during the login, or a period between multiple device registrations to the push server, etc. In any case, client can use only a session index that is already established on the server.
- `AD_HOC_INDEX` - 16B long random byte index that is generated for a given message, different and pseudo-unique for given data.

The resulting key is therefore derived using following algorithm:

```java
KEY_TRANSPORT_PARTIAL = KDF_INTERNAL(`KEY_TRANSPORT`, `SESSION_INDEX`)
KEY_TRANSPORT_ENCRYPTION = KDF_INTERNAL(KEY_TRANSPORT_PARTIAL, AD_HOC_INDEX)
```

The nice thing about this approach is that PowerAuth 2.0 Server is able to provide the `KEY_TRANSPORT_PARTIAL` and `SESSION_INDEX` to server application that integrates with it without exposing the underlying `KEY_TRANSPORT` master key. The server application can then generate ad-hoc transport key with random `AD_HOC_INDEX` and use it for data encryption, as shown on the following image:

<img src="https://raw.githubusercontent.com/lime-company/lime-security-powerauth/master/powerauth-docs/export/e2e-two-step-derivation.png" width="100%"/>

## Data Encryption and Decryption

Data are encrypted on server using AES algorithm:

```java
ENCRYPTED_DATA = AES.encrypt(DATA, NONCE, KEY_TRANSPORT_ENCRYPTION)
```

In order to allow client to decrypt the data, following information must be sent alongside with encrypted data:

- `ENCRYPTED_DATA`
- `SESSION_INDEX`
- `AD_HOC_INDEX`
- `NONCE`

Client decryption algorithm then goes as follows:

```java
// KEY_TRANSPORT was fetched from the device storage.
// See [[key derivation chapter|Key-Derivation]] for details.
KEY_TRANSPORT_PARTIAL = KDF_INTERNAL(`KEY_TRANSPORT`, `SESSION_INDEX`)
KEY_TRANSPORT_ENCRYPTION = KDF_INTERNAL(KEY_TRANSPORT_PARTIAL, AD_HOC_INDEX)
DATA = AES.decrypt(ENCRYPTED_DATA, NONCE, KEY_TRANSPORT_ENCRYPTION)
```

## Encrypt-Then-MAC Principle

As a part of the encryption, MAC of the encrypted data is computed and sent alongside the encrypted data. We use "Encrypt-then-MAC" principle, and we use `KEY_TRANSPORT_MAC = KDF.derive(KEY_TRANSPORT, 1)` as a shared MAC key.

## Standard Request and Response Payloads

PowerAuth 2.0 Libraries use following standard payload format for encrypted requests and responses (values are Base64 encoded).

### Request

```json
{
    "requestObject": {
        "encryptedData": "VGhlc2UgYXJlIGVuY3J5cHRlZCBkYXRh",
        "sessionIndex": "MTIzNDU2Nzg5MDEyMzQ1Ng==",
        "adHocIndex": "MTIzNDU2Nzg5MGFiY2RlZg==",
        "nonce": "YWJjZGVmYWJjZGVmYWJjZA=="
    }
}
```

### Response

```json
{
    "status": "OK",
    "responseObject": {
        "encryptedData": "VGhlc2UgYXJlIGVuY3J5cHRlZCBkYXRh",
        "sessionIndex": "MTIzNDU2Nzg5MDEyMzQ1Ng==",
        "adHocIndex": "MTIzNDU2Nzg5MGFiY2RlZg==",
        "nonce": "YWJjZGVmYWJjZGVmYWJjZA=="
    }
}
```
