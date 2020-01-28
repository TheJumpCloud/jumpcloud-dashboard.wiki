## Updating .psd1

### Version Number (Required) 

```Pwsh
 # Version number of this module.
    ModuleVersion     = '0.0.8'
```

Increment module version.

### Release Notes (Optional)

```Pwsh
            # ReleaseNotes of this module
            ReleaseNotes               = 'Welcome to the JumpCloud Dashboard.
To get started run the command: Start-JCDashboard'
```

Update release notes if applicable. 

## Publishing 

```
Publish-Module -Path .\JumpCloud.Dashboard\ -NuGetApiKey $NugetAPIKey
```

Update $NugetAPIKey with your API key
Be sure the Pwsh terminal is in the parent directory of the JumpCloud.Dashboard folder. 
