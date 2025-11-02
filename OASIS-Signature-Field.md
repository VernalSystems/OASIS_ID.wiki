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

++ No whitespace significance; normalize whitespace before signing.
++ Keys lower-cased, sorted lexicographically except signature.
++ Separator can be | or ; but must be fixed in the canonical form.
++ Encoding: UTF-8.
++ Optional prefix like OASISv1: to version the canonicalization scheme.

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


***

## Vocabulary and Entropy

By default, each OASIS Name draws from fixed lexical pools:

* Noun Pool (A): 65,536 entries
* Adjective Pool (B): 65,536 entries
* Noun Pool (C): 65,536 entries
* Numeric Range (D): 10,000 values

This yields a theoretical space of:

`65,536³ × 10,000 ≈ 2.8 × 10¹⁸ `

unique identifiers, providing an effectively collision-free namespace even at planetary scale.

***

## Design Principles

* Human Legibility: Names can be spoken, remembered, and transcribed without error-prone symbols or case sensitivity.

* Machine Parsability: The fixed grammar allows simple tokenization and pattern recognition for sorting, indexing, and mapping operations.

* Deterministic Generation: Implementations may use pseudo-random generation, hash-based derivation, or semantic assignment while retaining the same grammar.

* Transformation Unnecessary: Names may be stored, indexed, or queried directly without transformation.

### Recommendation:

* Semantic Density: The noun–adjective–noun sequence encodes a minimal narrative about the entity (e.g., “harbor-silent-hawk” intuitively suggests an aerial or marine system).

***

## Example Names

Example | Possible Interpretation
-- | --
forest-bright-owl-4421 | Environmental sensor unit
engine-cold-sparrow-9812 | UAV with engine monitoring
cloud-clear-lotus-0217 | Virtual node in cloud network
river-fast-lantern-8080 | Field gateway device
station-quiet-lion-7005 | Base station or controller

***

## Notes

[Work in progress]