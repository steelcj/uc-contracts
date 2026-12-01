---
title: "Client Inventory Layout"
description: "The client inventory as uc-controller builds it today, beside the layout it is heading towards: the client's private folder, a specialized stage, uc-node's intake and candidates, and the client log."
version: 0.1.1
status: provisional
date: 2026-11-27
language: en-CA
---

# Client Inventory Layout

## Abstract

Each client has one private inventory, which says which nodes the client has, at which stage, and the values that describe the client. This document sets the layout uc-controller builds today beside the one the design is heading towards, so the two can be compared as the work goes on. Today's layout is documented in uc-controller's client inventories guide <a id="cite-steel-guide"></a>([Steel, 2026a](#ref-steel-guide)). The proposed changes come from the raw node handoff design <a id="cite-steel-handoff"></a>([Steel, 2026b](#ref-steel-handoff)) and the node lifecycle overview <a id="cite-steel-lifecycle"></a>([Steel, 2026c](#ref-steel-lifecycle)). Like the other design documents, this is a guide to try and adjust as the design takes shape, not a settled rule.

## Contents

- [Today](#today)
- [Where it is heading](#where-it-is-heading)
- [What changes](#what-changes)
- [Open questions](#open-questions)
- [References](#references)
- [Changelog](#changelog)

## Today

As uc-controller 0.1.7 builds it, from `inventory-template/` through `scripts/new-inventory`:

```text
<client inventory>/
  .githooks/pre-commit        runs uc-controller's check_inventory.py and yamllint
  .yamllint
  README.md
  raw/                        not split by environment
    admitted.yml              written by 05_admit.yml
    discovered.yml            written by 00_discover.yml, overwritten each scan
    incus.yml                 Incus plugin config, edited by hand, deleted if no Incus
    group_vars/all.yml        uc_client_inventory: true
    group_vars/raw.yml        uc_known_hosts_file
  onboard/
    dev/                      hosts.yml written by promote_node.py
      group_vars/all.yml      facts: SSH key path and public keys, locale, ntp,
                              firewall_onboard_ssh (Foomuuri 10-base)
      group_vars/onboarded.yml  uc_known_hosts_file
    stage/                    the same
  normalized/
    dev/                      hosts.yml written by promote_node.py
      group_vars/all.yml      firewall_normalize_services (20-normalize)
      group_vars/normalized.yml  uc_known_hosts_file
      group_vars/webservers.yml  firewall_specialize_services (30-specialize)
    stage/                    the same, without webservers
  ssh/known_hosts             host keys, written by admission
```

A run loads uc-controller's `inventory-defaults/` first and the client's directories after them, through `scripts/inventory-args`, so a client value overrides a default.

## Where it is heading

The same inventory, with the proposed parts marked. Everything unmarked is as it is today:

```text
<private root>/uc/<client>/          one folder per client, with a short name, often from its main domain: example-org
  uc-inventory/                      the client inventory
    .githooks/pre-commit
    .yamllint
    README.md
    secrets.yml                      proposed: where the secrets are, never a secret
    intake/                          proposed: node definitions for uc-node, without hashes
    candidates/                      proposed: handoff records, one per node uc-node builds
    raw/                             keeps its name for now
      admitted.yml
      discovered.yml
      incus.yml
      group_vars/all.yml
      group_vars/raw.yml
    onboard/
      dev/
      stage/
    normalized/                      the baseline only
      dev/
        group_vars/all.yml           firewall_normalize_services (20-normalize)
        group_vars/normalized.yml    uc_known_hosts_file
      stage/
    specialized/                     proposed: the roles, as a layer on normalized
      dev/
        roles.yml                    proposed: which roles each node takes, written by hand
        group_vars/webservers.yml    firewall_specialize_services (30-specialize), one file per role
      stage/
    ssh/known_hosts
  logs/                              proposed: beside the inventory, never in it
    rejected/                        one file per rejected node
```

## What changes

| Change | Why | From |
| :-- | :-- | :-- |
| The inventory lives in `<private root>/uc/<client>/uc-inventory`, one folder per client | Each client's material is together and private, `uc lock` covers it, and it goes with the client when they leave | The private folder layout |
| `specialized/<env>/`, with `roles.yml` and a group file per role | Normalized holds the baseline only. Web servers, backups and other roles are specialization, a layer on normalized rather than a move | The node lifecycle overview |
| `intake/` and `candidates/` | uc-node reads its node definitions from the client inventory, and hands each built node over as a candidate for admission. Neither is an inventory source for uc-controller | The raw node handoff design |
| `secrets.yml` | Names where each controller finds its secrets, so both read the same pointer. It holds no secret | The raw node handoff design |
| `logs/rejected/` beside the inventory | Rejections are recorded without putting nodes the fleet does not want into the inventory | The node lifecycle overview |

The `raw/` folder keeps its name for now, and the SSH port stays 22.

## Open questions

- How `specialized/<env>/` gives `uc_known_hosts_file` its value, with a `specialized.yml` group file as the other stages do, or another way.
- Whether `roles.yml` is a hosts file of role groups, so Ansible reads it directly, or a list that a script turns into one.
- Whether `secrets.yml` is still needed once OpenBao serves the secrets by client namespace.
- Whether `logs/` is its own git repository, or is only backed up with the client's folder.

## References

<a id="ref-steel-guide"></a>
Steel, C. (2026a). *Client inventories* (Version 0.1.3) [Guide]. uc-controller, `en/docs/guides/client-inventories.md`. https://github.com/steelcj/uc-controller
[Return to citation](#cite-steel-guide)

<a id="ref-steel-handoff"></a>
Steel, C. (2026b). *Raw node handoff: Inventories and secrets* (Version 0.1.0) [Design document]. uc-contracts, `en/docs/design/raw-node-handoff-inventories-and-secrets-v0.1.0.md`. https://github.com/steelcj/uc-contracts
[Return to citation](#cite-steel-handoff)

<a id="ref-steel-lifecycle"></a>
Steel, C. (2026c). *Node lifecycle overview* (Version 0.1.5) [Design document]. Draft.
[Return to citation](#cite-steel-lifecycle)

## Changelog

| Version | Date | Change |
| :-- | :-- | :-- |
| 0.1.1 | 2026-11-27 | The client's folder has a short name, often taken from its main domain, rather than always being named for it. Tools take the folder's path, so nothing depends on how it is named. Found in uc-node's handoff phase one |
| 0.1.0 | 2026-11-26 | First draft: today's layout beside the proposed one, what changes and why, and open questions |
