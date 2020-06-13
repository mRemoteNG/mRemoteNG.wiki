This guide will direct you in setting up your development environment.
Make sure that you have met at least all of the non-optional prerequisites.

1. [Microsoft Visual Studio 2019](https://www.visualstudio.com/downloads/) with the following workload:
   - .NET desktop development
1. Microsoft .NET Framework 4.7
   -  Already included in Windows 10 Version 1803 and Windows Server 1803 or later
1. Microsoft Terminal Service Client 6.0 or later
   - Already included in all Windows Versions > Windows XP SP2
1. [Citrix ICA Client](https://www.citrix.com/downloads/citrix-receiver.html)
   - This provides several DLL files that are necessary to build mRemoteNG
1. (**Optional**) If you would like to build the MSI installer project get [WiX toolset](https://wixtoolset.org/releases/) and the [WiX Toolset Visual Studio Extension](https://wixtoolset.org/releases/) otherwise unload the _mRemoteNGInstaller_ project in VisualStudio.
   - Version 3.10 or higher required.
1. (**Optional**) If you would like to build the Sphinx documentation install [Python](https://www.python.org/downloads/) and the following python modules:
   - sphinx
   - sphinx_rtd_theme
1. (**Optional**) If you would like to develop or test the database functionality of mRemoteNG the [Sql Server Data Tools (SSDT)](https://docs.microsoft.com/en-us/sql/ssdt/download-sql-server-data-tools-ssdt) are also highly suggested
