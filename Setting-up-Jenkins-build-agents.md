## Overview
This guide will walk you through creating a new Jenkins build agent and linking it to the Jenkins master for use in builds of mRemoteNG.


## Prerequisites
- Access to the mRemoteNG AWS instance and permissions to launch instances


## Steps to create from snapshot
### Launch instance
1. Go to Services -> EC2
1. Launch a new instance


## Steps to create from scratch
### Create the machine in AWS
1. Go to Services -> EC2
1. Launch a new instance
 - AMI: Microsoft Windows Server 2012 R2 Base
 - Type: t2.micro (can support up to 2 build processes)
 - Network: Jenkins-Net
 - Subnet: PrivateJenkinsSubnet
 - Storage: 60 GB - General Purpose SSD (GP2)
 - Tag:
 - Security Groups: Jenkins-MasterAgent-Communication

## Setup the development environment on the new server

## Setup server to be a Jenkins agent
1. Install the most recent Java JRE
1. Setup Cygwin
 1. Download and install the most recent version https://cygwin.com/install.html
1. Setup Git
 1. Download and install the most recent version https://git-scm.com/downloads
1. Create folder C:\jenkins

## Further Resources
- https://wiki.jenkins-ci.org/display/JENKINS/Distributed+builds
- https://wiki.jenkins-ci.org/display/JENKINS/SSH+slaves+and+Cygwin
- http://www.noah.org/ssh/cygwin-sshd.html