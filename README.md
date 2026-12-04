# NTFS Access Recovery

## Field report — December 4, 2026

A Windows 10 user recovered Explorer access to an inaccessible NTFS volume without formatting or copying the entire disk. This is a single field case, not a universally validated recovery method.

### Diagnostic results

| Test | Observed result |
|---|---|
| Physical disk | Online, Healthy, 1 TB |
| Partition | Online, MBR type 7, approximately 971 GB |
| Volume | NTFS, size and allocation unit size reported as zero |
| BitLocker | Fully decrypted and unlocked |
| Dirty bit | Not dirty |
| Ordinary access, icacls, takeown, fsutil ntfsinfo | Access denied |
| Robocopy backup-mode dry run | 34 root files, 3.146 GiB, zero failures |
| Native root security repair | Explorer access restored; user subsequently reported drive working |

### Read-only diagnostic procedure

Run in elevated PowerShell on a computer you own or administer. Replace E: with the verified target data volume.

```powershell
Get-Disk
Get-Partition -DriveLetter E
Get-Volume -DriveLetter E
manage-bde -status E:
fsutil dirty query E:
icacls E:\
robocopy E:\ C:\E_Test /L /B /R:0 /W:0
```

The /L flag prevents copying; the Copied counter is hypothetical. Successful enumeration does not establish file integrity. A healthy status does not rule out hardware failure.

### Repair mechanism

The machine-specific repair enabled SeBackupPrivilege and SeRestorePrivilege, opened the root with CreateFile and FILE_FLAG_BACKUP_SEMANTICS, saved its security descriptor using GetKernelObjectSecurity, and added a root-only read/execute ACE for the authorized user using SetKernelObjectSecurity. Existing ownership and ACL entries were intended to remain intact. No recursive permission reset was requested.

The successful outcome was reported by the user and supported by an Explorer screenshot. No independent replication, full file-integrity audit, or child-ACL audit was performed. The original tool was hard-coded to one machine; a generalized executable requires testing on disposable NTFS volumes before release. Do not attempt on active system volumes or failing disks. Backup critical data first.

### References

- https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/robocopy
- https://learn.microsoft.com/en-us/windows/win32/api/fileapi/nf-fileapi-createfilew
- https://learn.microsoft.com/en-us/windows/win32/api/securitybaseapi/nf-securitybaseapi-adjusttokenprivileges
- https://learn.microsoft.com/en-us/windows/win32/api/securitybaseapi/nf-securitybaseapi-getkernelobjectsecurity
- https://learn.microsoft.com/en-us/windows/win32/api/securitybaseapi/nf-securitybaseapi-setkernelobjectsecurity

Personal account identifiers and unique volume identifiers omitted. AI-assisted documentation. No license assigned.
