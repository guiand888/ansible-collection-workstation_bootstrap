# earlyoom

Installs earlyoom, writes its arguments and enables the service. earlyoom kills the biggest process before the kernel OOM killer would, which on a swapless or small-swap host keeps the machine reachable over SSH.

## Requirements

- openSUSE Tumbleweed (verified against package 1.9.0) or Fedora.
- Root privileges.

## What it does

1. Installs `earlyoom`.
2. Writes `EARLYOOM_ARGS` to the file the unit reads: `/etc/sysconfig/earlyoom` on Tumbleweed.
3. Enables and starts `earlyoom.service`, and restarts it when the arguments change.

## Role Variables

See `defaults/main.yml`.

| Variable | Default |
| --- | --- |
| `earlyoom_enable` | `true` |
| `earlyoom_package` | `earlyoom` |
| `earlyoom_config_file` | `/etc/sysconfig/earlyoom` |
| `earlyoom_args` | `-r 3600 -m 10 -s 10`, plus an `--avoid` list (sshd, systemd, dbus-broker, podman and similar) |

## Example Playbook

```yaml
- hosts: devboxes
  become: true
  roles:
    - guiand888.workstation_bootstrap.earlyoom
```

## Notes

- The unit expands `$EARLYOOM_ARGS` on its `ExecStart` line and runs no shell. Write regular expressions without spaces and quotes, or the quotes become part of the pattern.
- On Fedora set `earlyoom_config_file: /etc/default/earlyoom`. Not tested there.

## License

AGPL-3.0-only

## Author

Guillaume Andre (@guiand888)
