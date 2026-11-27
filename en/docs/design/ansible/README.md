---
name: ansible-knowledge-base
org: universal-cake
lang: en
type: reference
version: 0.1.0
date: 2026-11-27
status: draft
---

# Ansible knowledge base

## Overview

A structured, locally maintained knowledge base supporting the design, development, evaluation and maintenance of reusable Ansible-based infrastructure automation. It provides shared reference and training material for human developers and AI assistants working on uc-gradus and related infrastructure projects.

Its initial focus is the Ansible roles and playbooks developed by Robert de Bock. The collection separates component discovery, conceptual and procedural knowledge, and architectural reference material so that each can be consulted and maintained independently.

The objective is to support portable, secure, reproducible and maintainable automation while reducing unnecessary duplication of existing work. This directory contains documentation, not executable Ansible roles or playbooks.

## Navigation

~~~mermaid
flowchart TD
    A[Ansible knowledge base] --> B[Role catalogue]
    A --> C[Role concepts, facts and procedures]
    A --> D[Playbook architecture]
    B --> E[Upstream role verification]
    C --> E
    D --> F[Infrastructure design and composition]
    E --> F
    F --> G[Implementation and testing outside this knowledge base]
    classDef root fill:#334155,stroke:#1e293b,color:#ffffff
    classDef discovery fill:#dbeafe,stroke:#2563eb,color:#172554
    classDef procedure fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef architecture fill:#f3e8ff,stroke:#9333ea,color:#581c87
    classDef application fill:#fef3c7,stroke:#b45309,color:#78350f
    class A root
    class B discovery
    class C,E procedure
    class D,F architecture
    class G application
    accTitle: Ansible knowledge base structure
    accDescr: The catalogue supports discovery, the CFAP supports evaluation, and playbook references support architecture. Upstream verification precedes implementation and testing.
~~~

