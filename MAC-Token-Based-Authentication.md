---
layout: page
title: MAC Token Based Authentication
---

While standard PowerAuth signatures are suitable for requests where high degree of authenticity and integrity is required, for high volume common access requests, the strong sequentiality caused by use of a counter might be too restricting. Signed requests must be sent one by one, and a request need to wait for the previous one to complete. This causes both data processing to be slow and the programming task related to request synchronization unnecessarily difficult.

This is why PowerAuth also supports a simplified MAC Token Based Authentication. As the name suggests, the authentication is achieved by computing a MAC / digest of a pre-shared token.

## Creating a Token

In order to create a new token, the client application must call a PowerAuth Standard RESTful API endpoint `/pa/token/create`.

This endpoint must be called with a standard PowerAuth signature. It can be any type of a signature - 1FA, 2FA or 3FA. The token then implicitly carries the information about the signature it was issued with. Using the PowerAuth signature assures authenticity and integrity of the request data.

The endpoint otherwise uses the same request and response encryption principles as described in a dedicated chapter for [End-to-End Encryption](./End-To-End-Encryption). The difference on the request side is that since there are no data to be encrypted and authenticity and integrity of the request is accomplished using the PowerAuth signature, the request does not need to contain encrypted data and a MAC value. It only contains the ephemeral public key.

To look at this topic from the cryptographic perspective, the client first generates an ephemeral key pair.

```java
KeyPair kp = KeyGenerator.randomKeyPair();
PrivateKey ephPrivateKey = kp.getPrivate();
PublicKey ephPublicKey = kp.getPublic();
```

The client stores the ephemeral private key from the key pair for the purpose of future response decryption (it uses `KEY_SERVER_MASTER_PUBLIC` to derive encryption keys). Then the client creates a request object consisting of a single property with a Base64 encoded ephemeral public key.

```json
{
    "requestObject": {
        "ephemeralPublicKey": "AhntJuqdqTli2sOwb3GtGR7qD0jElYpVI2AlpyNGOiH4"
    }
}
```

As mentioned, the consistency and authenticity of this public key (for example, to protect agains MITM) is achieved via standard PowerAuth data signature sent in the HTTP header.

Upon receiving and successfully validating a request authenticated using PowerAuth signature, server generates a new token for given activation ID and stores information about used signature type and factors with the token. Then, it takes the token value and sends ECIES encrypted response to the client, using `KEY_SERVER_MASTER_PRIVATE` key as the base encryption key used with ephemeral public key.

```json
{
    "requestObject": {
        "mac": "xvJ1Zq0mOtgvVqbspLhWMt2NJaTDZ5GkPBbcDxXRB9M=",
        "encryptedData": "6jeU9S2FeN5i+OWsTWh/iA5Tx5e9JKFW0u1D062lFsMRIQwcNJZYkPoxWXQDIHdT5OIQrxMe4+qH+pNec5HlzBacZPAy3fB3fCc25OJAoXIaBOTatVbAcsuToseNanIX3+ZNcyxIEVj16OoawPhm1w==",
    }
}
```

The client is able to decrypt response using the private key it stored earlier and `KEY_SERVER_MASTER_PUBLIC`. The decrypted response data payload contains following raw response format:

```json
{
   "token_id": "d6561669-34d6-4fee-8913-89477687a5cb",  
   "token_secret": "VqAXEhziiT27lxoqREjtcQ=="
}
```

The `token_id` value is in UUID level 4 format and it uniquely identifies the token in the system and is sent with every request that requires MAC token based authentication. The `token_secret` value is random 16B encoded as Base64, it is stored on the device and used as a secret key for computing the MAC.

Client stores these keys in a suitable local storage (iOS Keychain, Android Shared Preferences).

## Using the Tokens

When using MAC Token Based Authentication, the authentication is achieved by computing a `token_digest` digest value on a client side that can be later validated on the server side. The algorithms for calculation and verification of the digest are in principle the same.

The `token_digest` value is computed using a following algorithm:

```java
// 'timestamp' is a unix timestamp converted to string and
//             then to byte[] using UTF-8 encoding
long unix_timestamp = getCurrentUnixTimestamp();
byte[] timestamp = String.valueOf(unix_timestamp).getBytes("UTF-8");

// 'nonce' value is 16B of random data
byte[] nonce = Generator.randomBytes(16);

// 'nonce' is concatenated to 'timestamp' using '&' character
byte[] data = ByteUtils.concat(ByteUtils.concat(nonce, '&'), timestamp);

// 'token_secret' is 16B of random data
SecretKey key = KeyConversion.secretKeyFromBytes(token_secret);

// Compute the digest using HMAC-SHA256
byte[] token_digest = Mac.hmacSha256(key, data)
```

In order to use the token authentication with the RESTful API call, you need to set following HTTP header to the request:

```http
X-PowerAuth-Token: PowerAuth token_id="${TOKEN_ID}"
    token_digest="${TOKEN_DIGEST}"
    nonce="${NONCE}"
    timestamp="${TIMESTAMP}"
    version="2.1"
```

Transport representation of the HTTP header properties is following:

- `token_id` - Identifier of the token, UUID level 4.
- `token_digest` - Digest value computed using `token_secret`, `nonce` and `timestamp`, Base64 encoded.
- `nonce` - Random cryptographic nonce, 16B long, Base64 encoded.
- `timestamp` - Current timestamp, encoded as Unix timestamp, represented as string.
- `version` - Protocol version.

## Token Removal

You can remove a token with given ID anytime by sending signed request to the PowerAuth Standard RESTful API endpoint `/pa/token/remove`:

```json
{
    "requestObject": {
        "tokenId": "d6561669-34d6-4fee-8913-89477687a5cb"
    }
}
```

You can use any signature type to authenticate the request.

In case the signature validation is successful and the token is associated with the activation used for computing the signature, the token is removed on the server side. The response object only confirms the removal:

```json
{
    "requestObject": {
        "tokenId": "d6561669-34d6-4fee-8913-89477687a5cb"
    }
}
```

## Security Considerations

There are couple things you need to keep in ming while using MAC Token Based Authentication:

- **Data Integrity** - Since the resulting digest do not include any data, it does not prevent data from modification.
- **Replay Attack** - By default, there is no replay attack check when validating the tokens. You need to implement your own replay attack protection if needed, for example by storing already used values of `nonce` for given `token_id` and disallowing repeated values.
- **Single Factor** - While the token has an information about the factors used while the token was created, which is handy while distinguishing different grades of information (for example, some more sensitive info may require token that was created using 2FA), the authentication as such uses only a single factor. It does not include PIN/password or biometric information at all.

As a result, you must use MAC Token Based Authentication for read-only operations only. In other words, use the MAC Token Based Authentication to access resources, not to create or modify them. Use 1FA PowerAuth signature for active operations. This way, you avoid having repeated or inconsistent data.

Examples:

- MAC Token Based Authentication: Accessing simple information about the account, such as name and balance of the main account.
- PowerAuth 1FA Signature: Creating a small value payment.

