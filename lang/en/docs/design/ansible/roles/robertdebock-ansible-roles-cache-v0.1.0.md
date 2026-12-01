---
name: robertdebock-ansible-roles-cache
org: universal-cake
lang: en
type: reference
version: 0.1.0
date: 2026-11-10
---

# Robert de Bock Ansible Roles, Local Cache

Version: 0.1.0
Status: Draft

A local list of the Ansible roles created and maintained by Robert de Bock, for quick consultation before a new role, playbook or task is written for uc-gradus. Find a candidate here, then open its repository and check whether it can do what is needed.

## How this cache was made

| Item | Value |
|---|---|
| Source | `github.com/robertdebock/ansible-collection-roles`, version 1.8.3, last commit 2025-08-29 |
| Roles listed | 175 |
| Descriptions and platforms | Read from each role's `meta/main.yml` in that collection |
| Repository links | Each of the 175 repositories was confirmed to exist on 2026-11-10 |
| Not covered | Roles he published after the collection's last commit. His GitHub account could not be listed directly from where this cache was built. |

A role's own repository can be newer than the copy in the collection, so always read the repository, not this cache, before deciding.

## Naming

| Thing | Pattern | Example |
|---|---|---|
| Repository | `github.com/robertdebock/ansible-role-<name>` | `github.com/robertdebock/ansible-role-firewall` |
| Role name for `ansible-galaxy` | `robertdebock.<name>` | `robertdebock.firewall` |
| Role name inside the collection | `robertdebock.roles.<name>` | `robertdebock.roles.firewall` |

## Roles by need

A starting point for the needs uc-gradus has met so far. Every name is in the full list below.

| Need | Candidate roles |
|---|---|
| Make a raw node manageable | `bootstrap`, `core_dependencies`, `python_pip` |
| Users, groups and keys | `users` |
| SSH server | `openssh` |
| Firewall | `firewall` |
| Repeated failed logins | `fail2ban` |
| Updates and reboots | `update`, `upgrade`, `auto_update`, `reboot` |
| Umask and limits | `umask`, `ulimit` |
| Kernel and system settings | `sysctl`, `kernel`, `modprobe`, `grub` |
| Files and mounts | `mount`, `mount_options`, `filesystem`, `unowned_files`, `luks`, `lvm`, `swap` |
| Audit, integrity and benchmarks | `auditd`, `aide`, `cis`, `fips` |
| Time, name and locale | `ntp`, `hostname`, `locale`, `dns` |
| Logs | `rsyslog`, `logrotate`, `logwatch` |
| Scheduled jobs | `cron`, `at` |
| Certificates | `ca_certificates`, `ca`, `certbot`, `openssl` |
| Web servers | `httpd`, `nginx`, `haproxy` |
| Containers | `podman`, `docker`, `docker_ce`, `docker_compose` |
| Desktop environments | `gnome`, `mate`, `xrdp`, `tigervnc` |
| Developer tools | `git`, `buildtools`, `code`, `npm`, `java`, `cargo`, `molecule`, `vagrant`, `terraform` |
| Backup and restore | `backup`, `restore` |
| Services and software in general | `service`, `software`, `systemd`, `apt_repository`, `alternatives`, `environment` |

## Needs with no role

These names were looked for on 2026-11-10 and no repository exists for them: `caddy`, `incus`, `nftables`, `sshguard`, `cinnamon`, `apparmor`, `sudo`, `timezone`, `unattended_upgrades`. A need in this list may still be met by a role with another name, for example automatic updates by `auto_update`.

## All roles

"Debian" says whether the role's metadata lists Debian as a tested platform.

