## Overview
This guide will walk you through creating a new Jenkins build agent and linking it to the Jenkins master for use in builds of mRemoteNG.


## Prerequisites
- Access to the mRemoteNG AWS instance and permissions to launch instances
- Access to create nodes in the mRemoteNG Jenkins instance


## Steps to create from snapshot
### Launch instance
1. Go to Services -> EC2
1. Launch a new instance


## Steps to create from scratch
### Create the machine in AWS
1. Go to Services -> EC2
1. Launch a new instance
   - **AMI:** Microsoft Windows Server 2012 R2 Base
   - **Type:** t2.micro (can support up to 2 build processes)
   - **Network:** Jenkins-Net
   - **Subnet:** PrivateJenkinsSubnet
   - **Storage:** 80 GB - General Purpose SSD (GP2)
   - **Tag:**
   - **Security Groups:** Jenkins-MasterAgent-Communication

## Setup the development environment on the new server
1. Install Visual Studio 2015 Community Edition
1. Install NuGet to C drive. (C:\nuget.exe)
1. Install WIX to C drive. (C:\wix.exe)

## Setup server to be a Jenkins agent
1. Install the most recent Java JRE
1. Setup Cygwin
   1. Download and install the most recent version https://cygwin.com/install.html
1. Setup Git
   1. Download and install the most recent version https://git-scm.com/downloads
1. Create folder C:\jenkins

## Add server as a Jenkins build agent
1. Login to Jenkins web UI
1. Manage Jenkins -> Manage Nodes -> New Node
    1. **Name:** Name the node based on existing naming conventions
    1. **Type:** Permanent agent
    1. **# of executors:** Based on system resources. For `t2.micro` instances, set this to 2
    1. **Remote root directory:** C:\jenkins
    1. **Labels:** windows
    1. **Usage:** Use this node as much as possible
    1. **Launch method:** Launch slave agents via SSH
         1. **Host:** AWS private dns name
         1. **Credentials:** select the credentials for the windows agent
         1. **Host Key Verification Strategy:** Manually trusted key verification strategy
    1. **Availability:** Keep this agent online as much as possible

## Further Resources
- https://wiki.jenkins-ci.org/display/JENKINS/Distributed+builds
- https://wiki.jenkins-ci.org/display/JENKINS/SSH+slaves+and+Cygwin
- http://www.noah.org/ssh/cygwin-sshd.html