# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

This is an Ansible Pull repository. Nodes run `ansible-pull` to self-configure by pulling playbooks from this repo and applying them locally.

## Common Commands

```bash
# Run ansible-pull manually on a target node
ansible-pull -U git@github.com:brianhenson/ansible-pull.git -C main site.yml

# Syntax check a playbook
ansible-playbook --syntax-check site.yml

# Dry-run (check mode) a playbook
ansible-playbook --check site.yml

# Run a specific playbook with verbose output
ansible-playbook -v site.yml

# Run only tasks with a specific tag
ansible-playbook --tags "tagname" site.yml

# Run a single role in isolation
ansible-playbook -i inventory/ --limit hostname playbook.yml

# Lint all playbooks and roles
ansible-lint

# Test a role with Molecule
molecule test

# Run only the converge step (faster iteration)
molecule converge
```

## Repository Structure (Conventional)

```
site.yml              # Main playbook entry point for ansible-pull
roles/
  <role-name>/
    tasks/main.yml
    handlers/main.yml
    defaults/main.yml
    vars/main.yml
    templates/         # Jinja2 templates (.j2)
    files/
group_vars/           # Variables scoped to inventory groups
host_vars/            # Variables scoped to specific hosts
inventory/            # Inventory files (if used alongside ansible-pull)
```

## Per-Hostname Roles

`site.yml` always runs the `common` role, then checks if a role named after the host exists (`roles/<ansible_hostname>/`) and includes it if found. To add host-specific configuration:

1. Create `roles/<exact-hostname>/tasks/main.yml` (hostname must match `ansible_hostname` on that machine).
2. Add any host-specific tasks there — `common` always runs first.

Use `ansible -m setup localhost | grep ansible_hostname` on the target to confirm the exact hostname value.

## Key Conventions

- `site.yml` is the entrypoint called by `ansible-pull` on each node.
- Use `defaults/main.yml` for role variables that should be overridable; use `vars/main.yml` for constants.
- Handlers are only triggered when a task reports `changed`; use `flush_handlers` if immediate execution is needed.
- Templates use Jinja2 syntax; variables from `defaults/`, `vars/`, `group_vars/`, and `host_vars/` are all in scope.
- Tags should be applied at the task or block level to allow selective runs.
