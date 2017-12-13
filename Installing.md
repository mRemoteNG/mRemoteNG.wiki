The mRemoteNG installer is built with the Windows Installer XML framework and is provided as a .MSI file.

## Extended Installer Properties

The following extended properties can be provided to the installer when running it from the command line.  
You can specify these properties by running the installer from the cmd line in the following way:

`msiexec /i C:\Path\To\mRemoteNG-Installer.msi PROPERTY1=VALUE1 PROPERTY2=VALUE2`

| Property | Accepted Values | Description |
|----------|-----------------|-------------|
| `INSTALLDIR` | Any valid folder path | This allows you to set the installation directory from the command line. For paths that contain spaces, enclose the path in double quotes (""). This overrides any value found in the registry. Introduced in v1.75 beta 2. |
| `IGNOREPREREQUISITES` | 0<br>1 | When the `IGNOREPREREQUISITES` property is set to 1, the installer will not be halted if any prerequisite check is not met. You must still run the installer as Admin - this flag will not remove that requirement. Introduced in v1.74 |


## Examples

#### Install to a custom folder
`msiexec /i C:\Path\To\mRemoteNG-Installer.msi INSTALLDIR="D:\Work Apps\mRemoteNG"`


#### Ignore prerequisites during a normal install
`msiexec /i C:\Path\To\mRemoteNG-Installer.msi IGNOREPREREQUISITES=1`

#### Ignore prerequisites during a silent install
`msiexec /i C:\Path\To\mRemoteNG-Installer.msi /qn IGNOREPREREQUISITES=1`


## Registry entries
The mRemoteNG installer will save some data in the registry to aid the installer package. All registry entries are made in the following key location based on OS architecture:

| Arch | Registry Key |
|------|--------------|
| x86 | HKLM\Software\mRemoteNG |
| x64 | HKLM\Wow6432Node\mRemoteNG |


## Troubleshooting Your Installation

If you find that the installer is not working as expected, there are several things you can do to troubleshoot it.

- Turn on verbose logging by using the `/lv* <log path>` argument at the command line.
Example:
`msiexec /i C:\Path\To\mRemoteNG-Installer.msi /l*v C:\mremoteng_install.log`