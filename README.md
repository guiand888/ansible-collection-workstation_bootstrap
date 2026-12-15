# Ansible Collection: guiand888.workstation_bootstrap

Ansible collection for bootstrapping Fedora and openSUSE Tumbleweed workstations and headless dev hosts with system optimizations, package management, and hardware support.

## Installation

```bash
ansible-galaxy collection install guiand888.workstation_bootstrap
```

## Requirements

- Ansible >= 2.9, with the `ansible.posix` collection (installed as a dependency)
- Fedora or openSUSE Tumbleweed target system
- sudo privileges

## Roles

### System Configuration
- `zswap_config` - Configure zswap compressed swap (replaces swap-on-zram)
- `dnf_fastestmirror` - Enable DNF fastest mirror
- `hostname_config` - Set system hostname
- `timezone_config` - Configure system timezone
- `keyboard_config` - Set keyboard layout
- `users` - Create accounts with a fixed uid, login shell and groups
- `user_environment` - Login shell and home directory layout for named users
- `sysctl_config` - Persist and apply kernel parameters through a `sysctl.d` drop-in
- `sudo_targetpw` - Let named users authenticate to sudo with their own password or fingerprint (openSUSE Tumbleweed)
- `firewalld` - Allow selected firewalld services permanently in the default zone (KDE Connect for GSConnect, mDNS for Avahi), asserting that firewalld and the software behind each service are present

### Hardware Support
- `s3_deep_sleep` - Persist S3 deep sleep (`mem_sleep_default=deep`) on the kernel command line, on Fedora and openSUSE Tumbleweed
- `systemd_lid_config` - Systemd lid switch configuration
- `trezor_udev` - Trezor hardware wallet udev rules
- `ledger_udev` - Ledger hardware wallet udev rules

### Package Management
- `packages` - Install system packages (dnf or zypper)
- `gnome_extensions` - Install GNOME Shell extensions
- `ffmpeg_full` - Switch to full FFmpeg with codecs (Fedora)
- `packman_codecs` - Switch ffmpeg libraries and codec extras to a third-party repository, VideoLAN by default, and move anything left on Packman (discontinued 2026-12-31) off it (openSUSE)

### Flatpak Applications
- `flatpak` - Install Flatpak applications
- `flatpak_settings` - Configure Flatpak settings
- `flatpak_overrides` - Per-user Flatpak overrides (environment variables, filesystem access), e.g. pinning the SSH agent socket for Vorta
- `firefox_flatpak` - Replace Firefox RPM with Flatpak

### Applications
- `nextcloud_client` - Configure Nextcloud client
- `ansible_vault_bitwarden` - Install Bitwarden CLI and ansible-vault integration
- `appimage_extract_and_run` - Run AppImages unpacked (`APPIMAGE_EXTRACT_AND_RUN=1` through `environment.d`) instead of through a FUSE mount, which can deadlock the suspend freeze

### Developer Tooling
- `nix` - Distro-packaged multi-user Nix daemon (Fedora, openSUSE Tumbleweed)
- `podman_rootless` - Cgroup controller delegation and the Podman API socket for rootless users

### Service Management
- `earlyoom` - Install and configure the earlyoom out-of-memory daemon
- `service_management` - Manage systemd services
- `tuned_ppd` - GNOME power profiles through tuned-ppd, with the SELinux log-directory label fix (openSUSE Tumbleweed)

## Usage

```yaml
- name: Configure workstation
  hosts: localhost
  become: true
  roles:
    - guiand888.workstation_bootstrap.zswap_config
    - guiand888.workstation_bootstrap.packages
    - guiand888.workstation_bootstrap.flatpak
```

## Variables

Each role includes comprehensive default variables. Override in `host_vars` or `group_vars`:

```yaml
# Example overrides
zswap_config_max_pool_percent: 25
packages_packages_to_install:
  - htop
  - hugo
flatpak_packages_to_install:
  - name: org.gimp.GIMP
    method: user
```

## License

AGPL-3.0-only

## Author

Guillaume Andre (@guiand888)
