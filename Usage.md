# Usage
The CLI is the primary interface to the DevAudit program and is suitable both for interactive use and for non-interactive and batch use in scheduled tasks, shell scripts, CI build pipelines and post-build tasks in developer IDEs.
Concepts
---
####Audit Target
Represents a logical group of auditing functions. DevAudit currently supports the following audit targets:

- **Package Source**. A package source manages application and library dependencies using a package manager. Package managers install, remove or update applications and library dependencies for an operating system like Debian Linux, or for a development langauge or framework like .NET or nodejs. Examples of package sources are dpkg, yum, Chocolatey, and Bower.
- **Application**. An application like Drupal. DevAudit can audit applications and application modules and plugins against vulnerabilities reported for specific versions. DevAudit can also audit application configurations for known vulnerabilities and perform static analysis on application code looking for known weaknesses. 
- **Application Server**. Application servers provide continuously running services or daemons like a web or database server for other applications to use, or for users to access services like authentication. Examples of application servers are the OpenSSH sshd and Apache httpd serverz. DevAudit can audit application server modules and plugins against vulnerabilities reported for specific versions as well as audit server configuration
- **Code Project**. A code project is a collection of source code files used to build an appllication or module. Code Projects can be audited using static analysis of source code to find known weaknesses and potential vulnerabilities, in addition to package source auditing of development dependencies installed by package managers like NuGet and Bower.

####Audit Environment
Represents a logical environment where audits against audit targets are executed. Audit environments abstract the I/O and command executions required for an audit and allow identical functions to be performed against audit targets on whatever physical or network location the target's files and executables are located. There are 3 audit environments currently supported by DevAudit:

- **Local**. This is the default audit environment where audits are executed on the local machine.
- **SSH**. Audits are executed on a remote host connected over SSH.
- **Docker**. Audits are executed on a Docker container image.

####Audit Options
These are different options that can be enabled for the audit. You can specify options that apply to the DevAudit program for example, to run in non-interactive mode, as well as options that apply to the target e.g if you set the AppDevMode option for auditing ASP.NET applications to true then certain audit rules will not be enabled. 

Basic Usage
---
The basic DevAudit syntax is:

	devaudit TARGET [ENVIRONMENT] | [OPTIONS]
where `TARGET` specifies the audit target `ENVIRONMENT` specifies the audit environment and `OPTIONS` specifies the options for the audit target and environment. There are 2 ways to specify options: program options and general audit options that apply to more than one target can be specified directly on the command-line as parameters . Target-specific options can be specified with the `-o` options using the format:
`-o OPTION1=VALUE1,OPTION2=VALUE2,....`

When specifying file paths, an @ prefix before a path indicates to DevAudit that this path is relative to the root directory of the audit target e.g if you specify: 
`-r c:\myproject -c @app2.config`
DevAudit considers the path to the configuration file as c:\myproject\app2.config
Audit Targets
---
####Package Sources
`dpkg`   Do a package audit of a Dpkg package source.

`yum`    Do a package audit of a Yum package source.

`rpm`    Do a package audit of an RPM package source.

`msi`    Do a package audit of the Windows Installer MSI package source on Windows machines.

`choco`  Do a package audit of packages installed by the Choco package manager.

`oneget` Do a package audit of the OneGet package source on Windows.

####Applications
`aspnet` Do an application audit on a ASP.NET application. The relevant options are:
- `-r --root-directory` Specifies the root directory of the application. This is just the top-level application directory that contains files like Global.asax and Web.config.
- `-b --application-binary` Specifies the application binary. The is the .NET assembly that contains the application's .NET bytecode. This file is usually a .DLL and located in the bin sub-folder of the ASP.NET application root directory.
- `-c --configuration-file` or `-o AppConfig=configuration-file` Specifies the ASP.NET configuration file. You can override the default file @Web.config
- `-r --root-directory` Specify the root directory of the application. This is just the top-level directory of your Drupal install.

`drupal7` Do an application audit on a Drupal 7 application.
- `-r --root-directory` Specify the root directory of the application. This is just the top-level directory of your Drupal 7 install.

####Application Servers
`sshd` Do an application server audit on an OpenSSH sshd-compatible server. The relevant audit options are:
- `-r --root-directory` Specifies the root directory of the server. This is just t.
- `-c --configuration-file` Specifies the server configuration file. The is 

`drupal8` Do an application audit on a Drupal 8 application.
- `-r --root-directory` Specify the root directory of the application. This is just the top-level directory of your Drupal install.

`drupal7` Do an application audit on a Drupal 7 application.
- `-r --root-directory` Specify the root directory of the application. This is just the top-level directory of your Drupal 7 install.

###Environments

There are 3 kinds of audit environment supported: local, remote hosts over SSH, and Docker containers. Local environments are used by default when no other environment options are specified.

####SSH
An SSH environment is specifed by the following options:`-s SERVER -u USER [-k KEYFILE] [-p | --password-text PASSWORD]`
 
    
`-s SERVER` Specifies the remote host or IP to connect to via SSH.
`-k KEYFILE` Specifies the OpenSSH compatible private key file to use to cinnect to the remote server.. Currently only RSA or DSA keys in files in the PEM format are supported.
`-p` Provide a prompt with local echo disabled for interactive entry of the server password or key file passphrase.
`--password-text PASSWORD` Specify the server password or key file passphrase as plaintext on the command-line.

####Docker Container

A Docker container environment is specified by the following options: `-i CONTAINER_NAME | -i CONTAINER_ID`
`CONTAINER_(NAME|ID)` Specifes the name or id of a running Docker container to connect to. The container must be already running. 


#### Program Options
`-n --non-interactive` Run DevAudit in non-interactive mode with all interactive features and animations of the CLI disabled. This mode is necessary for running DevAudit in shell scripts for instance otherwise errors will occure when DevAudit attempts to use interactive console features. 

`-d --debug` Run DevAudit in debug mode. This will print a variety of informational and diagnostic messages. This mode is used for troubleshooting DevAudit errors and bugs.

