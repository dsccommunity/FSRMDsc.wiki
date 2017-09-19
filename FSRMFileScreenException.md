# FSRMFileScreenException

## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **Path** | Key | String | The path this FSRM File Screen applies to. ||
| **Description** | Write | String | An optional description for this FSRM File Screen. ||
| **Ensure** | Write | String | Specifies whether the FSRM File Screen should exist. |Present, Absent|
| **IncludeGroup** | Write | String[] | An array of File Groups to include in this File Screen. ||

## Description

This resource is used to configure File Screen Exceptions in File
Server Resource Manager.

## Examples

### Example 1

This configuration add a File Screen Exception that Includes 'E-mail Files' to
the path 'D:\Users'.

````powershell
Configuration Example
{
    param
    (
        [Parameter()]
        [System.String[]]
        $NodeName = 'localhost'
    )

    Import-DscResource -Module FSRMDsc

    Node $NodeName
    {
        FSRMFileScreenException DUsersFileScreenException
        {
            Path         = 'd:\users'
            Description  = 'File Screen for Blocking Some Files'
            Ensure       = 'Present'
            IncludeGroup = 'E-mail Files'
        } # End of FSRMFileScreenException Resource
    } # End of Node
} # End of Configuration
````

