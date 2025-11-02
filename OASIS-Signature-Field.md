## OASIS Signature Field
From the Open Addressable Semantic Identity System (OASIS)

***

## Overview

The Signature Block in an OASIS identity (#[ … ]) represents the trust and verification layer associated with a given name.
While the OASIS name itself (e.g., harbor-silent-hawk-2735) provides a unique and structured identifier, the signature block links that identity to verifiable credentials, cryptographic proofs, and contextual annotations.

A full example might look like:

```
harbor-silent-hawk-2735 
# [
      signature: 0xa3f9...; 
      format: signature format, such as ECDSA (secp256k1)
      publicKey: 0x...... [optional, read text for security details] ;
      issuer: dusk-signal-node-3452; 
      issued: 2025-03-15; 
      expires: 2030-03-15; 
      certificate: oasis-chain-main-0029.2478-2759-9503-5712;
      role: "sensor";
      notes: "Calibration verified"
  ]

```

### Recommendation:

ECDSA (secp256k1) is used for interoperability with blockchain systems.

***

## Syntax

* The signature must start with a `#` symbol, and enclosed by `[]`.
* The signature must be enclosed in balanced `[]`-s. If it is unbalanced, or unenclosed, then the whole ID will be fully rejected. 
* Semicolons (`;`) separate entries.
* The `[]` signifies that this is an object, not an array. OASIS however does not specify any memory layout for this object, as languages like C++ might do.

### Recommendation:

Entries could also be separated by a `;` followed by an Unix newline `\n`.


## Grammar and Structure

1. signature : Canonically, this is the first item in the signature block. 

Signature is built as follows:

* Input: OASIS_NAME + canonical_serialization_of_signature_block_without_signature_field_and_signature_format_and_public_key

Example: 

```
harbor-silent-hawk-2735
issuer:dusk-signal-node-3452
issued:2025-03-15
expires:2030-03-15
certificate:oasis-chain-main-0029.2478-2759-9503-5712
role:sensor
notes:Unit verified; calibration within ±0.2%
```

### Notes:

    + No whitespace significance; normalize whitespace before signing.
    + Keys lower-cased, sorted lexicographically except signature.
    + Separator can be | or ; but must be fixed in the canonical form.
    + Encoding: UTF-8.
    + Optional prefix like OASISv1: to version the canonicalization scheme.

Then compute the hash of that canonical string, e.g. SHA-256.

```
hash = SHA256(canonical_input)
signature = sign(private_key, hash)
```

* Output: The signature that will enter at the top of the block.


2. format : The format of the signature, such as `ECDSA (secp256k1)`.

3. publicKey : The public key of the node.

4. issuer : The issuer of the certificate pinned to the node.

5. issued : The date the certificate was issued.

6. expires : The date of expiry of the certificate.

7. certificate : The certificate and its location.

This is given in the form: 

```
<issuing authority> . <interface/endpoint to certificate>
```

The `.` will be discussed later, as well as the format of the end point.
The issuing authority itself is specified via its OASIS ID. 

### Note:
Multiple certificates can be specified, separated by a comma `,`.

Example:

```
certificate:oasis-chain-main-0029.2478-2759-9503-5712, oasis-chain-second-9371.2478-2759-9503-5712/3560-2716-8946-1736;
```

8. Role : Optional info on the node's roles, double quote (`"`) enclosed string.

9. Notes : Optional additional info, double quote enclosed string.

10. Additional : In addition, more key value pairs can be added, which are not part of OASIS specification, as long as a custom parser exists that can handle these.

### Recommendation:
Enclose strings in double quotes.

***

## Security

Supplying the public key is good, but without pinning the key with the node, there is always a risk of MITM attacks. An attacker can intercept the ID, replace the key and the signature using their own private and public key pair, and can generate a valid signature. 

To avoid this, it is important to implement a distributed verification system.

* Bootstrap: During deployment, several nodes would be deployed as trusted resolvers. This does not remove the risk of MITM attacks, but significantly increases the difficulty, as the attacker will need to control the majority of resolvers in the network.

* Registration: During registration, every new node will share their public key to all the resolvers.

### Recommendation: 

  - Use an out-of-band key sharing, e.g. a QR code to be processed by the resolvers captured via proximity, using QR scanners.
  - In fact, instead of sharing the public key itself, share a fingerprint of the key
  - Consider inserting keys in an append only blockchain, verified and mirrored by all the resolvers.

* Validation: 
  + Extract the public key of the ID, and generate a fingerprint
  + Ask all the resolvers for the (fingerprint of the) public key associated with the name. 
  + If `m` out of n` resolvers agree, then the name could correspond to a valid OASIS ID. 
  + Compare your generated fingerprint, and reported fingerprint (or the public key with the reported public key)
  + On agreement, verify signature and certificate

### Recommendation:

Consider ephimeral key exchange, nonce challenge, and other additional security measures.

***

## Design Principles

* Human Legibility: Names can be spoken, remembered, and transcribed without error-prone symbols or case sensitivity.

* Machine Parsability: The fixed grammar allows simple tokenization and pattern recognition for sorting, indexing, and mapping operations.

* Deterministic Generation: Implementations may use pseudo-random generation, hash-based derivation, or semantic assignment while retaining the same grammar.

* Transformation Unnecessary: Names may be stored, indexed, or queried directly without transformation.

### Recommendation:

* Semantic Density: The noun–adjective–noun sequence encodes a minimal narrative about the entity (e.g., “harbor-silent-hawk” intuitively suggests an aerial or marine system).

***

## Hierarchical Trust and Validation

Because OASIS is self-contained, trust does not rely on a central registry.
Validation occurs through peer-recognized issuers or parent network authorities—defined through the resolver relationships (~{…}) and network graph.

Thus, an entity can be independently verified if:

* Its signature is cryptographically valid.

* Its issuer exists within a reachable or trusted resolver path.

* Optional certificate references can be retrieved or validated by peers.

***

## Design Principles

* Self-verifiable: No need for external PKI infrastructure.
* Compact and serializable: Easily stored, transmitted, or embedded in metadata headers.
* Layered extensibility: Supports addition of more attributes (e.g., policy, scope, role).
* Human-parsable: Developers can inspect or audit entries directly without specialized tooling.

## Notes

[Work in progress]