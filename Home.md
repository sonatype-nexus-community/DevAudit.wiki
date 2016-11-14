# DevAudit: Development Auditing
![Screenshot of DevAudit package source audit](https://lh3.googleusercontent.com/tR98RwJops5G97vjm6-lXWHAxAhLA_pvan7qKF9wrxJttPt6C8VW9kGnruvPnUJ7q1jV2exWGH9w=w1382-h957-no)

![Screenshot of DevAudit configuration audit](https://lh3.googleusercontent.com/ZLnNFiFH-4KSFhE9Tvwqwz1jYUKpaxwlUhL7Zg_4Xojhp465fo4_armzWZ6kCIqE7C31qmQpcfuG=w1440-h957-no)
##About
DevAudit is an open-source, cross-platform, multi-purpose security auditing tool targeted at developers and DevOps practitioners that detects security vulnerabilities at all levels of the software development process. DevAudit provides a wide array of auditing capabilities that automate security practices and implementation of security auditing in the software development life-cycle. DevAudit can scan your operating system and application package dependencies, application server configurations, and application source code for potential vulnerabilities based on data aggregated by OSS Index from a wide array of sources and data feeds such as the NVD CVE data feed, Debian Security Tracker feed, Drupal Security Advisories, and several others. Support for other vulnerability databases like vulners.com is also planned.

## Features
* **Cross-platform with a Docker image also available.** DevAudit runs on Windows and Linux with *BSD and Mac support coming and ARM Linux a possibility. Only an up-to-date version of .NET or Mono is required to run DevAudit. A [DevAudit Docker image](https://hub.docker.com/r/ossindex/devaudit/) can also be pulled from Docker Hub and run on Linux without the need to install Mono.


* **CLI interface** DevAudit has a CLI interface with an option for non-interactive output and can be easily integrated into CI build pipelines or as post-build tasks in developer IDEs.

* **Audit operating system and development package dependencies.** DevAudit audits packages installed with the dpkg and yum/rpm Linux package mangers, Chocolatey, Windows MSI and OneGet installed applications and packages on Windows, and the NuGet v2, Bower, and Composer package managers for .NET and nodejs and PHP development. Support for many more is coming.

* **Audit application server configurations.** DevAudit audits the server configuration for OpenSSH sshd, Apache httpd, MySQL and Nginx with many more coming. Configuration auditing is based on the [Alpheus](https://github.com/allisterb/Alpheus) library and configuration rules are stored in YAML text files. Support for many more servers and applications is coming.
 
* **Audit application code by static analysis.** DevAudit currently supports static analysis of PHP7 code, and C# code via Roslyn. Analyzers reside in external script files and can be fully customized based on the needs of the developer. Support for many more languages and external static code analysis tools is coming.

* **Remote auditing**. DevAudit can connect to remote hosts via SSH with identical auditing features available in remote environments as in local environments. Support for other remote protocols like WinRM is also planned.

* **PowerShell** support*. DevAudit can also be run as a PowerShell module.
