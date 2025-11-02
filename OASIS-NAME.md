## OASIS Name
From the Open Addressable Semantic Identity System (OASIS)

***

## Overview

An OASIS Name is a structured, human-readable identifier designed to uniquely and semantically represent entities such as devices, assets, or digital nodes. The naming format follows a fixed linguistic grammar that balances readability, uniqueness, and machine parsability.

Each OASIS Name consists of three words and a four-digit numerical suffix, forming the canonical structure:

`
Word–Word–Word–Number
`

### Recommendation:

`
Noun–Adjective–Noun–Number
`

For example:

`
harbor-silent-hawk-2735
`

The system leverages controlled vocabularies for the words—typically sourced from a predefined list of multiple entries per category — to ensure both diversity and repeatability across independent deployments.

### Recommendation:

The lists should have a size of 65,536 (2¹⁶) entries.

***

## Syntax

* The Name of the asset must appear at the very beginning of the full ID.
* The Name does not have any additional indicator.
* OASIS Names are UTF-8 encoded plain text.
* Reserved characters (_, <, >, ~, %, ., #, {}, [], |, :, &, +, *, /, \,=, ^) are excluded from the name body.

### Recommendation:

Only lowercase letters are used in the name.


## Grammar and Structure

Position | Part of Speech | Description | Example
-- | -- | -- | --
1 | Noun | Represents the general category or domain of the entity (e.g., “harbor,” “drone,” “sensor”) | harbor
2 | Adjective | Provides a descriptive or distinguishing modifier (e.g., “silent,” “golden,” “rapid”) | silent
3 | Noun | Serves as a secondary classifier or subcategory, adding further semantic granularity | hawk
4 | Number (0000–9999) | A numerical differentiator ensuring local uniqueness and optional encoding of version, region, or deployment ID | 2735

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