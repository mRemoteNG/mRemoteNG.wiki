## Supported Operating Systems

- [Windows 7 SP1](https://en.wikipedia.org/wiki/Windows_7) (with required updates, [see below](#full-list-of-required-windows-updates-for-windows-7--server-2008-clients))
- [Windows Server 2008 R2](https://en.wikipedia.org/wiki/Windows_Server_2008_R2) (with required updates, [see below](#full-list-of-required-windows-updates-for-windows-7--server-2008-clients))
- [Windows 8.1](https://en.wikipedia.org/wiki/Windows_8.1)
- [Windows Server 2012](https://en.wikipedia.org/wiki/Windows_Server_2012)
- [Windows Server 2012 R2](https://en.wikipedia.org/wiki/Windows_Server_2012_R2)
- [Windows 10](https://en.wikipedia.org/wiki/Windows_10)


## Prerequisites

- [Microsoft .NET Framework 4.6](https://www.microsoft.com/en-us/download/details.aspx?id=48130)
- Microsoft Terminal Services Client 8.0 or later.
  - Needed if you use RDP. mstscax.dll and/or msrdp.ocx must be registered.
  - Included with newer Windows versions. [KB2574819](https://support.microsoft.com/en-us/kb/2574819) AND either [KB2592687](https://support.microsoft.com/en-us/kb/2592687) or [KB2923545](https://support.microsoft.com/en-us/kb/2923545) is required for Windows 7/Windows Server 2008 R2
- [PuTTY](http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html)
  - Needed if you use Telnet, SSH, Rlogin or RAW. Included in all packages.
  - An approprite and integrated version is included with mRemoteNG.
- [Citrix ICA Client](https://www.citrix.com/downloads/citrix-receiver.html)
  - Needed if you use ICA. wfica.ocx must be registered.

## Full list of required Windows updates for Windows 7 / Server 2008 clients

The following updates **must be present** on any Windows 7 or Server 2008 client that will be running mRemoteNG. (They must have been installed in the order provided below):
- [KB2574819 - _An update is available that adds support for DTLS in Windows 7 SP1 and Windows Server 2008 R2 SP1_ ](https://support.microsoft.com/en-us/kb/2574819)
- [KB2592687 - _Remote Desktop Protocol (RDP) 8.0 update for Windows 7 and Windows Server 2008 R2_](https://support.microsoft.com/en-us/kb/2592687)

The following are suggested (but not required) for Windows 7 / Server 2008 clients:
- [KB2857650 - _Update that improves the RemoteApp and Desktop Connections features is available for Windows 7_](https://support.microsoft.com/en-us/kb/2857650)
- [KB2830477 - _Update for RemoteApp and Desktop Connections feature is available for Windows_](https://support.microsoft.com/en-us/kb/2830477)
- [KB2913751 - _Smart card redirection in remote sessions fails in a Windows 7 SP1-based RDP 8.1 client_](https://support.microsoft.com/en-us/kb/2913751)
- [KB2923545 - _Update for RDP 8.1 is available for Windows 7 SP1_](https://support.microsoft.com/en-us/kb/2923545)
- [KB2965788 - _MS14-030: Description of the security update for Remote Desktop Security Release for Windows: June 10, 2014_](https://support.microsoft.com/en-us/kb/2965788)
- [KB2985461 - _Error 0x800401f0 when you update RemoteApp and Desktop Connections feeds in Windows 7 or Windows Server 2008 R2_](https://support.microsoft.com/en-us/kb/2985461)
- [KB2984972 - _Update for RDC 7.1 to support restricted administration logons on Windows 7 and Windows Server 2008 R2_](https://support.microsoft.com/en-us/kb/2984972)
- [KB2984976 - _RDP 8.0 update for restricted administration on Windows 7 or Windows Server 2008 R2_](https://support.microsoft.com/en-us/kb/2984976)

## CredSSP updates for CVE-2018-0886

mRemoteNG uses the Microsoft Terminal Services Client (MSTSC) libraries in order to make Remote Desktop connections. mRemoteNG has no control over the functionality changes implemented by Microsoft.

Relevant line of code that shows our "RDP Client" connection "object":
[`private MsRdpClient8NotSafeForScripting _rdpClient;`](https://github.com/mRemoteNG/mRemoteNG/blob/develop/mRemoteV1/Connection/Protocol/RDP/RdpProtocol.cs#L27)

Relevant MS documentation for this .NET class:
[MsRdpClient8NotSafeForScripting class](https://msdn.microsoft.com/en-us/library/mt787069(v=vs.85).aspx)



Please refer to [Microsoft's documentation](https://support.microsoft.com/en-us/help/4093492/credssp-updates-for-cve-2018-0886-march-13-2018) for full details regarding this problem.

Patched clients attempting to connect to Unpatched servers will fail with the following error:
![error](https://i.imgur.com/p3zMekR.png)

The same error will occur with MSTSC directly on a patched client attempting to connect to an unpatched server. 

Per the MS documentation, the only ways around this are to:
* Patch the servers
* set the "Encryption Oracle Remediation" policy to "Vulnerable" - refer to the MS documentation above for details:
![policy](https://i.imgur.com/I5TiOgS.png)
* Uninstall [KB4103727 ](https://support.microsoft.com/en-us/help/4103727/windows-10-update-kb4103727)