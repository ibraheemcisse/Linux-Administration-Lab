# INC-002: Contabo Cloud-init bootcmd Failure

## 1. Incident Summary

| Field | Details |
|---|---|
| Incident ID | INC-002 |
| Title | Contabo Cloud-init bootcmd Failure |
| Date detected | 3 December 2026 |
| Environment | Contabo Cloud VPS |
| Operating system | Rocky Linux 9.9 Minimal |
| Cloud-init version | 24.4-8.el9_8.1.rocky.0.1 |
| Datasource | DataSourceNoCloud |
| Status | Mitigated; recovery not yet verified |
| Severity | Not formally classified |

Cloud-init failed during the Network Stage because its `bootcmd` module returned a non-zero exit status.

The VPS remained operational, and SSH connectivity continued to work. Subsequent cloud-init modules also executed despite the bootcmd failure.

The investigation identified a provider-supplied bootcmd configuration that attempted to enable root SSH login. This conflicted with the intended SSH security configuration.

The exact command responsible for the failure has not been conclusively identified.

## 2. Environment

The affected system had the following characteristics:

- Rocky Linux 9.9 Minimal.
- Cloud-init 24.4-8.el9_8.1.rocky.0.1.
- NoCloud datasource using a seed device at `/dev/sr0`.
- SSH access configured with public-key authentication.
- Root SSH login disabled.
- Password-based SSH authentication disabled.
- SELinux enforcing.

## 3. Timeline

### 3 December 2026

1. Cloud-init reported a failure in the Network Stage.
2. Investigation of cloud-init logs identified a failure in the `bootcmd` module.
3. The provider-supplied user-data configuration was inspected.
4. The bootcmd configuration was found to contain commands attempting to modify SSH configuration and signal the SSH daemon.
5. The SSH configuration was reviewed to ensure that root login and password authentication remained disabled.
6. A local cloud-init configuration override was created to remove `bootcmd` from the `cloud_init_modules` execution list.
7. YAML validity and cloud-init schema validation were checked successfully.
8. The historical cloud-init failure was not replayed or cleared.

## 4. Technical Findings

### 4.1 Provider-supplied bootcmd

The provider-supplied user-data contained:

```bash
bootcmd:
  - sed 's/#PermitRootLogin .*/PermitRootLogin yes/' -i /etc/ssh/sshd_config
  - grep PermitRootLogin /etc/ssh/sshd_config || echo PermitRootLogin yes >> /etc/ssh/sshd_config
  - pkill -HUP sshd
```

These commands attempted to:

- Modify the SSH daemon configuration.
- Enable root SSH login.
- Send SIGHUP to the SSH daemon.

This configuration conflicted with the intended SSH hardening policy.

### 4.2 Cloud-init error

The logs reported:

```text
Failed to run bootcmd module bootcmd
ProcessExecutionError
Exit code: 1
```

The output also showed:

```text
PermitRootLogin yes
# the setting of "PermitRootLogin prohibit-password".
```

The logs did not identify which individual command returned the non-zero exit status.

### 4.3 Suspected failure point

The command:

```bash
pkill -HUP sshd
```

was identified as a possible failure point.

`pkill` returns a non-zero status when it cannot find a matching process. However, the available logs do not prove that this command caused the failure.

**Root cause remains unconfirmed.**

### 4.4 Subsequent module execution

Despite the bootcmd failure, subsequent cloud-init modules continued executing.

This demonstrates that a failure in one cloud-init module does not necessarily mean that every subsequent module stops executing.

The VPS remained reachable through SSH.

### 4.5 SSH security configuration

The effective SSH daemon configuration was verified:

```text
permitrootlogin no
pubkeyauthentication yes
passwordauthentication no
```

This confirmed that the intended SSH security settings were effective at the time of verification.

## 5. Impact

Observed impact:

- Cloud-init Network Stage service reported failure.
- The bootcmd module did not complete successfully.
- The systemd unit `cloud-init.service` entered a failed state.

No observed impact:

- SSH connectivity remained operational.
- The VPS remained accessible.
- Subsequent cloud-init modules executed.

The investigation did not establish whether other provider initialization operations were affected.

## 6. Root Cause Analysis

**Status: Not conclusively determined.**

Confirmed findings:

- The provider supplied a bootcmd configuration that attempted to modify SSH settings.
- The bootcmd module returned exit code 1.
- The exact failing command was not captured in the available logs.
- The provider configuration conflicted with the intended SSH security policy.

Working hypothesis:

The `pkill -HUP sshd` command may have returned a non-zero exit status because no matching process was found.

This remains a hypothesis, not a confirmed root cause.

## 7. Mitigation

The following actions were performed:

1. Reviewed the effective SSH daemon configuration.
2. Configured cloud-init SSH settings in `/etc/cloud/cloud.cfg.d/99-ssh.cfg`:

```yaml
disable_root: true
ssh_pwauth: false
ssh_deletekeys: false
```

3. Backed up `/etc/cloud/cloud.cfg`.
4. Removed `bootcmd` from the local `cloud_init_modules` execution list.
5. Validated the cloud-init configuration schema.
6. Confirmed that the intended SSH security settings remained effective.

The local override prevents the bootcmd module from executing through that configured module list.

**Important limitation:** This mitigation also disables execution of other bootcmd operations. It does not remove or correct the provider-supplied user-data.

## 8. Outstanding Actions

- [ ] Determine the exact command responsible for the bootcmd failure.
- [ ] Investigate the provider-supplied user-data and whether the configuration can be changed.
- [ ] Determine whether the provider's bootcmd configuration is applied on subsequent boots.
- [ ] Review the consequences of disabling the bootcmd module.
- [ ] Verify cloud-init behavior during a controlled future test.
- [ ] Confirm that SSH hardening remains effective after reboot.
- [ ] Verify that cloud-init completes successfully after an appropriate remediation.
- [ ] Review the related upstream cloud-init GitHub issue.

No cloud-init replay, state reset, or reboot has been performed specifically to verify recovery from this incident.

## 9. Lessons Learned

1. Provider-supplied cloud-init configuration can conflict with locally defined security policies.
2. Cloud-init module failures must be investigated at the individual command level.
3. Exit code 1 identifies a failure but does not independently identify its cause.
4. A failed systemd service does not necessarily mean the entire VPS is unavailable.
5. Local cloud-init overrides can mitigate unwanted behavior but may disable other intended functionality.
6. Security configuration should be verified using effective SSH daemon settings rather than relying only on configuration files.
7. Incident documentation must distinguish confirmed evidence from working hypotheses.

## 10. References

- [Cloud-init documentation](https://cloudinit.readthedocs.io/)
- [Cloud-init upstream GitHub issue #7281](https://github.com/canonical/cloud-init/issues/7281)

---

**Final Status:** Mitigation applied. Root cause unconfirmed. Recovery verification outstanding.
