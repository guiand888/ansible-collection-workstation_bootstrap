AppImage Extract and Run
========================

Makes every AppImage unpack to a temporary directory and run from plain files, instead of mounting its squashfs through a FUSE server, by setting `APPIMAGE_EXTRACT_AND_RUN=1` for all user sessions.

Why
---

A type-2 AppImage mounts itself under `/tmp/.mount_*` through a FUSE server that lives in the application's own cgroup. On suspend, systemd freezes `user.slice`, FUSE server included. A thread of the application that page-faults on that mount at that moment waits for a server that is now frozen, sits in uninterruptible sleep and can never be frozen itself. The suspend then fails in a recognisable way:

```
systemd-sleep: Failed to freeze unit 'user.slice': Connection timed out
kernel: Freezing user space processes failed after 20.002 seconds (1 tasks refusing to freeze, wq_busy=0):
kernel: task:gdbus  state:D ...  filemap_fault ... folio_wait_bit_common
systemd-sleep: Failed to put system to sleep. System resumed again: Device or resource busy
```

The refusing task runs from `/tmp/.mount_*` (ghostty, drawio and other Electron AppImages were seen). systemd then retries (with `s2idle` if it is allowed as a fallback, and again through logind when the lid is closed), which looks like a resume storm: the screen stays dark for 60 to 100 seconds, power-button presses during that window seem ignored, and the machine wakes without ever having slept.

With `APPIMAGE_EXTRACT_AND_RUN=1` the runtime extracts the image and executes the unpacked files, so no FUSE server exists to be frozen.

Requirements
------------

- Ansible 2.12 or later
- A systemd-based distribution (the drop-in is read by `systemd-environment-d-generator`)
- Root/sudo privileges

Role Variables
--------------

The following variables can be configured in `defaults/main.yml`:

- `appimage_extract_and_run_enable: true` - Whether to set `APPIMAGE_EXTRACT_AND_RUN=1`
- `appimage_extract_and_run_conf_path: "/etc/environment.d/50-appimage-extract-and-run.conf"` - environment.d drop-in written by this role

Dependencies
------------

None.

Example Playbook
----------------

```yaml
- hosts: workstations
  become: true
  roles:
    - role: guiand888.workstation_bootstrap.appimage_extract_and_run
```

What This Role Does
-------------------

1. Creates `/etc/environment.d` if it is missing (it is not shipped by default on openSUSE Tumbleweed).
2. Writes `APPIMAGE_EXTRACT_AND_RUN=1` to the drop-in. `systemd-environment-d-generator` adds it to every user's systemd user manager, so GNOME-launched applications, application launchers such as Gear Lever, and terminals all inherit it. No per-application change is needed and AppImage updates keep working.

**Important Notes:**
- A root play cannot change a running user manager's environment: **log out and back in (or reboot)**, then restart any AppImage that is already running. Running instances keep their FUSE mount until then.
- Trade-offs: each launch unpacks the image, so startup is slower by a few seconds, and the unpacked copy lives in `/tmp`, which is a RAM-backed tmpfs on openSUSE. A large Electron AppImage can take several hundred MB while it runs; it is removed when the application exits.
- The runtime must honour the variable (all type-2 runtimes from the last years do). To check an application: `mount | grep fuse` must show no `.mount_*` entry, and `readlink /proc/<pid>/exe` must point under `/tmp/appimage_extracted_*`.
- To revert, delete the drop-in and log out and back in.

License
-------

AGPL-3.0-only

Author Information
------------------

Guillaume Andre (@guiand888)
