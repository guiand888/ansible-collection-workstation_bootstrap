Lid Wake Disable
================

Disables the ACPI lid switch (`LID0`) as a wake source so the system stays suspended instead of waking instantly.

Why
---

On some laptops the EC reports a phantom lid state while the platform enters S3 with the lid open, which wakes the system ~60 ms later. On the Dell XPS 13 9300 this shows up as:

```
kernel: ACPI: button: [Firmware Bug]: Unexpected lid state reported by firmware
```

with `/sys/kernel/debug/wakeup_sources` attributing the wake to `PNP0C0D:00` (ACPI lid switch). Suspend triggered by closing the lid is unaffected (the lid event is consumed as the suspend trigger); only suspend with the lid open (power button, desktop menu) phantom-wakes.

Disabling the lid as a wake source removes the phantom wake. The lid keeps working as an input device: closing it still suspends the session through logind. The trade-off is that opening the lid no longer wakes the machine; the power button (`PBTN`) and the other wake sources still do.

Role Variables
--------------

The following variables can be configured in `defaults/main.yml`:

- `lid_wake_disable_enable: true` - Whether to disable the lid as a wake source
- `lid_wake_disable_device: "LID0"` - ACPI device name as listed in `/proc/acpi/wakeup`
- `lid_wake_disable_wakeup_file: "/proc/acpi/wakeup"` - Path to the kernel ACPI wakeup interface
- `lid_wake_disable_apply_runtime: true` - Also disable the wake source immediately, without a reboot
- `lid_wake_disable_script_path: "/usr/local/sbin/lid-wake-disable"` - Path of the idempotent disable script
- `lid_wake_disable_unit_name: "lid-wake-disable.service"` - Boot-time oneshot unit that re-applies the disable
- `lid_wake_disable_hook_name: "lid-wake-disable"` - systemd-sleep hook that re-applies the disable after every resume

Implementation notes
--------------------

- `/proc/acpi/wakeup` **toggles** a device on every write, so every write in this role (script, runtime task) is guarded by a read of the current state.
- Persistence is layered: a oneshot unit re-applies the disable at boot, and a `systemd-sleep` hook re-applies it after every resume in case firmware re-arms the wake bit across an S3 cycle.
- To re-enable lid wake by hand: `echo LID0 > /proc/acpi/wakeup` (toggles back) and disable `lid-wake-disable.service`.

Requirements
------------

- Ansible 2.12 or later
- Linux laptop exposing `/proc/acpi/wakeup` (ACPI wake support)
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
     - role: guiand888.workstation_bootstrap.lid_wake_disable
```

License
-------

AGPL-3.0-only
