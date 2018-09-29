## Overview
This guide will direct you in setting up your development environment.

## Steps
1. Ensure you have met all of the [[Prerequisites]] to run mRemoteNG
1. Install Visual Studio. We support these versions:
    - [Visual Studio 2015 Community Edition](https://www.visualstudio.com/en-us/products/visual-studio-community-vs.aspx) with the following additional features:
        - Programming Languages → Visual C++ (install all sub features)
    - [Visual Studio 2017 Community Edition](https://www.visualstudio.com/downloads/) with the following workloads:
        - .NET desktop development
        - Desktop development with C++
1. Download and install [Citrix Receiver](https://www.citrix.com/downloads/citrix-receiver.html)
   - This provides several DLL files that are necessary to build mRemoteNG
1. Within Visual Studio, install the following Extensions
   - [NUnit 3 Test Adapter](https://www.nuget.org/packages/NUnit3TestAdapter/)
       - This allows you to run the unit tests on your local machine. This is optional but highly suggested.
   - (Optional) Install the WiX toolset and Visual Studio extension. This is necessary for loading and building the MSI installer project.
   - [Wix Toolset Visual Studio 2017 Extension](https://marketplace.visualstudio.com/items?itemName=RobMensching.WixToolsetVisualStudio2017Extension)
   - [WiX Toolset](http://wixtoolset.org/releases/) (Install the latest if possible. Version 3.10 or higher required.)
1. If you would like to develop or test the database functionality of mRemoteNG, the following are also highly suggested:
    - [Sql Server Data Tools (SSDT)](https://docs.microsoft.com/en-us/sql/ssdt/download-sql-server-data-tools-ssdt)