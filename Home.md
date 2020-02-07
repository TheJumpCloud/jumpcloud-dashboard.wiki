## JumpCloud.Dashboard PowerShell Module

- [What is the JumpCloud.Dashboard PowerShell Module](#what-is-the-jumpclouddashboard-powershell-module)
- [How does the JumpCloud.Dashboard Module Work?](#how-does-the-jumpclouddashboard-module-work)
- [Getting Started with the JumpCloud.Dashboard PowerShell Module](#getting-started-with-the-jumpclouddashboard-powershell-module)
    - [Installation](#installation)
    - [Running the JumpCloud Dashboard](#running-the-jumpcloud-dashboard)

![home_image](./images/dashboard.png)

### What is the JumpCloud.Dashboard PowerShell Module

The JumpCloud.Dashboard PowerShell module contains a single PowerShell function **Start-JCDashboard**.

When the **Start-JCDashboard** function is called dashboards containing valuable JumpCloud directory information load within the default web browser on the local system.

### How does the JumpCloud.Dashboard Module Work?

The PowerShell terminal that calls the Start-JCDashboard command becomes the web server which hosts the webpage for the system that called the Start-JCDashboard function in the systems default browser.

The PowerShell terminal acts as a webserver using the [PowerShell Universal Dashboard web framework](https://docs.universaldashboard.io/) and only hosts the web page for the local machine.

No external systems can reach the web page hosted by the PowerShell terminal.

The webpage will continue to refresh as long as the PowerShell terminal which calls the Start-JCDashboard command stays open and operational.

The default port used by the JumpCloud.Dashboard module is **8003** on local host **127.0.0.1**.

The default refresh time is **30 seconds** for the users dashboard **60 seconds** for the systems dashboard.

When the **Start-JCDashboard** function is called
users are prompted to authenticate with a JumpCloud API key.

This API key is used to query and compile data from a JumpCloud organization using functions in the [JumpCloud Powershell module](https://github.com/TheJumpCloud/support/wiki/What-is-the-JumpCloud-PowerShell-Module).

  * *Note the JumpCloud.Dashboard module only gathers data using "GET" commands. No calls to modify directory objects are made using this module.*

Data is displayed in dashboards using functions in the [Universal Dashboard Community](https://docs.universaldashboard.io/) module. Dashboards load graphic using the [UniversalDashboard.UDunDraw](https://marketplace.universaldashboard.io/Dashboard/UniversalDashboard.UDunDraw) module.


### Getting Started with the JumpCloud.Dashboard PowerShell Module

#### Prerequisites

The JumpCloud.Dashboard PowerShell module is dependant on and requires the below modules to run:

- [JumpCloud](https://www.powershellgallery.com/packages/JumpCloud/1.15.3)
- [UniversalDashboard.Community](https://www.powershellgallery.com/packages/UniversalDashboard.Community/2.8.2)
- [UniversalDashboard.UDunDraw](https://www.powershellgallery.com/packages/UniversalDashboard.UDunDraw/1.0.2)

#### Installation

For more information on the install process, check out the [Installing the JumpCloud Dashboard Module](https://github.com/TheJumpCloud/jumpcloud-dashboard/wiki/Installing-The-JumpCloud-Dashboard-Module) wiki article.

#### Running the JumpCloud Dashboard

For more information on running the JumpCloud Dashboard, check out the [Running the JumpCloud Dashboard Module](https://github.com/TheJumpCloud/jumpcloud-dashboard/wiki/Running-The-JumpCloud-Dashboard-Module) wiki article and the [Start-JCDashboard](https://github.com/TheJumpCloud/jumpcloud-dashboard/wiki/Start-JCDashboard) documentation.