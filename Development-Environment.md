## Overview
This guide will direct you in setting up your development environment.

## Steps
1. Ensure you have met all of the [[Prerequisites]] to run mRemoteNG
1. Install Visual Studio. We support these versions:
    - [Visual Studio 2017 Community Edition](https://www.visualstudio.com/downloads/) with the following workloads:
        - .NET desktop development
        - Desktop development with C++
    - [Visual Studio 2019 Community Edition](https://www.visualstudio.com/downloads/) with the following workloads:
        - .NET desktop development
        - Desktop development with C++
        - Please note: while mRemoteNG can be built with VS2019, we are not yet accepting code which *requires* VS2019. This means that pull requests that use new compiler or C#8 features will not be accepted. We will update this note when that changes.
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


## Notes
* Code style is enforced via a top level [.editorconfig](https://docs.microsoft.com/en-us/visualstudio/ide/create-portable-custom-editor-options?view=vs-2017).
    - Changes to this file can be requested via an individual Pull Request with appropriate justifications
    - Pull Requests for the main code base that include .editorconfig will not be approved/merged without justifications for the .editorconfig changes. We may request that the .editorconfig changes be removed before the PR is accepted.