| Role | Description | Debian | Repository |
|---|---|---|---|
| `aide` | Install and configure aide on your system. | Yes | https://github.com/robertdebock/ansible-role-aide |
| `alternatives` | Set alternatives | Yes | https://github.com/robertdebock/ansible-role-alternatives |
| `apt_autostart` | Enable or disable automatic starting of services upon installation of packages. | Yes | https://github.com/robertdebock/ansible-role-apt_autostart |
| `apt_repository` | Manage apt repositor(y\|ies). | No | https://github.com/robertdebock/ansible-role-apt_repository |
| `artifactory` | Install and configure artifactory on your system. | No | https://github.com/robertdebock/ansible-role-artifactory |
| `at` | Install and configure at on your system. | Yes | https://github.com/robertdebock/ansible-role-at |
| `auditd` | Install and configure auditd on your system. | Yes | https://github.com/robertdebock/ansible-role-auditd |
| `auto_update` | Install and configure automatic package updates on your system. | Yes | https://github.com/robertdebock/ansible-role-auto_update |
| `autofs` | Install and configure autofs on your system. | Yes | https://github.com/robertdebock/ansible-role-autofs |
| `awx_configuration` | Configure AWX. | Yes | https://github.com/robertdebock/ansible-role-awx_configuration |
| `azure_cli` | Install and configure azure_cli on your system. | Yes | https://github.com/robertdebock/ansible-role-azure_cli |
| `backup` | The purpose of this role is to make backups of your system. | Yes | https://github.com/robertdebock/ansible-role-backup |
| `bareos_console` | Install and configure [Bareos](https://www.bareos.com/) Console (bconsole) on your system. | Yes | https://github.com/robertdebock/ansible-role-bareos_console |
| `bareos_dir` | Install and configure [Bareos](https://www.bareos.com/) Director. | Yes | https://github.com/robertdebock/ansible-role-bareos_dir |
| `bareos_fd` | Install and configure [Bareos](https://www.bareos.com/) File Daemon. | Yes | https://github.com/robertdebock/ansible-role-bareos_fd |
| `bareos_repository` | Setup the [Bareos](https://www.bareos.com/) repositories. | Yes | https://github.com/robertdebock/ansible-role-bareos_repository |
| `bareos_sd` | Install and configure [Bareos](https://www.bareos.com/) Storage Daemon. | Yes | https://github.com/robertdebock/ansible-role-bareos_sd |
| `bareos_webui` | Install and configure [Bareos](https://www.bareos.com/) WebUI on your system. | Yes | https://github.com/robertdebock/ansible-role-bareos_webui |
| `bootstrap` | Prepare your system to be managed by Ansible. | Yes | https://github.com/robertdebock/ansible-role-bootstrap |
| `buildtools` | Install buildtools on your system. | Yes | https://github.com/robertdebock/ansible-role-buildtools |
| `ca` | Install and configure a certificate authority on your system. | Yes | https://github.com/robertdebock/ansible-role-ca |
| `ca_certificates` | Install common CA certificates on your system. | Yes | https://github.com/robertdebock/ansible-role-ca_certificates |
| `cargo` | Install cargo on your system. | Yes | https://github.com/robertdebock/ansible-role-cargo |
| `certbot` | Install and configure certbot on your system. | Yes | https://github.com/robertdebock/ansible-role-certbot |
| `cis` | Apply and/or check recommendations from the CIS benchmarks. | No | https://github.com/robertdebock/ansible-role-cis |
| `cisco_anyconnect` | Install and configure Cisco AnyConnect Secure Mobility Client. | Yes | https://github.com/robertdebock/ansible-role-cisco_anyconnect |
| `clamav` | Install and configure clamav on your system. | Yes | https://github.com/robertdebock/ansible-role-clamav |
| `cntlm` | Install and configure cntlm on your system. | Yes | https://github.com/robertdebock/ansible-role-cntlm |
| `code` | Install visual studio code on your system. | Yes | https://github.com/robertdebock/ansible-role-code |
| `collabora_online` | Install and configure Collabora Online CODE on your system. | No | https://github.com/robertdebock/ansible-role-collabora_online |
| `collectd` | Install and configure collectd on your system. | Yes | https://github.com/robertdebock/ansible-role-collectd |
| `common` | The purpose of this role is to configure common things on your system. | Yes | https://github.com/robertdebock/ansible-role-common |
| `consul` | Install and configure consul on your system. | Yes | https://github.com/robertdebock/ansible-role-consul |
| `container_docs` | Change package manager configuration to install docs and manpages. | Yes | https://github.com/robertdebock/ansible-role-container_docs |
| `core_dependencies` | Install dependecies to support the Ansible core modules. | Yes | https://github.com/robertdebock/ansible-role-core_dependencies |
| `cron` | Install cron and scedule jobs on your system. | Yes | https://github.com/robertdebock/ansible-role-cron |
| `cve_2024_3094` | Check xz vulnerability (cve_2024_3094) on your system. | Yes | https://github.com/robertdebock/ansible-role-cve_2024_3094 |
| `debug` | Show variable per host. | Yes | https://github.com/robertdebock/ansible-role-debug |
| `dhcpd` | Install and configure dhcpd on your system. | Yes | https://github.com/robertdebock/ansible-role-dhcpd |
| `digitalocean_agent` | Install digitalocean agent on your system. | Yes | https://github.com/robertdebock/ansible-role-digitalocean_agent |
| `diskspace` | Check diskspace (or inodes) available, fail if too low. | Yes | https://github.com/robertdebock/ansible-role-diskspace |
| `dns` | Install and configure dns on your system. | Yes | https://github.com/robertdebock/ansible-role-dns |
| `dnsmasq` | Install and configure dnsmasq on your system. | Yes | https://github.com/robertdebock/ansible-role-dnsmasq |
| `docker` | Install and configure Docker (non-CE) on your system. | Yes | https://github.com/robertdebock/ansible-role-docker |
| `docker_ce` | Install and configure Docker CE on your system. | Yes | https://github.com/robertdebock/ansible-role-docker_ce |
| `docker_compose` | Install docker_compose. | Yes | https://github.com/robertdebock/ansible-role-docker_compose |
| `dovecot` | Install and configure dovecot on your system. | Yes | https://github.com/robertdebock/ansible-role-dovecot |
| `dryrun` | Try a few things with Ansible. | Yes | https://github.com/robertdebock/ansible-role-dryrun |
| `dsvpn` | Install and configure DSVPN on your system. | Yes | https://github.com/robertdebock/ansible-role-dsvpn |
| `earlyoom` | Install and configure Early Out Of Memory Killer on your system. | Yes | https://github.com/robertdebock/ansible-role-earlyoom |
| `eclipse` | Install eclipse and plugins on your system. | Yes | https://github.com/robertdebock/ansible-role-eclipse |
| `enpass` | Install the Enpass password manager on your system. | Yes | https://github.com/robertdebock/ansible-role-enpass |
| `environment` | Set system-wide variables. | Yes | https://github.com/robertdebock/ansible-role-environment |
| `epel` | Install epel on your system. | No | https://github.com/robertdebock/ansible-role-epel |
| `facts` | Place custom facts for Ansible on a system. | Yes | https://github.com/robertdebock/ansible-role-facts |
| `fail2ban` | Install and configure fail2ban on your system. | Yes | https://github.com/robertdebock/ansible-role-fail2ban |
| `filesystem` | Make filesystems. | Yes | https://github.com/robertdebock/ansible-role-filesystem |
| `fips` | Install and configure fips on your system. | No | https://github.com/robertdebock/ansible-role-fips |
| `firewall` | Manage firewall ports on all (known) Linux operating systems. | Yes | https://github.com/robertdebock/ansible-role-firewall |
| `forensics` | Install and configure forensics on your system. | Yes | https://github.com/robertdebock/ansible-role-forensics |
| `functions` | Try all kinds of functions. | Yes | https://github.com/robertdebock/ansible-role-functions |
| `git` | Install and configure git on your system. | Yes | https://github.com/robertdebock/ansible-role-git |
| `gitea` | Install gitea on your system. | Yes | https://github.com/robertdebock/ansible-role-gitea |
| `gitlab` | Install and configure GitLab on your system. | No | https://github.com/robertdebock/ansible-role-gitlab |
| `gitlab_runner` | Install and configure gitlab-runner on your system. | No | https://github.com/robertdebock/ansible-role-gitlab_runner |
| `glusterfs` | Install and configure glusterfs on your system. | Yes | https://github.com/robertdebock/ansible-role-glusterfs |
| `gnome` | Install Gnome on your system. | Yes | https://github.com/robertdebock/ansible-role-gnome |
| `grub` | Configure grub on your system. | Yes | https://github.com/robertdebock/ansible-role-grub |
| `haproxy` | Install and configure haproxy on your system. | Yes | https://github.com/robertdebock/ansible-role-haproxy |
| `harbor` | Install and configure harbor on your system. | Yes | https://github.com/robertdebock/ansible-role-harbor |
| `hashicorp` | Install HashiCorp products using packages. | Yes | https://github.com/robertdebock/ansible-role-hashicorp |
| `haveged` | Install and configure haveged on your system. | Yes | https://github.com/robertdebock/ansible-role-haveged |
| `hostname` | Install dependencies and configure the hostname on your system. | Yes | https://github.com/robertdebock/ansible-role-hostname |
| `httpd` | Install and configure httpd on your system. | Yes | https://github.com/robertdebock/ansible-role-httpd |
| `investigate` | Install and configure investigation tools on your system. | Yes | https://github.com/robertdebock/ansible-role-investigate |
| `java` | Install and configure java on your system. | Yes | https://github.com/robertdebock/ansible-role-java |
| `jenkins` | Install and configure jenkins on your system. | Yes | https://github.com/robertdebock/ansible-role-jenkins |
| `jitsi` | Install and configure jitsi on your system. | Yes | https://github.com/robertdebock/ansible-role-jitsi |
| `keepalived` | Install and configure keepalived | Yes | https://github.com/robertdebock/ansible-role-keepalived |
| `kernel` | Build and install a kernel | No | https://github.com/robertdebock/ansible-role-kernel |
| `locale` | Configure locale on your system. | Yes | https://github.com/robertdebock/ansible-role-locale |
| `logrotate` | Install and configure logrotate on your system. | Yes | https://github.com/robertdebock/ansible-role-logrotate |
| `logwatch` | Install and configure logwatch on your system. | Yes | https://github.com/robertdebock/ansible-role-logwatch |
| `luks` | Create encrypted devices using luks and open them at boot. | Yes | https://github.com/robertdebock/ansible-role-luks |
| `lvm` | Configure Logical Volumes Management (lvm), group and volumes. | Yes | https://github.com/robertdebock/ansible-role-lvm |
| `maintenance` | Maintain your system by cleaning up. | Yes | https://github.com/robertdebock/ansible-role-maintenance |
| `mate` | Install MATE on your system. | Yes | https://github.com/robertdebock/ansible-role-mate |
| `mediawiki` | Install and configure mediawiki on your system. | Yes | https://github.com/robertdebock/ansible-role-mediawiki |
| `memcached` | Install and configure Memcached on your system. | Yes | https://github.com/robertdebock/ansible-role-memcached |
| `microsoft_repository_keys` | Trust microsofts gpg keys | Yes | https://github.com/robertdebock/ansible-role-microsoft_repository_keys |
| `mitogen` | Install and configure mitogen on your system. | Yes | https://github.com/robertdebock/ansible-role-mitogen |
| `modprobe` | Load modules. | Yes | https://github.com/robertdebock/ansible-role-modprobe |
| `molecule` | Install Molecule on your system. | No | https://github.com/robertdebock/ansible-role-molecule |
| `mongodb` | Install and configure mongodb on your system. | Yes | https://github.com/robertdebock/ansible-role-mongodb |
| `mount` | Configure mounts | Yes | https://github.com/robertdebock/ansible-role-mount |
| `mount_options` | Install and configure mount_options on your system. | Yes | https://github.com/robertdebock/ansible-role-mount_options |
| `mysql` | Install and configure mysql on your system. | Yes | https://github.com/robertdebock/ansible-role-mysql |
| `nextcloud` | Install and configure Nextcloud on your system. | No | https://github.com/robertdebock/ansible-role-nextcloud |
| `nfsserver` | Setup exports on an nfs server | Yes | https://github.com/robertdebock/ansible-role-nfsserver |
| `nginx` | Install and configure nginx on your system. | Yes | https://github.com/robertdebock/ansible-role-nginx |
| `nomad` | Install and configure Nomad. | Yes | https://github.com/robertdebock/ansible-role-nomad |
| `npm` | Install npm on your system. | Yes | https://github.com/robertdebock/ansible-role-npm |
| `ntp` | Install and configure ntp on your system. | Yes | https://github.com/robertdebock/ansible-role-ntp |
| `obsproject` | Install obsproject on your system. | Yes | https://github.com/robertdebock/ansible-role-obsproject |
| `openbao` | Install and configure openbao on your system. | Yes | https://github.com/robertdebock/ansible-role-openbao |
| `openssh` | Install and configure openssh on your system. | Yes | https://github.com/robertdebock/ansible-role-openssh |
| `openssl` | Make openssl certificates. | Yes | https://github.com/robertdebock/ansible-role-openssl |
| `openvpn` | Install and configure openvpn server or client on your system. | Yes | https://github.com/robertdebock/ansible-role-openvpn |
| `oracle_instant_client` | Install oracle_instant_client on your system. | Yes | https://github.com/robertdebock/ansible-role-oracle_instant_client |
| `owncloud` | Install and configure owncloud on your system. | Yes | https://github.com/robertdebock/ansible-role-owncloud |
| `php` | Install and configure php on your system. | Yes | https://github.com/robertdebock/ansible-role-php |
| `php_fpm` | The purpose of this role is to install and configure php_fpm on your system. | Yes | https://github.com/robertdebock/ansible-role-php_fpm |
| `phpmyadmin` | Install and configure phpmyadmin on your system. | Yes | https://github.com/robertdebock/ansible-role-phpmyadmin |
| `podman` | Install and configure Podman on your system. | Yes | https://github.com/robertdebock/ansible-role-podman |
| `postfix` | Install and configure postfix on your system. | Yes | https://github.com/robertdebock/ansible-role-postfix |
| `postgres` | Install and configure postgres on your system. | Yes | https://github.com/robertdebock/ansible-role-postgres |
| `powertop` | Install powertop on your system and optimize at boot. | Yes | https://github.com/robertdebock/ansible-role-powertop |
| `prosody` | Install and configure prosody on your system. | Yes | https://github.com/robertdebock/ansible-role-prosody |
| `python_pip` | Install pythons pip on your system. | Yes | https://github.com/robertdebock/ansible-role-python_pip |
| `reboot` | The purpose of this role is to reboot your system. | Yes | https://github.com/robertdebock/ansible-role-reboot |
| `redis` | Install and configure redis on your system. | Yes | https://github.com/robertdebock/ansible-role-redis |
| `remi` | Install and enable remi yum repositories on your system. | No | https://github.com/robertdebock/ansible-role-remi |
| `restore` | The purpose of this role is to restore objects to your system. | Yes | https://github.com/robertdebock/ansible-role-restore |
| `revealmd` | Install and configure revealmd on your system. | Yes | https://github.com/robertdebock/ansible-role-revealmd |
| `roundcubemail` | Install and configure roundcubemail on your system. | Yes | https://github.com/robertdebock/ansible-role-roundcubemail |
| `rsyslog` | Install and configure rsyslog on your system. | Yes | https://github.com/robertdebock/ansible-role-rsyslog |
| `rundeck` | Install and configure rundeck on your system. | Yes | https://github.com/robertdebock/ansible-role-rundeck |
| `scl` | Install SCL on your system. | Yes | https://github.com/robertdebock/ansible-role-scl |
| `scripts` | Place scripts on your system. | Yes | https://github.com/robertdebock/ansible-role-scripts |
| `selinux` | Install and configure selinux and its required libraries on your system. | Yes | https://github.com/robertdebock/ansible-role-selinux |
| `service` | Add custom services to your Linux system. | Yes | https://github.com/robertdebock/ansible-role-service |
| `snmpd` | Install and configure snmpd on your system. | Yes | https://github.com/robertdebock/ansible-role-snmpd |
| `software` | Install or uninstall software on your system. | Yes | https://github.com/robertdebock/ansible-role-software |
| `sosreport` | Install, run and collect sosreports from your systems. | No | https://github.com/robertdebock/ansible-role-sosreport |
| `spamassassin` | Install and configure spamassassin on your system. | Yes | https://github.com/robertdebock/ansible-role-spamassassin |
| `squid` | Install and configure squid on your system | Yes | https://github.com/robertdebock/ansible-role-squid |
| `storage` | Create partitions, volume groups, volumes, filesystems and mounts | Yes | https://github.com/robertdebock/ansible-role-storage |
| `subversion` | Install subversion and create repositories on your system. | Yes | https://github.com/robertdebock/ansible-role-subversion |
| `swap` | Configure swap files on your system. | Yes | https://github.com/robertdebock/ansible-role-swap |
| `sysctl` | Configure sysctl on your system. | Yes | https://github.com/robertdebock/ansible-role-sysctl |
| `sysstat` | Install, start and enable sysstat on your system. | Yes | https://github.com/robertdebock/ansible-role-sysstat |
| `systemd` | Set default target and configure systemd. | Yes | https://github.com/robertdebock/ansible-role-systemd |
| `tailscale` | Install and configure tailscale on your system. | Yes | https://github.com/robertdebock/ansible-role-tailscale |
| `terraform` | Install and configure terraform on your system. | Yes | https://github.com/robertdebock/ansible-role-terraform |
| `terraform_agent` | Install and configure Terraform Agent (for TFC or TFE) on your system. | Yes | https://github.com/robertdebock/ansible-role-terraform_agent |
| `tfe` | Install and configure tfe on your system. | Yes | https://github.com/robertdebock/ansible-role-tfe |
| `tftpd` | Install and configure tftpd on your system. | Yes | https://github.com/robertdebock/ansible-role-tftpd |
| `tigervnc` | Install and configure tigervnc on your system. | No | https://github.com/robertdebock/ansible-role-tigervnc |
| `tomcat` | Install and configure tomcat on your system. | Yes | https://github.com/robertdebock/ansible-role-tomcat |
| `tune2fs` | tune ext3 and ext4 filesystems using tune2fs. | Yes | https://github.com/robertdebock/ansible-role-tune2fs |
| `types` | Try variables for their type. | Yes | https://github.com/robertdebock/ansible-role-types |
| `ulimit` | Configure ulimit on your system. | Yes | https://github.com/robertdebock/ansible-role-ulimit |
| `umask` | Install and configure umask on your system. | Yes | https://github.com/robertdebock/ansible-role-umask |
| `unowned_files` | Install and configure unowned_files on your system. | Yes | https://github.com/robertdebock/ansible-role-unowned_files |
| `update` | Install updates on your system. | Yes | https://github.com/robertdebock/ansible-role-update |
| `update_pip_packages` | Find and update pip packages. | Yes | https://github.com/robertdebock/ansible-role-update_pip_packages |
| `upgrade` | Upgrade a package only if it is installed otherwise do nothing. | Yes | https://github.com/robertdebock/ansible-role-upgrade |
| `users` | The purpose of this role is to add users and groups on your system. | Yes | https://github.com/robertdebock/ansible-role-users |
| `vagrant` | Install vagrant on your system. | Yes | https://github.com/robertdebock/ansible-role-vagrant |
| `vault` | Install Hashicorp Vault, either a package or a binary. | Yes | https://github.com/robertdebock/ansible-role-vault |
| `vault_agent` | Install and configure HashiCorp Vault Agent on your system. | Yes | https://github.com/robertdebock/ansible-role-vault_agent |
| `vault_auditdevice` | Install and configure vault_auditdevice on your system. | Yes | https://github.com/robertdebock/ansible-role-vault_auditdevice |
| `vault_autosnapshot` | Configure vault_autosnapshot on your system. | Yes | https://github.com/robertdebock/ansible-role-vault_autosnapshot |
| `vault_configuration` | Configure HashiCorp Vault on your system. | Yes | https://github.com/robertdebock/ansible-role-vault_configuration |
| `vault_initialize` | Initialize and unseal HashiCorp Vault. | Yes | https://github.com/robertdebock/ansible-role-vault_initialize |
| `vault_oracle_plugin` | Installs the vault_plugin-database-oracle on your system. | Yes | https://github.com/robertdebock/ansible-role-vault_oracle_plugin |
| `vault_snapshot` | Configure vault_snapshot on Vault. | Yes | https://github.com/robertdebock/ansible-role-vault_snapshot |
| `virtualbox` | Install and configure virtualbox on your system. | Yes | https://github.com/robertdebock/ansible-role-virtualbox |
| `vsftpd` | Install and configure vsftpd on your system. | Yes | https://github.com/robertdebock/ansible-role-vsftpd |
| `xrdp` | Install and configure xrdp on your system. | Yes | https://github.com/robertdebock/ansible-role-xrdp |
| `zabbix_agent` | Install and configure zabbix_agent on your system. | Yes | https://github.com/robertdebock/ansible-role-zabbix_agent |
| `zabbix_proxy` | Install and configure zabbix-proxy on your system. | Yes | https://github.com/robertdebock/ansible-role-zabbix_proxy |
| `zabbix_repository` | Install and configure zabbix_repository on your system. | Yes | https://github.com/robertdebock/ansible-role-zabbix_repository |
| `zabbix_server` | Install and configure zabbix_server on your system. | Yes | https://github.com/robertdebock/ansible-role-zabbix_server |
| `zabbix_web` | Install and configure zabbix_web on your system. | Yes | https://github.com/robertdebock/ansible-role-zabbix_web |

## Changelog

| Version | Status | Notes |
|---------|--------|-------|
| 0.1.0 | Draft | First cache: 175 roles from the roles collection at version 1.8.3, with repository links confirmed on 2026-11-10 |
