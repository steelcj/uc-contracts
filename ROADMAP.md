# uc-contracts ROADMAP.md

## Node onboarding pipeline

### Sort uc-controller node stages

`uc-controller-node-stages-v0.1.0.md` holds the raw node contract's clauses unchanged. It still calls itself "this contract", its Stages table includes Egress, which is uc-node's side, and its changelog mixes its own 0.1.0 with the contract's history. Move the clauses that describe the SSH channel, RN-ACC-01, RN-ACC-02, RN-ACC-04 to RN-ACC-06, RN-SSH-01 to RN-SSH-03 and the host keys, into uc-node SSH Communications Interface, and keep the clauses uc-controller checks or enforces at its own stages. Put the contract's history under a subheading of its own.

### The confirmation's contract field

Every confirmation carries `contract: "0.3.1"`, uc-node writes it, and uc-controller's checker accepts only `0.3.0` and `0.3.1`. The documents that replaced the contract are versioned from 0.1.0. Decide what the field names from now on, and change uc-node, the checker and its fixtures together.

### An Incus communications interface

uc-node SSH Communications Interface covers SSH only. Write the Incus one: the instance needs only the Incus agent, and the controller reaches it as root through the Incus API.

### Retire OE-ACC-03

The onboarding egress contract's OE-ACC-03 gives `initial` a password unique to the node, not yet delivered. Normalize removes `initial` soon after onboarding, so retire the clause: onboarding keeps the batch password, and the become password in What normalization receives is the batch password until normalize switches to the automation user.

### Scope PA-ESC-01 to servers

PA-ESC-01, no `NOPASSWD`, is server hardening. Linux Mint ships command-scoped `NOPASSWD` rules its own tools need. Scope the clause to servers, record command-scoped package rules on desktops as a deviation from the authorities if they are allowed there, and point to uc-controller's specialize layer, which applies it.

### Rename 1-raw-node-egress

Neither document in `en/docs/node-onboarding-pipeline/` is about egress any more, and the folder holds only the raw node contract's retirement note. Rename or remove it when the design documents that link to the contract are next revised.
