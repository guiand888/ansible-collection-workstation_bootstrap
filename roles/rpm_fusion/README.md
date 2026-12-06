RPM Fusion
=========

Installs the RPM Fusion free and nonfree repositories and enables the openh264 repository on Fedora.

Why
---

The codec and third-party package layer of a Fedora workstation is a configuration concern of the machine, not of the bootstrap. This role owns it so the bootstrap script does not have to: it installs the two RPM Fusion release RPMs (which carry the repository files and the GPG keys; bare .repo files would leave the keys untrusted) and flips the `enabled` value of the openh264 repository that fedora-release ships disabled.

Role Variables
--------------

The following variables can be configured in `defaults/main.yml`:

- `rpm_fusion_enable: true` - Whether to run this role at all
- `rpm_fusion_release_version: "{{ ansible_facts['distribution_version'] }}"` - Fedora release the RPM Fusion release RPMs are fetched for
- `rpm_fusion_release_rpms` - The release RPMs that provide the repository files and GPG keys
- `rpm_fusion_enable_openh264: true` - Enable the fedora-cisco-openh264 repository shipped (disabled) by fedora-release
- `rpm_fusion_openh264_repo_file: "/etc/yum.repos.d/fedora-cisco-openh264.repo"` - Path of the openh264 repository file
- `rpm_fusion_openh264_repo_id: "fedora-cisco-openh264"` - Repository id (the INI section) inside the openh264 repo file

Implementation notes
--------------------

- The role only runs on Fedora; other distributions skip with a debug message.
- `ansible.builtin.dnf` installs URL RPMs idempotently: an already installed release RPM is a no-op.
- The openh264 enable is an `ini_file` write, idempotent without shelling out to `dnf config-manager`.

Requirements
------------

- Ansible 2.12 or later
- Fedora
- Root/sudo privileges

**Testing Status**: Designed for Fedora workstations bootstrapped through the associated dotfiles repo.

Dependencies
------------

None.

Example Playbook
----------------

```yaml
- hosts: fedora
  become: true
  roles:
     - role: guiand888.workstation_bootstrap.rpm_fusion
```

License
-------

AGPL-3.0-only
