## OASIS Resolver Field
The Resolver Block in an OASIS identity (`~ [ … ]`) represents known destinations in the network capable of locating, verifying, or forwarding messages to a given OASIS ID. While the OASIS name encodes identity, routing logic, and trust information, resolvers provide the practical mechanism for discovery, routing, and accessibility.

A full example might look like:

```
business-hub-central-9999
~ [ dusk-signal-node-3452 + [ river-cusp-link-8419, some-other-blahblah-2938 ] ]

```

## Core Functions of OASIS Resolvers

Resolvers in OASIS are conceptualized as “known destinations” in the network. They provide mechanisms for discovery, verification, and message forwarding. Their primary roles are:

#### **1. Verify a Node’s Legitimacy**
   
* By being a known destination, resolvers allow external senders to confirm that a queried entity exists and is authorized to participate in the network. 

* This ensures trust without requiring direct contact with the target node.

#### **2. Serve as a Routing Mechanism to a Node**

* Resolvers map an OASIS ID to the node’s physical addressing mechanism, enabling senders to reach the target.

* Physical addressing can include:

      a. IP endpoints
      
      b. FDD/TDD wireless slots

      c. Any future non-IP based mechanism

* In essence, the node communicates:

      > “Sender, if you don’t know how to reach me directly, this resolver knows exactly how to locate me.”

#### **3. Resolve Nodes in the Routing Context**

* Resolvers must be able to resolve every node referenced in the routing context (`%[…]`).

* This ensures that, even if the sender is unaware of intermediate nodes in a hierarchy or graph, messages can traverse the network correctly.

* It extends the resolver’s role from simply reaching the target node to supporting full route discovery as needed by protocols built on OASIS.


## Syntax

`~ [ resolver1 + resolver2 ]`

or

`~ [ resolver3 , resolver4 ]`

or

`~ [ resolver1 + [ other resolvers ] ]`

or

`~ [ resolver1 , [ other resolvers ] ]`

* `~` – Denotes the start of the resolver block.

* `[ … ]` – Encloses the set of resolvers (must be balanced). It can include sub-blocks, which need to be balanced themselves. The `[]` pair designates that this is an object, and may have additional sub-objects inside.

* `+` – Fallback order: the system tries resolver1; if unavailable, it falls back to next resolver, such as resolver2. If such failures do not occur, the fallback options are ignored.

* `,` – Parallel attempts: multiple resolvers can be contacted simultaneously. In this example, resolver3 and resolver4 would be contacted simultaneously.

* Identifiers – Each resolver is itself a valid OASIS ID.

* Resolver Sub-block – Inside the resolver block, a sub-block may be provided - which could be treated as a single unit.

### Notes:

Resolvers are optional but recommended in most real-world deployments.

The resolver list may contain one or multiple entries, balancing fault tolerance, latency, and accessibility.

Protocols may define additional behavior for prioritization, load balancing, caching, or transparency.


## **Resolution Operational Sequence**

Depending on the protocol defined on top of OASIS, it might be necessary to call some resolvers in parallel, and others in sequence. OASIS provides mechanisms for both.

* `[ R1 , [ R2 + R3 ] ]`

  Two threads can run in parallel in client side. 

   + Thread 1 in client will attempt to communicate with `R1`; and in parallel,
   + Thread 2 will run a sequential attempt - first to `R2`, and in case of a failure, move on to `R3`

  ### Note: 
  Termination of one thread does not affect the other. Even if connection to R1 fails, or Threat 1 terminates before the connection to R3 is concluded, Thread 2 shall continue until its own termination.

* `[ [ RA + [ RB , [ RC + [ RP , RQ , RR , [ RS + RT ] ] + RE ] ] ] , [ R2 + R3 ] ]`

  Once again, two threads will be initialized: 

  * Thread 1: Starts with : `[ RA + [ RB , [ RC + [ RP , RQ , RR , [ RS + RT ] ] + RE ] ] ]`
    + Initially, we attempt to work with `RA`. If we fail, then we move on to Sub-block `[ RB , [ RC + [ RP , RQ , RR , [ RS + RT ] ] + RE ] ]`
    + Once in Sub-block `[ RB , [ RC + [ RP , RQ , RR , [ RS + RT ] ] + RE ] ]`, we launch twomore threads in parallel:
        - The first one handles `RB`
        - The second thread (to refer to it later in this discussion, we designate a name `T_spec`) handles `[ RC + [ RP , RQ , RR , [ RS + RT ] ] + RE ]` - which starts with `RC`. If it fails, then this thread splits into several children
            1. `RP`
            2. `RQ`
            3. `RR`
            4. This one will start with `RS` - and on failure, move on to `RT`. 
          
          In case, all off these 4 threads fail - controls returns to `T_spec`, which then moves on to `RE`.
  * Thread 2: Starts with `[ R2 + R3 ]`. Communication starts with `R2`, and in case of a failure the threads move on to `R3`.



## **Security Recommendations**

* Trust in Resolvers: Should be verified to avoid spoofing or MITM attacks.

* Tamper Resistance: Messages forwarded through resolvers should maintain integrity, e.g. the Signature block.

* Bootstrap & Discovery: Trusted resolvers should be pre-shared, verified out-of-band, or registered on distributed ledgers created during bootstrap phase of the network.

In general, the details are left on the protocol implemented on top of OASIS.

## **Protocol Implementation Notes**

* OASIS does not mandate forwarding behavior, routing policies, or trust verification—these are defined by the protocol layer.

* Protocols may specify:

    + Resolver caching

    + Interaction with routing context (`%[…]`)

    + Retry, timeout, and load balancing

    + Last mile on the road - whether the resolver itself is the last node before the destination or not

    + Security measures (mutual authentication, ephemeral keys, encryption)


## **Design Principles**

* **Known Destination Concept:** Resolvers are points the network knows how to reach.

* **Optional but Practical:** Recommended for real-world deployments.

* **Fault-Tolerant & Redundant:** Multiple resolvers ensure availability.

* **Forwarding Capable:** Can act as shallow hierarchies or gateways.

* **Protocol-Neutral:** OASIS defines structure, not resolver behavior.

[Work in progress]