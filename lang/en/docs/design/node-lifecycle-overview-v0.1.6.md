---
title: "Node Lifecycle Overview"
description: "An overview of the process a node flows through, from raw to specialized: uc-node takes a node from raw to connected securely, and uc-controller takes it from admission to specialized."
version: 0.1.6
status: provisional
date: 2026-11-27
language: en-CA
---

# Node Lifecycle Overview

## Abstract

This overview follows a node through the process as we see it now. A node becomes raw in uc-node, created with a tool uc-node integrates or taken in from one it does not. uc-node secures it per the contract, and the node, connected securely, is added to the client's inventory as a candidate: where uc-node's work ends and uc-controller's begins. uc-controller admits it, onboards it, normalizes it and specializes it. A node is rejected at two points, when uc-node cannot secure it and when it fails admission, and each rejection goes to the client's log, beside the inventory. The chart is the overview, and the text below it fills in the detail. Like the other design documents, this is a guide to try and adjust as the design takes shape, not a settled rule.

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
3. uc-controller checks before it trusts. Admission confirms the node's identity, that it is the node that was built, and that it meets the contract. Then onboarding takes over access and the firewall.
4. A node is rejected in two places. A node uc-node cannot secure does not reach admission, and uc-node logs it. A candidate that fails admission is refused, and admission logs it. uc-controller does not repair a node it has not admitted.
5. After admission, a failure is not a rejection. An admitted node belongs to the fleet, so a failure in onboarding, normalizing or specializing is uc-controller's to deal with, through its own run reports, and does not go to the rejected log.
6. Whoever started the node, a person or a machine, reads the client log and decides: fix it, rebuild it, or leave it. The log is kept apart from the inventory, so the inventory holds the nodes the fleet wants.
7. Specialized is a layer, not a move: a specialized node stays normalized, so baseline changes keep reaching it.

Later, not now: a node rejected by uc-controller goes back to uc-node automatically, to be fixed or rebuilt and handed over again. Until then, the client log is the feedback, and a person or the machine that started the build acts on it.

## The states

Where each state sits and where it is recorded, as the inventory works today:

| State | Owner | Reached by | Recorded in |
| :-- | :-- | :-- | :-- |
| raw | uc-node | Creating a node with an integrated tool, or taking in one made with another tool | uc-node's own records |
| connected securely | uc-node, handing over | Securing the raw node per contract, then adding its candidate to the client inventory | On the node, in its confirmation, and the candidate in the client inventory; once admitted, in `raw/admitted.yml` |
| onboarded | uc-controller | `05_admit.yml` confirms identity and contract, then `10_onboard.yml` takes over access and the firewall | `onboard/<env>/` in the client inventory |
| normalized | uc-controller | `20_normalize.yml` | `normalized/<env>/` |
| specialized | uc-controller | `30_specialize.yml` | `specialized/<env>/`, as a layer on normalized |
| rejected | The controller that refused it | uc-node cannot secure the node, or the candidate fails admission | The client log, one file per rejection |

## Connected securely

In this flow, connected means connected securely: the controller can reach the node, and others cannot, over an encrypted channel where each side has verified the other. Today, with SSH, that looks like this:

| Part | Today, with SSH |
| :-- | :-- |
| Encrypted | Traffic between controller and node goes over SSH |
| The node is verified | Its host key fingerprint arrives by a separate channel, the console or uc-node's platform connection, and is checked at admission |
| The controller is verified | The initial user logs in with the controller's key, not a password over the network |
| Reachable by the controller | The firewall admits the management port from the controller's sources, and little else inbound beyond what networking needs |
| Least privilege | The initial user becomes root with the batch password, which the controller holds |

A node that can be reached but falls short of these is still raw, and still uc-node's to finish. The description names no transport, so WireGuard or another could take SSH's place later.

## The client log

The client log is a folder in the client's private folder, beside its inventory, not inside it:

```text
<private root>/uc/<client>/
  uc-inventory/        the client inventory: the nodes the fleet wants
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

A rejection is a failure the controller did not recover from. A failure it handles and goes past, such as a first probe before Python is installed, is not one, and neither is a run that is interrupted. `step` is free text saying where the failure was: a playbook, such as `05_admit`, or a play and a task, as `<play>: <task>`, for a controller with one playbook. Names are unique by the second, and a controller that would take a name already used waits for the next second rather than write over a file.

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

- Nothing unwanted in the inventory. The inventory holds the nodes the fleet wants, and rejections live beside it.
- One file per rejection, written once by the controller that refused the node. Both controllers write to the same folder without touching each other's files.
- The names sort by time, and say at a glance who refused what and why, as the session records do.
- It names the step and the reason, not secrets. A failed contract lists the clause identifiers, not the values that failed.
- It is private, under the client's folder, so `uc lock` covers it, and it goes with the client when they leave.

## Open

- Whether admission should read the client log, and refuse a candidate whose fingerprint was rejected before, or leave that to whoever reads the log.
- Whether `logs/` is its own git repository, or only backed up with the client's folder.

## Changelog

| Version | Date | Change |
| :-- | :-- | :-- |
| 0.1.6 | 2026-11-27 | The client log says what a rejection is, a failure the controller did not recover from, that `step` is free text naming where it was, and that names are unique by the second. Found in uc-node's handoff phase one |
| 0.1.5 | 2026-11-26 | Built on Christopher's the-lifecycle draft: his chart, with uc-node from raw to connected securely and uc-controller from connected to specialized, his description of how it works, his client log section and his two open questions. The descriptions read as an overview of the flow rather than rules: "only", "never" and "only ever" softened where they described the flow. The table and the connected section follow the chart's names, connected securely replacing secured for network and connected |
| 0.1.4 | 2026-11-26 | Rejections go to the client log instead of a rejected box: two rejection points, uc-node and admission. Admission confirms identity and the contract. New sections: Connected, defined; How it works; The client log; and Open questions |
| 0.1.3 | 2026-11-26 | Christopher's edits to the chart: labels on several lines, the connected state shown inside uc-node, the separate verification step removed, and the steps renamed |
| 0.1.2 | 2026-11-26 | The chart gains custom raw nodes from unintegrated tools above uc-node, creation with integrated tools inside it, the client inventory between the controllers, admission and onboarding as steps inside uc-controller, and a rejected box outside both |
| 0.1.1 | 2026-11-26 | The chart reads from the top down, uc-node above uc-controller. The client inventory's `raw/` folder keeps its name for now |
| 0.1.0 | 2026-11-26 | First draft of the top: the lifecycle as a chart and a table, with the two controllers and the connected state between them |
