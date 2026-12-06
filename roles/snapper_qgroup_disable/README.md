Snapper Qgroup Disable
=====================

Clears the `QGROUP` setting in snapper configs and disables btrfs quota, so snapper keeps working without kernel qgroup accounting.

Why
---

While btrfs quota is enabled, every qgroup number change (snapshot create, delete, cleanup) can schedule qgroup accounting or rescan work on freezable btrfs workqueues. A rescan in flight blocks the suspend freezer: the kernel reports `Freezing remaining freezable tasks failed after 20.008 seconds (wq_busy=1)`, systemd fails the suspend with `Device or resource busy`, and on a laptop with a closed lid logind immediately re-arms suspend, turning one failed freeze into a self-sustaining freeze/thaw storm. The machine stays hot in the bag and never reaches S3.

Snapper does not need qgroups to function. Number cleanup keeps pruning by count, and free-space protection uses the df-based `FREE_LIMIT`; only the qgroup-based per-snapshot space accounting (`SPACE_LIMIT`) is lost, which snapper's own stock config template already declares unnecessary by shipping `QGROUP=""`.

Role Variables
--------------

The following variables can be configured in `defaults/main.yml`:

- `snapper_qgroup_disable_enable: true` - Whether to clear snapper qgroups and disable btrfs quota
- `snapper_qgroup_disable_configs: ["root"]` - snapper config names whose QGROUP setting is cleared
- `snapper_qgroup_disable_config_dir: "/etc/snapper/configs"` - directory holding the snapper config files
- `snapper_qgroup_disable_subvolume: "/"` - btrfs subvolume (mount point) on which quota is disabled
- `snapper_qgroup_disable_apply_runtime: true` - Also disable quota on the running filesystem, without a reboot

Implementation notes
--------------------

- The snapper config edit uses `QGROUP=""`, matching the stock openSUSE config template; snapper never assigns qgroups for new snapshots afterwards.
- The runtime quota disable is guarded by `btrfs quota show`, so re-runs report no change once quota is off.
- Disabling quota takes effect immediately and survives reboots by itself; there is no unit or hook to persist.
- To re-enable quota accounting by hand: set `QGROUP="1/0"` in `/etc/snapper/configs/root` and run `btrfs quota enable /` followed by `btrfs quota rescan /`.

Requirements
------------

- Ansible 2.12 or later
- btrfs root (or other subvolume) with snapper configured
- Root/sudo privileges

**Testing Status**: Designed for the Dell XPS 13 9300 on openSUSE Tumbleweed; the mechanism is distribution-agnostic.

Dependencies
------------

None.

Example Playbook
----------------

```yaml
- hosts: laptops
  become: true
  roles:
     - role: guiand888.workstation_bootstrap.snapper_qgroup_disable
```

License
-------

AGPL-3.0-only
