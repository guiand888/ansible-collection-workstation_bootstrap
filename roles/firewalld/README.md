Firewalld
=========

Allows selected firewalld services permanently in a zone (the default zone unless an entry names one), and asserts that firewalld is enabled and that the software behind each service is installed. It ships with two entries: `kdeconnect` for GSConnect and KDE Connect, and `mdns` for Avahi.

Why
---

On openSUSE Tumbleweed the Wi-Fi interface lands in firewalld's `public` zone, which allows only `dhcpv6-client` and `ssh`. Everything else is rejected by the last rule of the `filter_INPUT` chain:

```
reject with icmpx admin-prohibited
```

- **GSConnect / KDE Connect** listens on 1716 (tcp and udp) and broadcasts its identity every 5 seconds, so the outbound half works. The phone's discovery broadcast and its pairing connection back to the laptop both arrive inbound on 1714-1764, and are rejected, so the devices can never pair. Nothing is logged: `LogDenied` is `off` by default.
- **Avahi** answers mDNS queries with multicast, which connection tracking does not match to the query, so inbound mDNS on UDP 5353 is rejected too and discovery of printers, Chromecast or AirPlay devices only half works.

Requirements
------------

- Ansible 2.12 or later
- firewalld enabled and running (the role fails otherwise, it does not install or enable it, and changes nothing)
- Root/sudo privileges

Role Variables
--------------

The following variables can be configured in `defaults/main.yml`:

- `firewalld_enable: true` - Whether to apply `firewalld_services`
- `firewalld_on_missing: skip` - What an entry does when none of its required software is installed: `skip` leaves it closed and says so, `fail` raises an assertion error
- `firewalld_services` - List of services to allow. Each entry:

| Key | Meaning |
|---|---|
| `service` | firewalld service name (required), see `firewall-cmd --get-services` |
| `zone` | Zone name. Empty or omitted: firewalld's default zone, resolved at run time. |
| `requires_packages` | Optional. Any one of these RPMs installed satisfies the requirement. |
| `requires_paths` | Optional. Any one of these paths existing satisfies the requirement. |
| `on_missing` | Optional, `skip` or `fail`; defaults to `firewalld_on_missing`. |
| `description` | Free text. |

An entry that lists neither `requires_*` key has no requirement. When it lists some and none is found, the entry is **left closed**. With `on_missing: skip` (the default) the role prints a message and the run stays clean, so a host with only Avahi or only GSConnect ends with just that service allowed. With `on_missing: fail` the role raises an assertion error naming what it looked for, for a host where the program is expected to be there.

The default `kdeconnect` entry accepts the RPMs `gnome-shell-extension-gsconnect`, `kdeconnect-kde` or `kdeconnect`, or the GSConnect extension directory in `/usr/share/gnome-shell/extensions` or in the running user's `~/.local/share/gnome-shell/extensions` (how GSConnect is installed from extensions.gnome.org, with no RPM on Tumbleweed). That second path comes from the `HOME` of the user who runs Ansible; under `su -` it is `/root`, so override `requires_paths` in that case.

Dependencies
------------

None. The role calls `firewall-cmd` directly rather than `ansible.posix.firewalld`, so it adds no collection dependency.

Example Playbook
----------------

```yaml
- hosts: workstations
  become: true
  roles:
    - role: guiand888.workstation_bootstrap.firewalld
      vars:
        firewalld_services:
          - service: kdeconnect
            zone: public
            requires_paths:
              - /usr/share/gnome-shell/extensions/gsconnect@andyholmes.github.io
```

What This Role Does
-------------------

1. Asserts `firewalld.service` is enabled and running, and reads the default zone, the permanent zones and the known services.
2. For each entry: asserts its requirement is met, asserts firewalld knows the service and the zone, then checks the permanent configuration with `--query-service`.
3. When the service is absent, adds it with `--permanent --add-service` and runs `firewall-cmd --reload` so the runtime matches. Nothing changes, and no reload runs, when it is already allowed, so a second run reports `changed=0`.
4. Asserts that the runtime configuration now allows the service.

**Important Notes:**
- **A failed or skipped check blocks only its own entry.** Nothing is changed for that entry and the other entries still run, also when the playbook sets `ignore_errors: true` (a failure then only shows up as `ignored` in the recap). Unknown services and zones are always errors, as is `firewalld` not running. If firewalld itself is not enabled and running, no entry is changed.
- **Exposure:** these ports are open on every network that uses the zone, including cafes and hotels. KDE Connect's protocol authenticates paired devices, but the ports still accept connections from anyone on the network. To limit it, put only your trusted networks in another zone (for example `nmcli connection modify <ssid> connection.zone home`) and set `zone:` on the entry.
- On Fedora Workstation the default zone is `FedoraWorkstation`, which already allows the unprivileged port range, so the `kdeconnect` entry changes nothing useful there. It is harmless.
- A reload drops runtime-only changes made with `firewall-cmd` without `--permanent`.
- In check mode the role reports what it would add but does not run the `--add-service` and reload commands.
- The role does not manage the stock `ssh` rule in `public`. Port 22 is reachable on every network when sshd runs; review that separately.
- To revert: `firewall-cmd --permanent --zone=public --remove-service=kdeconnect`, then `firewall-cmd --reload`.

License
-------

AGPL-3.0-only

Author Information
------------------

Guillaume Andre (@guiand888)
