---
title: "Node Lifecycle Overview"
description: "The states a node passes through, from raw to specialized, which controller owns each, and how a node reaches it: uc-node takes a node from raw to connected, and uc-controller takes it from connected to specialized."
version: 0.1.4
status: provisional
date: 2026-11-26
language: en-CA
---

# Node Lifecycle Overview

## Abstract

A node becomes raw in uc-node, either created with a tool uc-node integrates or taken in from one it does not. uc-node makes it secure to reach, and the node, secured for network, becomes connected: the state where uc-node's work ends and uc-controller's begins. It is added to the client's inventory as a candidate. uc-controller then admits it, onboards it, normalizes it and specializes it. A node can be rejected in two places only: when uc-node cannot secure it, and when it fails admission. Each rejection is written to the client's log, beside the inventory and never in it. Each controller has one job, and the line between them is a named state with a definition both sides can check. Like the other design documents, this is a guide to try and adjust, not a settled rule.

## The lifecycle

```mermaid
flowchart TB
    TAKE["raw nodes created
          with other tools"]

    subgraph NODE["uc-node"]
        direction TB
        CREATE["create raw node
                using integrated tools"]
        RAW(["raw"])
        MAKE["secure raw nodes
              per contract"]
        SEC(["secured node
              connection"])
        CREATE --> RAW
        RAW --> MAKE
        MAKE --> SEC
    end

    INV[("candidate added to
          client inventory")]

    subgraph CTRL["uc-controller"]
        direction TB
        ADMIT["05_admit
               confirm node
               meets contract"]
        ONBOARD["10_onboard
                 secure nodes
                 onboarded"]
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

    TAKE --> RAW
    SEC --> INV
    INV --> ADMIT
    MAKE -. "cannot be secured" .-> LOG
    ADMIT -. "contract not met" .-> LOG
```

The chart reads from the top down. Nodes made with tools uc-node does not integrate come in from above. uc-node's work is in the upper box and uc-controller's in the lower one, with the connected state and the client inventory between them. Steps are rectangles, states are rounded, and the inventory and the client log are data stores. Dashed arrows lead to rejection. uc-node's egress is uc-controller's ingress: the node leaves uc-node connected, and uc-controller takes it in connected.

| State | Owner | Reached by | Recorded in |
| :-- | :-- | :-- | :-- |
| raw | uc-node | Creating a node with an integrated tool, or taking in a custom raw node made with an unintegrated one | uc-node's own records |
| secured for network | uc-node | Making the node secure to reach: it meets the contract, and its confirmation is written | On the node, in its confirmation |
| connected | The handoff: uc-node's egress, uc-controller's ingress | uc-node adds the node to the client's inventory as a candidate | The client inventory: the candidate, then the admitted node in `raw/admitted.yml`, whose folder keeps its name for now |
| onboarded | uc-controller | `05_admit.yml` checks the node's identity and the contract, then `10_onboard.yml` confirms it is secure | `onboard/<env>/` in the client inventory |
| normalized | uc-controller | `20_normalize.yml` | `normalized/<env>/` |
| specialized | uc-controller | `30_specialize.yml` | `specialized/<env>/`, as a layer on normalized |
| rejected | The controller that refused it | uc-node cannot secure the node, or the candidate fails admission | The client log, one file per rejection |

## Connected, defined

A node is connected when the controller can reach it, and only the controller can, over an encrypted channel where each side has verified the other. Connected always means connected securely.

| Part | What it means today, with SSH |
| :-- | :-- |
| Encrypted | All traffic between controller and node goes over SSH |
| The node is verified | Its host key fingerprint arrives by a separate channel, the console or uc-node's platform connection, and is checked at admission before any trust is given |
| The controller is verified | The initial user logs in with the controller's key only, never a password over the network |
| Only the controller can reach it | The firewall admits the management port from the controller's sources, and nothing else inbound beyond what networking needs |
| Least privilege | The initial user becomes root only with the batch password, which only the controller holds |

A node that can be reached but fails any of these is not connected: it is still raw, and still uc-node's to finish. The definition names no transport, so WireGuard or another could meet it later.

## How it works