The [document index](#document-index) below provides accessible text navigation equivalent to the diagram.

## Guiding principle

**Consult before you create.**

Before creating a new Ansible role, playbook or task to serve a particular need, consult Robert de Bock's existing work. Reuse suitable implementations, adapt them where justified, and create new components when existing solutions cannot satisfy the requirements.

Record both positive and negative findings. A documented negative finding prevents future developers and AI assistants from unnecessarily repeating the same research.

## Document index

| Document | Purpose | Status |
|---|---|---|
| [Role cache v0.1.0](roles/robertdebock-ansible-roles-cache-v0.1.0.md) | Discovery catalogue of 175 roles, repository links, descriptions, Debian support indicators, candidate roles by need and known gaps. | Draft, snapshot dated 2026-11-10 |
| [Role CFAP v0.1.1](roles/robertdebock-ansible-roles-cfap-v0.1.1.md) | Concepts, facts, principles and procedures for discovering, evaluating, installing, updating and maintaining roles. Includes open questions. | Draft, preferred working version |
| [Role CFAP v0.1.0](roles/robertdebock-ansible-roles-cfap-v0.1.0.md) | Earlier version of the role training and procedural reference. | Draft, historical version |
| [Playbook reference](playbooks/robertdebock-playbooks.md) | Concepts, facts, processes and principles derived from Robert de Bock's playbook repositories, including role composition, inventory, provisioning, variable organization and operational runbooks. | Draft, dated 2026-11-23 |

## Directory structure

~~~text
ansible/
├── README.md
├── playbooks/
│   └── robertdebock-playbooks.md
└── roles/
    ├── robertdebock-ansible-roles-cache-v0.1.0.md
    ├── robertdebock-ansible-roles-cfap-v0.1.0.md
    └── robertdebock-ansible-roles-cfap-v0.1.1.md
~~~

## Using the knowledge base

1. Identify the infrastructure requirement in plain language, including target platforms and relevant constraints.
2. Consult the role cache and identify candidate roles using the roles-by-need table.
3. Consult the current CFAP for the evaluation procedure, naming conventions and dependency management policy.
4. Inspect candidate upstream repositories, including `README.md`, `defaults/main.yml`, platform metadata and relevant implementation and test files.
5. Record whether each candidate satisfies the requirement, why, and any necessary adaptations or unresolved questions.
6. Consult the playbook reference when composing roles into a larger infrastructure solution.
7. Pin selected dependencies in `requirements.yml` according to the uc-gradus policy, then implement and test against the actual target environment outside this knowledge base.

~~~mermaid
flowchart TD
    A[Identify need] --> B[Consult role cache]
    B --> C{Candidate found?}
    C -->|Yes| D[Inspect upstream repository]
    C -->|No| E[Search beyond cache]
    E --> F{Suitable candidate found?}
    F -->|Yes| D
    F -->|No| G[Document gap and evaluate alternatives]
    D --> H{Meets requirements?}
    H -->|Yes| I[Record positive finding and pin dependency]
    H -->|No| J[Record negative finding and assess alternatives]
    G --> K[Design justified solution]
    J --> K
    I --> L[Compose and test]
    K --> L
    classDef action fill:#dbeafe,stroke:#2563eb,color:#172554
    classDef decision fill:#fef3c7,stroke:#b45309,color:#78350f
    classDef success fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef gap fill:#f3e8ff,stroke:#9333ea,color:#581c87
    class A,B,D,E action
    class C,F,H decision
    class I,L success
    class G,J,K gap
    accTitle: Consult before you create workflow
    accDescr: Identify the need, search the catalogue, verify upstream candidates, record positive or negative findings, and implement and test a justified solution.
~~~

## Source authority and limitations

| Source | Appropriate use | Limitation |
|---|---|---|
| Local role cache | Finding candidate roles | Based on collection version 1.8.3, last commit dated 2025-08-29; later roles may be absent. |
| Individual upstream repositories | Verifying role behaviour, variables and declared platform support | Inspect the relevant version and validate against the actual target environment. |
| Role CFAP | Understanding uc-gradus procedures and decisions | Draft material; unresolved questions remain. |
| Playbook reference | Learning recurring architecture and composition patterns | Historical examples may require modernization before use. |
| Project owner decisions | Establishing project intent and requirements | Do not infer approval from reference examples. |

The cache's Debian support flag reflects declared platform metadata in the source snapshot, not a guarantee of compatibility with Debian 13. Absence from the cache does not establish that a role does not exist.

## Guidance for AI assistants

- Consult the current CFAP and relevant cache entries before proposing new Ansible components.
- Treat the cache as a discovery index rather than proof of current role behaviour.
- Distinguish verified upstream facts, local project decisions, recommendations and unresolved questions.
- Identify the source and version used when reporting findings.
- Report unsuccessful consultations as well as successful ones.
- Do not silently substitute generic Ansible conventions for documented project requirements.
- Do not claim compatibility, security, successful testing or upstream verification without supporting evidence.

## Maintenance

The following maintenance practices are proposed for this knowledge base:

- Refresh the role cache when upstream collection or role coverage changes, retaining source versions and verification dates.
- Update the CFAP when project decisions, procedures or confirmed technical facts change.
- Preserve historical versions and cumulative changelogs while clearly identifying the preferred working version.
- Revisit architectural references when relevant Ansible interfaces or project requirements change.
- Maintain relative links, consistent metadata and accessible diagrams with text equivalents.
- Keep credentials, private keys and other secrets outside the knowledge base.

## Resources

- [Robert de Bock on GitHub](https://github.com/robertdebock)
- [Ansible roles collection](https://github.com/robertdebock/ansible-collection-roles)
- [Cloudtop reference playbook](https://github.com/robertdebock/ansible-playbook-cloudtop)
- [Ansible documentation](https://docs.ansible.com/)

## License

No collection-wide license is established by this README. Consult the applicable project and upstream repository licenses before redistribution or reuse.

## Changelog

| Version | Date | Changes |
|---|---|---|
| 0.1.0 | 2026-11-27 | Initial README, document index, consultation workflow, source authority and maintenance guidance. |
