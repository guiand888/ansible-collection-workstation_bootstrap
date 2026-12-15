# users

Creates login accounts with a fixed uid, login shell and supplementary groups, or adjusts accounts that already exist. It sets no password and installs no SSH keys; run `passwd` afterwards.

## Requirements

- Fedora or openSUSE Tumbleweed.
- Root privileges.
- The login shell installed and listed in `/etc/shells`, and the supplementary groups existing. Run the role after the packages role.

## What it does

1. Validates every entry: a name, a shell listed in `/etc/shells`, and a uid equal to the existing one when the account exists.
2. Creates the account with its home directory, or sets the shell and appends the groups.
3. Reads the passwd database again and checks uid and shell.

An existing account with a different uid fails the run. It is never renumbered, because that would leave files owned by the old uid.

## Role Variables

See `defaults/main.yml`.

| Variable | Default |
| --- | --- |
| `users_enable` | `true` |
| `users_accounts` | `[]` |

Each `users_accounts` entry takes `name` (required), `uid`, `shell` and `groups`.

## Example Playbook

```yaml
- hosts: devboxes
  become: true
  roles:
    - role: guiand888.workstation_bootstrap.users
      vars:
        users_accounts:
          - { name: guillaume, uid: 1000, shell: /bin/bash, groups: [wheel] }
          - { name: gaston, uid: 1001, shell: /usr/bin/zsh }
```

## License

AGPL-3.0-only

## Author

Guillaume Andre (@guiand888)
