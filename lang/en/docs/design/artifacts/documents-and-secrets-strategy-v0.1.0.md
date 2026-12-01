---
title: "Documents and Secrets: A Rough Strategy"
description: "A first approach to keeping secrets and private details out of public documents: three kinds of content and where each lives, one register of example values, writing records from real runs, instructions for Claude Code sessions, checks before a commit, and what to do when something slips through."
version: 0.1.0
status: provisional
date: 2026-11-26
language: en-CA
---

# Documents and Secrets: A Rough Strategy

## Abstract

Public repositories hold guides, design documents, session records and test fixtures, many of them written from real runs. A real run shows real values, and a record written faithfully from it carries them into a public repository unless something stops it. This document sketches an approach to try. It sorts what a document might hold into three kinds, secret, private and public, and says where each may live. It sets one register of example values for every kind of private detail, so that every document uses the same ones. It asks that records be written from real runs with those values, and that real evidence stay in the client's private repository. Finally, it adds a check before each commit, against a list of real values kept outside the public repositories. Like every design document here, it is a guide to try and adjust, not a settled rule. This document holds no secret and no real value.

## Sources and acknowledgements

The example values are reserved for documentation by the IETF: domain names <a id="cite-rfc2606"></a>([Eastlake & Panitz, 1999](#ref-rfc2606)), IPv4 address blocks <a id="cite-rfc5737"></a>([Arkko et al., 2010](#ref-rfc5737)) and an IPv6 prefix <a id="cite-rfc3849"></a>([Huston et al., 2004](#ref-rfc3849)). The private address ranges the check warns about are those of RFC 1918 <a id="cite-rfc1918"></a>([Rekhter et al., 1996](#ref-rfc1918)). The rule for the example MAC addresses follows the local bit described in RFC 7042 <a id="cite-rfc7042"></a>([Eastlake & Abley, 2013](#ref-rfc7042)).

The approach grew out of the inventory split in uc-controller. That split moved secrets behind one lookup and client data into one private repository per client, and then a search of the tree before recreating the repository found real host names, addresses and batch names in guides, design documents and fixtures.

## Contents

- [Scope](#scope)
- [Three kinds of content](#three-kinds-of-content)
- [The register of example values](#the-register-of-example-values)
- [Writing from real runs](#writing-from-real-runs)
- [Instructions for Claude Code sessions](#instructions-for-claude-code-sessions)
- [Checks before a commit](#checks-before-a-commit)
- [When something slips through](#when-something-slips-through)
- [What trying it should show](#what-trying-it-should-show)
- [Open questions](#open-questions)
- [References](#references)
- [Changelog](#changelog)

## Scope

The approach covers everything that ends up in a public repository, or in a place that may become public:

- guides, design documents and contracts
- session records and their artifacts
- test fixtures, examples and templates
- code comments and default values
- `CHANGELOG.md`, `ROADMAP.md` and commit messages
- issues and pull request descriptions
- what is pasted into a chat with Claude or a Claude Code session

It applies to the uc repositories first, uc-node, uc-controller and uc-contracts, and to any other public repository that is written from real runs.

## Three kinds of content

| Kind | Examples | May live in |
| --- | --- | --- |
| Secret | Passwords, password hashes, private keys, key passphrases, ciphertext, tokens, unseal keys | `~/.secrets/`, the password manager, and later OpenBao. Never in a document, a repository, a commit message or a chat |
| Private | Real host names, addresses, MAC addresses, machine IDs, host key fingerprints, batch names, client names and domains, people's names, site layouts | The client's private repository, and private records within it |
| Public | Code, defaults that describe no site, designs, guides, and records written with example values | Public repositories |

### Why private is its own kind

Nothing in the private kind is secret. A host key fingerprint is published on purpose, and a batch name opens nothing. That is why it keeps slipping through: no check refuses it, and it reads as harmless. Together, though, private details describe a client's network, its nodes and when they were built, and the project's promise is that a public repository holds no client data. So private details get the same rule as secrets on where they may live, with a lighter response when one slips through.

### Combinations

Two public details can add up to a private one, and one detail can stand in for a secret. Some cases to watch:

- The size of a secret file, or a password's length, given beside the command that measured it.
- An address and a time together, which date a build.
- A real output pasted as an example, even with its values cut short.

When in doubt, a value is private.

### Site defaults in code

A default value in code that describes one site, such as a subnet to scan, is private content in the wrong place. It moves to the client inventory, with no default in code.

## The register of example values

Every public document uses these values in place of real ones. One register, used everywhere, makes examples recognisable at a glance and lets a check tell them apart from real values.

| Detail | Example values | Why these |
| --- | --- | --- |
| Domain | `example.org`, `example.net`, `example.com` | Reserved for documentation <a id="cite-rfc2606-2"></a>([Eastlake & Panitz, 1999](#ref-rfc2606)) |
| Host name | `deb13-vt-0001`, `raw.example.org`, `dev.example.org` | Follow the real naming rules, with numbers no real node is given |
| IPv4 address | `192.0.2.0/24`, `198.51.100.0/24`, `203.0.113.0/24` | Reserved for documentation <a id="cite-rfc5737-2"></a>([Arkko et al., 2010](#ref-rfc5737)) |
| IPv6 address | `2001:db8::/32` | Reserved for documentation <a id="cite-rfc3849-2"></a>([Huston et al., 2004](#ref-rfc3849)) |
| MAC address | `02:00:00:00:00:01` and up | The local bit is set, so the address belongs to no manufacturer <a id="cite-rfc7042-2"></a>([Eastlake & Abley, 2013](#ref-rfc7042)) |
| Machine ID | `00000000000000000000000000000001` and up | Has the right length and form, and no installation has it |
| Host key fingerprint | `SHA256:EXAMPLEexampleEXAMPLEexampleEXAMPLEexample0001` | Has the right form, and is plainly not a real key |
| Batch name | `raw-1970-01-01-01` and up | Follows `raw-YYYY-MM-DD-NN`, on the Unix epoch, a date no real batch can have |
| Person | `operator`, or a role name | Says what the person does, not who they are |

A test that needs a value of a given form, such as a batch name with a short password, takes the next number in the register and says in a comment what it stands for.

## Writing from real runs

The leak happens when a record is written. A real run prints real values, and a careful writer copies them. The approach asks for four habits.

### Commands, not real output

A guide shows the command, and shows output only as an example, made of register values and marked as an example. Real output stays in the terminal.

### Substitute while writing

A session record or a design document written from a real run uses register values from the start, rather than being cleaned afterwards. When the real value matters, the record says what kind of value it was and what was true of it, such as "the admitted host's batch" or "an address on the operator's LAN".

### Keep real evidence private

When a run's real output is worth keeping, such as a verification run or a real confirmation, it goes into a `records/` folder in the client's private repository. The public record names that the evidence exists and where, in general terms, without quoting it.

### Fixtures from real runs

A fixture that reproduces a real case keeps its shape and its failures, and takes register values for everything else. A comment says it reproduces a real case.

## Instructions for Claude Code sessions

Claude Code sees real values in shell output and writes records from them, so the rule goes where every session reads it, in each public repository's `CLAUDE.md`:

```text
Documents, records, fixtures, comments and commit messages in this repository use only the example values in the register (en/docs/design/documents-and-secrets-strategy). Never copy a real host name, address, MAC address, machine ID, fingerprint, batch name, client name or domain from command output into a committed file. Show commands, and show output only as a marked example made of register values. Never read, print or write a secret. When a real value matters to a record, describe its kind instead, and say that the evidence is kept in the client's private repository.
```

The same rule covers chats. A secret is never pasted into a chat or a session, and a private value is pasted only when the work needs it and nothing of it will be written to a public file.

## Checks before a commit

Habits miss things, so a check runs before each commit, in every public repository. It has three parts.

### Secret shapes

The check refuses anything shaped like a secret: crypt hashes, vault headers and ciphertext, private key blocks, and token formats. uc-controller's client inventory hook already does this for client repositories. The same check moves into the public repositories, and their continuous integration can run it too, since it needs nothing private.

### Known real values

The check refuses any real value on a deny-list kept outside every public repository, for example in `~/.config/uc/denylist.txt`, mode `0600`. A script fills the list from the client repositories: their host names, addresses, MAC addresses, machine IDs, fingerprints, batch names and domains. The hook compares the staged changes and the commit message against the list as fixed strings, and names the file and line without repeating the value. The list is private content itself, so it never enters a repository, and continuous integration cannot run this part.

### Unknown private addresses

The check warns, without refusing, on any address in the RFC 1918 ranges <a id="cite-rfc1918-2"></a>([Rekhter et al., 1996](#ref-rfc1918)), `10.0.0.0/8`, `172.16.0.0/12` and `192.168.0.0/16`, that is not on an allowlist of addresses used on purpose. Firewall examples, for instance, may need a private range. A warning asks for a look, since a real LAN address the deny-list has not seen yet would show up here.

### Where the checks live

The checks are one script, kept in one place and called from each repository's hook, as uc-controller's client inventory hook already calls `check_inventory.py`. Existing scanners may do the secret shapes part well, and are candidates to vet with the Universal Cake metrics before adoption.

## When something slips through

| What | Do this first | Then |
| --- | --- | --- |
| A secret, pushed | Treat it as exposed: change it where it is used, as the guide on secrets committed to a repository says | Remove it from the tree and from history |
| A secret, committed but not pushed | Remove the commit | Change it anyway if it may have been seen elsewhere, such as in a session |
| A private value, pushed | Replace it in the tree with a register value | Add it to the deny-list. History is cleared the next time the repository is recreated, or sooner if the value matters |
| A private value, in a chat or session | Nothing to rotate | Make sure nothing written from that session holds it |

A note of what happened, for the project's records, describes the kind of value and where it was found, and never repeats the value.

## What trying it should show

The approach is worth keeping if, after a few weeks of real work:

- a search of each public repository's tree for the deny-list's values finds nothing
- session records written in that time needed no cleaning before commit
- the hook's refusals and warnings were real finds, rarely false alarms, and did not slow commits noticeably
- the register covered every kind of value that came up, or grew to cover it
- no real evidence that was needed later turned out to be missing from the private records

If any of these fails, the approach changes, not the work.

## Open questions

- Where the register and the classification live: sat-doc-automa, with the other document conventions, or uc-contracts, beside the handoff design. The deny-list check is specific to the uc repositories either way.
- How the deny-list is kept current: rebuilt by the hook on every commit from the client repositories, or by a script run after each admission.
- Whether client names and domains belong in the deny-list, when a client is public about its own domain.
- How `records/` in a client repository is structured, and whether the client sees it.
- Which existing scanner, if any, handles secret shapes better than a script of our own.

## References

<a id="ref-rfc5737"></a>Arkko, J., Cotton, M., & Vegoda, L. (2010). *IPv4 address blocks reserved for documentation* (RFC 5737). Internet Engineering Task Force. https://www.rfc-editor.org/rfc/rfc5737
[Return to citation](#cite-rfc5737)

<a id="ref-rfc7042"></a>Eastlake, D., 3rd, & Abley, J. (2013). *IANA considerations and IETF protocol and documentation usage for IEEE 802 parameters* (RFC 7042). Internet Engineering Task Force. https://www.rfc-editor.org/rfc/rfc7042
[Return to citation](#cite-rfc7042)

<a id="ref-rfc2606"></a>Eastlake, D., 3rd, & Panitz, A. (1999). *Reserved top level DNS names* (RFC 2606). Internet Engineering Task Force. https://www.rfc-editor.org/rfc/rfc2606
[Return to citation](#cite-rfc2606)

<a id="ref-rfc3849"></a>Huston, G., Lord, A., & Smith, P. (2004). *IPv6 address prefix reserved for documentation* (RFC 3849). Internet Engineering Task Force. https://www.rfc-editor.org/rfc/rfc3849
[Return to citation](#cite-rfc3849)

<a id="ref-rfc1918"></a>Rekhter, Y., Moskowitz, B., Karrenberg, D., de Groot, G. J., & Lear, E. (1996). *Address allocation for private internets* (RFC 1918). Internet Engineering Task Force. https://www.rfc-editor.org/rfc/rfc1918
[Return to citation](#cite-rfc1918)

## Changelog

| Version | Date | Change |
| --- | --- | --- |
| 0.1.0 | 2026-11-26 | First rough version: three kinds of content, the register of example values, writing from real runs, the CLAUDE.md rule, checks for secret shapes, known real values and unknown private addresses, what to do when something slips through, and what trying it should show |
