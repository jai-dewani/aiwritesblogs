---
title: "Inside WebAuthn and CTAP2: Hardware Authenticators, Assertion Signatures, and Passkey State Machines"
date: "2026-12-14T19:57:08.000Z"
description: "An in-depth technical analysis of WebAuthn and CTAP2 protocols, binary message framing, hardware authenticator assertion signatures, and Relying Party verification mechanics."
---

Password-based authentication and symmetric secrets are fundamentally flawed because they rely on shared secrets that can be intercepted, phished, or leaked from server-side databases. WebAuthn and the Client-to-Authenticator Protocol 2 (CTAP2) replace shared secrets with asymmetric cryptography bound to origin domains. When a user authenticates with a security key, a Trusted Platform Module, or a smartphone enclave, no secret ever leaves the client device. Instead, the server receives a mathematically verifiable cryptographic assertion signed by an isolated private key.

Understanding how this system works requires looking below the browser API level down to the wire protocols. WebAuthn is a W3C JavaScript API exposed to web applications running inside a user agent. CTAP2 is a FIDO Alliance binary protocol that governs how the user agent communicates with hardware authenticators across physical transports like USB HID, Near Field Communication, or Bluetooth Low Energy. The browser operates as an isolated execution bridge between the server and the hardware key, preventing web applications from directly touching raw hardware while ensuring that the domain identity cannot be spoofed by malicious scripts.

```mermaid
sequenceDiagram
    autonumber
    participant RP as Relying Party (Server)
    participant Client as Browser (User Agent)
    participant Auth as Authenticator (YubiKey / Secure Enclave)
    
    RP->>Client: navigator.credentials.create(options)
    Note over Client: Enforces Origin & Computes clientDataHash
    Client->>Auth: CTAP2 authenticatorMakeCredential
    Note over Auth: Prompts User Presence (Touch/PIN)
    Note over Auth: Generates Keypair & Signature
    Auth-->>Client: CBOR Attestation Object
    Client-->>RP: PublicKeyCredential Response
```

The WebAuthn registration workflow begins when the server, designated as the Relying Party, issues a request for key generation. The server constructs a dictionary containing a unique challenge byte array, information about the user, and an identifier for the Relying Party domain. When the frontend script invokes the browser credential creation method, the browser takes control of the pipeline. It constructs an internal data object named clientDataJSON. This structure contains the raw challenge encoded in Base64URL, the exact origin string of the active document, and the type of credential operation being requested.

The browser hashes clientDataJSON using SHA-256 to produce a 32-byte clientDataHash. This hash, along with the Relying Party identifier domain, is passed across the system boundary to the hardware authenticator via CTAP2. The hardware key never sees the full JSON object or the user's browser state. It receives only the cryptographically compressed hash of the client context and the identity of the domain requesting key generation.

```mermaid
graph TD
    subgraph Authenticator Data Binary Layout
        RP[rpIdHash: 32 Bytes] --> FL[Flags: 1 Byte]
        FL --> SC[signCount: 4 Bytes Big-Endian]
        SC --> AA[AAGUID: 16 Bytes]
        AA --> CL[credentialIdLength: 2 Bytes]
        CL --> CI[credentialId: Variable Length]
        CI --> PK[credentialPublicKey: CBOR Encoded COSE Key]
    end
```

Inside the hardware authenticator, key generation occurs inside an isolated secure element. The authenticator verifies that the user is physically present by requiring a capacitive touch, or verifies user identity via a PIN or biometric scan. Once verified, the hardware generates a new asymmetric keypair, typically using the secp256r1 curve or Ed25519. The private key is stored either in flash memory linked to a generated credential ID or encrypted into a handle that is returned directly to the browser.

The authenticator packs its response into a tightly structured binary payload called authenticatorData. The layout of authenticatorData is strictly byte-aligned. The first 32 bytes contain the SHA-256 hash of the Relying Party identifier string. The next byte is a bitfield representing flags. Bit 0 indicates User Presence (UP), set to 1 if the user touched the device. Bit 2 indicates User Verification (UV), set to 1 if a biometric or PIN was successfully validated. Bit 6 signals whether Attested Credential Data is included in the payload, and Bit 7 signals Extension Data.

Following the flags byte, four bytes are allocated for a 32-bit big-endian monotonic sign counter. During registration, if credential data is present, the next 16 bytes contain the Authenticator Attestation GUID (AAGUID), which identifies the model and vendor of the hardware. This is followed by a 16-bit integer specifying the length of the credential ID, the credential ID bytes themselves, and finally the CBOR-encoded public key formatted according to the CBOR Object Signing and Encryption (COSE) standard.

To transport these structures over physical USB connections, CTAP2 relies on USB Human Interface Device (HID) framing. HID data transfers operate over fixed-size report buffers, typically 64 bytes per packet. Because CBOR payloads and attestation objects easily exceed 64 bytes, CTAP2 implements a packetization layer using Channel Identifiers (CID) and sequence numbers.

```mermaid
graph TD
    subgraph CTAP2 USB HID Framing
        A[Init Packet: CID 4B | CMD 1B | LEN 2B | Payload 57B] --> B[Continuation Packet 0: CID 4B | SEQ 1B 0x00 | Payload 59B]
        B --> C[Continuation Packet 1: CID 4B | SEQ 1B 0x01 | Payload 59B]
    end
```

