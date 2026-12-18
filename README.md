# Ansible Role: `os_update`
allcom01
![Ansible Lint](https://github.com/allcom01/ansible-role-os-update/actions/workflows/lint.yml/badge.svg)

An Ansible role to perform automated operating system updates across **Debian/Ubuntu**, **Red Hat Enterprise Linux (RHEL, AlmaLinux, Rocky, Fedora)**, and **SUSE (SLES, openSUSE)** systems. It automatically detects affected services and restarts them—or triggers a controlled system reboot if required (e.g., after kernel updates).

## Features

- **Multi-OS & Appliance Support:** Automatically selects the appropriate package manager and update routine for Debian/Ubuntu (`apt`), RHEL (`dnf`), SUSE (`zypper`), and Grommunio (`grommunio.yml`).
- **Smart Service Restarts:** Uses `needrestart` (Debian/Ubuntu), `needs-restarting` (RHEL), and `zypper ps` (SUSE/Grommunio) to restart only services affected by updated libraries.
- **Controlled Reboots:** Detects reboot requirements and reboots hosts safely if permitted.
- **Granular Control:** Allows disabling automatic reboots per host or group via inventory variables, and excluding critical services (e.g., databases, container engines) from automatic restarts.


## Requirements

- **Ansible:** `>= 2.14`
- **Collections:**
  - `community.general` (required for `zypper` on SUSE systems)
- **Privilege Escalation:** `become: true` is required on target hosts.

Install required collections using:

```bash
ansible-galaxy collection install -r requirements.yml
```

## Role Variables

Available variables are listed below, along with default values (see `defaults/main.yml`):

| Variable | Default | Description |
| :--- | :--- | :--- |
| `os_update_allow_reboot` | `true` | Whether the role is allowed to reboot the host if a reboot is required (e.g., kernel update). Set to `false` in inventory for critical hosts like hypervisors or databases. |
| `os_update_reboot_timeout` | `600` | Maximum time in seconds to wait for a host to come back online after a reboot. |
| `os_update_exclude_services` | `['postgresql', 'mysql', 'mariadb', 'docker']` | List of systemd service names that must **never** be restarted automatically on RHEL and SUSE systems. *(Note: On Debian/Ubuntu, service exclusions are managed via `/etc/needrestart/needrestart.conf`.)* |

## Dependencies

None.

## Example Playbook

### Standard Rolling Update

Using `serial: 1` (or a percentage like `20%`) is strongly recommended to prevent simultaneous reboots across clusters:

```yaml
---
- name: Perform OS updates on all servers
  hosts: all
  become: true
  serial: 1

  roles:
    - role: os_update
```

### Inventory Configuration (Preventing Reboots on Specific Hosts)

You can disable automatic reboots for specific hosts (such as Proxmox nodes or database servers) directly in your inventory:

```yaml
all:
  children:
    hypervisors:
      hosts:
        pve01:
          ansible_host: 192.168.16.10
          os_update_allow_reboot: false
```

## License

MIT / BSD

## Author Information

Created and maintained by your Infrastructure / DevOps Team.