1. Two ways in, one state. A node becomes raw when uc-node creates it with a tool it integrates, or takes in a node made with another tool. From then on both are treated the same.
2. uc-node's job ends when the node is connected: it meets the contract, its confirmation is on the node, and its candidate is in the client's inventory.
3. uc-controller checks before it trusts. Admission confirms the node's identity, that it is the node that was built, and that it meets the contract. Only then does onboarding take over access and the firewall.
4. A node can be rejected in two places only. A node uc-node cannot secure never reaches admission, and uc-node logs it. A candidate that fails admission is refused, and admission logs it. uc-controller never repairs a node it has not admitted.
5. After admission, a failure is not a rejection. An admitted node belongs to the fleet, so a failure in onboarding, normalizing or specializing is uc-controller's to deal with, through its own run reports, and does not go to the client log.
6. Whoever started the node, a person or a machine, reads the client log and decides: fix it, rebuild it, or leave it. The log is kept apart from the inventory, so the inventory only ever holds nodes the fleet wants.
7. Specialized is a layer, not a move: a specialized node stays normalized, so baseline changes keep reaching it.

Later, not now: a node that fails admission goes back to uc-node automatically, to be fixed or rebuilt and handed over again. Until then, the client log is the feedback, and whoever started the build acts on it.

## The client log

The client log is a folder in the client's private folder, beside its inventory, not inside it:

```text
<private root>/uc/<client>/
  uc-inventory/        the client inventory: only nodes the fleet wants
  logs/
    rejected/          one file per rejected node
```

### File names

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

### Reasons

| Reason | Written by | Step |
| :-- | :-- | :-- |
| `cannot-be-secured` | uc-node | secure raw nodes per contract |
| `contract-not-met` | uc-controller | `05_admit`, the identity check included |

A wrong identity, a node whose host key does not match its candidate, is a contract failure here: the entry's `clauses` names the identity check instead of a contract clause.

### An entry

With example values:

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

### Why it works

- Nothing unwanted in the inventory. The inventory holds only nodes the fleet wants, and rejections live beside it.
- One file per rejection, written once by the controller that refused the node. Both controllers write to the same folder without ever touching each other's files.
- The names sort by time, and say at a glance who refused what and why, as the session records do.
- It names the step and the reason, never a secret. A failed contract lists the clause identifiers, not the values that failed.
- It is private, under the client's folder, so `uc lock` covers it, and it goes with the client when they leave.

## Open questions

- Whether a wrong identity keeps the reason `contract-not-met`, or gets a reason of its own, `not-the-node-built`, still written by admission.
- Whether admission should read the client log and refuse a candidate whose fingerprint was rejected before, or leave that to whoever reads the log.
- Whether `logs/` is its own git repository, or is only backed up with the client's folder.
- Whether a node fixed in place, keeping its fingerprint, can be handed over again after a rejection, or must always be rebuilt.

## Changelog

| Version | Date | Change |
| :-- | :-- | :-- |
| 0.1.4 | 2026-11-26 | Rejections go to the client log instead of a rejected box: two rejection points only, uc-node and admission, and onboarding's failure is no longer a rejection. Admission confirms identity and the contract. New sections: Connected, defined; How it works; The client log, with file names, reasons and an entry; and Open questions. The abstract and the table follow |
| 0.1.3 | 2026-11-26 | Christopher's edits to the chart: labels on several lines, the connected state shown inside uc-node as the secured node connection, the separate verification step removed, and the steps renamed: secure raw nodes per contract, 05_admit confirm node meets contract, 10_onboard secure nodes onboarded |
| 0.1.2 | 2026-11-26 | The chart gains custom raw nodes from unintegrated tools above uc-node, creation with integrated tools and the secured-for-network state inside it, the client inventory between the controllers, admission and onboarding as steps inside uc-controller, and a rejected box outside both. The table gains the secured-for-network and rejected states |
| 0.1.1 | 2026-11-26 | The chart reads from the top down, uc-node above uc-controller. The client inventory's `raw/` folder keeps its name for now |
| 0.1.0 | 2026-11-26 | First draft of the top: the lifecycle as a chart and a table, with the two controllers and the connected state between them. Details follow in the next version |
