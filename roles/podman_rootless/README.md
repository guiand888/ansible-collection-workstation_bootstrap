# podman_rootless

Prepares a host for rootless Podman: delegates the cgroup v2 controllers to user managers and enables the Podman API socket for every user. It does not install Podman.

## Requirements

- openSUSE Tumbleweed or Fedora, with `podman` installed (and `podman-docker` for a `docker` command that talks to the user socket).
- The users exist and have entries in `/etc/subuid` and `/etc/subgid`. `useradd` allocates them; the role fails when they are missing.
- Root privileges.

## What it does

1. Asserts `podman.socket` ships as a user unit and each user owns subordinate ids.
2. Writes `/etc/systemd/system/user@.service.d/delegate.conf` with `Delegate=cpu cpuset io memory pids`. systemd delegates only memory and pids by default, so `--cpus` and `--cpuset-cpus` would otherwise fail.
3. Enables `podman.socket` globally (`systemctl --global`), which needs no user session.
4. Optionally enables lingering so containers survive the last logout.

## Role Variables

See `defaults/main.yml`.

| Variable | Default |
| --- | --- |
| `podman_rootless_enable` | `true` |
| `podman_rootless_users` | `[]` |
| `podman_rootless_controllers` | `cpu cpuset io memory pids` |
| `podman_rootless_dropin_dir` | `/etc/systemd/system/user@.service.d` |
| `podman_rootless_linger` | `false` |

## Example Playbook

```yaml
- hosts: devboxes
  become: true
  roles:
    - role: guiand888.workstation_bootstrap.podman_rootless
      vars:
        podman_rootless_users: [gaston]
```

## Notes

- A user manager that is already running keeps its old delegation. Log out and in, or reboot, after the first run.
- Check with `cat /sys/fs/cgroup/user.slice/user-$(id -u).slice/user@$(id -u).service/cgroup.controllers`.

## License

AGPL-3.0-only

## Author

Guillaume Andre (@guiand888)
