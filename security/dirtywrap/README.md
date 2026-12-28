Dirty Wrap (CVE-2026-145930) is a local privilege escalation bug/exploit in the Linux kernel TLS (kTLS) module, `tls`.
Any user can trigger loading the module, so a host is exploitable even when the module is not loaded.

This module reports the vulnerability state of each host in inventory.
It can also block and unload the `tls` module, as a mitigation until a patched kernel is installed.
Mitigation is off by default.

## Inventory

The **Dirty Wrap CVE-2026-145930 status** attribute has one of these values:

| Status                                             | Meaning                                                                              |
| -------------------------------------------------- | ------------------------------------------------------------------------------------ |
| `PATCHED (kernel fix applied)`                     | The running kernel has the fix, whether or not `tls` is blocked.                     |
| `VULNERABLE (built into kernel)`                   | `tls` is compiled into the kernel. Only a kernel patch helps.                        |
| `VULNERABLE (module required by: ...)`             | `tls` is loaded and required by the listed modules. Not mitigated, patch the kernel. |
| `VULNERABLE (module in use, blocked after reboot)` | `tls` is blocked, but still loaded because a socket uses kernel TLS.                 |
| `VULNERABLE (module loaded)`                       | `tls` is loaded.                                                                     |
| `MITIGATED (modprobe block)`                       | `tls` is on disk, but blocked from loading.                                          |
| `VULNERABLE (module on disk)`                      | `tls` is on disk and can be loaded by any user.                                      |
| `NOT AFFECTED`                                     | `tls` is not available on this host.                                                 |

### Patched kernels

The running kernel is compared to the first fixed version for these kernels:

- Debian 6.1, 6.12 and 7.3
- RHEL, and rebuilds using the same versions, 8.4, 8.6, 8.8, 8.10, 9.2, 9.4, 9.6, 9.8, 9.9, 10.0, 10.2 and 10.3

All other kernels, including Ubuntu, are reported as vulnerable even if they are patched.
Live patches are not detected either.
If you have verified that a host is patched, define the `dirtywrap_patched` class on it, in the same way as `dirtywrap_mitigate` below.

A patched kernel only changes the status.
It does not stop or revert the mitigation, see [Reverting mitigation](#reverting-mitigation).

## Enabling mitigation

Define the `dirtywrap_mitigate` class on the hosts you want to mitigate.
The module then:

- Writes `/etc/modprobe.d/dirtywrap-tls.conf` containing `install tls /bin/false`.
  This makes any attempt to load `tls` fail.
- Unloads `tls` if it is loaded.
  This is not possible while a socket uses kernel TLS, and is checked again on the next run.

The class can be set within `def.json` ([Augments](https://docs.cfengine.com/docs/master/reference-language-concepts-augments.html)), from policy, or in the **Host specific data** or group data in Mission Portal, the CFEngine Enterprise Web UI.

For example, to mitigate all hosts with augments:

```json
{
  "classes": {
    "dirtywrap_mitigate": ["any"]
  }
}
```

The mitigation does nothing when `tls` is built into the kernel.

### Modules depending on `tls`

Blocking `tls` also blocks every module that depends on it, such as `bonding` and some network drivers (`mlx5_core`, `cxgb4`).
A host using them could lose its network on the next reboot.
While a loaded module depends on `tls`, the mitigation is not applied, and an existing block is removed.
These hosts need a patched kernel.

The exception is `bonding` when it is loaded, but no bonds exist.
Then it is unloaded together with `tls`, and the mitigation is applied.
Bonds in other network namespaces are not detected.
No bond can be created until the mitigation is reverted.

To do this even if bonds exist, define the `dirtywrap_force_unload_bonding` class together with `dirtywrap_mitigate`.

**Warning:** This removes all bonds on the host, and they do not come back after a reboot.
If the host is reached through a bond, it loses its network, and can only be recovered from the console.

Other modules depending on `tls`, such as network drivers, are never unloaded.

Only loaded modules are detected.
If a host needs such a module later, or has already rebooted with the block and lost its network, define `dirtywrap_revert_mitigation` on it, or delete `/etc/modprobe.d/dirtywrap-tls.conf`.

If the initramfs was rebuilt while the block was in place, it still contains a copy of the block.
Rebuild it (for example with `dracut -f`) after the block is removed, especially if the host needs network early in boot.

## Reverting mitigation

Removing the `dirtywrap_mitigate` class does not remove the block.
To remove it, define the `dirtywrap_revert_mitigation` class.
The module then deletes `/etc/modprobe.d/dirtywrap-tls.conf`, and `tls` can load again on demand.
Do this once the host runs a patched kernel.

`dirtywrap_revert_mitigation` wins over `dirtywrap_mitigate`.
This allows exceptions for single hosts, for example via **Host specific data**, while a group or `def.json` mitigates the rest.

## Example

```
$ cf-agent -KI
R: Dirty Wrap: tls module found on disk: /lib/modules/7.0.0-1021-aws/kernel/net/tls/tls.ko.zst
R: Dirty Wrap: tls module is blocked by modprobe conf
R: Dirty Wrap CVE-2026-145930: MITIGATED (modprobe block)
$ modprobe tls
modprobe: ERROR: Error running install command '/bin/false' for module tls: retcode 1
modprobe: ERROR: could not insert 'tls': Invalid argument
```
