---
title: "Ansible playbooks by Robert de Bock: concepts, facts, processes and principles"
version: 0.1.0
date: 2026-11-23
status: draft
subject: https://github.com/robertdebock/ansible-playbook-cloudtop
---

# Ansible playbooks by Robert de Bock: concepts, facts, processes and principles

## Overview

Robert de Bock publishes a large set of single-purpose Ansible roles under the `robertdebock` namespace, and a smaller set of `ansible-playbook-*` repositories that compose those roles into working systems. This document uses `ansible-playbook-cloudtop` as the reference example <a id="cite-debock-2022a"></a>([de Bock, 2022a](#ref-debock-2022a)) and compares it with five sibling repositories to separate the recurring pattern from one-off details. All findings come from reading the repositories as cloned on 2026-11-23.

## Concepts

### Roles are the unit of reuse, playbooks are compositions

Each role lives in its own repository (`ansible-role-<name>`) and is published to Ansible Galaxy as `robertdebock.<name>`. The roles are also bundled as the `robertdebock.roles` collection <a id="cite-ecosystems-2025"></a>([Ecosyste.ms, n.d.](#ref-ecosystems-2025)). A playbook repository contains almost no task logic of its own. It is a list of roles in order, plus the variables that configure them.

### Provision-then-configure in one entry point

The cloudtop playbook has two plays. The first runs on `localhost` and calls Terraform through the `terraform` module, then registers the resulting hostname with `add_host` and waits for port 22. The second play runs the roles against the freshly created host. The inventory therefore exists only in memory for the duration of the run, and there is no static inventory file to maintain. The `ansible-playbook-terraform` README describes this as an experiment in letting Ansible call Terraform, store the hosts in an in-memory inventory, and then configure them <a id="cite-debock-2021"></a>([de Bock, 2021](#ref-debock-2021)).

### One variable file per role

Variables are split by role, not by topic: `group_vars/all/firewall.yml` configures the `firewall` role, `group_vars/all/users.yml` configures `users`, and so on. Each file holds only that role's prefixed variables (`firewall_*`, `users_*`). Finding where a role is configured is a matter of looking for a file with the role's name.

### Host variables for distribution differences

Where distributions differ, the difference sits in `host_vars/<fqdn>/`. In cloudtop, the only host-specific file is `software.yml`, because the Chromium package is called `chromium` on Fedora and `chromium-browser` on Ubuntu.

### Groups as architecture

Multi-node playbooks (haproxy, zabbix, vault) map each tier to an inventory group (`frontends`, `backends`, `zabbix_web`, `mysql_server`, `vault_a`, and so on). Each tier gets its own play and its own `group_vars/<group>/` directory, and the README carries a small ASCII diagram of the tiers.

### Numbered playbooks as a runbook

`ansible-playbook-vault` replaces the single `playbook.yml` with numbered, executable files (`1_install_vault.yml`, `2_backup_vault.yml`, `3_upgrade_vault.yml`, `4_setup_dr.yml`, and so on, with `9_*` for resets). The file names encode the order of a procedure, so the repository doubles as an operations runbook.

## Facts

### The playbook repositories

The GitHub search API returned 13 repositories named `ansible-playbook-*` under `robertdebock` on 2026-11-23. Dates are the last push.

| Repository | Description (from GitHub) | Last push |
|---|---|---|
| ansible-playbook-cve-2024-3094 | A small repo with a single playbook. | 2024-04-05 |
| ansible-playbook-cloudtop | A cloud desktop. | 2022-10-06 |
| ansible-playbook-dryrun | A repository to try things. | 2022-09-19 |
| ansible-playbook-mylucie | All Ansible code for owncloud.mylucie.com | 2022-05-30 |
| ansible-playbook-zabbix | An Ansible playbook (and Terraform code) to spin up a Zabbix server and agent. | 2022-03-03 |
| ansible-playbook-rancher | Setup rancher in Vagrant. | 2022-01-11 |
| ansible-playbook-elk | An ELK stack. | 2021-10-07 |
| ansible-playbook-haproxy | A test environment for HAProxy using Ansible | 2021-10-05 |
| ansible-playbook-minikube | (none) | 2021-10-05 |
| ansible-playbook-terraform | A demonstration of how Ansible and Terraform can work together. | 2021-10-05 |
| ansible-playbook-consul | (none) | 2021-09-15 |
| ansible-playbook-vault | Playbooks to setup a (development) vault environment. | 2021-08-25 |
| ansible-playbook-vault-dynamic-secrets | Show how dynamic secrets in Vault work. | 2021-05-06 |

None are archived, but apart from the 2024 CVE check, none has been touched since 2022. They are best read as reference designs and demonstrations, not maintained products.

### Cloudtop layout

```text
ansible-playbook-cloudtop/
  README.md
  ansible/
    ansible.cfg
    playbook.yml
    roles/requirements.yml
    group_vars/all/<role>.yml      (16 files)
    host_vars/<fqdn>/software.yml  (Fedora and Ubuntu variants)
  terraform/
    main.tf  outputs.tf  providers.tf  variables.tf  versions.tf
    terraform.tfvars
    volume/                        (separate DigitalOcean volume)
  ssh_keys/                        (git-ignored except *.pub)
```

### Cloudtop infrastructure

The Terraform code creates a DigitalOcean project, an SSH key from `../ssh_keys/id_rsa.pub`, one droplet, a cloud firewall and an AWS Route53 `A` record with a TTL of 300. The firewall allows inbound TCP 22 (SSH), TCP 3389 (RDP) and ICMP from anywhere, and all outbound traffic. The committed `terraform.tfvars` selects `fedora-35-x64` on `s-2vcpu-4gb-amd` in `fra1`. The only output, `cloudtop_hostnames`, is the Route53 FQDN, which the playbook feeds to `add_host`. The README lists the credentials needed: `TF_VAR_do_token` for DigitalOcean and `AWS_ACCESS_KEY_ID` plus `AWS_SECRET_ACCESS_KEY` for Route53, and notes that Ansible connects as `root` with the generated key <a id="cite-debock-2022b"></a>([de Bock, 2022b](#ref-debock-2022b)).

### Cloudtop configuration

The second play applies 27 roles in this order: bootstrap, epel, update, grub, locale, buildtools, python_pip, digitalocean_agent, sysstat, auto_update, cron, ntp, openssh, fail2ban, firewall, postfix, users, docker, libvirt, git, gitlab_runner, ansible, molecule, software, hashicorp, gnome, xrdp. The order reads as a layering: make the host manageable, update and tune the base OS, harden access, add people, add developer tooling, and finally add the desktop and remote access. The play uses `become: yes`, `gather_facts: yes` and `strategy: free`, so each host proceeds at its own pace.

`ansible.cfg` sets `roles_path: roles`, disables retry files and host key checking, enables pipelining, uses the YAML stdout callback and runs 10 forks.

### Drift within cloudtop

The repository is not fully self-consistent, which is worth knowing before copying it:

- `roles/requirements.yml` lists 31 roles, but the playbook applies 27. `lvm`, `filesystem` and `mount` have variable files (a `data` volume group mounted on `/home`) yet are not in the play, and `ansible_lint` is downloaded but unused.
- The README's role table mentions `atom` and the Zabbix roles, which the playbook no longer applies, although `group_vars/all/zabbix_agent.yml` remains.
- `versions.tf` pins the `digitalocean` (2.16.0) and `cloudflare` (3.4.0) providers, while `main.tf` uses AWS Route53 resources and declares no `aws` provider requirement.
- `group_vars/all/users.yml` and `git.yml` contain the author's own user name, public key, password hash and e-mail address. They must be replaced, not merely edited, before reuse.
- Fedora 35, the committed image, has been end of life since December 2022.

### Variations across siblings

| Repository | Infrastructure | Inventory | Distinctive feature |
|---|---|---|---|
| cloudtop | Terraform (DigitalOcean, Route53) | in-memory via `add_host` | `ansible/` and `terraform/` side by side, destroy via variable |
| terraform | Terraform | static `inventory/hosts` with `development` and `production` groups, both `localhost` | group variable `amount` passed as `TF_VAR_amount` |
| zabbix | Terraform | in-memory, three groups | separate `update.yml` playbook for patching |
| vault | Terraform via `0_terraform.yml` | in-memory, several groups | numbered runbook playbooks, `.ansible-lint` |
| haproxy | Vagrant with libvirt | Vagrant-generated groups | `dummy.yml` provisioner so Vagrant only builds machines |
| cve-2024-3094 | none | static one-line `inventory` | one role, one play, `ansible.cfg` points at the inventory |

### Version currency

The playbooks predate several ansible-core changes. The vault playbook uses the bare `include:` keyword, and <a id="cite-ansible-2024"></a>the Ansible documentation states that this module was removed and that `include_tasks` or `import_tasks` replace it ([Ansible Project, n.d.-a](#ref-ansible-2024)); the removal landed in ansible-core 2.16. The `terraform` module is called by its short name, but it lives in the `community.general` collection and is not included in ansible-core <a id="cite-ansible-terraform"></a>([Ansible Project, n.d.-b](#ref-ansible-terraform)). Role references use the standalone Galaxy names (`robertdebock.bootstrap`), not collection-qualified names.

## Processes

### Running cloudtop as published

1. Generate a key pair at the repository root: `mkdir ssh_keys && ssh-keygen -f ssh_keys/id_rsa`.
2. Export `TF_VAR_do_token`, `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY`.
3. Edit `terraform/terraform.tfvars` (project name, domain, region, size, image) and replace `ansible/group_vars/all/users.yml` and `git.yml` with your own users and repositories.
4. Initialise Terraform: `cd terraform && terraform init && cd ..`.
5. Install the roles: `cd ansible && ansible-galaxy install -r roles/requirements.yml`.
6. Run the playbook, which is executable through its shebang: `./playbook.yml`.
7. Connect with an RDP client to the Route53 name on port 3389, as the user defined in `users.yml`.

### Destroying it

The first play passes `state: "{{ terraform_state | default('present') }}"` to Terraform, so `ansible-playbook playbook.yml -e terraform_state=absent` destroys the infrastructure from the same entry point. Because the second play then has a host that no longer exists, running `terraform destroy` inside `terraform/` is the cleaner alternative, and it is what the sibling READMEs document.

### Building a new playbook in this style

1. Draw the tiers as ASCII boxes in the README, one box per inventory group.
2. Write the Terraform (or Vagrantfile) so that each tier is an output list.
3. In the first play, run Terraform, `add_host` each output into its group, and `wait_for` SSH.
4. Add one play per tier, starting with a shared play on `all` for the base roles.
5. For every role used, add `group_vars/<group>/<role>.yml` containing only that role's variables.
6. List every role in `roles/requirements.yml`, git-ignore `roles/*` except that file, and git-ignore private keys.
7. Put distribution-specific values in `host_vars/<fqdn>/`.
8. For procedures with several steps (upgrade, backup, failover), split them into numbered playbooks.

### Modernising a copy for current ansible-core

1. Use fully qualified names: `community.general.terraform`, `ansible.builtin.add_host`, `ansible.builtin.wait_for`.
2. Replace `include:` with `ansible.builtin.include_tasks` or `ansible.builtin.import_tasks`.
3. Add `community.general` under `collections:` in `requirements.yml`, and consider switching roles to the `robertdebock.roles` collection.
4. Replace `yes` and `no` with `true` and `false` so `ansible-lint` passes its truthy rule.
5. Run `ansible-lint` and `ansible-playbook --syntax-check` before the first real run.
6. Pin provider versions that match the resources actually used, and remove unused ones.

## Principles

### Keep playbooks thin

The playbook says what goes where; roles say how. Almost every behaviour change in these repositories is made by editing a variable file, not a task.

### Test the parts, not the composition

The roles carry their own Molecule tests and CI badges, which the playbook READMEs reproduce as a status table. The playbook repositories have no tests of their own. Confidence comes from tested roles plus a disposable environment to try the composition in.

### Treat environments as disposable

Each repository creates its machines, configures them and can tear them down. Nothing assumes a long-lived, hand-maintained host, which makes the designs suitable for demonstrations, labs and rebuild-on-failure services.

### One entry point

A single command (`./playbook.yml`) takes an empty cloud account to a configured system. The README, the shebang and the in-memory inventory all serve that goal.

### Name things after what they configure

Variable files carry role names, groups carry tier names, numbered playbooks carry step names. The structure can be navigated without documentation.

### Keep secrets and downloads out of git

Fetched roles and private keys are ignored, and credentials come from environment variables. Cloudtop's committed password hash is the exception that shows why the rule matters.

## Considerations for reuse

The pattern is provider-neutral in principle, since only the Terraform directory names DigitalOcean and Route53. Swapping in another provider, an Incus or libvirt backend, or a static inventory for bare metal leaves the Ansible side unchanged as long as the first play still registers hosts into the expected groups. The main costs of adopting it as-is are the drift listed above, dependence on dozens of small external roles maintained by one person, and the update work needed for current ansible-core.

## References

<a id="ref-ansible-2024"></a>
Ansible Project. (n.d.-a). *include module*. Ansible Documentation. Retrieved November 23, 2026, from https://docs.ansible.com/projects/ansible/latest/collections/ansible/builtin/include_module.html
[Return to citation](#cite-ansible-2024)

<a id="ref-ansible-terraform"></a>
Ansible Project. (n.d.-b). *community.general.terraform module: Manages a Terraform deployment (and plans)*. Ansible Documentation. Retrieved November 23, 2026, from https://docs.ansible.com/projects/ansible/latest/collections/community/general/terraform_module.html
[Return to citation](#cite-ansible-terraform)

<a id="ref-debock-2021"></a>
de Bock, R. (2021). *ansible-playbook-terraform* [Computer software]. GitHub. https://github.com/robertdebock/ansible-playbook-terraform
[Return to citation](#cite-debock-2021)

<a id="ref-debock-2022a"></a>
de Bock, R. (2022a). *ansible-playbook-cloudtop* [Computer software]. GitHub. https://github.com/robertdebock/ansible-playbook-cloudtop
[Return to citation](#cite-debock-2022a)

<a id="ref-debock-2022b"></a>
de Bock, R. (2022b). *ansible-playbook-cloudtop: README* [Computer software documentation]. GitHub. https://github.com/robertdebock/ansible-playbook-cloudtop/blob/master/README.md
[Return to citation](#cite-debock-2022b)

<a id="ref-ecosystems-2025"></a>
Ecosyste.ms. (n.d.). *robertdebock/ansible-collection-roles*. Retrieved November 23, 2026, from https://awesome.ecosyste.ms/projects/github.com%2Frobertdebock%2Fansible-collection-roles
[Return to citation](#cite-ecosystems-2025)

Sibling repositories consulted without in-text citation: `ansible-playbook-vault`, `ansible-playbook-zabbix`, `ansible-playbook-haproxy` and `ansible-playbook-cve-2024-3094`, all at https://github.com/robertdebock.
