---
title: "Node Lifecycle Overview"
description: "The states a node passes through, from raw to specialized, which controller owns each, and how a node reaches it: uc-node takes a node from raw to connected, and uc-controller takes it from connected to specialized."
version: 0.1.2
status: provisional
date: 2026-11-26
language: en-CA
---

# Node Lifecycle Overview

## Abstract

A node becomes raw in uc-node, either created with a tool uc-node integrates or taken in from one it does not. uc-node makes it secure to reach, and the node, secured for network, becomes connected: the state where uc-node's work ends and uc-controller's begins. It is added to the client's inventory as a candidate. uc-controller then admits it, onboards it, normalizes it and specializes it. A node that neither controller can fix is rejected. Each controller has one job, and the line between them is a named state with a definition both sides can check. Like the other design documents, this is a guide to try and adjust, not a settled rule.

## The lifecycle

```mermaid
flowchart TB
    TAKE["Take in nodes made with unintegrated tools<br/>custom raw nodes"]

    subgraph NODE["uc-node"]
        direction TB
        CREATE["Create raw nodes with integrated tools<br/>Incus, Ventoy, SSH host, cloud"]
        RAW(["raw"])
        MAKE["Make secure to reach<br/>meet the contract"]
        SEC(["secured for network"])
        CREATE --> RAW
        RAW --> MAKE
        MAKE --> SEC
    end

    CON{{"connected<br/>securely"}}
    INV[("client inventory<br/>candidate added")]

    subgraph CTRL["uc-controller"]
        direction TB
        ADMIT["05_admit<br/>checks the node against the contract"]
        ONBOARD["10_onboard<br/>confirms it is secure"]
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

    REJ["rejected<br/>not fixed by either controller"]

    TAKE --> RAW
    SEC --> CON
    CON --> INV
    INV --> ADMIT
    MAKE -. "cannot be secured" .-> REJ
    ADMIT -. "contract not met" .-> REJ
    ONBOARD -. "not secure" .-> REJ
```

The chart reads from the top down. Nodes made with tools uc-node does not integrate come in from above. uc-node's work is in the upper box and uc-controller's in the lower one, with the connected state and the client inventory between them. Steps are rectangles, states are rounded, and dashed arrows lead to rejection. uc-node's egress is uc-controller's ingress: the node leaves uc-node connected, and uc-controller takes it in connected.

| State | Owner | Reached by | Recorded in |
| :-- | :-- | :-- | :-- |
| raw | uc-node | Creating a node with an integrated tool, or taking in a custom raw node made with an unintegrated one | uc-node's own records |
| secured for network | uc-node | Making the node secure to reach: it meets the contract, and its confirmation is written | On the node, in its confirmation |
| connected | The handoff: uc-node's egress, uc-controller's ingress | uc-node adds the node to the client's inventory as a candidate | The client inventory: the candidate, then the admitted node in `raw/admitted.yml`, whose folder keeps its name for now |
| onboarded | uc-controller | `05_admit.yml` checks the node against the contract, then `10_onboard.yml` confirms it is secure | `onboard/<env>/` in the client inventory |
| normalized | uc-controller | `20_normalize.yml` | `normalized/<env>/` |
| specialized | uc-controller | `30_specialize.yml` | `specialized/<env>/`, as a layer on normalized |
| rejected | Neither | A node that cannot be secured, fails the contract at admission, or fails onboarding's checks, and is not fixed by either controller | To be decided |

## Changelog

| Version | Date | Change |
| :-- | :-- | :-- |
| 0.1.2 | 2026-11-26 | The chart gains custom raw nodes from unintegrated tools above uc-node, creation with integrated tools and the secured-for-network state inside it, the client inventory between the controllers, admission and onboarding as steps inside uc-controller, and a rejected box outside both. The table gains the secured-for-network and rejected states |
| 0.1.1 | 2026-11-26 | The chart reads from the top down, uc-node above uc-controller. The client inventory's `raw/` folder keeps its name for now |
| 0.1.0 | 2026-11-26 | First draft of the top: the lifecycle as a chart and a table, with the two controllers and the connected state between them. Details follow in the next version |
