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

    FAIL["build fails
          reported to whoever
          started it"]

    REJ[("rejected nodes log
          in the client inventory")]

    OTHER --> RAW
    CON --> INV
    INV --> VERIFY

    SECURE -. "cannot be secured" .-> FAIL
    VERIFY -. "not the node built" .-> REJ
    ADMIT -. "contract not met" .-> REJ
    ONBOARD -. "not secure" .-> REJ
```

Shapes: steps are square, states are rounded, and the inventory and the log are data stores. Dashed arrows are failures.

How it works:

1. Two ways in, one state. A node becomes raw when uc-node creates it with a tool it integrates, or takes in a node made with another tool. From then on both are treated the same.
2. uc-node's job ends at connected securely: the node meets the contract, its confirmation is on the node, and its candidate is in the client's inventory.
3. uc-controller checks before it trusts. Verify asks whether this is the node that was built: its host key matches the candidate. Admit asks whether it meets the contract: its confirmation passes. Only then does onboarding take over access and the firewall.
4. A node uc-node cannot secure never becomes a candidate. The build fails, and uc-node reports it to whoever started it, a person or a machine, who decides what to do.
5. A node that fails one of uc-controller's checks is rejected and recorded in the client inventory's rejected nodes log. uc-controller never repairs a node it has not admitted. Whoever started the node reads the log and decides: fix it, rebuild it, or leave it.
6. Specialized is a layer, not a move: a specialized node stays normalized, so baseline changes keep reaching it.

Later, not now: a rejected node goes back to uc-node automatically, to be fixed or rebuilt and handed over again. Until then, the log is the feedback, and a person or the machine that started the build acts on it.

## The rejected nodes log

One file at the client inventory's root, beside the candidates:

```text
<client inventory>/
  candidates/        written by uc-node
  rejected.yml       written by uc-controller, one entry per rejection
  raw/
  onboard/
  ...
```

It sits at the root, not under `raw/`, because Ansible would read a file in a stage folder as part of the inventory.

An entry, with example values:

```yaml
# rejected.yml: nodes uc-controller has refused. Written only by uc-controller,
# one entry added per rejection, never edited. Committed.
- node: dev.example.org
  rejected: 2026-11-26T21:30:00-05:00
  step: 05_admit
  reason: contract not met
  clauses: [RN-ACC-08]
  fingerprint: "SHA256:EXAMPLEexampleEXAMPLEexampleEXAMPLEexample0"
  raw_node_batch: raw-1970-01-01-01
```

What makes it effective:

- One writer. Only uc-controller adds to it, and only by adding, so the history is the record.
- It is in the inventory, so it travels with the client and is committed with everything else.
- Admission can read it. A candidate whose fingerprint is already in the log is refused straight away, so the same node is never admitted by mistake.
- It names the step and the reason, never a secret. A failed contract lists the clause identifiers, not the values that failed.
- A rebuilt node is a new node: it has a new fingerprint, so an old entry never blocks it.

Open: whether a fixed node, with the same fingerprint, can be cleared from the log, or must always be rebuilt.