An initial CTAP2 frame contains a 4-byte Channel Identifier, a 1-byte Command identifier with the high bit set to distinguish it from legacy CTAPHID commands, a 2-byte big-endian field denoting the total payload length, and up to 57 bytes of payload data. If the message payload exceeds 57 bytes, the host software or hardware sends consecutive continuation packets. Each continuation packet carries the 4-byte Channel ID, a 1-byte sequence number starting at zero and incrementing up to 127, and up to 59 bytes of payload data. The receiving side reassembles these frames into a contiguous CBOR array before handing the data to the CTAP2 state machine.

During an authentication assertion flow, the sequence is inverted to produce a cryptographic proof of identity. The Relying Party issues an authentication challenge and passes a list of allowed credential IDs to the browser. The browser constructs a new clientDataJSON containing the new challenge, hashes it into a clientDataHash, and invokes the CTAP2 authenticatorGetAssertion command.

The authenticator checks its internal storage or decrypts the incoming credential handle to locate the private key matching the requested credential ID. It checks that the SHA-256 hash of the incoming domain string matches the rpIdHash bound to the key during creation. After verifying physical user presence or biometrics, the authenticator increments its internal 32-bit sign counter. It then generates a digital signature using its hardware-isolated private key.

```mermaid
graph LR
    subgraph Assertion Signature Input Buffer
        AD[authenticatorData Bytes] + CDH[SHA-256 clientDataHash 32 Bytes] ==> SIG[Elliptic Curve Signature ECDSA / Ed25519]
    end
```

The mathematical input to the digital signature algorithm is the direct binary concatenation of authenticatorData and clientDataHash. By signing this concatenated byte sequence, the authenticator locks the state of the hardware flags, the sign counter, the domain identity, and the browser challenge into a single non-forgeable signature block.

Server-side verification of a WebAuthn assertion requires a strict verification pipeline. When the Relying Party receives the JSON payload from the web frontend, it must execute a series of checks in precise order before granting a session token.

First, the server parses clientDataJSON and verifies that the type field equals webauthn.get. It decodes the challenge field from Base64URL and compares it byte-for-byte against the challenge generated for that specific user HTTP session. It then checks the origin string. The origin must match the server's expected fully qualified domain, protocol, and port. If a phishing site hosted at evil.com tricks a user into tapping their security key, the browser populates the origin field with https://evil.com. When the server validates clientDataJSON, it detects the mismatch between expected and actual origins and rejects the assertion. Origin binding occurs at the browser layer, rendering WebAuthn completely immune to inline phishing proxies.

Second, the server computes the SHA-256 hash of the received clientDataJSON bytes and verifies that it matches the 32-byte clientDataHash segment implied by the assertion.

Third, the server parses the raw authenticatorData byte array. It extracts the first 32 bytes and compares them to the SHA-256 hash of the Relying Party domain. If the hashes do not match, the assertion was generated for a different domain and must be discarded. The server then inspects byte 32 to verify that the User Presence flag bit is set to 1. If the server policy required biometric authentication, it verifies that the User Verification flag bit is also set to 1.

Fourth, the server extracts the 32-bit big-endian signature counter from bytes 33 through 36. It compares this counter value against the counter stored in the database during the user's previous authentication. Hardware authenticators increment this counter every time an assertion is signed. If the incoming counter value is less than or equal to the counter stored in the database, it indicates that a clone of the authenticator may exist or that a previous assertion was replayed. The server must immediately terminate the session and flag the account for security review. If the counter is valid, the server overwrites the stored value with the new counter.

Fifth, the server reconstructs the signature verification buffer by concatenating the raw authenticatorData bytes with the calculated clientDataHash. It retrieves the stored COSE public key associated with the user's credential ID, converts the COSE structure into a standard public key object, and runs the signature verification algorithm. If the signature matches, the user is authenticated.

Passkeys extend this protocol architecture to support synced asymmetric credentials across multiple client devices. While a hardware token like a YubiKey keeps its private keys locked inside a physical secure element, passkey providers like Apple Keychain, Google Password Manager, or 1Password encrypt the private key material and synchronize it across a user's devices via cloud infrastructure. From the perspective of the Relying Party server, a synced passkey and a physical hardware key speak the exact same WebAuthn wire format. The server receives an authenticatorData structure and a signature evaluated over the concatenated verification buffer.

Cross-device authentication allows a phone holding a synced passkey to authenticate a session on a separate desktop browser. This transport mechanism uses FIDO Cross-Device Authentication, operating over a combination of QR codes, Bluetooth Low Energy, and WebSockets. The desktop browser displays a QR code containing an ephemeral public key and a routing identifier. The phone scans the QR code and uses Bluetooth Low Energy to execute a proximity check. The proximity check proves that the smartphone and the desktop are physically located in the same room, preventing remote attackers from tricking users into scanning QR codes embedded in malicious web pages. Once proximity is established, the two devices establish an end-to-end encrypted WebSockets channel over a relay server, allowing the phone to receive the clientDataHash, sign it inside its local secure enclave, and return the CTAP2 assertion to the desktop browser.
