---
title: "Node Lifecycle Overview"
description: "The states a node passes through, from raw to specialized, which controller owns each, and how a node reaches it: uc-node takes a node from raw to connected, and uc-controller takes it from connected to specialized."
version: 0.1.1
status: provisional
date: 2026-11-26
language: en-CA
---

# Node Lifecycle Overview

## Abstract

A node passes through five states. uc-node owns the first: it creates a node, or takes one in, and makes it securely reachable. That makes the node connected, the state where uc-node's work ends and uc-controller's begins. uc-controller then admits the node, onboards it, normalizes it and specializes it. Each controller has one job, and the line between them is a named state with a definition both sides can check. Like the other design documents, this is a guide to try and adjust, not a settled rule.

## The lifecycle

```mermaid
flowchart TB
    subgraph NODE["uc-node"]
        direction TB
        SRC["Create or take in<br/>Incus, Ventoy, SSH host, cloud"]
        RAW(["raw"])
        SRC --> RAW
    end

    CON{{"connected<br/>securely"}}

    subgraph CTRL["uc-controller"]
        direction TB
        ONB(["onboarded"])
        NOR(["normalized"])
        SPE(["specialized"])
        ONB -- "20_normalize" --> NOR
        NOR -- "30_specialize" --> SPE
    end

    RAW -- "make secure to reach<br/>contract met" --> CON
    CON -- "05_admit<br/>10_onboard" --> ONB
```

The chart reads from the top down: uc-node's work above, uc-controller's below, and the connected state between them. uc-node's egress is uc-controller's ingress: the node leaves uc-node connected, and uc-controller takes it in connected.

| State | Owner | Reached by | Recorded in |
| :-- | :-- | :-- | :-- |
| raw | uc-node | Creating a node, or taking in one someone else made | uc-node's own records |
| connected | The handoff: uc-node's egress, uc-controller's ingress | uc-node meets the contract, then writes the node's confirmation and a candidate | The client inventory: the candidate, then the admitted node in `raw/admitted.yml`, whose folder keeps its name for now |
| onboarded | uc-controller | `05_admit.yml`, then `10_onboard.yml` | `onboard/<env>/` in the client inventory |
| normalized | uc-controller | `20_normalize.yml` | `normalized/<env>/` |
| specialized | uc-controller | `30_specialize.yml` | `specialized/<env>/`, as a layer on normalized |

## Changelog

| Version | Date | Change |
| :-- | :-- | :-- |
| 0.1.1 | 2026-11-26 | The chart reads from the top down, uc-node above uc-controller. The client inventory's `raw/` folder keeps its name for now |
| 0.1.0 | 2026-11-26 | First draft of the top: the lifecycle as a chart and a table, with the two controllers and the connected state between them. Details follow in the next version |
