## Installing the JumpCloud.Dashboard PowerShell Module

- [Installing the JumpCloud.Dashboard PowerShell Module](#installing-the-jumpclouddashboard-powershell-module)
  - [Supported Platforms](#supported-platforms)
  - [Installing the JumpCloud Dashboard](#installing-the-jumpcloud-dashboard)

### Supported Platforms

The JumpCloud.Dashboard module is supported on the following versions of PowerShell

* PowerShell Core Versions > 6.2 on Mac, Windows, and Linux
  - On a Mac or Linux machine and need to install PowerShell? See [Installing PowerShell on Mac and Linux](https://github.com/TheJumpCloud/support/wiki/Installing-PowerShell-on-Mac-and-Linux)
* Windows PowerShell > 5.0

The JumpCloud.Dashboard module is dependant on and requires the below modules to run:
* [JumpCloud](https://www.powershellgallery.com/packages/JumpCloud/1.15.3)
* [UniversalDashboard.Community](https://www.powershellgallery.com/packages/UniversalDashboard.Community/2.8.2)
* [UniversalDashboard.UDunDraw](https://www.powershellgallery.com/packages/UniversalDashboard.UDunDraw/1.0.2)

### Installing the JumpCloud Dashboard

Installing the JumpCloud.Dashboard module can be done by running a single PowerShell command to install the module and its dependencies.

Run the following command to install the JumpCloud.Dashboard module:

```PowerShell
Install-Module  "UniversalDashboard.Community", "UniversalDashboard.UDunDraw", "JumpCloud",  "JumpCloud.Dashboard"  -Force -Scope CurrentUser
```

- On a Mac or Linux machine and need to install PowerShell? See [Installing PowerShell on Mac and Linux](https://github.com/TheJumpCloud/support/wiki/Installing-PowerShell-on-Mac-and-Linux)