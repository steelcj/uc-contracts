---
title: uc-node Communications Interface
description: The interface uc-node produces for each node it builds: the values both sides share, so that uc-controller can reach the node and take control of it.
version: 0.1.0
status: draft
date: 2026-11-30
language: en-CA
---

# uc-node Communications Interface

## Shared parameters

Both sides know these values for each node:

| Parameter | Meaning |
| :-- | :-- |
| `initial_username` | The temporary account used for ingress |
| `initial_password` | The password of `initial_username`. Ingress holds it in the controller's secret store, and the producer receives only its hash. |
| `ssh_public_key` | The public key whose private key ingress holds |
| `ssh_port` | The SSH port. Default 22. |
| `ssh_sources` | The addresses or networks allowed to reach SSH. Empty means any. |

A producer builds nodes before their hostnames exist, so `initial_password` may be shared by every node of one build batch. Onboarding replaces it with a password unique to the node.

Ingress holds `initial_password`. Every other secret used to build the node, such as the `root` password, belongs to the producer, and ingress never needs it.

## Changelog

| Version | Date | Change |
| :-- | :-- | :-- |
| 0.1.0 | 2026-11-30 | First version: the shared parameters, taken unchanged from the raw node contract 0.3.1 |
