Nix Takeover
============

Removes distro packages and bootstrap artifacts once Nix, through home-manager, provides the same tools.

Why
---

Bootstrap tooling (ansible, git, chezmoi, age) has to come from the distro package manager during bootstrap, because nothing else exists yet. The end state, however, is that home-manager owns all of it. This role converges from the first state to the second: a distro package is removed only once a user's Nix profile already provides the same tool, and the ephemeral curl-installed chezmoi of the bootstrap is cleaned up.

The check is deliberately not PATH-based: whether the replacement exists on disk is a fact, while what PATH shows depends on which shell invoked the playbook. A distro package is removed when `/home/<user>/.nix-profile/bin/<tool>` exists for one of `nix_takeover_users`.

The bootstrap-provided ansible that runs the playbook is never uninstalled from under itself: a Nix ansible can only appear in the profile after `home-manager switch`, which happens after the bootstrap play finished. On the first bootstrap run the role is therefore a clean no-op, and the first subsequent run converges fully.

Role Variables
--------------

The following variables can be configured in `defaults/main.yml`:

- `nix_takeover_enable: true` - Whether to run this role at all
- `nix_takeover_packages: []` - Distro packages that are (or will be) owned by Nix through home-manager; set by the deployment
- `nix_takeover_users: []` - Login users whose Nix profiles are checked and whose bootstrap caches are cleaned; set by the deployment
- `nix_takeover_bootstrap_cache: ".cache/chezmoi-bootstrap"` - Directory under each user's home that held the ephemeral bootstrap chezmoi; removed unconditionally when present

Implementation notes
--------------------

- The convergence rule is one uniform check: profile binary exists on disk, distro package goes away; otherwise nothing is done and the role says so.
- `ansible.builtin.package` with `state: absent` handles both dnf and zypper and is a no-op when the distro package is already gone.
- The bootstrap cache cleanup is unconditional and idempotent: the directory is by definition a throwaway.

Requirements
------------

- Ansible 2.12 or later
- Distro-managed packages plus Nix with home-manager profiles under `~/.nix-profile`
- Root/sudo privileges

**Testing Status**: Designed for Fedora and openSUSE Tumbleweed workstations bootstrapped through the associated dotfiles repo.

Dependencies
------------

None.

Example Playbook
----------------

```yaml
- hosts: workstations
  become: true
  roles:
     - role: guiand888.workstation_bootstrap.nix_takeover
       vars:
         nix_takeover_packages: [age, ansible, chezmoi, git]
         nix_takeover_users: ["guillaume"]
```

License
-------

AGPL-3.0-only
