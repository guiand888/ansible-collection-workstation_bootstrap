Flatpak Overrides
=================

Applies per-user Flatpak overrides (environment variables and filesystem access) to applications that are already installed. Idempotent: the current override is read first and `flatpak override` runs only for what is missing, so it never clobbers entries added by hand or in Flatseal.

Why
---

A Flatpak only gets the host SSH agent when `SSH_AUTH_SOCK` is set in the environment of the `flatpak run` that starts it. An application autostarted at login (Vorta, for example) can come up a second before the agent's socket unit exports the variable, and then every SSH authentication in that process fails for good: ssh cannot reach the agent, falls back to a passphrase-protected key file, tries an askpass helper that does not exist in the sandbox, and the application only reports a generic error ("Connection closed by remote host. Is borg working on the server?").

Pinning the socket in an override removes the race, but it takes **both** halves. Pinning `SSH_AUTH_SOCK` alone points at a path the sandbox cannot see (`/run/user/<uid>` is not exposed), and fails exactly like before; the socket's directory must also be granted with `--filesystem=xdg-run/<dir>`.

Requirements
------------

- Ansible 2.12 or later
- `flatpak` on the host, with the target applications already installed (see the `flatpak` role)
- The play must run as the desktop user, not as root: overrides are written to `~/.local/share/flatpak/overrides`. The role refuses to run when the invoking user is root.

Role Variables
--------------

The following variables can be configured in `defaults/main.yml`:

- `flatpak_overrides_enable: true` - Whether to apply the overrides
- `flatpak_overrides_apps: []` - Applications to override. Each item takes:
  - `app` - Flatpak application id (required); it must be installed
  - `env` - dict of environment variables to pin (optional)
  - `filesystems` - list of `--filesystem` entries to add, written as `flatpak override --show` prints them (optional)

Values can use `flatpak_overrides_xdg_run`, the invoking user's `/run/user/<uid>` directory, which the role resolves with `id -u` at run time (so no uid is hardcoded).

Dependencies
------------

None. Run it after the `flatpak` role so the applications exist.

Example Playbook
----------------

```yaml
- hosts: workstations
  roles:
    - role: guiand888.workstation_bootstrap.flatpak
    - role: guiand888.workstation_bootstrap.flatpak_overrides
      vars:
        flatpak_overrides_apps:
          - app: com.borgbase.Vorta
            env:
              SSH_AUTH_SOCK: "{{ flatpak_overrides_xdg_run }}/gcr/ssh"
            filesystems:
              - xdg-run/gcr
```

What This Role Does
-------------------

For each application, in order:

1. Checks that it is installed with `flatpak info`.
2. Asserts it, with a message naming the missing application.
3. Reads `flatpak override --user --show` and works out which env entries and filesystems are missing.
4. Runs `flatpak override --user` for the missing ones only.
5. Reads the override again and asserts every requested entry is present.

**Important Notes:**
- When including the role, give `include_role` an `apply:` block carrying the tags you select with: tags on the include statement alone cover only the include, so `--tags` would skip the role's own tasks.
- The apply step is gated on the installed check, not on the assert having passed. A caller that sets `ignore_errors: true` on the play still gets the loud assertion message, but no override is written for an application that is not installed.
- A running instance keeps the environment and sandbox it started with: **quit and relaunch** the application after the role reports a change. The role does not stop it, since that could interrupt a running backup.
- The socket directory depends on the desktop. `gcr-ssh-agent` (GNOME) listens on `/run/user/<uid>/gcr/ssh` (verified on openSUSE Tumbleweed with GNOME), GNOME Keyring's agent on `/run/user/<uid>/keyring/ssh`; the `--filesystem=xdg-run/<dir>` entry must match. Check with `echo $SSH_AUTH_SOCK` in a regular shell.
- Filesystem entries are compared literally as flatpak prints them, so `xdg-run/gcr` and `xdg-run/gcr:rw` count as different.
- To undo: `flatpak override --user --reset <app>` resets all overrides of that application, so check `flatpak override --user --show <app>` first.

License
-------

AGPL-3.0-only

Author Information
------------------

Guillaume Andre (@guiand888)
