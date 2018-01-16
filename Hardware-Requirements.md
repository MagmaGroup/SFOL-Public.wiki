## General

### Servers - Usually 4 are required
1. one [**Build** server](#build-and-test-not-stress-environments)  -IIS, UDI, OPC, SQL Server
2. one [**Test** server](#build-and-test-not-stress-environments) -IIS, UDI, OPC, SQL Server
3. [**Production** environment](#production) - One IIS/UDI/OPC Server and one SQL Server

### Additional Requirements
1. User Accounts
2. Label Printing (If applicable)


## Production

The following table specifics the hardware and software requirements of a standard SFOL production environment.
Requirements may change depending on the specific solution provided 

||Database Server|Web Server|Client PC|
|-|--------------|----------|---------|
|OS|Windows 2012|Windows 2012|Windows 7 + (not CE or embedded)
|RAM|64 GB|32 GB|4 GB|
|CPU cores|8|4|2
|DISK|OS Disk 100GB|OS Disk 100 GB|Requirements for OS and IE|
||Data/Log Disk **preferably fast storage** * 200 GB|50 GB support disk|
|Software|SQL Server 2014+ standard or enterprise edition|IIS, MSMQ|IE version 11.0**|
|.NET Framework|4.62|4.62||

\* The speed of the disk is the bottleneck of the database performance (which is the bottleneck of the whole system) - physical server disks are usually not enough as the database gets bigger. you will need some SSD or enterprise storage solution.

\** for SFOL version 7 (HTML 5.0) a webkit browser is required (i.e Chrome, Safari, Firefox, Edge)


## Build and Test (not stress) environments
As part of the development and testing process, two more environments are required - Build and Test. These environments are not used for stress therefore we may settle for a single server (for web and db) per environment which may have less resources. Software versions of OS and SQL must be the same as the production environment 

||Test/Build Server|
|-|--------------|
|OS|Windows 2012|
|RAM|16 GB|
|CPU cores|4|
|DISK|OS Disk 100GB|
||Data/Log Disk **preferably fast storage** * 200 GB|
|Software|SQL Server 2014+ (may use developer free edition if available), IIS, MSMQ
|.NET Framework|4.62|4.62||

## User Accounts

|username|Type|Purpose|Requirements|
|--------|----|-------|------------|
|sfolservice|Active Directory|The Service account for all SFOL components (IIS, UDI)|Member of the local Administrators group on every SFOL server


## Label Printing

### BarTender

### Loftware
