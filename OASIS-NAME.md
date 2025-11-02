## OASIS Name
From the Open Addressable Semantic Identity System (OASIS)

***

## Overview

An OASIS Name is a structured, human-readable identifier designed to uniquely and semantically represent entities such as devices, assets, or digital nodes. The naming format follows a fixed linguistic grammar that balances readability, uniqueness, and machine parsability.

Each OASIS Name consists of three words and a four-digit numerical suffix, forming the canonical structure:

`
Noun–Adjective–Noun–Number
`

For example:

`
harbor-silent-hawk-2735
`

The system leverages controlled vocabularies for the words—typically sourced from a predefined list of 65,536 (2¹⁶) entries per category—to ensure both diversity and repeatability across independent deployments.

***

## Grammar and Structure

Position | Part of Speech | Description | Example
-- | -- | -- | --
1 | Noun | Represents the general category or domain of the entity (e.g., “harbor,” “drone,” “sensor”) | harbor
2 | Adjective | Provides a descriptive or distinguishing modifier (e.g., “silent,” “golden,” “rapid”) | silent
3 | Noun | Serves as a secondary classifier or subcategory, adding further semantic granularity | hawk
4 | Number (0000–9999) | A numerical differentiator ensuring local uniqueness and optional encoding of version, region, or deployment ID | 2735
