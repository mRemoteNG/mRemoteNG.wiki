The mRemoteNG installer is built with the Windows Installer XML framework and is provided as a .MSI file.

## Extended Installer Properties

| Property | Accepted Values | Description |
|----------|-----------------|-------------|
| `IGNOREPREREQUISITES` | 0 (off), 1 (on) | When the `IGNOREPREREQUISITES` property is set to 1, the installer will not be halted if any prerequisite check is not met. You must still run the installer as Admin - this flag will not remove that requirement. |

