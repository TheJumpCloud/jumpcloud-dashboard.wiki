## Functional Tests

Run through the following tests to validate the JumpCloud.Dashboard module functionality prior to a release.

## Test Environments

Tests should be run on the following PowerShell/OS versions

* Windows / PowerShell 5.1
* macOS / PowerShell Core 6.3

### Test Environment Setup

Dependencies

```PowerShell
Install-Module "JumpCloud", "UniversalDashboard.Community", "UniversalDashboard.UDunDraw" -Force
```

The `JumpCloud-Dashboard` module requires the following modules to load. Install these modules prior to running through the below tests.

#### Loading the module

On the test machine you wish to run the tests on clone the JumpCloud-Dashboard repo and pull down the appropriate test branch.

Load the module using the `Import-Module` command pointed to the `JumpCloud.Dashboard.psd1` file.

```Pwsh
$DashboardModule = '~/Git/jumpcloud-dashboard/JumpCloud.Dashboard/JumpCloud.Dashboard.psd1'
Import-Module $DashboardModule
```

### Start-JCDashboard Tests

For all tests use the `-NoUpdate` param. This parameter prevents the module from attempting to update to the latest version.

### Default 

```PowerShell
Start-JCDashboard -NoUpdate
```

### LastContactDays param

```PowerShell
Start-JCDashboard -NoUpdate -LastContactDays
```

### RefreshInterval param  

```PowerShell
Start-JCDashboard -NoUpdate -RefreshInterval
```
