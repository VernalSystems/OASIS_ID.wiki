## OASIS Resolver Field
The Resolver Block in an OASIS identity (~{ … }) represents known destinations in the network capable of locating, verifying, or forwarding messages to a given OASIS ID. While the OASIS name encodes identity, routing logic, and trust information, resolvers provide the practical mechanism for discovery, routing, and accessibility.

A full example might look like:

```
business-hub-central-9999
~ { dusk-signal-node-3452 + { river-cusp-link-8419, some-other-blahblah-2938 } }

```

## Core Functions of OASIS Resolvers

Resolvers in OASIS are conceptualized as “known destinations” in the network. They provide mechanisms for discovery, verification, and message forwarding. Their primary roles are:

#### **1. Verify a Node’s Legitimacy**
   
   By being a known destination, resolvers allow external senders to confirm that a queried entity exists and is authorized to participate in the network. This ensures trust without requiring direct contact with the target node.

#### **2. Serve as a Routing Mechanism to a Node**

   Resolvers map an OASIS ID to the node’s physical addressing mechanism, enabling senders to reach the target.
   Physical addressing can include:

      a. IP endpoints
      
      b. FDD/TDD wireless slots

      c. Any future non-IP based mechanism

   In essence, the node communicates:

      > “Sender, if you don’t know how to reach me directly, this resolver knows exactly how to locate me.”

#### **3. Serve as a Representative Gateway / Intermediary**

If the node is not directly reachable, resolvers can forward messages or requests on its behalf.

This forms a shallow hierarchical layer, where the resolver receives queries and internally routes them to the target node.

This functionality allows partial decentralization while maintaining global accessibility.


## Syntax

`~ { resolver1 + { resolver2 , resolver3 } }`

* `~` – Denotes the start of the resolver block.

* `{ … }` – Encloses the set of resolvers (must be balanced). It can include sub-blocks, which need to be balanced themselves.

* `+` – Fallback order: the system tries resolver1; if unavailable, it falls back to next resolver, or the resolver sub-block. In this example, it is `{ resolver2 , resolver3 }`.

* `,` – Parallel attempts: multiple resolvers can be contacted simultaneously.

* Identifiers – Each resolver is itself a valid OASIS ID.

### Notes:

Resolvers are optional but recommended in most real-world deployments.

The resolver list may contain one or multiple entries, balancing fault tolerance, latency, and accessibility.

Protocols may define additional behavior for prioritization, load balancing, or caching, or transparency.

[Work in progress]