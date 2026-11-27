## The lifecycle

```mermaid
flowchart TB
    OTHER["raw node created
           with other tools"]

    subgraph NODE["uc-node: raw to connected"]
        direction TB
        CREATE["create raw node
                using integrated tools"]
        RAW(["raw"])
        SECURE["secure raw node
                per contract"]
        CON(["connected
              securely"])
        CREATE --> RAW
        RAW --> SECURE
        SECURE --> CON
    end

    INV[("candidate added to
          client inventory")]

    subgraph CTRL["uc-controller: connected to specialized"]
        direction TB
        VERIFY["verify identity
                is this the node built"]
        ADMIT["05_admit
               confirm node
               meets contract"]
        ONBOARD["10_onboard
                 take over access
                 and firewall"]
        ONB(["onboarded"])
        NORM["20_normalize"]
        NOR(["normalized"])
        SPEC["30_specialize"]
        SPE(["specialized"])
        VERIFY --> ADMIT
        ADMIT --> ONBOARD
        ONBOARD --> ONB
        ONB --> NORM
        NORM --> NOR
        NOR --> SPEC
        SPEC --> SPE
    end

    REJ["rejected
         recorded, never
         admitted again"]

    OTHER --> RAW
    CON --> INV
    INV --> VERIFY

    SECURE -. "cannot be secured" .-> REJ
    VERIFY -. "fails: back to uc-node" .-> SECURE
    ADMIT -. "fails: back to uc-node" .-> SECURE
    ONBOARD -. "fails: back to uc-node" .-> SECURE
```

Shapes: steps are square, states are rounded, the inventory is a data store. Dashed arrows are failures.

How it works:

1. Two ways in, one state. A node becomes raw when uc-node creates it with a tool it integrates, or takes in a node made with another tool. From then on both are treated the same.
2. uc-node's job ends at connected securely: the node meets the contract, its confirmation is on the node, and its candidate is in the client's inventory.
3. uc-controller checks before it trusts. Verify asks whether this is the node that was built: its host key matches the candidate. Admit asks whether it meets the contract: its confirmation passes. Only then does onboarding take over access and the firewall.
4. A failure goes back to uc-node first. uc-controller never repairs a node it has not admitted, so a failed check returns the node to uc-node, which fixes or rebuilds it and hands it over again.
5. Rejection is the end, and only when uc-node cannot secure the node. It is recorded, so the same node is never admitted by mistake later. Where to record it is still open.
6. Specialized is a layer, not a move: a specialized node stays normalized, so baseline changes keep reaching it.

Open question: should uc-controller reject outright in some cases, such as a node that is not the one built, instead of sending it back to uc-node?
