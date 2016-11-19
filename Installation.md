     _____               _______           __ __ __
    |     \.-----.--.--.|   _   |.--.--.--|  |__|  |_
    |  --  |  -__|  |  ||       ||  |  |  _  |  |   _|
    |_____/|_____|\___/ |___|___||_____|_____|__|____|  

###Requirements
DevAudit is a .NET 4.6 application. You will need either the Microsoft .NET Framework 4.6 runtime on Windows, or Mono 4.4+ on Linux. .NET 4.6 should be already installed on most recent versions of Windows, if not then it is available as a Windows feature that can be turned on or installed from the Programs and Features control panel applet on consumer Windows, or from Add Roles and Features option in Server Manager on server versions of Windows. For older versions of Windows, the .NET 4.6 installer from Microsoft can be found [here](https://www.microsoft.com/en-us/download/details.aspx?id=48130).

On Linux You must have a recent version (4.4.* or higher) of Mono. Check that the existing Mono packages provided by your distro are at least for Mono version 4.4 and above, otherwise you may have to install Mono packages manually.  Installation instructions for the most recent packages provided by the Mono project for several major Linux distros is [here](http://www.mono-project.com/docs/getting-started/install/linux/) It is recommended you have the mono-devel package installed as this will reduce the chances of missing assemblies.
 

## Installation
DevAudit can be installed by the following methods: 

1. Building from source.
2. On Windows or Linux using the release archive file downloaded from Github.
3. On Windows using the release MSI installer downloaded from Github.
4. On Windows using the Chocolatey package manager.
5. On Linux by pulling the DevAudit image from Docker Hub.

### Building from source on Linux

1. Pre-requisites: Mono 4.4+ and the mono-devel package which provides the compiler and other tools needed for building Mono apps. Check that the existing Mono packages provided by your distro are at least for Mono version 4.4 and above, otherwise you may have to install Mono packages manually.  Installation instructions for the most recent packages provided by the Mono project for several major Linux distros is [here](http://www.mono-project.com/docs/getting-started/install/linux/)

2. Clone the DevAudit repository from https://github.com/OSSIndex/DevAudit.git

3. Run the build.sh script in the root DevAudit directory. DevAudit should compile without any errors.

4. Run ./devaudit --help and you should see the DevAudit version and help screen printed.

### Building from source on Windows

1. Pre-requisites: You must have one of:
    * A [.NET Framework 4.6](http://getdotnet.azurewebsites.net/target-dotnet-platforms.html) SDK or developer pack.
    * Visual Studio 2015.
  
2. Clone the DevAudit repository from https://github.com/OSSIndex/DevAudit.git

3. Run the build.cmd script in the root DevAudit directory. DevAudit should compile without any errors.

4. Run ./devaudit --help and you should see the DevAudit version and help screen printed.

### Installing from the release archive files on Windows on Linux
1. Download the latest release archive file for Windows e.g DevAudit-0.2.0-Windows.zip or for Linux e.g DevAudit-0.2.0-Linux.tgz from the project [releases](https://github.com/OSSIndex/DevAudit/releases) page. Unpack this file to a directory.

2. From the directory where you unpacked the release archive run devaudit --help on Windows or ./devaudit --help on Linux. You should see the version and help screen printed.

3. Add the install directory into your PATH environment variable

### Installing using the MSI Installer on Windows

The MSI installer for a release can be found on the release page.

1. Click on the [releases](https://github.com/OSSIndex/DevAudit/releases) link near the top of the page.
2. Identify the release you would like to install.
3. A "DevAudit.exe" link should be visible for each release that has a pre-built installer.
4. Download the file and execute the installer. You will be guided through a simple installation.
6. Open a *new* command prompt or PowerShell window in order to have DevAudit in path.
7. Run DevAudit.

### Installing on Windows using Chocolatey

DevAudit is also available on [Chocolatey](https://chocolatey.org/packages/devaudit/1.0.1)

1. Install [Chocolatey](https://chocolatey.org).
2. Open an admin console or PowerShell window.
3. Type `choco install devaudit`
4. Run DevAudit.