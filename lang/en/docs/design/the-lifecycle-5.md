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
        ADMIT["05_admit
               confirm identity
               and contract"]
        ONBOARD["10_onboard
                 take over access
                 and firewall"]
        ONB(["onboarded"])
        NORM["20_normalize"]
        NOR(["normalized"])
        SPEC["30_specialize"]
        SPE(["specialized"])
        ADMIT --> ONBOARD
        ONBOARD --> ONB
        ONB --> NORM
        NORM --> NOR
        NOR --> SPEC
        SPEC --> SPE
    end

    LOG[("client log
          rejected nodes")]

    OTHER --> RAW
    CON --> INV
    INV --> ADMIT

    SECURE -. "cannot be secured" .-> LOG
    ADMIT -. "contract not met" .-> LOG
```

Shapes: steps are square, states are rounded, and the inventory and the client log are data stores. Dashed arrows are failures.

How it works:

1. Two ways in, one state. A node becomes raw when uc-node creates it with a tool it integrates, or takes in a node made with another tool. From then on both are treated the same.
2. uc-node's job ends at connected securely: the node meets the contract, its confirmation is on the node, and its candidate is in the client's inventory.
3. uc-controller checks before it trusts. Admission confirms the node's identity, that it is the node that was built, and that it meets the contract. Only then does onboarding take over access and the firewall.
4. A node can be rejected in two places only. A node uc-node cannot secure never reaches admission, and uc-node logs it. A candidate that fails admission is refused, and admission logs it. uc-controller never repairs a node it has not admitted.
5. After admission, a failure is not a rejection. An admitted node belongs to the fleet, so a failure in onboarding, normalizing or specializing is uc-controller's to deal with, through its own run reports, and does not go to the rejected log.
6. Whoever started the node, a person or a machine, reads the client log and decides: fix it, rebuild it, or leave it. The log is kept apart from the inventory, so the inventory only ever holds nodes the fleet wants.
7. Specialized is a layer, not a move: a specialized node stays normalized, so baseline changes keep reaching it.

Later, not now: a node rejected by uc-controller goes back to uc-node automatically, to be fixed or rebuilt and handed over again. Until then, the client log is the feedback, and a person or the machine that started the build acts on it.

## The client log

The client log is a folder in the client's private folder, beside its inventory, not inside it:

```text
<private root>/uc/<client>/
  uc-inventory/        the client inventory: only nodes the fleet wants
  logs/
    rejected/          one file per rejected node
```

Each rejection is one file, named by when it happened, which controller refused the node, and why:

```text
<YYYY-MM-DD--HH-MM-SS>-rejected-uc-node-<reason>.yml
<YYYY-MM-DD--HH-MM-SS>-rejected-uc-controller-<reason>.yml
```

For example:

```text
2026-11-26--21-12-04-rejected-uc-node-cannot-be-secured.yml
2026-11-26--21-30-00-rejected-uc-controller-contract-not-met.yml
```

The reasons, one per failure in the chart:

| Reason | Written by | Step |
| :-- | :-- | :-- |
| `cannot-be-secured` | uc-node | secure raw node per contract |
| `contract-not-met` | uc-controller | `05_admit`, the identity check included |

A wrong identity, a node whose host key does not match its candidate, is a contract failure for this purpose: the entry's `clauses` names the identity check instead of a contract clause.

An entry, with example values:

```yaml
# 2026-11-26--21-30-00-rejected-uc-controller-contract-not-met.yml
node: dev.example.org
rejected: "2026-11-26T21:30:00-05:00"
controller: uc-controller
step: 05_admit
reason: contract-not-met
clauses: [RN-ACC-08]
fingerprint: "SHA256:EXAMPLEexampleEXAMPLEexampleEXAMPLEexample0"
raw_node_batch: raw-1970-01-01-01
```

What makes it work:

- Nothing unwanted in the inventory. The inventory holds only nodes the fleet wants, and rejections live beside it.
- One file per rejection, written once by the controller that refused the node. Both controllers write to the same folder without ever touching each other's files.
- The names sort by time, and say at a glance who refused what and why, as the session records do.
- It names the step and the reason, never a secret. A failed contract lists the clause identifiers, not the values that failed.
- It is private, under the client's folder, so `uc lock` covers it, and it goes with the client when they leave.

Open:

- Whether admission should read the client log, and refuse a candidate whose fingerprint was rejected before, or leave that to whoever reads the log.
- Whether `logs/` is its own git repository, or only backed up with the client's folder.
