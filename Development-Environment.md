## Overview
This guide will direct you in setting up your development environment.

## Prerequisites
- Windows 7 + SP1 or higher
- If you are running Windows 7, you will also need [KB2592687](https://support.microsoft.com/en-us/kb/2592687)
 - To verify that you have the required update, you can run the following command in PowerShell:  
`gwmi win32_quickfixengineering | ?{($_.HotFixID -eq "KB2592687")}`

## Steps
1. Install [Visual Studio 2015 Community Edition](https://www.visualstudio.com/en-us/products/visual-studio-community-vs.aspx) with the following additional features:
 - Programming Languages → Visual C++ (install all sub features)
1. Download and install [Citrix Receiver](https://www.citrix.com/downloads/citrix-receiver.html)
1. Install [WiX Toolset](http://wixtoolset.org/) (version 3.10 or higher)
1. Within Visual Studio 2015, install the following Extensions
 - NUnit 3 Test Adapter
 - WiX Toolset