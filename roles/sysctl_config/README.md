# sysctl_config

Writes kernel parameters to a `sysctl.d` drop-in and sets them at runtime, so they apply now and after a reboot.

## Requirements

- Ansible 2.12 or later, with the `ansible.posix` collection.
- Root privileges.

## Role Variables

See `defaults/main.yml`.

| Variable | Default |
| --- | --- |
| `sysctl_config_enable` | `true` |
| `sysctl_config_file` | `/etc/sysctl.d/90-workstation.conf` |
| `sysctl_config_settings` | `{}` |

## Example Playbook

```yaml
- hosts: devboxes
  become: true
  roles:
    - role: guiand888.workstation_bootstrap.sysctl_config
      vars:
        sysctl_config_settings:
          fs.inotify.max_user_instances: 2048
```

## Notes

- Parameters are never removed from the drop-in when you drop them from `sysctl_config_settings`; delete the line by hand.

## License

AGPL-3.0-only

## Author

Guillaume Andre (@guiand888)
