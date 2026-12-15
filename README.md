# Netbox-Role

[![AlmaLinux9-CI](https://github.com/philnewm/ansible-netbox/actions/workflows/almalinux9-ci-caller.yml/badge.svg)](https://github.com/philnewm/ansible-netbox/actions/workflows/almalinux9-ci-caller.yml)  [![Rocky9-CI](https://github.com/philnewm/ansible-netbox/actions/workflows/rocky9-ci-caller.yml/badge.svg)](https://github.com/philnewm/ansible-netbox/actions/workflows/rocky9-ci-caller.yml)  [![CentOSStream9-CI](https://github.com/philnewm/ansible-netbox/actions/workflows/centosstream9-ci-caller.yml/badge.svg)](https://github.com/philnewm/ansible-netbox/actions/workflows/centosstream9-ci-caller.yml)  [![Debian13-CI](https://github.com/philnewm/ansible-netbox/actions/workflows/debian13-ci-caller.yml/badge.svg)](https://github.com/philnewm/ansible-netbox/actions/workflows/debian13-ci-caller.yml)  [![Ubuntu2404-CI](https://github.com/philnewm/ansible-netbox/actions/workflows/ubuntu2404-ci-caller.yml/badge.svg)](https://github.com/philnewm/ansible-netbox/actions/workflows/ubuntu2404-ci-caller.yml)  [![Ubuntu2604-CI](https://github.com/philnewm/ansible-netbox/actions/workflows/ubuntu2604-ci-caller.yml/badge.svg)](https://github.com/philnewm/ansible-netbox/actions/workflows/ubuntu2604-ci-caller.yml)

Role description

This role includes a vagrant based molecule testing setup as a submodule at `molecule/`

## Structure

```code
📦 ansible-netbox
 ┣ 📂 defaults
 ┃ ┗ 📜 main.yml
 ┣ 📂 handlers
 ┃ ┗ 📜 main.yml
 ┣ 📂 meta
 ┃ ┗ 📜 main.yml
 ┣ 📂 molecule
 ┃ ┗ 📂 default
 ┃   ┗ 📜, 📜, 📜, scenario_files
 ┣ 📂 tasks
 ┃ ┣ 📜 absent.yml
 ┃ ┣ 📜 main.yml
 ┃ ┣ 📜 prepare_volumes.yml
 ┃ ┣ 📜 present.yml
 ┃ ┣ 📜 service_setup.yml
 ┃ ┣ 📜 tests.yml
 ┃ ┣ 📜 volumes.yml
 ┃ ┗ 📜 worker.yml
 ┣ 📂 templates
 ┃ ┣ ⛩️ netbox-worker.j2
 ┃ ┗ ⛩️ netbox-workers.target.j2
 ┗ 🗒️ README.md
 ┗ 📓 requirements.txt
 ┗ 📓 requirements.yml

```

Describe and explain role structure.

## Requirements

Elaborate external dependencies and how to use them.

## Role Variables

* defaults/main.yml
  * first_var
  * sec_var
  * third_var
* vars/main.yml
  * first_var
  * sec_var
  * third_var

## Dependencies

List role ansible-galaxy dependencies - if any.

## Example Playbook

Add an example playbook

```yaml
---

tasks:
  - name: Include ansible-netbox present
    ansible.builtin.include_role:
      name: ansible-netbox
    vars:
      state: present

...
```

## License

Add license - if any.
