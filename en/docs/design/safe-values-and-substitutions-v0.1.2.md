---
title: "Safe Values and Substitutions"
description: "The public register of safe values that may appear in any public document, and the private substitution map that pairs each real value with its safe substitute and a description, for examples and for statements of fact."
version: 0.1.2
status: provisional
date: 2026-11-26
language: en-CA
---

# Safe Values and Substitutions

## Abstract

Public documents use safe values wherever a real one would appear. This document holds the two lists that make that work. The safe values register is public: it lists every value that is fine in a public document, as a table for people and as a file for the check before a commit. The substitution map is private: it pairs each real value with the safe value that replaces it in an example, and with a description that replaces it in a sentence that states a fact. The map's format is described here with placeholders, while the real map lives outside every repository. Both lists belong to the approach in the documents and secrets strategy <a id="cite-steel-strategy"></a>([Steel, 2026](#ref-steel-strategy)), and like it they are provisional, to try and adjust. This document holds no secret and no real value.

## Sources and acknowledgements

The safe domains, address blocks and prefix are reserved for documentation by the IETF <a id="cite-rfc2606"></a>([Eastlake & Panitz, 1999](#ref-rfc2606)), <a id="cite-rfc5737"></a>([Arkko et al., 2010](#ref-rfc5737)), <a id="cite-rfc3849"></a>([Huston et al., 2004](#ref-rfc3849)). The safe MAC addresses follow the local bit described in RFC 7042 <a id="cite-rfc7042"></a>([Eastlake & Abley, 2013](#ref-rfc7042)). The split between examples and facts came from cleaning uc-controller before recreating its repository, where a blind replacement made true sentences about real batches false.

## Contents

- [The safe values register](#the-safe-values-register)
- [The substitution map](#the-substitution-map)
- [Open questions](#open-questions)
- [References](#references)
- [Changelog](#changelog)

## The safe values register

Every public document uses these values in place of real ones. One register, used everywhere, makes examples recognisable at a glance, and tells the check before a commit which values are fine to include. The register is public: it holds only safe values.

| Detail | Safe values | Why these |
| --- | --- | --- |
| Domain | `example.org`, `example.net`, `example.com` | Reserved for documentation <a id="cite-rfc2606-2"></a>([Eastlake & Panitz, 1999](#ref-rfc2606)) |
| Host name | `deb13-vt-0001`, `raw.example.org`, `dev.example.org` | Follow the real naming rules, with numbers no real node is given |
| IPv4 address | `192.0.2.0/24`, `198.51.100.0/24`, `203.0.113.0/24` | Reserved for documentation <a id="cite-rfc5737-2"></a>([Arkko et al., 2010](#ref-rfc5737)) |
| IPv6 address | `2001:db8::/32` | Reserved for documentation <a id="cite-rfc3849-2"></a>([Huston et al., 2004](#ref-rfc3849)) |
| MAC address | `02:00:00:ab:00:01` and up | The local bit is set, so the address belongs to no manufacturer. The `ab` keeps letters in the address, so tests of case normalization stay meaningful, and the last part matches the host number <a id="cite-rfc7042-2"></a>([Eastlake & Abley, 2013](#ref-rfc7042)) |
| Machine ID | `1970010100000000000000000000ab01` and up, shortened in prose as `19700101...` | 32 hexadecimal digits, as in `/etc/machine-id`. It starts with the epoch date, like the batch names, and ends with the host number |
| Host key fingerprint | `SHA256:EXAMPLEexampleEXAMPLEexampleEXAMPLEexample0` and up, numbered by the last character, one value per key | A SHA256 fingerprint is 43 characters after `SHA256:`, as `ssh-keygen -l` prints it, and admission refuses any other length. These have that form, and are plainly not a real key |
| Batch name | `raw-1970-01-01-01` and up | Follows `raw-YYYY-MM-DD-NN`, on the Unix epoch, a date no real batch can have |
| Person | `operator`, or a role name | Says what the person does, not who they are |
| Workstation account | `operator` | The same, for the account that runs the controllers |
| Home directory | `/home/operator` | Follows from the account |
| Operator's machine | `workstation`, as in `operator@workstation` | Says what the machine is, not what it is called |
| Client | `example-org`, `example-net` | Follow the domains above |
| Incus bridge address | `10.0.0.21` and up within `10.0.0.0/24`, each host keeping its last number, with `10.0.0.1` as the Incus host's side of the bridge | A private range, as a real bridge uses, and plainly not anyone's real bridge. Not a documentation range, so the register file lists it under `private_ranges_allowed` |
| SSH key file | `example-org-raw-initial-id_ed25519` | Follows the real naming, `<prefix>-raw-initial-id_ed25519`, where the prefix is the project's or client's name, here the safe client name. The real path lives in the client inventory, as `onboard_ssh_private_key_file` |

A test that needs a value of a given form, such as a batch name with a short password, takes the next number in the register and says in a comment what it stands for.

### The register as a file

The check before a commit, described in the documents and secrets strategy, reads the register as data, so it lives as a file beside the check script, as well as in the table above. The file and the table hold the same values, and a change to one is made to the other in the same commit.

```yaml
# safe-values.yml: values that are fine in any public document.
# Public. Holds no real value.
domains: [example.org, example.net, example.com]
hosts:
  - pattern: '^deb13-vt-0\d{3}$'
  - pattern: '^(raw|dev|stage|prod)\.example\.(org|net|com)$'
  - pattern: '^workstation$'
ipv4: [192.0.2.0/24, 198.51.100.0/24, 203.0.113.0/24]
ipv6: [2001:db8::/32]
mac:
  - pattern: '^02:00:00:ab:00:[0-9a-f]{2}$'
machine_id:
  - pattern: '^19700101[0-9a-f]{24}$'
fingerprint:
  - pattern: '^SHA256:EXAMPLEexampleEXAMPLEexampleEXAMPLEexample[0-9]$'
batch:
  - pattern: '^raw-1970-01-01-\d{2}$'
account: [operator]
home: [/home/operator]
client: [example-org, example-net]
key_file:
  - pattern: '^example-(org|net)-raw-initial-id_ed25519(\.pub)?$'
# Addresses used on purpose that are not documentation ranges,
# such as a private range in a firewall example, and the Incus
# bridge examples, 10.0.0.1 and 10.0.0.21 and up.
private_ranges_allowed: [10.0.0.0/24]
```

## The substitution map

The substitution map pairs each real value with its safe substitute. Its left column is real data, so the map is private: it lives outside every repository, for example at `~/.secrets/uc/en/docs/substitutions.yml`, mode `0600`, in directories of mode `0700`, and is never pasted into a chat or a session. That place is interim. It sits under `~/.secrets/`, which no session reads, and outside `~/.secrets/uc/fleet/` and `~/.secrets/uc/build/`, so neither controller's `uc_secret` reaches it.

Each entry has three parts: the real value, the safe value that replaces it in an example, and a description that replaces it in a sentence that states a fact.

```yaml
# ~/.secrets/uc/en/docs/substitutions.yml: real values and what replaces them.
# Private, mode 0600. Never in a repository, a chat or a session.
# The values below are placeholders; the real file holds real ones.
- real: "<the operator's real home directory>"
  safe: /home/operator
  describe: the operator's home directory
- real: "<the admitted dev host's real name>"
  safe: deb13-vt-0001
  describe: the admitted dev host
- real: "<that host's real address>"
  safe: 203.0.113.10
  describe: an address on the operator's LAN
- real: "<the admitted host's real batch>"
  safe: raw-1970-01-01-01
  describe: the admitted host's batch
```

### Example or fact

The two replacements serve different sentences, and the difference matters:

- An example uses `safe`: "Run `ls -l /home/operator/.secrets/uc/fleet/batches/raw-1970-01-01-01.yml`."
- A sentence that states something true about a real thing uses `describe`: "The passwords of the admitted host's batch and the manual batch were in the public history, and are changed."

Giving a fact a safe value makes it false, because no batch `raw-1970-01-01-01` was ever committed. A blind search and replace cannot tell the two apart, so a person or a session reads each match and chooses.

### What the map drives

- The check before a commit: every `real` value in the map is refused. The map replaces a separate deny-list.
- A filter, `uc-substitute`, that reads text and writes it with every `real` value replaced by its `safe` one. Real output passed through it, as in `some-command | uc-substitute`, can be shown in a record as an example.
- The cleaning of a repository before it is recreated, with each match reviewed as an example or a fact.

### Keeping the map current

An entry is added whenever a new real value appears: a node is admitted, a batch is made, a client is added. A script can propose entries from the client repositories, for the operator to accept. The map is longest match first, so a real home directory is replaced before any shorter real value inside it.

## Open questions

- Where both lists live: sat-doc-automa, with the other document conventions, or uc-contracts. The register file sits beside the check script either way.
- A value can be private in one place and public by design in another, such as an account name that is both the operator's workstation account and a documented account on nodes. The map then needs context, matching a full path rather than a bare name, and the check must not refuse the public use.
- Whether client names and domains go in the map when a client is public about its own domain.
- Whether `uc-substitute` proposes descriptions for whole sentences, or leaves every fact to a person.

## References

<a id="ref-rfc5737"></a>Arkko, J., Cotton, M., & Vegoda, L. (2010). *IPv4 address blocks reserved for documentation* (RFC 5737). Internet Engineering Task Force. https://www.rfc-editor.org/rfc/rfc5737
[Return to citation](#cite-rfc5737)

<a id="ref-rfc7042"></a>Eastlake, D., 3rd, & Abley, J. (2013). *IANA considerations and IETF protocol and documentation usage for IEEE 802 parameters* (RFC 7042). Internet Engineering Task Force. https://www.rfc-editor.org/rfc/rfc7042
[Return to citation](#cite-rfc7042)

<a id="ref-rfc2606"></a>Eastlake, D., 3rd, & Panitz, A. (1999). *Reserved top level DNS names* (RFC 2606). Internet Engineering Task Force. https://www.rfc-editor.org/rfc/rfc2606
[Return to citation](#cite-rfc2606)

<a id="ref-rfc3849"></a>Huston, G., Lord, A., & Smith, P. (2004). *IPv6 address prefix reserved for documentation* (RFC 3849). Internet Engineering Task Force. https://www.rfc-editor.org/rfc/rfc3849
[Return to citation](#cite-rfc3849)

<a id="ref-steel-strategy"></a>Steel, C. (2026). *Documents and secrets: A rough strategy* (Version 0.1.2) [Provisional].
[Return to citation](#cite-steel-strategy)

## Changelog

| Version | Date | Change |
| --- | --- | --- |
| 0.1.2 | 2026-11-26 | Four changes. Host key fingerprints are `SHA256:EXAMPLEexampleEXAMPLEexampleEXAMPLEexample0` and up, numbered by the last character, one value per key, with the pattern `^SHA256:EXAMPLEexampleEXAMPLEexampleEXAMPLEexample[0-9]$`; the earlier example had 46 characters after `SHA256:`, where a SHA256 fingerprint has 43 and admission refuses any other length. The operator's machine added, as `workstation`, and in the hosts of the register file. The SSH key file's rule is `<prefix>-raw-initial-id_ed25519`, the prefix being the project's or client's name. Incus bridge addresses added, `10.0.0.21` and up within `10.0.0.0/24` with `10.0.0.1` as the Incus host's side, covered by `private_ranges_allowed` |
| 0.1.1 | 2026-11-26 | The register follows the values already used in uc-controller: MAC addresses `02:00:00:ab:00:NN` and machine IDs starting `19700101`, replacing the earlier forms. SSH key file names added, as `example-org-raw-initial-id_ed25519`, since a key file named after a client is private |
| 0.1.0 | 2026-11-26 | First version, moved out of the documents and secrets strategy: the safe values register as a table and a file, with account, home directory and client added, and the private substitution map, with a safe value and a description for each real value, examples and facts told apart, what the map drives, and how it is kept current. The map's interim place is `~/.secrets/uc/en/docs/substitutions.yml` |
