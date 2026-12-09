# ansible-hardening

Learning project: Ansible roles for system hardening on RHEL-family systems.

## Structure
- `roles/harden` — user creation, SSH hardening, systemd service deployment
- `group_vars/all.yml` — all configuration variables

## Usage
```bash
ansible-playbook site.yml --check --diff   # dry run
ansible-playbook site.yml                  # apply
```
# systemd-hardening-guide
