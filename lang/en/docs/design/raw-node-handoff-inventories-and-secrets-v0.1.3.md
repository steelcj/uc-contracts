---
title: "Raw Node Handoff: Inventories and Secrets"
description: "The inventories uc-node and uc-controller read and write, where each lives and who may write it, and how their secrets move from files to OpenBao, with one OpenBao instance for non-production and one for production."
version: 0.1.3
status: provisional
date: 2026-11-27
language: en-CA
---

# Raw Node Handoff: Inventories and Secrets

## Abstract

uc-node and uc-controller are two controllers with separate jobs. uc-node creates raw nodes that meet the raw node contract. uc-controller admits them and manages them as a fleet from then on. This document sets out, in YAML, the inventories on either side of that line: what uc-node takes in, what it hands over, and what uc-controller keeps, with a single writer for each. It then places every secret either controller uses, first as files under `~/.secrets/uc/` and later in OpenBao. It recommends two OpenBao instances, split by environment rather than by controller: one for raw, dev and stage, and one for production. The paths are the same in the files and in both instances, so moving from files to OpenBao, and later from one instance to two, changes configuration, not playbooks.

## Sources and acknowledgements

The design builds on three documents of the project. The raw node contract says what crosses the line, and that ingress holds the initial password while the producer receives only its hash <a id="cite-steel-contract"></a>([Steel, 2026b](#ref-steel-contract)). The inventory split plan moves secrets behind the `uc_secret` lookup and client data into one private repository per client <a id="cite-steel-split"></a>([Steel, 2026a](#ref-steel-split)). uc-node's README describes how node definitions are kept today <a id="cite-steel-uc-node"></a>([Steel, 2026c](#ref-steel-uc-node)). OpenBao and Ansible facts come from their documentation, each cited where it is used.

uc-node was read at release 0.2.0, commit `7a96243`, and uc-controller at `0a76f1e` on `main`. Neither has OpenBao code yet. What prepares uc-node for it is that its secrets already live outside the repository, as hashes, in one node definition per node. If local, unpushed work goes further than those commits, it takes precedence over this document.

## Contents

- [The line between the controllers](#the-line-between-the-controllers)
- [The client inventory repository](#the-client-inventory-repository)
- [uc-node intake](#uc-node-intake)
- [uc-node egress](#uc-node-egress)
- [uc-controller fleet inventory](#uc-controller-fleet-inventory)
- [Secrets](#secrets)
- [Migration order](#migration-order)
- [Open decisions](#open-decisions)
- [References](#references)
- [Changelog](#changelog)

## The line between the controllers

| | uc-node | uc-controller |
| --- | --- | --- |
| Job | Creates a raw node and makes it meet the contract | Admits raw nodes, then onboards, normalizes and specializes them |
| Reaches the node | Through its platform: `incus exec`, or SSH as root for the first build on the ssh platform | SSH as the initial user, with the controller's key, and the batch passphrase for sudo |
| Firewall | Writes a bootstrap rule that lets the controller in, and nothing more | Owns every firewall fragment from admission on. The contract lets onboarding keep the firewall manager it finds or replace it <a id="cite-steel-contract-2"></a>([Steel, 2026b](#ref-steel-contract)) |
| Writes | `intake/` (through `scripts/new-node`) and `candidates/` | `raw/`, `onboard/`, `normalized/` and `ssh/known_hosts` |
| Never | Edits fleet inventory, or reads the batch password | Creates or rebuilds a node, or reads build secrets |

## The client inventory repository

The inventory split plan gives each client one private repository, made from uc-controller's `inventory-template/`. This document adds two directories to it for uc-node, `intake/` and `candidates/`, and one file both controllers read, `secrets.yml`. Neither directory is an inventory source for uc-controller: `scripts/inventory-args` lists only stage directories, so uc-controller never loads them as hosts.

```text
uc-inventory/                  one private repository per client
  secrets.yml                  where the secrets are, never a secret
  intake/                      node definitions, without hashes
    defaults.yml
    dev.example.org.yml
    prod.example.org.yml
  candidates/                  handoff records, one per built node
    dev.example.org.yml
  raw/
    incus.yml
    admitted.yml
    discovered.yml
    group_vars/all.yml
  onboard/
    dev/
    stage/
    prod/                      when the first production node is due
  normalized/
    dev/
    stage/
    prod/
  ssh/
    known_hosts
```

| Path | Written by | Read by |
| --- | --- | --- |
| `secrets.yml` | The operator | Both controllers |
| `intake/` | The operator, through uc-node's `scripts/new-node` | uc-node |
| `candidates/` | uc-node, at the end of a build | uc-controller's admission |
| `raw/`, `onboard/`, `normalized/`, `ssh/known_hosts` | uc-controller | uc-controller |

The rule in uc-controller's design that no script adds a host under `raw/` still holds. uc-node writes a candidate, and only admission writes `raw/admitted.yml`. `scripts/check_inventory.py` can cover the new directories with the checks it already has: no crypt hash, vault header, private key or lookup in any file.

## uc-node intake

Node definitions move from `~/.secrets/uc-raw/` into `intake/`, without their hashes. In their place, a node definition names its batch. The batch name is not secret, which is what lets the file sit in a repository.

```yaml
# uc-inventory/intake/dev.example.org.yml
# Written by uc-node's scripts/new-node, read by build.yml. No secrets.
client_domain: example.org
node_label: dev
platform: incus
initial_username: initial
ssh_public_key: "ssh-ed25519 AAAAC3Nza... example-org-raw-initial-id_ed25519"
ssh_port: 22
ssh_sources:
  - 198.51.100.10/32          # bootstrap only: the controller's address
raw_node_batch: raw-1970-01-01-01
```

```yaml
# uc-inventory/intake/prod.example.org.yml
client_domain: example.org
node_label: prod
platform: ssh
node_address: 203.0.113.40
initial_username: initial
ssh_public_key: "ssh-ed25519 AAAAC3Nza... example-org-raw-initial-id_ed25519"
ssh_port: 22
ssh_sources:
  - 198.51.100.10/32
raw_node_batch: raw-1970-01-01-02
```

`~/.secrets/uc-raw/defaults.yml` becomes `intake/defaults.yml` the same way, keeping the client domain, initial user, key, port and sources, and dropping the default hashes.

| Field | Change |
| --- | --- |
| `root_password_hash`, `initial_password_hash` | Removed. uc-node reads them from the batch, through `uc_secret` |
| `raw_node_batch` | Added, required. Names the batch whose secrets the build uses |
| Every other field | Unchanged from uc-node's README |

uc-node resolves the hashes the same way uc-controller resolves the batch password, through its own `uc_secret` lookup. The lookups are written inline where the users are defined, not as `root_password_hash` and `initial_password_hash` variables:

```yaml
# uc-node: inventory/group_vars/all/users.yml
users:
  - name: root
    password: "{{ lookup('uc_secret', 'batches/' ~ raw_node_batch, key='root_password_hash') }}"
  - name: "{{ initial_username }}"
    password: "{{ lookup('uc_secret', 'batches/' ~ raw_node_batch, key='initial_password_hash') }}"
```

A node definition is passed with `-e`, which overrides every group variable. Had the hashes been variables, an old node definition that still held one would replace the batch's without a word, and the check play could not tell the two apart. With the lookups inline, nothing in the inventory defines either name, so a value can only come from a node definition, and the check play refuses it.

`build.yml` changes in two places. `node_required_fields` loses the two hashes and gains `raw_node_batch`. Its check play gains a refusal for a node definition that still holds a hash, in the same way it already refuses one that still sets `hostname`.

## uc-node egress

uc-node hands a node over in two places.

On the node, `/var/lib/raw-node/confirmation.yml`, as RN-REP-01 defines it. Nothing changes here. uc-node's ROADMAP already lists writing it as later work.

In the client repository, one candidate file per node, written after the reboot check passes:

```yaml
# uc-inventory/candidates/dev.example.org.yml
# Written by uc-node after a build, read by uc-controller's 05_admit.yml.
dev.example.org:
  address: "203.0.113.21"
  ssh_port: 22
  fingerprint: "SHA256:EXAMPLEexampleEXAMPLEexampleEXAMPLEexample0"   # ED25519, read through the platform, not over SSH
  raw_node_batch: "raw-1970-01-01-01"
  node_label: "dev"
  platform: "incus"
  producer: "uc-node"
  producer_version: "0.2.0"
  contract: "0.3.1"
  built: "2026-11-26T12:30:00-05:00"
```

| Field | Meaning |
| --- | --- |
| Top-level key | The node's fully qualified domain name |
| `address`, `ssh_port` | Where admission connects |
| `fingerprint` | The fingerprint of one of the node's host keys |
| `raw_node_batch` | The batch the node was built with, so admission knows which passphrase to use |
| `node_label` | The label uc-node built the node under |
| `platform`, `producer`, `producer_version` | Provenance |
| `contract` | The contract version the build targets. Admission still reads the version the node reports in its confirmation |
| `built` | When the build finished, in ISO 8601 with offset |

The values are quoted for the same reason the contract gives for the confirmation <a id="cite-steel-contract-3"></a>([Steel, 2026b](#ref-steel-contract)).

### Why uc-node may supply the fingerprint

Admission trusts a host key only when its fingerprint arrives by a channel other than the SSH connection that reads the confirmation. Today that channel is the operator at the console. On the incus platform, uc-node reads the fingerprint with `incus exec`, which does not go through SSH, so the property holds. On the ssh platform, uc-node's first contact is SSH as root, so its fingerprint is only as good as the host key the operator put in `~/.ssh/known_hosts` before the first build, which uc-node's guide already requires. Either way, admission still compares the fingerprint with the keys the node presents and the keys its confirmation lists, as it does now.

### What changes in admission

- `05_admit.yml` reads the candidates for one batch from `candidates/`, instead of from a file passed with `-e @`. The console path stays, for nodes that uc-node did not build, such as uc-ventoy installs.
- Admission refuses a candidate whose `node_label` does not belong to the environment of the run, such as a `prod` candidate admitted with `onboard/dev`.
- Admission never changes `candidates/`. A rebuild overwrites the node's candidate. A candidate whose node is already admitted is reported as known, by the identity match admission already makes.
- Admission names the admitted host by its fully qualified domain name, the candidate's top-level key, such as `dev.example.org`, never by its hostname alone. The confirmation stays keyed by the hostname, `dev`, as the raw node contract has it, so admission checks that the hostname is the first label of the name it admits. Two domains in one client inventory, such as `dev.example.org` and `dev.example.net`, then cannot collide, and the node keeps one name from `intake/` to `normalized/`.

## uc-controller fleet inventory

This side is the split plan's layout, with the values from the earlier firewall discussion. The logic stays in uc-controller's `inventory-defaults/`, and the client repository holds only hosts and values.

```yaml
# uc-controller: inventory-defaults/raw/group_vars/admitted.yml (logic, from the split plan)
ansible_become_password: "{{ lookup('uc_secret', 'batches/' ~ raw_node_batch, key='initial_password') }}"
```

```yaml
# uc-inventory/raw/admitted.yml
# Written by 05_admit.yml. The host is named by its fully qualified domain
# name. The other keys are illustrative: admission's own win.
admitted:
  hosts:
    dev.example.org:
      ansible_host: 203.0.113.21
      raw_node_batch: raw-1970-01-01-01
```

Promotion and demotion carry that name from `raw/admitted.yml` into `onboard/` and `normalized/` unchanged, and `check_inventory.py` refuses an admitted host whose name is not a fully qualified domain name. Known hosts entries are keyed by the admitted name, through `HostKeyAlias`, not by address, so they move with the name: a node admitted again under a new name has its keys under that name, and its entries under the old name are removed by hand. The reason is that a key held by name stays with the node when its address changes, while addresses are reused between nodes, as test nodes reuse those in 203.0.113.0/24. A key held by address would follow the address to whichever node takes it next.

Firewall values stay on their stage, one variable per stage, so a run that combines stages cannot clobber one with another. `10-base` replaces uc-node's bootstrap rule at onboarding.

```yaml
# uc-inventory/onboard/dev/group_vars/all.yml   -> Foomuuri fragment 10-base
firewall_onboard_ssh:
  port: 22
  sources: []                   # empty means any address, IPv4 or IPv6
```

```yaml
# uc-inventory/onboard/stage/group_vars/all.yml -> 10-base
firewall_onboard_ssh:
  port: 22
  sources:
    - 0.0.0.0/0                 # TODO: narrow. Stage should be tighter than dev
```

```yaml
# uc-inventory/normalized/dev/group_vars/all.yml -> 20-normalize
firewall_normalize_services:
  - name: 9100                  # node exporter
    protocol: tcp
    sources:
      - 198.51.100.0/24
```

```yaml
# uc-inventory/normalized/dev/group_vars/webservers.yml -> 30-specialize
firewall_specialize_services:
  - name: http
    protocol: tcp
    sources:
      - 0.0.0.0/0
```

These are the variable names and shapes of uc-controller 0.2.0's client inventory template, from which `steelcj.foomuuri` writes each stage's fragment. `firewall_onboard_ssh` is a mapping of the SSH port and its sources, and onboarding refuses to run without it. `firewall_normalize_services` and `firewall_specialize_services` are lists of services, each a Foomuuri macro, such as `http`, or a port, such as `9100`, with a protocol, `sources`, empty or absent meaning any, and `state`. An empty list removes the stage's fragment.

## Secrets

### Every secret, and who reads it

| Secret | Made by | Read by | Today | Planned path |
| --- | --- | --- | --- | --- |
| Batch password, `initial_password` | The operator, with dice | uc-controller, for become | One batch file, under the split plan | `fleet/batches/<batch>`, key `initial_password` |
| Its hash, `initial_password_hash` | The operator, from the password | uc-node | The node definition | `build/batches/<batch>`, key `initial_password_hash` |
| Root password hash, `root_password_hash` | The operator | uc-node | The node definition | `build/batches/<batch>`, key `root_password_hash` |
| Root password | The operator | The operator, as a last resort at the console | Password manager | Password manager, unchanged |
| A node's own password, after onboarding | uc-controller | uc-controller | Not yet | `fleet/nodes/<fqdn>` |
| The initial user's SSH private key | The operator | uc-controller, through ssh-agent | A key file and the agent | Unchanged |
| OpenBao unseal keys and root token | Each instance, at initialization | The operator | Not yet | Password manager, never inside OpenBao |

### Split the batch file now

The split plan keeps `initial_password` and `initial_password_hash` in one batch file, and phase two has uc-node read the same file. The contract says the producer receives only the hash. Two files, one per controller, keep that promise and already match the OpenBao layout:

```text
~/.secrets/uc/fleet/batches/raw-1970-01-01-01.yml   initial_password                          read by uc-controller
~/.secrets/uc/build/batches/raw-1970-01-01-01.yml   initial_password_hash, root_password_hash read by uc-node
```

Each controller's `uc_secret` then has its own root, `~/.secrets/uc/fleet` or `~/.secrets/uc/build`, and the lookup's interface stays as the plan defines it. On one workstation the operator's account can read both files, so here the split holds by convention. In OpenBao, policies enforce it.

### The OpenBao layout

Each instance holds one namespace per client, such as `clients/example-org`. A namespace is an isolated tenant within one instance, whose administration can be delegated <a id="cite-openbao-namespaces"></a>([OpenBao, n.d.-c](#ref-openbao-namespaces)). Namespaces have been in OpenBao since 2.3, each with its own secrets engines, auth methods, tokens and policies <a id="cite-openbao-2-3"></a>([OpenBao, n.d.-d](#ref-openbao-2-3)). Inside each client namespace are two KV version 2 mounts, `build` and `fleet`, whose paths repeat the file layout above.

The policy for uc-node:

```hcl
path "build/data/batches/*" {
  capabilities = ["read"]
}
```

The policy for uc-controller:

```hcl
path "fleet/data/batches/*" {
  capabilities = ["read"]
}

path "fleet/data/nodes/*" {
  capabilities = ["create", "update", "read"]
}
```

The policy for the operator's batch-making role:

```hcl
path "build/data/batches/*" {
  capabilities = ["create", "update"]
}

path "fleet/data/batches/*" {
  capabilities = ["create", "update"]
}

path "build/metadata/batches/*" {
  capabilities = ["list", "delete"]
}

path "fleet/metadata/batches/*" {
  capabilities = ["list", "delete"]
}
```

Capabilities map to HTTP verbs, so a role with create and update but no read can write a batch without reading one back <a id="cite-openbao-policies"></a>([OpenBao, n.d.-e](#ref-openbao-policies)). Listing returns key names unfiltered by policy, so key names must hold nothing secret <a id="cite-openbao-policies-2"></a>([OpenBao, n.d.-e](#ref-openbao-policies)). Batch names and fully qualified domain names hold nothing secret.

### Two instances, split by environment

| Instance | Serves node labels | Holds |
| --- | --- | --- |
| `nonprod` | `raw`, `dev`, `stage` | The build and fleet secrets of every node with those labels |
| `prod` | `prod` | The build and fleet secrets of production nodes, and nothing else |

This is close to the idea of one instance for uc-node and development and one for production, with one change: uc-node is not tied to the non-production instance. It uses the instance of the node it is building.

- uc-node builds production nodes too. If its secrets lived only in the non-production instance, the build inputs of every production node would sit in the less guarded instance, and the production fleet would read its batch passwords from there.
- The split between the controllers is already enforced inside each instance, by mounts and policies. The split between instances adds what policies cannot: separate unseal keys, hosts, storage, backups and upgrade timing. `nonprod` is where upgrades, restores and unsealing are practised before they are done on `prod`.
- One instance could separate production with a sealable namespace, which has its own encryption keys, apart from the global seal <a id="cite-openbao-sealable"></a>([OpenBao, n.d.-f](#ref-openbao-sealable)). A namespace cannot be made sealable after it is created <a id="cite-openbao-sealable-guide"></a>([OpenBao, n.d.-a](#ref-openbao-sealable-guide)), and it still shares the binary, the host and the storage. For a single operator, two instances keep a mistake on `nonprod` from reaching `prod`.

### Choosing the instance

The client repository says where its secrets are, once, for both controllers:

```yaml
# uc-inventory/secrets.yml
# Where the secrets are. This file never holds a secret.
uc_secret_namespace: clients/example-org
uc_secret_instances:
  nonprod:
    url: https://bao-nonprod.example.net:8200
    labels: [raw, dev, stage]
  prod:
    url: https://bao-prod.example.net:8200
    labels: [prod]
```

uc-node picks the instance from the node's `node_label`. uc-controller picks it from the environment of the run: `dev` and `stage` mean `nonprod`, and `prod` means `prod`. Each mount holds one small entry, `instance`, that lists the labels the instance serves, and the lookup refuses a run whose label is not among them. A wrong URL then fails before any secret is read.

The split plan makes `uc_secret` a file reader with no backend variable. The OpenBao version replaces the file read and reads `secrets.yml`. Its two new settings say where to look, not which backend to use.

### Reaching OpenBao from Ansible

OpenBao intends to stay API compatible with HashiCorp Vault, so most Vault libraries work with it <a id="cite-openbao-libraries"></a>([OpenBao, n.d.-b](#ref-openbao-libraries)). The `community.hashi_vault` collection is built on the hvac library <a id="cite-ansible-hashi-vault"></a>([Ansible project contributors, n.d.](#ref-ansible-hashi-vault)), so the OpenBao version of `uc_secret` can call hvac directly, or the collection's KV version 2 lookup.

The operator logs in at the start of a session and gets a short-lived token for one controller's role, and each run uses only that controller's token. The auth method is an open decision. Unattended runs, later, would use AppRole. Tokens follow the rule the vault guide sets for passphrases: never in a repository, a log or a Claude Code session.

### Running the instances

- Each instance is a node like any other: built by uc-node, admitted by uc-controller, and specialized with the `uc_openbao` role at stage 30. `robertdebock.openbao` installs and configures the server <a id="cite-robertdebock-openbao"></a>([de Bock, n.d.](#ref-robertdebock-openbao)), alongside the robertdebock roles both controllers already use.
- An instance cannot hold the secrets used to build it. Both instances are built from the file backend, and `prod` never depends on `nonprod`. The file backend stays for that reason.
- Storage is integrated Raft. OpenBao 2.7 removed the file storage backend <a id="cite-infoq-2-7"></a>([InfoQ, 2026](#ref-infoq-2-7)).
- Unseal keys are Shamir shares, kept in the password manager and never inside OpenBao, with `prod`'s shares held apart from `nonprod`'s.
- Backups are Raft snapshots, and restoring one is practised on `nonprod`.

## Migration order

| Step | When | What changes |
| --- | --- | --- |
| Split the batch file | In the split plan's first phase, before it merges | `~/.secrets/uc/fleet/` and `~/.secrets/uc/build/`, and a root for each controller's `uc_secret` |
| uc-node reads batches | The split plan's second phase | uc-node's `uc_secret` reads `build/batches/<batch>`. Node definitions move to `intake/` without hashes, and the check play refuses a hash |
| Handoff | The split plan's third phase | uc-node writes `confirmation.yml` and `candidates/`, and admission reads `candidates/` |
| `nonprod` instance | After the handoff works | Build it, copy the files in (the paths match), and replace the file read in both controllers' `uc_secret` |
| `prod` instance | When the first production node is due | Build it from the file backend, and add `onboard/prod/` and `normalized/prod/` |

## Open decisions

- Stage on `nonprod`, as recommended, or on `prod`, so that stage also exercises the production instance.
- One namespace per client from the start, or a single namespace until there is a second client.
- Whether uc-controller keeps its `incus` raw source, which reaches containers as root through `incus exec`, now that uc-node builds Incus nodes to contract. Keeping it lets the fleet controller reach nodes the way a generator does, which is the mixing the two-controller split is meant to avoid. The recommendation is to retire it once candidates work.
- One `uc_secret` shared by both controllers, as a small collection, or one copy in each repository.
- The OpenBao auth method for the operator, and how it is protected with a second factor.
- Whether uc-ventoy writes candidates too, or its nodes keep the console path.

## References

<a id="ref-ansible-hashi-vault"></a>Ansible project contributors. (n.d.). *User guide* (community.hashi_vault collection). Ansible Community Documentation. Retrieved November 26, 2026, from https://docs.ansible.com/ansible/9/collections/community/hashi_vault/docsite/user_guide.html
[Return to citation](#cite-ansible-hashi-vault)

<a id="ref-robertdebock-openbao"></a>de Bock, R. (n.d.). *ansible-role-openbao* [Computer software]. GitHub. Retrieved November 26, 2026, from https://github.com/robertdebock/ansible-role-openbao
[Return to citation](#cite-robertdebock-openbao)

<a id="ref-infoq-2-7"></a>InfoQ. (2026, November 6). *Vault fork OpenBao 2.7* [News article]. https://infoq.com/news/2026/11/vault-fork-openbao-27
[Return to citation](#cite-infoq-2-7)

<a id="ref-openbao-sealable-guide"></a>OpenBao. (n.d.-a). *Getting started with sealable namespaces*. Retrieved November 26, 2026, from https://openbao.org/docs/next/guides/sealable-namespaces/
[Return to citation](#cite-openbao-sealable-guide)

<a id="ref-openbao-libraries"></a>OpenBao. (n.d.-b). *Libraries*. Retrieved November 26, 2026, from https://openbao.org/docs/api/libraries/
[Return to citation](#cite-openbao-libraries)

<a id="ref-openbao-namespaces"></a>OpenBao. (n.d.-c). *Namespaces*. Retrieved November 26, 2026, from https://openbao.org/docs/concepts/namespaces/
[Return to citation](#cite-openbao-namespaces)

<a id="ref-openbao-2-3"></a>OpenBao. (n.d.-d). *OpenBao 2.3.x release notes*. Retrieved November 26, 2026, from https://openbao.org/docs/release-notes/2-3-0
[Return to citation](#cite-openbao-2-3)

<a id="ref-openbao-policies"></a>OpenBao. (n.d.-e). *Policies*. Retrieved November 26, 2026, from https://openbao.org/docs/concepts/policies/
[Return to citation](#cite-openbao-policies)

<a id="ref-openbao-sealable"></a>OpenBao. (n.d.-f). *Sealable namespaces*. Retrieved November 26, 2026, from https://openbao.org/docs/concepts/namespaces/sealable-namespaces/
[Return to citation](#cite-openbao-sealable)

<a id="ref-steel-split"></a>Steel, C. (2026a). *Inventory split for uc-controller, plan and kickoff prompt* (Version 0.1.11) [Provisional]. uc-controller. https://github.com/steelcj/uc-controller/blob/main/en/docs/sessions/2026-11-24--22-46-54-uc-controller-inventory-split-plan-and-kickoff.md
[Return to citation](#cite-steel-split)

<a id="ref-steel-contract"></a>Steel, C. (2026b). *Raw node contract* (Version 0.3.1) [Draft]. uc-contracts. https://github.com/steelcj/uc-contracts/blob/main/en/docs/node-onboarding-pipeline/1-raw-node-egress/uc-raw-node-contract.md
[Return to citation](#cite-steel-contract)

<a id="ref-steel-uc-node"></a>Steel, C. (2026c). *uc-node, the raw node controller* (Release 0.2.0) [README]. uc-node. https://github.com/steelcj/uc-node
[Return to citation](#cite-steel-uc-node)

## Changelog

| Version | Date | Change |
| --- | --- | --- |
| 0.1.3 | 2026-11-27 | Known hosts entries are keyed by the admitted name, through `HostKeyAlias`, not by address as 0.1.2 said, with the reason: a key held by name stays with the node when its address changes, and addresses are reused between nodes. The firewall examples take the names and shapes uc-controller 0.2.0's client inventory template uses, `firewall_onboard_ssh`, `firewall_normalize_services` and `firewall_specialize_services`, in place of `firewall_rules_onboard`, `firewall_rules_normalize` and `firewall_rules_specialize`. Found in uc-controller's handover work |
| 0.1.2 | 2026-11-27 | uc-node's lookups are shown inline in the users list rather than as `root_password_hash` and `initial_password_hash` variables, with the reason: an extra variable overrides a group variable, so an old node definition holding a hash would replace the batch's unseen. Found in uc-node's handoff phase one. Admission names the admitted host by its fully qualified domain name, as the candidate does, and checks the confirmation's hostname against its first label; promotion, demotion and `check_inventory.py` keep the name. Decided by Christopher after phase two's admission named `dev.example.org` as `dev` |
| 0.1.1 | 2026-11-27 | Examples follow the safe values register, safe values and substitutions 0.1.2: batch names `raw-1970-01-01-01` and `-02` in place of `raw-EXAMPLE-01` and `-02`, the key comment `example-org-raw-initial-id_ed25519` in place of `gradus-raw-initial`, and the candidate's fingerprint `SHA256:EXAMPLEexampleEXAMPLEexampleEXAMPLEexample0` in place of a shortened one, which admission would refuse for its length. No change to the design |
| 0.1.0 | 2026-11-26 | First version: the client repository with `intake/`, `candidates/` and `secrets.yml` added for uc-node, one writer per path; node definitions without hashes; the candidate file and its trust argument; the batch file split into `fleet/` and `build/`; the OpenBao layout and policies; two instances split by environment; the migration order and open decisions |
