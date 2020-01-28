## Updating .psd1

### Version Number (Required) 

```Pwsh
 # Version number of this module.
    ModuleVersion     = '0.0.8'
```

Increment module version. The version must be a different number than the current published version. 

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


## Testing

Have another machine or VM with the current JumpCloud.Dashboard module installed. Update the JumpCloud.Dashboard module and call Start-JCDashboard on this test machine. The new module should install and the release notes should populate. Ensure new functionality of module update load on test machine. 

The -RequiredVersion parameter of Install-Module can also be used to install previous versions of the JumpCloud.Dashboard module. 